---
title: "Transactional Outbox 패턴 정리"
date: 2026-12-02
last_modified_at: 2026-12-02
categories: [dev, design]
tags: [study note, outbox, kafka, messaging, distributed-system, event-driven, cdc]
toc: true
comments: true
---

## Summary

- **이중 쓰기 문제**: DB 커밋과 메시지 발행은 하나의 트랜잭션으로 묶을 수 없다. 어느 순서로 하든 둘 사이에서 장애가 나면 "저장됐는데 발행 안 됨" 또는 "발행됐는데 저장 안 됨"이 생긴다
- Transactional Outbox는 **이벤트를 메시지 브로커 대신 같은 DB의 outbox 테이블에 비즈니스 데이터와 함께 커밋**하고, 별도의 **릴레이가 커밋된 이벤트만 브로커로 전달**하는 패턴이다 — 원자성을 로컬 트랜잭션으로 해결한다
- 릴레이 방식은 **폴링**(구현 단순, 주기만큼 지연, DB 부하)과 **CDC**(Debezium으로 DB 로그를 읽음, 지연 낮음, 운영 컴포넌트 추가)가 있다
- Outbox가 보장하는 것은 **최소 한 번(at-least-once)** 전달이다. 릴레이는 발행 후 상태 갱신 전에 죽으면 다시 보내므로 **컨슈머의 멱등 처리가 반드시 필요**하다
- 순서가 중요하면 **애그리거트 ID를 파티션 키**로 쓰고, outbox 테이블은 발행 완료 건을 **주기적으로 정리**한다

---

## 이중 쓰기 문제 (Dual Write)

주문이 생성되면 `OrderCreated` 이벤트를 Kafka로 발행해 알림 · 포인트 서비스가 처리하게 하고 싶다.

### 방법 1: 트랜잭션 안에서 발행

```java
@Transactional
public void createOrder(OrderRequest request) {
    Order order = orderRepository.save(Order.from(request));
    kafkaTemplate.send("order-created", OrderCreatedEvent.from(order)); // 발행
    // ... 이후 로직에서 예외 → DB 롤백
}
```

```text
DB 저장 ──▶ Kafka 발행 (성공) ──▶ 예외 발생 ──▶ DB 롤백
결과: 존재하지 않는 주문에 대한 이벤트가 이미 나갔다 (유령 이벤트)
```

Kafka 발행은 DB 트랜잭션에 참여하지 않으므로 **롤백되지 않는다**.

### 방법 2: 커밋 후 발행

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void publish(OrderCreatedEvent event) {
    kafkaTemplate.send("order-created", event);
}
```

```text
DB 커밋 (성공) ──▶ 서버 다운 / Kafka 장애 ──▶ 발행 안 됨
결과: 주문은 있는데 이벤트가 영원히 유실된다
```

### 근본 원인

| 순서 | 실패 지점 | 결과 |
|---|---|---|
| 발행 → 커밋 | 커밋 실패 | 유령 이벤트 |
| 커밋 → 발행 | 발행 실패 / 서버 다운 | 이벤트 유실 |

DB와 메시지 브로커는 **서로 다른 시스템**이라 하나의 원자적 연산으로 묶을 수 없다. 분산 트랜잭션(2PC, XA)으로 묶을 수는 있지만 Kafka는 XA를 지원하지 않고, 지원하더라도 무겁고 가용성을 떨어뜨린다.

---

## Transactional Outbox

**"메시지 발행"을 "DB에 쓰기"로 바꾸면** 로컬 트랜잭션 하나로 원자성을 얻을 수 있다.

```text
┌────────────── 하나의 로컬 트랜잭션 ──────────────┐
│  INSERT INTO orders (...)                       │
│  INSERT INTO outbox (aggregate_id, type, payload)│
└───────────────────── COMMIT ────────────────────┘
                          │
                          ▼
              ┌──── Message Relay ────┐
              │ 커밋된 outbox 행을 읽어  │
              │ Kafka로 발행           │
              └───────────┬───────────┘
                          ▼
                       Kafka ──▶ Consumer (알림, 포인트)
