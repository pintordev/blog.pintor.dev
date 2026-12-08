---
title: "다중 서버 스케줄러 중복 실행 방지 정리"
date: 2026-12-08
last_modified_at: 2026-12-08
categories: [dev, concurrency]
tags: [study note, spring, scheduler, shedlock, distributed-lock, batch]
toc: true
comments: true
---

## Summary

- Spring `@Scheduled`는 **각 인스턴스 안에서** 동작한다. 서버를 3대로 늘리면 같은 작업이 **3번 실행**된다 — 정산 중복, 알림 중복 발송, 같은 데이터 동시 수정 같은 문제가 생긴다
- 해결 방향은 세 가지다: **실행 권한을 하나로 모으거나**(락 · 리더 선출), **작업을 나눠 갖거나**(`SKIP LOCKED` 파티셔닝), **스케줄러를 애플리케이션 밖으로 빼는 것**(외부 트리거)
- 가장 흔한 방법은 **ShedLock** — 작업 이름으로 공유 저장소(DB, Redis)에 락을 잡아 **한 인스턴스만** 실행한다. `lockAtMostFor`(최대 보유 시간)와 `lockAtLeastFor`(최소 보유 시간)를 작업 특성에 맞게 정한다
- 락은 "동시에 두 번"을 막을 뿐 **"정확히 한 번"을 보장하지 않는다** — 작업이 `lockAtMostFor`를 넘기거나 실패 후 재실행되면 중복이 생길 수 있으므로 **작업 자체를 멱등하게** 설계한다
- 실행 이력 · 재시작 · 대량 처리가 필요하면 **Spring Batch**의 `JobRepository`가 같은 파라미터의 중복 실행을 막고 실패 지점부터 재시작하게 해준다

---

## 문제 상황

```java
@Component
public class SettlementScheduler {

    @Scheduled(cron = "0 0 3 * * *")   // 매일 새벽 3시
    public void settle() {
        settlementService.settleYesterday();
    }
}
```

```text
03:00:00  서버 A  settle() 실행 ─┐
03:00:00  서버 B  settle() 실행 ─┼──▶ 같은 날짜를 3번 정산
03:00:00  서버 C  settle() 실행 ─┘
```

스케줄러는 애플리케이션 코드의 일부라 **인스턴스 수만큼 복제**된다. 서버 한 대일 때는 문제가 없다가 스케일 아웃 · 무중단 배포(신구 버전이 잠시 공존) 시점에 드러난다.

| 작업 | 중복 실행 시 결과 |
|---|---|
| 정산 · 집계 | 금액 중복 반영 |
| 알림 · 메일 발송 | 사용자가 같은 알림을 여러 번 받는다 |
| 상태 만료 처리 (쿠폰 만료, 미결제 주문 취소) | 같은 행을 동시에 수정 — 락 경합, 중복 이벤트 |
| 외부 API 동기화 | 레이트 리밋 초과, 비용 증가 |

---

## 해결 방법 개요

| 방법 | 아이디어 | 적합한 경우 |
|---|---|---|
| **분산 락 (ShedLock)** | 작업 이름으로 락 — 잡은 인스턴스만 실행 | 대부분의 정기 작업 |
| 리더 선출 | 클러스터에서 리더 하나만 모든 스케줄 실행 | 스케줄이 많고 항상 한 곳에서 돌리고 싶을 때 |
| 작업 분할 (`SKIP LOCKED`) | 모든 인스턴스가 실행하되 **처리할 행을 나눠 가짐** | 처리량이 많아 병렬로 나누고 싶을 때 |
| 외부 스케줄러 | 스케줄링을 앱 밖에서 — 하나의 트리거만 존재 | K8s CronJob, EventBridge, Jenkins |
| 전용 인스턴스 | 배치 전용 서버 하나에서만 스케줄 활성화 | 단순하지만 단일 장애점, 설정 실수 위험 |

---

## ShedLock

### 동작 원리

```text
03:00:00  서버 A: INSERT/UPDATE shedlock SET lock_until = 03:10 WHERE name='settle' AND lock_until <= now
          → 1행 변경 → 락 획득 → 실행
03:00:00  서버 B: 같은 쿼리 → 0행 변경 (A가 이미 잡음) → 건너뜀
03:00:00  서버 C: 0행 변경 → 건너뜀
03:02:15  서버 A: 완료 → lock_until을 max(now, 시작 + lockAtLeastFor)로 갱신 (해제)
```

ShedLock은 **스케줄러가 아니다**. 기존 `@Scheduled`가 각 인스턴스에서 트리거되는 것은 그대로이고, 실행 직전에 **공유 저장소의 락**을 확인해 하나만 통과시킨다.

### 설정

