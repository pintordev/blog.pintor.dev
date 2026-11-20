---
title: "CompletableFuture와 가상 스레드 정리"
date: 2026-11-20
last_modified_at: 2026-11-20
categories: [dev, concurrency]
tags: [study note, java, completablefuture, virtual-thread, async, spring]
toc: true
comments: true
---

## Summary

- `Future`는 결과를 받으려면 `get()`으로 **블로킹**해야 하고 조합이 불가능했다. `CompletableFuture`는 **콜백 체인으로 후속 작업을 조합**하고 예외를 처리할 수 있게 만든 비동기 API다
- `thenApply`(값 변환) / `thenCompose`(비동기 작업 연결) / `thenCombine`(두 결과 합치기) / `allOf`(모두 대기)를 구분해서 쓰고, `*Async` 메서드와 **기본 풀(`ForkJoinPool.commonPool`)에 주의**한다 — I/O 작업에는 반드시 전용 `Executor`를 넘긴다
- Spring `@Async`는 프록시 기반이라 **자기 호출 시 동작하지 않고**, 기본 실행기 설정을 확인해야 한다
- **가상 스레드**(Java 21)는 JVM이 관리하는 가벼운 스레드로, 블로킹 I/O를 만나면 **캐리어(OS) 스레드를 반납**한다 — 동기 코드를 그대로 쓰면서 수십만 개의 동시 작업을 처리할 수 있다
- 가상 스레드는 **풀링하지 않고**, CPU 바운드 작업엔 이점이 없으며, `synchronized` 안의 블로킹으로 인한 **핀닝**과 DB 커넥션 풀 같은 **하위 자원의 한계**를 따로 관리해야 한다

---

## Future의 한계

```java
ExecutorService executor = Executors.newFixedThreadPool(10);

Future<User> userFuture = executor.submit(() -> userClient.fetch(id));
Future<Point> pointFuture = executor.submit(() -> pointClient.fetch(id));

User user = userFuture.get();     // 블로킹
Point point = pointFuture.get();  // 블로킹
return new Profile(user, point);
```

Java 5의 `Future`는 작업을 다른 스레드에서 실행하게는 해주지만 다음이 불가능하다.

| 한계 | 설명 |
|---|---|
| 콜백 없음 | 완료 시 무언가 하려면 `get()`으로 **기다려야** 한다 |
| 조합 불가 | "A가 끝나면 그 결과로 B를 실행" 같은 연결을 표현할 수 없다 |
| 예외 처리 | `get()`에서 `ExecutionException`으로 감싸서 터진다 |
| 수동 완료 불가 | 외부에서 결과를 채워 넣을 수 없다 |

---

## CompletableFuture

Java 8의 `CompletableFuture`는 `Future`와 `CompletionStage`를 함께 구현해 **비동기 작업의 파이프라인**을 만들 수 있게 한다.

### 시작하기

```java
// 반환값이 있는 작업
CompletableFuture<User> f1 = CompletableFuture.supplyAsync(() -> userClient.fetch(id), ioExecutor);

// 반환값이 없는 작업
CompletableFuture<Void> f2 = CompletableFuture.runAsync(() -> auditLog.write(id), ioExecutor);

// 이미 결과를 아는 경우
CompletableFuture<User> f3 = CompletableFuture.completedFuture(cachedUser);
```

### 조합 메서드

| 메서드 | 입력 → 출력 | 용도 | Stream 대응 |
|---|---|---|---|
| `thenApply(fn)` | `T → U` | 결과를 동기적으로 변환 | `map` |
| `thenAccept(consumer)` | `T → void` | 결과를 소비 | `forEach` |
| `thenRun(runnable)` | `() → void` | 결과와 무관한 후속 작업 | |
| `thenCompose(fn)` | `T → CompletableFuture<U>` | **비동기 작업을 이어 붙임** (중첩 평탄화) | `flatMap` |
| `thenCombine(other, fn)` | `(T, U) → V` | **독립적인 두 작업**의 결과를 합침 | `zip` |
| `allOf(...)` | 여러 개 → `Void` | 모두 끝날 때까지 | |
| `anyOf(...)` | 여러 개 → `Object` | 가장 먼저 끝난 것 | |

```java
// thenApply vs thenCompose
CompletableFuture<CompletableFuture<Order>> nested =
        userFuture.thenApply(user -> orderClient.fetchAsync(user.getId()));   // 중첩된다

CompletableFuture<Order> flat =
        userFuture.thenCompose(user -> orderClient.fetchAsync(user.getId())); // 평탄화
```

`thenApply`에 비동기 작업을 넘기면 `CompletableFuture<CompletableFuture<T>>`가 된다. Stream의 `map`과 `flatMap` 차이와 같은 구조다 — [map과 flatMap의 차이](/dev/map-vs-flatmap) 참고.

### 독립 호출을 동시에 실행하기

