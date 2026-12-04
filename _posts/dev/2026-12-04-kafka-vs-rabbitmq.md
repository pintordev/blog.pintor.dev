---
title: "Kafka와 RabbitMQ 정리"
date: 2026-12-04
last_modified_at: 2026-12-04
categories: [dev, messaging]
tags: [study note, kafka, rabbitmq, message-queue, event-driven, distributed-system]
toc: true
comments: true
---

## Summary

- 메시지 브로커는 **생산자와 소비자를 시간적 · 공간적으로 분리**한다 — 비동기 처리, 트래픽 완충(버퍼), 서비스 간 결합도 감소가 목적이다
- **RabbitMQ**는 **메시지 큐**다. 브로커가 익스체인지 규칙으로 메시지를 큐에 **라우팅**하고, 소비자가 ack하면 **삭제**한다. 작업 분배, 복잡한 라우팅, 메시지 단위 제어에 강하다
- **Kafka**는 **분산 커밋 로그**다. 메시지를 파티션에 **순서대로 덧붙이고 보존 기간 동안 유지**하며, 소비자는 자신의 **오프셋**으로 읽은 위치를 관리한다. 높은 처리량, **재처리(replay)**, 여러 소비자 그룹의 독립 소비에 강하다
- 순서는 Kafka는 **파티션 안에서만**, RabbitMQ는 큐 하나 + 소비자 하나일 때만 보장된다. 두 브로커 모두 기본적으로 **at-least-once**이므로 소비자 멱등 처리가 필요하다
- 도입 시점은 "**비동기로 처리해도 되는 일이 있고, 동기 호출의 결합 · 지연 · 장애 전파가 실제 문제가 될 때**"다. 단순한 백그라운드 작업은 `@Async`나 DB 기반 큐로도 충분하다

---

## 메시지 브로커가 필요한 이유

```text
동기 호출:
  주문 서비스 ──▶ 알림 서비스 (2초)
             ──▶ 포인트 서비스 (장애)   ← 주문까지 실패
             ──▶ 통계 서비스

메시지 브로커:
  주문 서비스 ──▶ [ 브로커 ] ──▶ 알림 서비스
                            ──▶ 포인트 서비스 (장애 → 복구 후 처리)
                            ──▶ 통계 서비스
```

| 목적 | 설명 |
|---|---|
| 비동기 처리 | 응답에 필요 없는 작업(메일, 알림)을 뒤로 미뤄 응답 시간 단축 |
| 장애 격리 | 소비자가 죽어도 메시지는 브로커에 남는다 — 복구 후 처리 |
| 트래픽 완충 | 순간 폭증을 브로커가 받아두고 소비자는 자기 속도로 처리 |
| 결합도 감소 | 생산자는 누가 소비하는지 몰라도 된다 — 소비자 추가가 자유롭다 |

대가도 있다. 결과적 일관성, 중복 · 순서 문제, 디버깅 난이도, 운영할 인프라가 늘어난다.

---

## RabbitMQ — 메시지 큐

### 구조

```text
Producer ──▶ Exchange ──(binding 규칙)──▶ Queue A ──▶ Consumer 1
                     └──────────────────▶ Queue B ──▶ Consumer 2
                                                 └──▶ Consumer 3 (경쟁 소비)
```

| 구성 요소 | 역할 |
|---|---|
| Exchange | 메시지를 받아 **라우팅 규칙**에 따라 큐로 보낸다 |
| Binding | Exchange와 Queue를 잇는 규칙 (routing key 패턴) |
| Queue | 메시지가 소비될 때까지 저장되는 곳 |
| Consumer | 큐에서 메시지를 받아 처리 후 **ack** |

### Exchange 유형

| 유형 | 라우팅 | 용도 |
|---|---|---|
| Direct | routing key가 **정확히 일치**하는 큐 | 작업 종류별 분배 |
| Topic | routing key **패턴 매칭** (`order.*.created`, `#`) | 유연한 구독 |
| Fanout | 바인딩된 **모든 큐**에 복사 | 브로드캐스트 |
| Headers | 헤더 값 매칭 | 복잡한 조건 |

### 소비 방식 — Push + ack