```sql
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL PRIMARY KEY,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at  TIMESTAMP(3) NOT NULL,
    locked_by  VARCHAR(255) NOT NULL
);
```

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "10m")
public class SchedulerConfig {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
                JdbcTemplateLockProvider.Configuration.builder()
                        .withJdbcTemplate(new JdbcTemplate(dataSource))
                        .usingDbTime()   // 서버 시계가 아니라 DB 시계 기준 — 서버 간 시계 차이 방지
                        .build());
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class SettlementScheduler {

    @Scheduled(cron = "0 0 3 * * *", zone = "Asia/Seoul")
    @SchedulerLock(name = "settlement", lockAtMostFor = "30m", lockAtLeastFor = "1m")
    public void settle() {
        settlementService.settleYesterday();
    }
}
```

Redis(`RedisLockProvider`), MongoDB, ZooKeeper 등 다른 저장소도 지원한다. 이미 쓰고 있는 DB를 쓰면 **추가 인프라가 필요 없다**.

### lockAtMostFor와 lockAtLeastFor

| 설정 | 의미 | 정하는 기준 |
|---|---|---|
| `lockAtMostFor` | 락을 **최대** 얼마나 유지할지 — 실행 중인 서버가 죽었을 때 락이 풀리는 시간 | 작업의 **최대 예상 소요 시간보다 넉넉하게** |
| `lockAtLeastFor` | 작업이 빨리 끝나도 **최소** 이 시간은 락 유지 | 서버 간 **시계 차이**보다 길게 |

```text
lockAtLeastFor가 필요한 이유:

서버 A 시계: 03:00:00.000  실행 → 0.5초 만에 끝 → 락 해제
서버 B 시계: 03:00:00.000 (실제로는 A보다 1초 늦음) → 이제 트리거 → 락이 비어 있다 → 또 실행
```

작업이 매우 빨리 끝나면 다른 서버의 트리거가 **조금 늦게** 도착했을 때 이미 해제된 락을 잡을 수 있다. `lockAtLeastFor`로 이 틈을 막는다.

`lockAtMostFor`가 작업 시간보다 짧으면 **실행 중에 락이 만료**되어 다른 서버가 같은 작업을 시작할 수 있다. 너무 길면 서버가 죽었을 때 다음 실행까지 오래 막힌다.

---

## 락만으로는 부족하다 — 멱등한 작업 설계

ShedLock은 "**같은 시각에 두 번**"을 막을 뿐이다. 다음 경우에는 여전히 중복이 생긴다.

| 상황 | 결과 |
|---|---|
| 작업이 `lockAtMostFor`보다 오래 걸림 | 다른 서버가 같은 작업 시작 |
| 작업 중간에 실패 → 수동 재실행 | 이미 처리된 부분이 다시 처리 |
| 배포로 서버가 작업 중 종료 → 다음 주기 재실행 | 일부 중복 |

그래서 작업 자체가 **두 번 실행되어도 결과가 같도록** 만든다.

```java
// 멱등하지 않다 — 두 번 실행되면 두 번 적립
public void settleYesterday() {
    List<Order> orders = orderRepository.findCompletedOn(yesterday());
    orders.forEach(o -> sellerBalance.add(o.getSellerId(), o.getAmount()));
}

// 멱등하다 — 처리 단위마다 상태를 기록하고, 처리되지 않은 것만 처리
public void settleYesterday() {
    List<Order> orders = orderRepository.findCompletedAndNotSettledOn(yesterday());
    for (Order o : orders) {
        settlementService.settle(o);   // 정산 기록 INSERT (order_id 유니크) + order.settled = true, 한 트랜잭션
    }
}
```

| 기법 | 예시 |
|---|---|
| 처리 여부 플래그 · 상태 | `settled = false`인 것만 조회 |
| 유니크 제약 | 정산 기록에 `UNIQUE (order_id)` — 두 번째 INSERT 실패 |
| 조건부 UPDATE | `UPDATE coupon SET status='EXPIRED' WHERE status='ACTIVE' AND expires_at < now` |
| 날짜 단위 실행 기록 | `UNIQUE (job_name, target_date)` 실행 기록 테이블 |

멱등성 설계는 [멱등성과 중복 요청 처리](/dev/idempotency)에 정리했다. **락은 효율(불필요한 중복 실행 방지), 멱등성은 정확성(중복돼도 안전)**을 맡는다.

---

## 작업을 나눠 갖기 — SKIP LOCKED

처리할 데이터가 많다면 한 서버만 실행하는 대신 **모든 서버가 나눠서** 처리할 수도 있다.

```sql
SELECT * FROM notification_job
WHERE status = 'PENDING'
ORDER BY id
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