```java
public Profile getProfile(Long id) {
    CompletableFuture<User> userF =
            CompletableFuture.supplyAsync(() -> userClient.fetch(id), ioExecutor);
    CompletableFuture<Point> pointF =
            CompletableFuture.supplyAsync(() -> pointClient.fetch(id), ioExecutor);

    return userF.thenCombine(pointF, Profile::new)
            .orTimeout(2, TimeUnit.SECONDS)
            .join();
}
```

```text
순차 실행:  [user 300ms][point 200ms]          = 500ms
동시 실행:  [user 300ms]
            [point 200ms]                       = 300ms
```

### 여러 개를 모두 기다리기

```java
List<CompletableFuture<Price>> futures = productIds.stream()
        .map(pid -> CompletableFuture.supplyAsync(() -> priceClient.fetch(pid), ioExecutor))
        .toList();

List<Price> prices = CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new))
        .thenApply(v -> futures.stream().map(CompletableFuture::join).toList())
        .join();
```

`allOf`는 `CompletableFuture<Void>`를 반환하므로 결과는 각 future에서 `join()`으로 꺼낸다. 이 시점에는 모두 완료됐으므로 블로킹되지 않는다.

### 예외 처리

| 메서드 | 동작 |
|---|---|
| `exceptionally(fn)` | 예외가 났을 때만 대체 값을 반환 |
| `handle((result, ex) -> ...)` | 성공 · 실패 모두 받아 새 값을 반환 |
| `whenComplete((result, ex) -> ...)` | 성공 · 실패 모두 받아 **부수 효과만** (결과는 그대로 전달) |

```java
CompletableFuture<Point> pointF = CompletableFuture
        .supplyAsync(() -> pointClient.fetch(id), ioExecutor)
        .orTimeout(1, TimeUnit.SECONDS)                 // Java 9+
        .exceptionally(ex -> {
            log.warn("포인트 조회 실패, 기본값 사용", ex);
            return Point.ZERO;                           // 부가 정보는 실패해도 전체를 살린다
        });
```

체인 중간에서 예외가 나면 이후 `thenApply` 등은 **건너뛰고** 예외가 끝까지 전파된다. `join()`은 `CompletionException`으로, `get()`은 `ExecutionException`으로 감싸서 던진다.

### 스레드 풀 주의 — commonPool

```java
CompletableFuture.supplyAsync(() -> userClient.fetch(id)); // Executor 생략
```

`Executor`를 생략하면 **`ForkJoinPool.commonPool()`**에서 실행된다. 이 풀은

- 크기가 **CPU 코어 수 - 1**이다 — CPU 바운드 작업을 위한 풀이다
- JVM 전체에서 **공유**된다 — parallel stream도 같은 풀을 쓴다

여기에 블로킹 I/O를 넣으면 몇 개의 호출만으로 풀이 가득 차고, 같은 풀을 쓰는 다른 코드까지 멈춘다. **I/O 작업에는 항상 전용 `Executor`를 넘긴다.**

`thenApply`처럼 `Async`가 없는 메서드는 **이전 단계를 완료한 스레드**(또는 이미 완료됐다면 호출한 스레드)에서 실행되고, `thenApplyAsync`는 지정한 풀(생략 시 commonPool)에 새로 제출된다.

---

## Spring @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("mailExecutor")
    public ThreadPoolTaskExecutor mailExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("mail-");
        executor.initialize();
        return executor;
    }
}

@Service
public class MailService {

    @Async("mailExecutor")
    public CompletableFuture<Void> sendWelcome(Long userId) {
        mailClient.send(userId);
        return CompletableFuture.completedFuture(null);
    }
}
```

| 주의점 | 이유 · 대응 |
|---|---|
| 자기 호출 시 동작 안 함 | `@Transactional`처럼 **프록시 기반** — 같은 클래스 안에서 호출하면 프록시를 거치지 않는다 |
| 반환 타입 | `void` 또는 `CompletableFuture` / `Future`. `void`면 예외가 호출자에게 전달되지 않으므로 `AsyncUncaughtExceptionHandler` 설정 |
| 기본 실행기 | Spring Boot는 `ThreadPoolTaskExecutor`를 자동 구성한다 (기본 큐 무제한 — 설정 확인 필요) |
| 트랜잭션 | 새 스레드에서 실행되므로 호출자의 트랜잭션에 **참여하지 않는다** |
| 컨텍스트 | `ThreadLocal` 기반 MDC · SecurityContext가 전달되지 않는다 — `TaskDecorator`로 복사 |

컨텍스트 전파는 [비동기 환경의 MDC, SecurityContext 전파](/dev/mdc-security-context-propagation)에 정리했다.

---

## 가상 스레드 (Virtual Thread)

### 등장 배경

thread-per-request 모델은 코드가 단순하지만 **플랫폼 스레드가 비싸서** 동시 요청 수에 한계가 있다. 이를 피하려면 WebFlux 같은 리액티브 모델로 가야 했는데, 코드 스타일 전체를 바꿔야 하는 큰 비용이 따랐다.

가상 스레드는 "**스레드를 싸게 만들어서** thread-per-request를 그대로 쓰자"는 접근이다. Java 21에서 정식 기능이 되었다(JEP 444).

### 동작 원리

```text
  가상 스레드 (수십만 개 가능, JVM 힙에 저장)
  VT1  VT2  VT3  VT4  VT5  ...  VT100000
   │    │    │
   ▼    ▼    ▼    마운트 / 언마운트
 ┌────┬────┬────┬────┐
 │ C1 │ C2 │ C3 │ C4 │   캐리어 스레드 = 플랫폼 스레드 (ForkJoinPool, 기본 코어 수)
 └────┴────┴────┴────┘
          OS 스레드