```

1. 비즈니스 데이터와 **이벤트 레코드를 같은 트랜잭션**으로 저장한다 — 둘 다 커밋되거나 둘 다 롤백된다
2. 별도의 **릴레이(relay)**가 outbox 테이블에서 아직 발행되지 않은 이벤트를 읽어 브로커로 보낸다
3. 발행에 성공하면 해당 레코드를 발행 완료로 표시(또는 삭제)한다

트랜잭션이 롤백되면 outbox 레코드도 없으므로 **유령 이벤트가 없고**, 커밋되면 레코드가 DB에 남아 있으므로 릴레이가 언젠가 반드시 보낸다 — **유실이 없다**.

### outbox 테이블

```sql
CREATE TABLE outbox (
    id             BIGINT PRIMARY KEY AUTO_INCREMENT,
    event_id       CHAR(36)     NOT NULL UNIQUE,   -- 컨슈머 멱등 처리용
    aggregate_type VARCHAR(50)  NOT NULL,          -- 'Order'
    aggregate_id   VARCHAR(50)  NOT NULL,          -- 파티션 키
    event_type     VARCHAR(100) NOT NULL,          -- 'OrderCreated'
    payload        JSON         NOT NULL,
    status         VARCHAR(20)  NOT NULL DEFAULT 'PENDING',
    created_at     DATETIME(6)  NOT NULL,
    published_at   DATETIME(6)
);
CREATE INDEX idx_outbox_status_created ON outbox (status, created_at);
```

### 저장

```java
@Transactional
public Long createOrder(OrderRequest request) {
    Order order = orderRepository.save(Order.from(request));

    outboxRepository.save(OutboxEvent.of(
            "Order", order.getId().toString(), "OrderCreated",
            objectMapper.writeValueAsString(OrderCreatedPayload.from(order))));

    return order.getId();
}
```

도메인 이벤트(`ApplicationEventPublisher`)를 쓴다면 `@TransactionalEventListener(phase = BEFORE_COMMIT)` 리스너에서 outbox에 저장해도 같은 트랜잭션에 포함된다.

---

## 릴레이 방식

### 폴링 (Polling Publisher)

```java
@Component
@RequiredArgsConstructor
public class OutboxRelay {

    @Scheduled(fixedDelay = 1000)
    @Transactional
    public void relay() {
        List<OutboxEvent> events = outboxRepository.findPendingForUpdate(100); // FOR UPDATE SKIP LOCKED

        for (OutboxEvent event : events) {
            try {
                kafkaTemplate.send(event.getTopic(), event.getAggregateId(), event.getPayload())
                        .get(5, TimeUnit.SECONDS);       // 발행 성공 확인
                event.markPublished();
            } catch (Exception e) {
                event.increaseRetry();                   // 다음 주기에 재시도
                break;                                    // 순서 보장을 위해 중단
            }
        }
    }
}
```

```sql
SELECT * FROM outbox
WHERE status = 'PENDING'
ORDER BY id
LIMIT 100
FOR UPDATE SKIP LOCKED;   -- 릴레이 인스턴스가 여럿이어도 같은 행을 중복 처리하지 않는다
```

| 장점 | 단점 |
|---|---|
| 구현이 단순하다 — 스케줄러 + 쿼리 | 폴링 주기만큼 **지연** |
| 추가 인프라 불필요 | 주기적인 쿼리로 **DB 부하** |
| 동작을 이해하기 쉽다 | 서버가 여러 대면 중복 실행 방지 필요 (`SKIP LOCKED`, ShedLock) |

### CDC (Change Data Capture)

```text
INSERT outbox ──▶ DB 트랜잭션 로그 (MySQL binlog / PostgreSQL WAL)
                         │
                         ▼
                 Debezium (Kafka Connect)  ── 로그를 읽어 ──▶ Kafka
