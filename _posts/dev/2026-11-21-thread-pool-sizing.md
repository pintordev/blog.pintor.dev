---
title: "스레드 풀 크기 산정과 거부 정책 정리"
date: 2026-11-21
last_modified_at: 2026-11-21
categories: [dev, concurrency]
tags: [study note, java, thread-pool, executor, spring, hikaricp, performance]
toc: true
comments: true
---

## Summary

- 스레드 풀은 스레드 생성 비용을 없애고 **동시 실행 수에 상한을 두는** 장치다 — 풀 크기는 "많을수록 좋은 값"이 아니라 **처리량과 자원 경합 사이의 균형점**이다
- `ThreadPoolExecutor`는 **core 스레드 → 큐 → max 스레드 → 거부** 순서로 동작한다. 큐가 무제한이면 max는 영영 쓰이지 않는다
- 출발점 공식: **CPU 바운드는 코어 수 ~ 코어 수+1**, **I/O 바운드는 `코어 수 × (1 + 대기시간/처리시간)`**. 필요한 동시성은 **리틀의 법칙 `L = λ × W`**로 추정하고, 최종 값은 **부하 테스트**로 확정한다
- 큐는 반드시 상한을 두고 **거부 정책**을 정한다. 느린 외부 호출은 **별도 풀로 분리(벌크헤드)**해 장애가 번지지 않게 한다
- 스레드 수가 **DB 커넥션 풀보다 훨씬 크면** 대부분의 스레드가 커넥션을 기다린다 — 두 풀은 함께 설계해야 한다

---

## 스레드 풀이 필요한 이유

[프로세스와 스레드](/dev/process-vs-thread)에서 봤듯이 Java 플랫폼 스레드는 OS 스레드와 1:1이라 비싸다.

| 문제 | 스레드 풀 없이 | 스레드 풀로 |
|---|---|---|
| 생성 · 소멸 비용 | 작업마다 시스템 콜 | 미리 만든 스레드를 재사용 |
| 동시 실행 수 | 요청이 폭증하면 스레드도 폭증 → 메모리 부족, 컨텍스트 스위칭 폭증 | **상한**이 있어 시스템이 버틸 수 있는 만큼만 실행 |
| 관리 | 흩어진 스레드 | 큐 길이, 활성 수 등을 **관측** 가능 |

스레드 풀의 진짜 가치는 재사용보다 **"동시에 몇 개까지만 실행할 것인가"를 강제하는 것**이다. 상한이 없으면 과부하 상황에서 시스템 전체가 무너진다.

---

## ThreadPoolExecutor의 동작 순서

```java
new ThreadPoolExecutor(
    corePoolSize,     // 기본 유지 스레드 수
    maximumPoolSize,  // 최대 스레드 수
    keepAliveTime,    // core 초과 스레드가 놀면 제거되기까지 시간
    TimeUnit.SECONDS,
    workQueue,        // 대기 큐
    rejectedHandler   // 거부 정책
);
```

```text
새 작업 도착
  │
  ├─ 실행 중 스레드 < core ? ──▶ 새 스레드 생성해서 실행
  │
  ├─ 큐에 자리가 있나?     ──▶ 큐에 넣는다 (스레드는 늘리지 않는다!)
  │
  ├─ 스레드 < max ?       ──▶ 새 스레드 생성해서 실행
  │
  └─ 그 외               ──▶ 거부 정책 실행
```

가장 많이 틀리는 부분이다. **core가 다 차면 스레드를 늘리는 게 아니라 큐에 먼저 넣는다.** 큐가 가득 차야 비로소 max까지 늘린다.

| 설정 | 결과 |
|---|---|
| core=10, max=50, 큐 무제한 (`LinkedBlockingQueue()`) | 스레드는 **영원히 10개**. 큐만 끝없이 쌓인다 → 메모리 부족, 지연 폭증 |
| core=10, max=50, 큐 100 | 동시 10개 → 큐 100개까지 쌓임 → 그 다음부터 50개까지 증가 → 그 이상 거부 |
| core=10, max=50, `SynchronousQueue` (용량 0) | 큐가 없으므로 바로 max까지 증가 → 그 이상 거부 |

### Executors 팩토리 메서드의 함정

| 메서드 | 내부 설정 | 위험 |
|---|---|---|
| `newFixedThreadPool(n)` | core=max=n, **무제한 큐** | 작업이 계속 쌓여 OOM |
| `newCachedThreadPool()` | core=0, max=**Integer.MAX_VALUE**, SynchronousQueue | 스레드가 무한정 생성 |
| `newSingleThreadExecutor()` | 1개, **무제한 큐** | 작업이 계속 쌓여 OOM |

