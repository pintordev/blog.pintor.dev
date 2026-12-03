---
title: "멱등성과 중복 요청 처리 정리"
date: 2026-12-03
last_modified_at: 2026-12-03
categories: [dev, design]
tags: [study note, idempotency, distributed-system, kafka, api-design, retry]
toc: true
comments: true
---

## Summary

- 분산 시스템에서 **"요청이 처리됐는지 알 수 없는 상황"은 반드시 생긴다** — 타임아웃, 응답 유실, 재시도, 메시지 재전달. 그래서 같은 요청이 여러 번 도착해도 결과가 한 번 처리한 것과 같아야 한다. 이것이 **멱등성**이다
- 멱등성은 **응답이 아니라 서버 상태**를 기준으로 한다. `SET x = 5`는 멱등하고 `x = x + 1`은 멱등하지 않다 — 가능하면 연산 자체를 **절대값 설정**으로 바꾸는 것이 가장 쉬운 방법이다
- API에서는 클라이언트가 보내는 **멱등 키(`Idempotency-Key`)**를 저장해 같은 키의 재요청에 **최초 결과를 반환**한다. 핵심은 같은 키의 **동시 요청**을 막는 원자적 선점이다
- 메시지 컨슈머에서는 **처리한 이벤트 ID를 비즈니스 처리와 같은 트랜잭션에 기록**하고, 유니크 제약으로 중복을 걸러낸다
- 외부 결제처럼 되돌리기 어려운 호출은 타임아웃 시 **바로 재시도하지 않고 상태를 조회해 확정**한다

---

## 중복 요청은 왜 생기는가

```text
클라이언트 ──── 결제 요청 ────▶ 서버 (결제 처리 완료)
클라이언트 ◀─── ✕ 응답 유실 ─── 서버
클라이언트: "실패한 건가?" → 재시도 → 이중 결제
```

| 발생 지점 | 예시 |
|---|---|
| 사용자 | 버튼 더블 클릭, 새로고침, 뒤로 가기 후 재제출 |
| 클라이언트 · 라이브러리 | 타임아웃 후 자동 재시도 |
| 중간 계층 | 로드 밸런서 · 게이트웨이의 재시도 |
| 메시지 시스템 | at-least-once 전달 — 처리 후 커밋 전 장애 시 재전달 |
| 배치 · 스케줄러 | 실패 후 재실행, 다중 서버에서 중복 실행 |

**타임아웃은 "실패"가 아니라 "모름"**이다. 서버는 처리를 끝냈을 수도, 시작도 안 했을 수도 있다. 이 불확실성을 안전하게 다루는 유일한 방법이 재시도이고, 재시도를 안전하게 만드는 것이 멱등성이다.

---

## 멱등성이란

> 같은 연산을 여러 번 적용해도 **한 번 적용한 것과 결과(상태)가 같은** 성질

| 연산 | 멱등? | 이유 |
|---|---|---|
| `UPDATE member SET nickname = 'lee' WHERE id = 1` | O | 몇 번을 실행해도 nickname은 lee |
| `UPDATE post SET view_count = view_count + 1` | X | 실행할 때마다 증가 |
| `DELETE FROM orders WHERE id = 1` | O | 두 번째부터는 아무 일도 없다 — 상태는 같다 |
| `INSERT INTO orders (...)` | X | 실행할 때마다 행이 생긴다 |
| `INSERT ... ON CONFLICT (order_no) DO NOTHING` | O | 같은 주문 번호는 한 번만 |

HTTP 메서드 중 GET · PUT · DELETE는 멱등하고 POST · PATCH는 그렇지 않다 — [REST API 설계](/dev/rest-api-design) 참고. 멱등성은 **응답이 같다는 뜻이 아니다**. 두 번째 DELETE가 404를 응답해도 서버 상태는 같으므로 멱등하다.

### 가장 쉬운 방법 — 연산을 멱등하게 설계

| 멱등하지 않은 설계 | 멱등한 설계 |
|---|---|
| "포인트를 100 적립하라" | "주문 123에 대한 적립 기록을 만들어라" (주문 ID에 유니크 제약) |
| "재고를 1 차감하라" | "주문 123의 재고 예약을 만들어라" |
| "상태를 다음 단계로 넘겨라" | "상태를 `PAID`로 바꿔라" (현재 상태가 `PENDING`일 때만) |

**증감 대신 "어떤 사건에 대한 기록"으로** 표현하면, 그 사건의 식별자로 중복을 막을 수 있다. 별도의 멱등 처리 장치보다 이쪽이 단순하고 견고하다.

```sql
-- 조건부 상태 전이 — 두 번 실행돼도 두 번째는 영향 행 0
UPDATE orders SET status = 'PAID', paid_at = NOW()
WHERE id = 123 AND status = 'PENDING';
```