브로커가 소비자에게 메시지를 **밀어 준다(push)**. 소비자가 처리 후 ack하면 메시지는 **큐에서 삭제**된다. ack 없이 소비자가 죽으면 메시지는 다시 다른 소비자에게 전달된다. `prefetch`로 소비자가 한 번에 받을 미확인 메시지 수를 제한한다.

같은 큐에 소비자가 여러 개면 메시지를 **나눠서**(경쟁 소비, competing consumers) 받는다 — 작업 분배에 자연스럽다.

### 강점

- 메시지 단위의 세밀한 제어 — 우선순위 큐, TTL, 지연 메시지, 메시지별 ack/nack
- 유연한 라우팅 — 하나의 메시지를 조건에 따라 여러 큐로
- **Dead Letter Exchange** — 거부 · 만료된 메시지를 별도 큐로
- 요청-응답(RPC) 패턴 지원
- 상대적으로 단순한 운영 (작은 규모에서)

---

## Kafka — 분산 커밋 로그

### 구조

```text
Topic: order-events (파티션 3개)

Partition 0: [0][1][2][3][4][5] ──▶ 계속 덧붙는다 (append-only)
Partition 1: [0][1][2][3]
Partition 2: [0][1][2][3][4]

Consumer Group "point-service"          Consumer Group "analytics"
  Consumer A ← Partition 0, 1              Consumer X ← Partition 0, 1, 2
  Consumer B ← Partition 2                 (독립적으로 처음부터 읽을 수도 있다)
```

| 구성 요소 | 역할 |
|---|---|
| Topic | 메시지 범주 |
| Partition | 토픽을 나눈 **순서 있는 로그** — 병렬성의 단위 |
| Offset | 파티션 안에서 메시지의 위치(순번) |
| Consumer Group | 같은 그룹의 소비자들이 파티션을 **나눠 맡는다** |
| Broker | 파티션을 저장하는 서버, 파티션은 여러 브로커에 **복제** |

### 소비 방식 — Pull + 오프셋

소비자가 브로커에서 메시지를 **당겨 온다(pull)**. 메시지는 읽어도 **삭제되지 않고** 보존 기간(예: 7일) 동안 남는다. 소비자 그룹은 "어디까지 읽었는가"를 **오프셋으로 커밋**할 뿐이다.

| 특징 | 결과 |
|---|---|
| 메시지가 남는다 | 오프셋을 되돌려 **재처리(replay)** 가능, 새 서비스가 과거 데이터부터 읽기 가능 |
| 소비자 그룹이 독립적 | 같은 토픽을 여러 서비스가 각자 속도로 소비 |
| 순차 디스크 쓰기 · 배치 | 매우 높은 처리량 (초당 수십만 ~ 수백만 건) |
| 파티션 = 병렬성 상한 | 그룹 내 소비자 수 > 파티션 수면 남는 소비자는 논다 |

### 순서 보장

Kafka는 **파티션 안에서만** 순서를 보장한다. 같은 키의 메시지는 같은 파티션으로 가므로, 순서가 필요한 단위(주문 ID, 회원 ID)를 **메시지 키**로 쓴다.

```java
kafkaTemplate.send("order-events", order.getId().toString(), event); // key = 주문 ID
```

### 강점

- 높은 처리량과 수평 확장
- 메시지 보존과 재처리 — 이벤트 소싱, 데이터 파이프라인, 장애 후 복구
- 여러 소비자 그룹의 독립 소비 — 이벤트 하나를 여러 서비스가 각자 활용
- 스트림 처리 생태계 (Kafka Streams, Kafka Connect, CDC)

---

## 비교

| 항목 | RabbitMQ | Kafka |
|---|---|---|
| 모델 | 메시지 큐 (스마트 브로커, 단순 소비자) | 분산 로그 (단순 브로커, 스마트 소비자) |
| 전달 | Push | Pull |
| 소비 후 메시지 | **삭제** | **보존** (기간 · 용량 기준) |
| 재처리 | 어렵다 (이미 삭제) | 오프셋 이동으로 가능 |
| 라우팅 | Exchange로 유연한 라우팅 | 토픽 + 파티션 키 |
| 순서 | 큐 하나 + 소비자 하나일 때 | 파티션 안에서 |
| 처리량 | 수만 건/초 수준 | 수십만 ~ 수백만 건/초 |
| 확장 | 큐 단위 | 파티션 단위 수평 확장 |
| 메시지 단위 기능 | 우선순위, TTL, 지연, 개별 ack | 제한적 |
| 운영 | 비교적 단순 | 파티션 · 복제 · 리밸런싱 이해 필요 (KRaft로 ZooKeeper 의존 제거) |