운영 코드에서는 큐 크기와 거부 정책을 명시할 수 있도록 `ThreadPoolExecutor`(Spring이면 `ThreadPoolTaskExecutor`)를 직접 구성한다.

---

## 풀 크기를 정하는 기준

### 작업 특성부터 구분한다

| 작업 유형 | 특징 | 예시 |
|---|---|---|
| CPU 바운드 | 대부분 계산, 기다리는 시간이 거의 없다 | 이미지 처리, 암호화, 대량 정렬 |
| I/O 바운드 | 대부분 기다린다 | DB 쿼리, 외부 API 호출, 파일 I/O |

### CPU 바운드: 코어 수 ~ 코어 수 + 1

코어가 4개면 동시에 계산할 수 있는 것도 4개다. 스레드를 더 늘리면 **컨텍스트 스위칭 비용만 늘어난다**. `+1`은 페이지 폴트 등으로 가끔 멈추는 스레드가 있을 때 코어를 놀리지 않기 위한 여유분이다.

### I/O 바운드: 코어 수 × (1 + 대기시간 / 처리시간)

스레드가 기다리는 동안에는 코어를 쓰지 않으므로, 그 시간을 채울 만큼 스레드가 더 있어야 코어가 놀지 않는다.

```text
코어 4개, 요청당 CPU 처리 10ms, 외부 API 대기 90ms
→ 4 × (1 + 90/10) = 40 스레드
```

*Java Concurrency in Practice*의 공식이다. 정확히는 목표 CPU 사용률(U)까지 곱하지만(`N × U × (1 + W/C)`), 출발점으로는 위 식으로 충분하다.

### 리틀의 법칙으로 필요 동시성 추정

```text
L = λ × W
L: 시스템 안에 동시에 있는 요청 수
λ: 초당 도착하는 요청 수 (처리량)
W: 요청 하나가 시스템에 머무는 평균 시간 (응답 시간)
```

| 예시 | 계산 |
|---|---|
| 목표 200 RPS, 평균 응답 100ms | L = 200 × 0.1 = **20** — 최소 20개가 동시에 처리되어야 한다 |
| 목표 200 RPS, 외부 API가 느려져 응답 1초 | L = 200 × 1 = **200** — 같은 처리량을 내려면 동시성이 10배 필요 |

두 번째 예시가 중요하다. **응답 시간이 늘어나면 필요한 스레드 수도 비례해서 늘어난다.** 풀 크기가 고정되어 있으면 처리량이 떨어지고 대기열이 쌓인다. 외부 API 하나가 느려졌을 뿐인데 서비스 전체가 느려지는 메커니즘이 이것이다.

### 공식은 출발점, 확정은 부하 테스트

공식은 대기/처리 시간이 일정하다고 가정하지만, 실제로는 분포가 넓고 DB · 외부 API의 한계도 있다. 다음 순서로 확정한다.

1. 공식으로 초기값을 잡는다
2. 부하를 단계적으로 올리며 **p95/p99 응답 시간, 처리량, 에러율**을 측정한다
3. **처리량이 더 이상 오르지 않고 지연만 늘어나는 지점**을 찾는다
4. 그 지점의 병목(CPU, 커넥션 풀, 외부 API)을 확인하고 풀 크기를 조정해 재측정한다

---

## 큐와 거부 정책

### 큐에는 반드시 상한을

큐가 무제한이면 과부하 시 요청이 **끝없이 쌓인다**. 사용자는 이미 타임아웃으로 떠났는데 서버는 쌓인 작업을 뒤늦게 처리하느라 자원을 쓰고, 결국 메모리가 터진다. 큐에 상한을 두고 **넘치면 빨리 거절하는 편이** 시스템 전체에는 낫다.

### 거부 정책

| 정책 | 동작 | 용도 |
|---|---|---|
| `AbortPolicy` (기본) | `RejectedExecutionException` 발생 | 실패를 즉시 알리고 호출자가 처리 (503 응답 등) |
| `CallerRunsPolicy` | **작업을 제출한 스레드가 직접 실행** | 자연스러운 속도 조절(백프레셔) — 제출자가 바빠져서 제출 속도가 줄어든다 |
| `DiscardPolicy` | 조용히 버림 | 유실돼도 되는 작업 (통계 샘플링 등) |
| `DiscardOldestPolicy` | 큐의 가장 오래된 작업을 버리고 재시도 | 최신 데이터만 의미 있는 작업 |

