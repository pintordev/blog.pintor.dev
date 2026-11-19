---
title: "Java 비동기 처리 모델 정리"
date: 2026-11-19
last_modified_at: 2026-11-19
categories: [dev, concurrency]
tags: [study note, java, spring, async, non-blocking, webflux, event-loop]
toc: true
comments: true
---

## Summary

- **동기/비동기**는 "결과를 누가 언제 확인하는가", **블로킹/논블로킹**은 "호출한 스레드가 기다리며 멈추는가"의 문제다 — 서로 다른 축이다
- Spring MVC(Tomcat)는 **요청 하나에 스레드 하나(thread-per-request)**를 쓴다. DB · 외부 API를 기다리는 동안 스레드가 묶이므로, 동시 요청이 스레드 풀 크기를 넘으면 대기한다
- Spring WebFlux(Netty)는 **소수의 이벤트 루프 스레드가 논블로킹 I/O로 많은 연결을 처리**한다. I/O 대기 중에 스레드를 점유하지 않는 대신, 이벤트 루프에서 **블로킹 호출을 하면 전체가 멈춘다**
- MVC는 **스레드를 늘려서**, WebFlux는 **스레드를 아껴서** 동시성을 얻는다. 논블로킹은 단일 요청을 빠르게 하는 게 아니라 **같은 자원으로 더 많은 동시 요청**을 처리하게 한다
- Java 21 **가상 스레드**는 MVC의 동기 코드 스타일을 유지하면서 스레드 비용 문제를 푸는 세 번째 선택지다

---

## 동기/비동기, 블로킹/논블로킹

두 개념은 자주 섞여 쓰이지만 **관심사가 다르다**.

| 축 | 질문 | 구분 |
|---|---|---|
| 동기 / 비동기 | 작업 완료를 **누가 신경 쓰는가** | 동기: 호출자가 결과를 직접 받아 처리 / 비동기: 완료되면 콜백 · 이벤트로 통지 |
| 블로킹 / 논블로킹 | 호출한 스레드가 **제어권을 바로 돌려받는가** | 블로킹: 끝날 때까지 멈춤 / 논블로킹: 즉시 반환 |

| 조합 | 예시 |
|---|---|
| 동기 + 블로킹 | JDBC `executeQuery()`, `RestTemplate` — 가장 일반적 |
| 동기 + 논블로킹 | 논블로킹 소켓을 루프로 계속 polling ("다 됐어?") |
| 비동기 + 블로킹 | `Future.get()`으로 결국 기다림 — 비동기의 이점을 버리는 흔한 실수 |
| 비동기 + 논블로킹 | `CompletableFuture` 콜백 체인, Reactor `Mono`, Netty 이벤트 루프 |

```java
// 비동기로 시작했지만 바로 get()으로 기다리면 결국 블로킹이다
Future<User> future = executor.submit(() -> userClient.fetch(id));
User user = future.get(); // 호출 스레드가 여기서 멈춘다
```

---

## I/O 대기가 문제인 이유

일반적인 웹 요청 하나의 시간 구성을 보면 대부분이 **기다리는 시간**이다.

```text
요청 1건 (100ms)
├─ CPU 작업 (파싱, 로직, 직렬화)      ~5ms
├─ DB 쿼리 대기                      ~40ms
└─ 외부 API 대기                     ~55ms
```

블로킹 모델에서는 이 95ms 동안 스레드가 **아무 일도 하지 않으면서** 메모리(스택)와 스케줄링 슬롯을 차지한다. 동시성을 높이려면 두 가지 방향이 있다.

1. **스레드를 더 많이** 둔다 — 기다리는 스레드가 있어도 다른 스레드가 일한다 (MVC, 가상 스레드)
2. **기다리는 동안 스레드를 반납**한다 — 적은 스레드로 많은 요청을 처리한다 (WebFlux)

---

## Spring MVC — thread-per-request

```text
           ┌──────────── Tomcat ────────────┐
요청 ──▶ Connector(NIO) ──▶ 워커 스레드 풀 (기본 max 200)
                              │
                              ├─ Thread-1: 요청 A — DB 응답 대기 중 (블로킹)
                              ├─ Thread-2: 요청 B — 외부 API 대기 중 (블로킹)
                              ├─ ...
                              └─ Thread-200: 요청 Z
                          201번째 요청 → accept-count 큐에서 대기
```