---

## API 멱등 키

결제 API(Stripe, Toss Payments 등)가 쓰는 방식이다.

```http
POST /api/payments
Idempotency-Key: 8e0f6a1c-3b2d-4c5e-9f7a-1b2c3d4e5f60
Content-Type: application/json

{ "orderId": 123, "amount": 10000 }
```

1. 클라이언트는 **하나의 의도(결제 한 건)마다 고유한 키**를 만든다. 재시도할 때는 **같은 키**를 보낸다
2. 서버는 키를 처음 보면 처리하고 **결과를 키와 함께 저장**한다
3. 같은 키가 다시 오면 처리하지 않고 **저장된 결과를 그대로 반환**한다

### 동시 요청이 핵심

```text
요청 A (key=K) ── 조회: 없음 ──▶ 처리 시작
요청 B (key=K) ── 조회: 없음 ──▶ 처리 시작   ← 둘 다 처리된다!
```

"조회 후 없으면 처리"는 **check-then-act 경쟁 상태**다([Race Condition 정리](/dev/race-condition) 참고). 키를 **원자적으로 선점**해야 한다.

```sql
CREATE TABLE idempotency_key (
    idem_key      VARCHAR(64) PRIMARY KEY,
    request_hash  CHAR(64)    NOT NULL,    -- 같은 키 + 다른 본문 감지
    status        VARCHAR(20) NOT NULL,    -- PROCESSING / COMPLETED
    response_code INT,
    response_body TEXT,
    created_at    DATETIME    NOT NULL
);
```

```java
public interface IdempotencyKeyRepository extends JpaRepository<IdempotencyKey, String> {

    @Modifying
    @Query(value = """
            INSERT INTO idempotency_key (idem_key, request_hash, status, created_at)
            VALUES (:key, :hash, 'PROCESSING', NOW())
            ON CONFLICT (idem_key) DO NOTHING
            """, nativeQuery = true)                 // MySQL은 INSERT IGNORE
    int tryAcquire(@Param("key") String key, @Param("hash") String hash);
}
```

```java
@Transactional
public PaymentResponse pay(String idemKey, PaymentRequest request) {
    String hash = sha256(request);

    if (idempotencyRepository.tryAcquire(idemKey, hash) == 0) { // PK로 원자적 선점
        return handleDuplicate(idemKey, hash);                  // 이미 선점된 키
    }

    PaymentResponse response = paymentProcessor.process(request);
    idempotencyRepository.complete(idemKey, response);
    return response;
}

private PaymentResponse handleDuplicate(String idemKey, String hash) {
    IdempotencyKey saved = idempotencyRepository.findById(idemKey).orElseThrow();
    if (!saved.getRequestHash().equals(hash)) {
        throw new IdempotencyKeyReusedException();     // 422 — 같은 키로 다른 요청
    }
    if (saved.isProcessing()) {
        throw new RequestInProgressException();        // 409 — 아직 처리 중, 잠시 후 재시도
    }
    return saved.toResponse();                         // 최초 결과 그대로
}
```

`save()` 후 `DataIntegrityViolationException`을 잡는 방식도 흔하지만, 같은 `@Transactional` 안에서 예외를 잡으면 **트랜잭션이 이미 rollback-only로 표시되어** 이후 조회 · 커밋이 실패한다. 충돌을 예외가 아니라 **영향받은 행 수(0 또는 1)**로 받는 편이 안전하다.

| 상황 | 응답 |
|---|---|
| 처음 보는 키 | 처리 후 결과 저장 |
| 처리 완료된 키 + 같은 본문 | **저장된 결과 반환** (재처리 X) |
| 처리 중인 키 | `409 Conflict` — 클라이언트가 잠시 후 재시도 |
| 같은 키 + 다른 본문 | `422` — 키 재사용 오류 |

### 설계 시 고려할 점

| 항목 | 고려 |
|---|---|
| 저장소 | DB(유니크 제약, 비즈니스 처리와 같은 트랜잭션 가능) 또는 Redis(`SET key value NX EX`, 빠르지만 비즈니스 DB와 원자성 없음) |
| 만료 | 키를 영원히 저장할 수 없다 — 클라이언트 재시도 기간보다 길게 (예: 24시간) |
| 처리 중 장애 | `PROCESSING`으로 남은 키 — 일정 시간 후 만료시켜 재처리 허용 |
| 실패 결과도 저장? | 4xx(검증 실패)는 저장해 같은 결과 반환, 5xx(일시 장애)는 저장하지 않고 재시도 허용 |

---

## 메시지 컨슈머의 멱등 처리

[Transactional Outbox](/dev/transactional-outbox)와 Kafka는 **최소 한 번** 전달을 보장한다. 같은 메시지가 두 번 오는 것은 정상 동작이다.