```

DB가 원래 기록하는 **변경 로그를 읽어서** 발행한다. Debezium은 outbox 테이블용 변환기(Outbox Event Router)를 제공해 `aggregate_type`으로 토픽을, `aggregate_id`로 메시지 키를 정한다.

| 장점 | 단점 |
|---|---|
| 지연이 매우 낮다 (거의 실시간) | Kafka Connect · Debezium **운영 부담** |
| DB에 폴링 쿼리 부하가 없다 | binlog / WAL 설정, 권한 필요 |
| 커밋 순서대로 읽는다 | 장애 시 디버깅 지점이 늘어난다 |

### 선택 기준

| 상황 | 선택 |
|---|---|
| 초 단위 지연 허용, 팀 규모가 작다, 인프라를 늘리기 부담 | 폴링 |
| 이벤트 양이 많고 지연이 중요하다, Kafka Connect 운영 경험 | CDC |

---

## 전달 보장 — 최소 한 번

```text
릴레이: Kafka 발행 성공 ──▶ (서버 다운) ──▶ status 갱신 못 함
재시작: 같은 이벤트를 다시 발행
```

Outbox는 **유실은 막지만 중복은 막지 못한다**. 발행과 상태 갱신 사이에 장애가 나면 같은 이벤트가 두 번 나간다. Kafka 컨슈머도 처리 후 오프셋 커밋 전에 죽으면 같은 메시지를 다시 받는다.

| 전달 보장 | 의미 | 대가 |
|---|---|---|
| At-most-once | 최대 한 번 — 유실 가능, 중복 없음 | 데이터 유실 |
| **At-least-once** | 최소 한 번 — 유실 없음, **중복 가능** | 컨슈머 멱등 처리 필요 |
| Exactly-once | 정확히 한 번 | 시스템 경계를 넘으면 사실상 "at-least-once + 멱등 처리"로 구현 |

그래서 Outbox는 항상 **멱등 컨슈머**와 짝을 이룬다. outbox 레코드에 `event_id`(UUID)를 두는 이유다.

```java
@KafkaListener(topics = "order-created")
@Transactional
public void on(OrderCreatedEvent event) {
    if (processedEventRepository.existsById(event.eventId())) return; // 이미 처리
    pointService.earn(event.memberId(), event.amount());
    processedEventRepository.save(new ProcessedEvent(event.eventId()));
}
```

멱등 처리 방법은 별도 글에서 더 자세히 정리한다.

---

## 순서 보장

같은 주문에 대해 `OrderCreated → OrderPaid → OrderCanceled` 순서가 바뀌면 안 된다.

| 지점 | 순서 보장 방법 |
|---|---|
| outbox → 릴레이 | `id`(또는 커밋 순서)로 정렬해 읽는다. 발행 실패 시 **뒤 이벤트를 먼저 보내지 않는다** |
| Kafka | **같은 키는 같은 파티션** — `aggregate_id`를 메시지 키로. Kafka는 파티션 안에서만 순서를 보장한다 |
| 컨슈머 | 파티션당 하나의 스레드가 순서대로 처리 |

전체 순서가 아니라 **애그리거트 단위의 순서**만 보장하면 충분한 경우가 대부분이다. 순서가 깨질 가능성에 대비해 컨슈머가 이벤트의 버전 · 시각을 보고 오래된 이벤트를 무시하게 할 수도 있다.

---

## 운영 고려사항

| 항목 | 방법 |
|---|---|
| 테이블 증가 | 발행 완료 건을 보존 기간(예: 7일) 후 배치 삭제, 또는 날짜 파티셔닝 후 파티션 drop |
| 폴링 쿼리 성능 | `(status, created_at)` 인덱스, 발행 완료 건이 많이 쌓이지 않게 정리 |
| 계속 실패하는 이벤트 | 재시도 횟수 상한 → `FAILED` 상태로 전환하고 알림, 원인 수정 후 재처리 |
| 모니터링 | `PENDING` 건수, 가장 오래된 `PENDING`의 나이(지연), 실패 건수 |
| 페이로드 | 컨슈머가 다시 조회하지 않아도 되게 필요한 정보를 담되, 스키마 버전을 관리 |

---

## 대안과 비교

| 방법 | 원자성 | 복잡도 | 비고 |
|---|---|---|---|
| 트랜잭션 안에서 발행 | X (유령 이벤트) | 낮음 | |
| 커밋 후 발행 (`AFTER_COMMIT`) | X (유실) | 낮음 | 유실돼도 되는 이벤트엔 충분 |
| 2PC / XA | O | 높음 | Kafka 미지원, 가용성 저하 |
| **Transactional Outbox** | O (로컬 트랜잭션) | 중간 | at-least-once + 멱등 컨슈머 |
| 이벤트 소싱 | O (이벤트가 곧 저장소) | 매우 높음 | 저장 모델 자체를 바꾼다 |

---

## Reference

- [Chris Richardson — Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Chris Richardson — Pattern: Polling publisher](https://microservices.io/patterns/data/polling-publisher.html)
- [Chris Richardson — Pattern: Transaction log tailing](https://microservices.io/patterns/data/transaction-log-tailing.html)
- [Debezium Docs — Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Confluent — Message Delivery Guarantees](https://docs.confluent.io/kafka/design/delivery-semantics.html)
- Chris Richardson, *마이크로서비스 패턴* — 3장 프로세스 간 통신 (트랜잭셔널 메시징)