```text
서버 A: 1~100번 행 잠금 → 처리
서버 B: 1~100은 잠겨 있으므로 건너뜀 → 101~200번 잠금 → 처리
서버 C: 201~300번 → 처리
```

`SKIP LOCKED`는 다른 트랜잭션이 잠근 행을 기다리지 않고 **건너뛴다**(MySQL 8.0+, PostgreSQL 9.5+). 각 서버가 서로 다른 행을 가져가므로 락 없이도 중복 없이 병렬 처리가 된다. [Transactional Outbox](/dev/transactional-outbox)의 폴링 릴레이도 이 방식을 쓴다.

---

## Spring Batch

대량 데이터를 처리하는 정기 작업이라면 Spring Batch가 중복 실행 방지와 재시작을 기본으로 제공한다.

| 개념 | 역할 |
|---|---|
| `JobInstance` | Job 이름 + **식별 파라미터**(예: `targetDate=2026-12-07`)의 조합 — 논리적 실행 단위 |
| `JobExecution` | JobInstance의 실제 실행 시도 (실패 후 재시도하면 여러 개) |
| `JobRepository` | 실행 이력 · 상태 · 처리 위치를 메타 테이블에 저장 |

```text
같은 파라미터로 이미 COMPLETED된 JobInstance를 다시 실행 → JobInstanceAlreadyCompleteException
같은 파라미터로 실행 중인 Job을 또 실행              → JobExecutionAlreadyRunningException
FAILED된 JobInstance를 다시 실행                    → 실패한 Step · 청크부터 재시작
```

`JobRepository`가 DB에 있으므로 **여러 서버에서 같은 파라미터로 동시에 실행하려 해도** 하나만 성공한다(메타 테이블의 유니크 제약과 상태 검사). 날짜를 식별 파라미터로 쓰면 "**그 날짜의 정산은 한 번만 완료된다**"가 프레임워크 차원에서 보장된다.

| 구분 | `@Scheduled` + ShedLock | Spring Batch |
|---|---|---|
| 목적 | 가벼운 주기 작업 | 대량 데이터 처리 |
| 중복 방지 | 시간 기반 락 | 파라미터 기반 실행 이력 |
| 실패 시 | 다음 주기에 처음부터 | 실패 지점부터 재시작 |
| 실행 이력 | 없음 (직접 로깅) | 메타 테이블에 기록 |
| 복잡도 | 낮음 | 높음 |

Spring Batch는 "언제 실행할지"는 정하지 않는다. 트리거는 여전히 `@Scheduled`(+ ShedLock)나 외부 스케줄러가 맡는다.

---

## 외부 스케줄러

스케줄링 자체를 애플리케이션 밖으로 빼면 트리거가 **원래부터 하나**다.

| 방법 | 동작 |
|---|---|
| Kubernetes CronJob | 정해진 시각에 작업용 Pod를 하나 띄워 실행 (`concurrencyPolicy: Forbid`로 중복 방지) |
| AWS EventBridge Scheduler | 정해진 시각에 ECS 태스크 · Lambda · API 호출 |
| Jenkins · Airflow | 의존 관계가 있는 작업 흐름까지 관리 |

| 장점 | 단점 |
|---|---|
| 앱 인스턴스 수와 무관 | 인프라 설정 · 관리 포인트 증가 |
| 작업이 API 서버의 자원을 쓰지 않는다 | 로컬에서 재현 · 테스트가 번거롭다 |
| 실행 이력 · 실패 알림이 플랫폼에 있다 | |

외부 트리거도 재시도 · 중복 호출이 있을 수 있으므로 **작업의 멱등성은 여전히 필요**하다.

---

## 정리 — 선택 가이드

| 상황 | 추천 |
|---|---|
| 가벼운 주기 작업 (만료 처리, 캐시 갱신, 리마인더) | `@Scheduled` + ShedLock + 멱등한 작업 |
| 처리할 행이 많아 병렬로 나누고 싶다 | `FOR UPDATE SKIP LOCKED` 파티셔닝 |
| 대량 처리, 실패 시 재시작, 실행 이력 필요 (정산, 통계) | Spring Batch (+ ShedLock 또는 외부 트리거) |
| 스케줄이 많고 인프라가 쿠버네티스 · 클라우드 | 외부 스케줄러 |
| 어떤 경우든 | **작업을 멱등하게**, 실패 알림과 실행 기록 |

---

## Reference

- [ShedLock — GitHub](https://github.com/lukas-krecan/ShedLock)
- [Spring Framework Reference — Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Batch Reference — The Domain Language of Batch](https://docs.spring.io/spring-batch/reference/domain.html)
- [PostgreSQL Docs — SELECT ... SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [Kubernetes Docs — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