1. 커넥터가 연결을 수락한다 (Tomcat 커넥터 자체는 NIO로 연결을 받는다)
2. 요청마다 **워커 스레드 하나**를 할당한다
3. 컨트롤러 → 서비스 → DB/외부 호출. 응답이 올 때까지 **그 스레드는 블로킹**된다
4. 응답을 쓰고 스레드를 풀에 반납한다

| 장점 | 단점 |
|---|---|
| 코드가 위에서 아래로 읽힌다 (동기 · 명령형) | 동시 요청 수 ≈ 스레드 수로 제한된다 |
| 디버깅 · 스택 트레이스가 직관적 | 스레드마다 스택 메모리, 컨텍스트 스위칭 비용 |
| `ThreadLocal` 기반 기능(트랜잭션, 보안 컨텍스트, MDC)이 자연스럽게 동작 | 느린 외부 API 하나가 스레드를 묶어 **전체 처리량 저하**로 번진다 |
| JDBC, JPA 등 블로킹 생태계를 그대로 사용 | |

스레드 풀이 고갈되면 새 요청은 대기열에서 기다리고, 대기열까지 가득 차면 연결이 거부된다. 외부 API가 느려졌을 뿐인데 **관련 없는 API까지 느려지는** 현상이 이렇게 생긴다.

### MVC 안에서의 비동기 — 작업 오프로딩

MVC에서도 오래 걸리는 작업은 **별도 스레드 풀로 넘길 수** 있다.

```java
@Service
public class NotificationService {

    @Async("notificationExecutor")
    public void sendWelcomeEmail(Long userId) {
        // 요청 스레드와 별개의 스레드에서 실행 — 요청은 바로 응답한다
    }
}
```

요청 스레드는 빨리 반납되지만, 작업 자체는 여전히 다른 스레드에서 **블로킹으로** 실행된다. 대기 시간이 사라지는 게 아니라 **다른 풀로 옮겨진 것**이다. `@Async`, `CompletableFuture`의 사용법은 다음 글에서 정리한다.

---

## 논블로킹 I/O와 이벤트 루프

### NIO와 셀렉터

Java NIO의 `Selector`는 OS의 I/O 다중화(Linux `epoll`, macOS `kqueue`)를 사용해 **스레드 하나가 여러 소켓을 감시**하게 한다.

```text
                  ┌──────────── Selector ────────────┐
소켓 1 (읽기 가능) ─┤                                   │
소켓 2 (대기 중)  ─┤  select() → "읽을 준비된 소켓 목록"  ├──▶ 이벤트 루프 스레드가
소켓 3 (쓰기 가능) ─┤                                   │     준비된 것만 처리
...  수천 개       ─┤                                   │
                  └──────────────────────────────────┘
```

"데이터가 올 때까지 기다리는" 대신 "**데이터가 준비된 소켓만 골라서 처리**"한다. 준비되지 않은 소켓을 위해 스레드를 묶어 둘 필요가 없다.

### 이벤트 루프

```text
while (true) {
    events = selector.select();       // 준비된 I/O 이벤트 수집
    for (event : events) {
        handler(event);               // 짧게 처리하고 바로 다음 이벤트로
    }
}
```

Netty는 이 루프를 도는 스레드(이벤트 루프)를 **CPU 코어 수 정도**만 둔다. 각 핸들러는 짧게 실행되고 I/O가 필요하면 논블로킹으로 시작만 해 두고 다음 이벤트로 넘어간다. I/O가 완료되면 그 완료 이벤트가 다시 루프에 들어와 이어서 처리된다.

---

## Spring WebFlux

```text
요청 A ─▶ 이벤트 루프 ─▶ 핸들러: DB 조회 시작(논블로킹) ─▶ 스레드 즉시 반납
요청 B ─▶ 이벤트 루프 ─▶ 핸들러: 외부 API 호출 시작    ─▶ 스레드 즉시 반납
   ...
DB 응답 도착 ─▶ 이벤트 루프 ─▶ 요청 A의 다음 단계 실행 ─▶ 응답 쓰기
```

```java
@GetMapping("/users/{id}")
public Mono<UserResponse> getUser(@PathVariable Long id) {
    return userRepository.findById(id)                  // R2DBC — 논블로킹
            .zipWith(pointClient.getPoint(id))          // WebClient — 논블로킹, 두 호출이 동시에 진행
            .map(t -> UserResponse.of(t.getT1(), t.getT2()));
}
```

`Mono`(0~1개), `Flux`(0~N개)는 "**나중에 도착할 값**"을 나타내는 타입이다. 메서드는 즉시 반환되고, 실제 실행은 프레임워크가 구독(`subscribe`)할 때 시작된다.