```

1. 가상 스레드는 실행될 때 **캐리어 스레드(플랫폼 스레드)에 마운트**된다
2. 블로킹 I/O(소켓 읽기, `sleep`, `LockSupport.park` 등)를 만나면 JVM이 가상 스레드의 스택을 힙에 저장하고 **언마운트** — 캐리어는 다른 가상 스레드를 실행한다
3. I/O가 완료되면 다시 아무 캐리어에 마운트되어 이어서 실행된다

개발자는 블로킹 코드를 쓰지만, 실제로는 **JVM이 내부에서 논블로킹처럼** 스레드를 반납해 준다. M개의 가상 스레드를 N개의 OS 스레드에 매핑하는 M:N 모델이다.

### 플랫폼 스레드 vs 가상 스레드

| 항목 | 플랫폼 스레드 | 가상 스레드 |
|---|---|---|
| 매핑 | OS 스레드와 1:1 | 캐리어 위에서 M:N |
| 스택 | 고정 크기 예약 (~1MB) | 힙에 필요한 만큼, 늘었다 줄었다 |
| 생성 비용 | 시스템 콜, 비쌈 | 객체 생성 수준 |
| 개수 | 수천 개 수준 | 수십만 ~ 수백만 개 |
| 스케줄링 | OS 커널 | JVM (ForkJoinPool) |
| 풀링 | 필요 | **하지 않는다** — 작업마다 새로 만든다 |

### 사용법

```java
// 직접 생성
Thread.ofVirtual().start(() -> handle(request));

// 작업마다 새 가상 스레드를 만드는 Executor
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Price>> futures = productIds.stream()
            .map(pid -> executor.submit(() -> priceClient.fetch(pid))) // 블로킹 코드 그대로
            .toList();
}
```

```yaml
# Spring Boot 3.2+ — Tomcat 요청 처리, @Async 등을 가상 스레드로
spring:
  threads:
    virtual:
      enabled: true
```

### 주의할 점

| 주의점 | 설명 | 대응 |
|---|---|---|
| 핀닝(Pinning) | `synchronized` 블록 안이나 네이티브 호출 중에 블로킹하면 가상 스레드가 캐리어에서 **내려오지 못한다** — 캐리어가 묶여 다른 가상 스레드가 실행되지 못한다 | `ReentrantLock` 사용 (Java 24에서 `synchronized` 핀닝은 해소됨, JEP 491) |
| 하위 자원 한계 | 가상 스레드 10만 개가 동시에 DB를 찌르면 **커넥션 풀**(예: 10개)에서 대기 · 타임아웃 | 커넥션 풀, `Semaphore`로 동시성 제한 |
| `ThreadLocal` 남용 | 가상 스레드가 수십만 개면 `ThreadLocal`에 큰 객체를 두는 것도 수십만 배 | 가볍게 유지, `ScopedValue` 고려 |
| CPU 바운드 | 기다리는 시간이 없으면 반납할 것도 없다 — 이점 없음 | 플랫폼 스레드 풀 그대로 |
| 풀링 | 가상 스레드를 풀에 넣는 건 의미가 없다 | 동시성 제한이 목적이면 `Semaphore` |

### 가상 스레드 vs WebFlux

| 관점 | 가상 스레드 | WebFlux |
|---|---|---|
| 코드 스타일 | 동기 · 명령형 그대로 | `Mono` / `Flux` 연산자 |
| 기존 블로킹 라이브러리(JDBC) | 그대로 사용 | 리액티브 드라이버 필요 |
| 백프레셔 | 없음 — 직접 제한해야 한다 | Reactive Streams 규약으로 제공 |
| 스트리밍 처리 | 직접 구현 | `Flux`로 자연스럽게 표현 |
| 디버깅 | 일반 스택 트레이스 | 연산자 체인 |

일반적인 I/O 위주 CRUD 서버라면 가상 스레드가 적은 비용으로 큰 효과를 낸다. 스트리밍, 백프레셔가 중요한 경우엔 여전히 리액티브 모델이 의미가 있다.

---

## Reference

- [Java SE 21 API — CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491 — Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [Spring Framework Reference — Annotation Support for Scheduling and Asynchronous Execution](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Boot Reference — Virtual Threads](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.virtual-threads)
- Brian Goetz, *Java Concurrency in Practice* — Chapter 6 Task Execution