### 전달 보장과 중복

두 브로커 모두 기본은 **at-least-once**다.

| 브로커 | 중복이 생기는 상황 |
|---|---|
| RabbitMQ | 처리 후 ack 전에 소비자 다운 → 재전달 |
| Kafka | 처리 후 오프셋 커밋 전에 소비자 다운 / 리밸런싱 → 재전달 |

Kafka는 `enable.idempotence=true`(프로듀서 중복 방지)와 트랜잭션으로 **Kafka 내부에서의 exactly-once**를 지원하지만, 소비자가 DB 같은 외부 시스템에 쓰는 순간 그 보장은 끝난다. 결국 **소비자 멱등 처리**가 필요하다 — [멱등성과 중복 요청 처리](/dev/idempotency) 참고.

---

## 선택 기준

| 상황 | 선택 |
|---|---|
| 작업 큐 — 이미지 변환, 메일 발송을 워커들에게 분배 | RabbitMQ |
| 메시지별 라우팅 · 우선순위 · 지연 처리가 중요 | RabbitMQ |
| 도메인 이벤트를 **여러 서비스가 각자 구독** | Kafka |
| 이벤트를 보존하고 **재처리 · 신규 서비스의 과거 데이터 소비** | Kafka |
| 로그 · 클릭스트림 · 대량 이벤트 파이프라인 | Kafka |
| CDC (Debezium), Outbox 릴레이 | Kafka (Kafka Connect 생태계) |

한 줄로 요약하면 RabbitMQ는 "**이 일을 누군가 처리해 줘**"(명령 · 작업), Kafka는 "**이런 일이 일어났어**"(이벤트 · 사실의 기록)에 가깝다.

---

## 언제 메시지 브로커를 도입하는가

브로커는 인프라 · 운영 · 일관성 비용을 함께 가져온다. 다음 질문에 "예"가 많을 때 도입한다.

| 질문 | |
|---|---|
| 응답에 필요 없는 작업이 응답 시간을 늘리고 있는가? | 비동기화 필요 |
| 하위 서비스 장애가 상위 요청 실패로 번지는가? | 장애 격리 필요 |
| 순간 트래픽이 처리 능력을 넘는가? | 완충 필요 |
| 하나의 사건을 여러 서비스가 알아야 하는가? | 발행-구독 필요 |
| 서버가 여러 대이고 이벤트 유실이 허용되지 않는가? | 영속적인 브로커 필요 |

### 더 가벼운 대안

| 대안 | 적합한 경우 | 한계 |
|---|---|---|
| `@Async` / 스레드 풀 | 단일 서버, 유실 허용 | 서버가 죽으면 작업 유실 |
| Spring `ApplicationEvent` | 같은 애플리케이션 안의 결합도 감소 | 프로세스 경계를 넘지 못한다 |
| DB 테이블 기반 큐 (`SKIP LOCKED`) | 작은 규모, 추가 인프라 부담 | 처리량 한계, DB 부하 |
| Redis Pub/Sub | 실시간 브로드캐스트, 유실 허용 | 메시지 보존 X — 구독자가 없으면 사라진다 |
| Redis Streams | 가벼운 영속 스트림, 소비자 그룹 | Kafka만큼의 보존 · 처리량 · 생태계는 아님 |

처음부터 Kafka를 도입하기보다, **유실 허용 여부와 규모**를 기준으로 가장 가벼운 수단부터 검토한다.

---

## Reference

- [Apache Kafka Documentation — Design](https://kafka.apache.org/documentation/#design)
- [RabbitMQ Docs — AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts)
- [RabbitMQ Docs — Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [Confluent — Message Delivery Guarantees](https://docs.confluent.io/kafka/design/delivery-semantics.html)
- [Spring for Apache Kafka Reference](https://docs.spring.io/spring-kafka/reference/)
- Martin Kleppmann, *데이터 중심 애플리케이션 설계* — 11장 스트림 처리 (메시징 시스템, 파티셔닝된 로그)