```text
컨슈머: 메시지 처리 (DB 반영) ──▶ (서버 다운) ──▶ 오프셋 커밋 못 함
재시작: 같은 메시지를 다시 받는다
```

### 처리 기록 테이블 (Inbox / Dedup Table)

```sql
CREATE TABLE processed_event (
    event_id     CHAR(36) PRIMARY KEY,
    processed_at DATETIME NOT NULL
);
```

```java
@KafkaListener(topics = "order-completed", groupId = "point-service")
@Transactional
public void on(OrderCompletedEvent event) {
    // INSERT ... ON CONFLICT (event_id) DO NOTHING — 영향 행 0이면 이미 처리된 이벤트
    if (processedEventRepository.tryInsert(event.eventId()) == 0) {
        log.info("이미 처리된 이벤트 {}", event.eventId());
        return;
    }
    pointService.earn(event.memberId(), event.amount()); // 같은 트랜잭션
}
```

**처리 기록과 비즈니스 처리가 같은 트랜잭션**이어야 한다. 따로 커밋하면 "기록은 했는데 처리 실패" 또는 "처리는 했는데 기록 실패"가 생긴다 — 이중 쓰기 문제가 다시 나타난다.

### 키 설계

| 키 | 용도 |
|---|---|
| 이벤트 ID (UUID) | **중복 판단** — 같은 이벤트인가 |
| 애그리거트 ID (주문 ID) | **순서 보장** — Kafka 파티션 키 |
| 비즈니스 키 (주문 ID + 이벤트 타입) | 이벤트 ID가 재발행 시 바뀔 수 있다면 이것으로 중복 판단 |

### 오프셋 커밋 순서

| 순서 | 장애 시 | 결과 |
|---|---|---|
| 커밋 → 처리 | 처리 전 다운 | **유실** (at-most-once) |
| 처리 → 커밋 | 커밋 전 다운 | **중복** (at-least-once) → 멱등 처리로 해결 |

유실보다 중복이 다루기 쉬우므로 **처리 후 커밋 + 멱등 처리**가 기본이다.

### 재처리 전략

| 오류 유형 | 처리 |
|---|---|
| 일시적 오류 (DB 타임아웃, 외부 API 503) | 지수 백오프로 재시도 |
| 영구적 오류 (역직렬화 실패, 비즈니스 규칙 위반) | 재시도해도 소용없다 — **DLQ(Dead Letter Queue)**로 보내고 알림 |
| DLQ 처리 | 원인을 수정한 뒤 다시 주입 — 멱등 처리 덕분에 안전 |

---

## 외부 시스템 호출 — 결제

외부 결제 API 호출은 **되돌리기 어렵고 우리 DB 트랜잭션에 포함되지 않는다**.

```text
서버 ── 결제 승인 요청 ──▶ PG사 (승인 완료)
서버 ◀── ✕ 타임아웃 ─────
```

이때 바로 재시도하면 이중 결제가 될 수 있다.

| 단계 | 방법 |
|---|---|
| 1. 요청 전 상태 기록 | 우리 DB에 결제 시도를 `PENDING`으로 먼저 저장 |
| 2. 멱등 키 전달 | PG사가 지원하면 결제 시도 ID를 멱등 키로 전달 — PG사가 중복을 막아준다 |
| 3. 타임아웃 시 | **재시도하지 않고 상태 조회 API로 확인** — 승인됐으면 `PAID`로 확정 |
| 4. 확정되지 않은 건 | 주기적으로 `PENDING` 건의 상태를 조회해 맞추는 보정 배치 |

"모르는 상태"를 그대로 두지 않고 **조회로 확정하는 흐름**이 핵심이다.

---

## 정리 — 계층별 중복 방지

| 계층 | 방법 |
|---|---|
| UI | 버튼 비활성화, 중복 제출 방지 — 편의일 뿐 보장이 아니다 |
| API | 멱등 키, 조건부 상태 전이 |
| DB | **유니크 제약** — 최종 방어선 (`order_no`, `(member_id, coupon_id)`) |
| 메시지 | 이벤트 ID 처리 기록 + 같은 트랜잭션 |
| 외부 호출 | 멱등 키 전달, 타임아웃 시 상태 조회로 확정 |

어떤 장치를 쓰든 **DB 유니크 제약을 마지막 방어선**으로 두는 것이 좋다. 애플리케이션 로직은 경쟁 상태로 뚫릴 수 있지만 유니크 제약은 뚫리지 않는다.

---

## Reference

- [IETF Draft — The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Stripe Docs — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Brandur Leach — Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys)
- [Chris Richardson — Pattern: Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [RFC 9110 — Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#name-idempotent-methods)