`CallerRunsPolicy`는 요청 스레드(Tomcat 워커)에서 비동기 작업을 제출하는 경우, 과부하 시 **요청 스레드가 직접 작업을 실행**하게 되어 응답이 느려질 수 있다는 점을 알고 써야 한다.

---

## 벌크헤드 — 풀 분리

```text
분리하지 않으면:
  [공용 풀 50] ← 일반 요청 + 느린 외부 API 호출
  외부 API가 느려짐 → 50개 전부 외부 API 대기 → 일반 요청도 처리 불가

분리하면:
  [일반 요청 풀 40]   ← 정상 동작
  [외부 API 풀 10]    ← 여기만 포화, 거부 정책으로 빠르게 실패
```

배의 격벽(bulkhead)처럼 한 구획이 침수돼도 배 전체가 가라앉지 않게 한다. 느린 외부 호출, 배치성 작업, 알림 발송처럼 **성격이 다른 작업은 각자의 풀**을 쓴다.

---

## Spring에서의 설정

### 요청 처리 스레드 (Tomcat)

```yaml
server:
  tomcat:
    threads:
      max: 200          # 워커 스레드 최대 (기본 200)
      min-spare: 10     # 최소 유지
    accept-count: 100   # 워커가 모두 바쁠 때 대기할 연결 수
    max-connections: 8192
```

### 비동기 작업 스레드

```yaml
spring:
  task:
    execution:
      pool:
        core-size: 8
        max-size: 16
        queue-capacity: 100   # 기본값은 무제한 — 반드시 지정
        keep-alive: 60s
      thread-name-prefix: app-async-
```

```java
@Bean("externalApiExecutor")
public ThreadPoolTaskExecutor externalApiExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(8);
    executor.setMaxPoolSize(16);
    executor.setQueueCapacity(100);
    executor.setThreadNamePrefix("ext-api-");   // 스레드 덤프에서 식별 가능하게
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    executor.setWaitForTasksToCompleteOnShutdown(true);
    executor.setAwaitTerminationSeconds(30);    // graceful shutdown
    executor.initialize();
    return executor;
}
```

스레드 이름 접두사는 사소해 보이지만 장애 시 스레드 덤프를 볼 때 **어느 풀이 막혔는지** 바로 알 수 있게 해준다.

---

## DB 커넥션 풀과의 관계

```text
Tomcat 스레드 200개 ──▶ HikariCP 커넥션 10개 ──▶ DB
                         └─ 190개 스레드가 커넥션 대기
```

DB를 쓰는 요청이라면 실제 동시성은 **커넥션 풀 크기**로 결정된다. 스레드가 아무리 많아도 커넥션을 얻지 못하면 기다린다.

| 항목 | 내용 |
|---|---|
| HikariCP 기본 `maximumPoolSize` | 10 |
| 출발점 공식 (PostgreSQL 위키, HikariCP 문서) | `커넥션 수 ≈ (DB 코어 수 × 2) + 유효 디스크 수` |
| 크게 잡으면? | DB 쪽에서 락 · CPU · 디스크 경합이 커져 **오히려 느려진다** |
| `connectionTimeout` | 커넥션을 기다리는 최대 시간 (기본 30초 — 너무 길면 장애가 늦게 드러난다) |

커넥션 풀은 작게 시작하고, 커넥션을 오래 잡는 코드(트랜잭션 안의 외부 API 호출 등)를 먼저 없애는 것이 풀을 키우는 것보다 효과적이다.

---

## 관측 지표

| 지표 | 의미 | 경고 신호 |
|---|---|---|
| `executor.active` | 실행 중 스레드 수 | 계속 max에 붙어 있다 |
| `executor.queued` | 큐 대기 작업 수 | 계속 증가한다 |
| `executor.rejected` (거부 건수) | 거부된 작업 | 0이 아니다 |
| `tomcat.threads.busy` | 바쁜 워커 스레드 | max에 근접 |
| `hikaricp.connections.pending` | 커넥션 대기 스레드 | 0보다 큰 상태가 지속 |
| `hikaricp.connections.timeout` | 커넥션 획득 실패 | 0이 아니다 |

Spring Boot Actuator + Micrometer로 위 지표를 수집할 수 있다. 큐 길이와 커넥션 대기는 **응답 시간이 나빠지기 전에** 먼저 신호를 준다.

---

## Reference

- [Java SE 21 API — ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [HikariCP Wiki — About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
- [Spring Boot Reference — Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- Brian Goetz, *Java Concurrency in Practice* — 8.2 Sizing Thread Pools
- Michael T. Nygard, *Release It!* — Bulkheads