### 이벤트 루프 블로킹 — 가장 치명적인 실수

```java
@GetMapping("/legacy")
public Mono<Result> legacy() {
    Result r = jdbcRepository.findSlow(); // 블로킹 JDBC가 이벤트 루프 스레드를 점유
    return Mono.just(r);
}
```

이벤트 루프 스레드는 몇 개뿐이다. 그중 하나가 JDBC 응답을 기다리며 멈추면 **그 스레드가 맡은 모든 연결이 함께 멈춘다**. MVC에서는 스레드 200개 중 하나가 막히는 것이지만, WebFlux에서는 4~8개 중 하나가 막히는 것이다.

블로킹 호출이 불가피하면 **블로킹 전용 스케줄러로 분리**한다.

```java
public Mono<Result> legacy() {
    return Mono.fromCallable(() -> jdbcRepository.findSlow())
            .subscribeOn(Schedulers.boundedElastic()); // 블로킹 작업용 별도 스레드 풀
}
```

테스트에서는 **BlockHound**로 이벤트 루프 안의 블로킹 호출을 탐지할 수 있다.

### 백프레셔

생산자가 소비자보다 빠르면 데이터가 쌓여 메모리가 터진다. Reactive Streams는 소비자가 **처리할 수 있는 만큼만 요청(`request(n)`)**하는 규약으로 이를 막는다. 이것이 단순 콜백 방식과 리액티브 스트림의 차이다.

### 주의할 점

| 항목 | 내용 |
|---|---|
| 블로킹 라이브러리 | JDBC · JPA는 블로킹 — R2DBC, 리액티브 드라이버(MongoDB, Redis Lettuce) 필요 |
| `ThreadLocal` | 요청이 여러 스레드를 오가므로 깨진다 — 트랜잭션, MDC, SecurityContext를 **Reactor Context**로 전파해야 한다 |
| 디버깅 | 스택 트레이스가 연산자 체인으로 채워져 읽기 어렵다 |
| 학습 비용 | `map` / `flatMap` / `zip` 등 연산자 사고방식 필요 |

---

## 세 가지 모델 비교

| 항목 | Spring MVC | Spring WebFlux | MVC + 가상 스레드 (Java 21+) |
|---|---|---|---|
| 모델 | thread-per-request | 이벤트 루프 + 논블로킹 I/O | thread-per-request, 스레드가 매우 저렴 |
| 요청 처리 스레드 | 워커 풀 (Tomcat 기본 max 200) | 이벤트 루프 (코어 수 기준) | 요청마다 가상 스레드 |
| I/O 대기 중 스레드 | 블로킹된 채 점유 | 점유하지 않음 | 캐리어 스레드를 반납 |
| 코드 스타일 | 동기 · 명령형 | `Mono` / `Flux` 연산자 체인 | 동기 · 명령형 그대로 |
| JDBC / JPA | 사용 가능 | **금지** (오프로딩 필요) | 사용 가능 |
| 병목 신호 | 스레드 풀 고갈 | 이벤트 루프 블로킹 | 핀닝, DB 커넥션 풀 |
| 적합한 경우 | 일반적인 CRUD, 블로킹 생태계 | 많은 동시 연결 (SSE, 스트리밍, 게이트웨이) | 기존 MVC 코드로 동시성 확장 |

### 논블로킹이면 항상 빠른가?

아니다. 논블로킹은 **단일 요청의 지연 시간을 줄이지 않는다**. DB가 40ms 걸리면 어느 모델이든 40ms를 기다린다. 이점은 **같은 하드웨어로 처리할 수 있는 동시 요청 수**와 자원 효율에 있다.

- I/O 대기가 많고 동시 연결이 많다 → WebFlux의 이점이 크다
- CPU 바운드 작업이 대부분이다 → 이점이 거의 없다 (어차피 코어 수만큼만 동시에 계산한다)
- 블로킹 라이브러리 의존이 많다 → 오프로딩 비용이 이점을 상쇄한다

---

## Reference

- [Spring Framework Reference — Web on Reactive Stack](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Spring Framework Reference — Web on Servlet Stack, Asynchronous Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
- [Reactive Streams Specification](https://www.reactive-streams.org/)
- [Project Reactor Reference — Schedulers](https://projectreactor.io/docs/core/release/reference/coreFeatures/schedulers.html)
- [BlockHound](https://github.com/reactor/BlockHound)
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)
