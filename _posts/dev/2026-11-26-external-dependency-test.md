---
title: "외부 의존성 테스트 정리"
date: 2026-11-26
last_modified_at: 2026-11-26
categories: [dev, test]
tags: [study note, test, wiremock, testcontainers, awaitility, integration-test]
toc: true
comments: true
---

## Summary

- 외부 의존성은 **경계의 종류**에 따라 다른 도구로 대체한다 — 메서드 수준의 협력은 **Mockito**, HTTP 상호작용은 **WireMock**, DB · Redis · Kafka 같은 인프라는 **Testcontainers**
- Mockito로 HTTP 클라이언트를 목 처리하면 **URL, 헤더, JSON 매핑, 타임아웃, 상태 코드 처리**를 검증하지 못한다. WireMock은 실제 HTTP 서버를 띄워 이를 모두 검증하고 **지연 · 에러 · 타임아웃**을 재현한다
- H2 같은 인메모리 DB는 운영 DB와 문법 · 기능 · 락 동작이 다르다. **Testcontainers**는 Docker로 운영과 **같은 엔진 · 같은 버전**을 띄워 경계 버그를 잡는다
- Spring Boot의 `@ServiceConnection`과 **싱글톤 컨테이너 패턴**으로 설정과 기동 비용을 줄인다
- 비동기 결과는 `Thread.sleep` 대신 **Awaitility**로 조건이 만족될 때까지 기다린다

---

## 경계별 도구 선택

```text
OrderService ──▶ PaymentClient ──HTTP──▶ 외부 결제 API      ← WireMock
     │
     ├──▶ OrderRepository ──JDBC──▶ PostgreSQL              ← Testcontainers
     ├──▶ StockCache ──────────────▶ Redis                  ← Testcontainers
     └──▶ EventPublisher ──────────▶ Kafka                  ← Testcontainers
```

| 경계 | 도구 | 검증하는 것 |
|---|---|---|
| 클래스 간 협력 | Mockito | 비즈니스 로직의 분기 |
| HTTP (외부 API) | WireMock | 요청 형식, 응답 매핑, 에러 · 지연 · 타임아웃 처리 |
| DB | Testcontainers (PostgreSQL, MySQL) | 쿼리, 스키마, 제약 조건, 락 동작 |
| 캐시 · 메시지 | Testcontainers (Redis, Kafka) | 직렬화, TTL, 발행 · 소비 |

선택 기준은 **"무엇이 틀릴 수 있는가"**다. HTTP 클라이언트 코드에서 틀릴 수 있는 것은 URL, 헤더, JSON 필드명, 타임아웃 설정인데, 이는 Mockito로 클라이언트를 대체하면 **전부 테스트 밖으로 빠진다**.

---

## WireMock — 외부 HTTP API

### Mockito로 클라이언트를 목 처리하면

```java
given(paymentClient.pay(any())).willReturn(new PaymentResult("OK"));
```

이 테스트는 `PaymentClient` **내부**가 맞는지 전혀 검증하지 않는다.

- 요청 URL 경로나 HTTP 메서드가 틀렸다
- `Authorization` 헤더를 빠뜨렸다
- 응답 JSON의 `payment_id`를 `paymentId`로 매핑했다
- 타임아웃이 설정되지 않아 외부가 느려지면 무한정 기다린다
- 4xx와 5xx를 구분하지 않고 모두 재시도한다

### WireMock 기본 사용

WireMock은 **실제 HTTP 서버**를 띄우고, 정해진 요청에 정해진 응답을 돌려준다.

```java
@SpringBootTest
@WireMockTest(httpPort = 8089)
class PaymentClientTest {

    @Autowired PaymentClient paymentClient; // base-url이 http://localhost:8089로 설정된 클라이언트

    @Test
    void 결제_성공_응답을_매핑한다() {
        stubFor(post(urlEqualTo("/v1/payments"))
                .withHeader("Authorization", equalTo("Bearer test-key"))
                .withRequestBody(matchingJsonPath("$.amount", equalTo("10000")))
                .willReturn(okJson("""
                        { "payment_id": "pay_123", "status": "APPROVED" }
                        """)));

        PaymentResult result = paymentClient.pay(new PaymentRequest(10_000));

        assertThat(result.paymentId()).isEqualTo("pay_123");
        verify(1, postRequestedFor(urlEqualTo("/v1/payments")));
    }
}
```

테스트 설정(`application-test.yml`)에서 외부 API의 base URL을 WireMock 주소로 바꿔 둔다. `@DynamicPropertySource`로 WireMock의 랜덤 포트를 주입할 수도 있다.

### 실패 시나리오 재현 — WireMock의 진짜 가치

실제 외부 API로는 **일부러 실패를 일으키기 어렵다**. WireMock은 이를 자유롭게 재현한다.

```java
// 1. 응답 지연 → 타임아웃 검증
stubFor(post("/v1/payments").willReturn(okJson("{}").withFixedDelay(3_000)));
assertThatThrownBy(() -> paymentClient.pay(request))
        .isInstanceOf(PaymentTimeoutException.class);   // 클라이언트 타임아웃 2초 가정

// 2. 5xx → 재시도 검증
stubFor(post("/v1/payments").willReturn(serverError()));
assertThatThrownBy(() -> paymentClient.pay(request));
verify(3, postRequestedFor(urlEqualTo("/v1/payments"))); // 3회 재시도했는가

// 3. 4xx → 재시도하지 않아야 한다
stubFor(post("/v1/payments").willReturn(badRequest()));
assertThatThrownBy(() -> paymentClient.pay(request));
verify(1, postRequestedFor(urlEqualTo("/v1/payments")));

// 4. 연결 끊김
stubFor(post("/v1/payments").willReturn(aResponse().withFault(Fault.CONNECTION_RESET_BY_PEER)));
```

### 상태가 바뀌는 시나리오

```java
// 첫 번째 호출은 503, 두 번째부터 성공 — 재시도 후 성공하는가
stubFor(post("/v1/payments").inScenario("retry")
        .whenScenarioStateIs(STARTED)
        .willReturn(serviceUnavailable())
        .willSetStateTo("recovered"));

stubFor(post("/v1/payments").inScenario("retry")
        .whenScenarioStateIs("recovered")
        .willReturn(okJson("{ \"payment_id\": \"pay_123\", \"status\": \"APPROVED\" }")));
```

| 시나리오 | 검증하는 코드 |
|---|---|
| 지연 | 커넥션 · 읽기 타임아웃 설정 |
| 5xx | 재시도 정책, 서킷 브레이커 |
| 4xx | 재시도하지 않음, 에러 변환 |
| 연결 끊김 | 예외 처리, 폴백 |
| 실패 후 회복 | 재시도 후 성공 |

`RestClient` / `RestTemplate`만 쓴다면 Spring의 `@RestClientTest` + `MockRestServiceServer`도 선택지다. 다만 실제 네트워크를 거치지 않으므로 **타임아웃처럼 HTTP 계층의 동작**은 WireMock이 더 정확하다.

---

## Testcontainers — 실제 인프라

### H2로 충분하지 않은 이유

| 차이 | 예시 |
|---|---|
| SQL 문법 · 함수 | `ON DUPLICATE KEY UPDATE`(MySQL), `JSONB` 연산자(PostgreSQL), 윈도 함수 일부 |
| 기능 | 부분 인덱스, `SKIP LOCKED`, 전문 검색 |
| 락 · 격리 수준 동작 | 갭 락, MVCC 구현 차이 |
| 제약 · 타입 | 문자열 길이 처리, 대소문자 구분, 날짜 정밀도 |
| 마이그레이션 | Flyway 스크립트가 운영 DB 문법으로 작성됨 |

H2의 호환 모드(`MODE=MySQL`)도 일부만 흉내 낼 뿐이다. 테스트는 통과했는데 운영에서 SQL 문법 오류가 나는 경험을 막으려면 **운영과 같은 DB로 테스트**해야 한다.

### 기본 사용

Testcontainers는 테스트 코드에서 **Docker 컨테이너를 띄우고 정리**하는 라이브러리다.

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIntegrationTest {

    @Container
    @ServiceConnection // Spring Boot 3.1+ — 접속 정보를 자동으로 주입
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired OrderRepository orderRepository;

    @Test
    void 비관적_락으로_조회한다() {
        // 운영과 같은 PostgreSQL에서 SELECT ... FOR UPDATE 동작 검증
    }
}
```

`@ServiceConnection`이 없던 시절에는 `@DynamicPropertySource`로 직접 넣었다.

```java
@DynamicPropertySource
static void props(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}
```

### 싱글톤 컨테이너 패턴

`@Container`를 테스트 클래스마다 선언하면 **클래스마다 컨테이너를 새로 띄운다**(수 초씩). 여러 테스트 클래스가 컨테이너 하나를 공유하도록 static 블록에서 한 번만 시작한다.

```java
public abstract class IntegrationTestSupport {

    @ServiceConnection
    static final PostgreSQLContainer<?> POSTGRES = new PostgreSQLContainer<>("postgres:16-alpine");

    @ServiceConnection(name = "redis")
    static final GenericContainer<?> REDIS = new GenericContainer<>("redis:7-alpine").withExposedPorts(6379);

    static {
        POSTGRES.start();
        REDIS.start();
    }
}
```

JVM이 끝나면 Testcontainers의 Ryuk 컨테이너가 남은 컨테이너를 정리한다. 이 베이스 클래스는 테스트 컨텍스트 캐싱과도 잘 맞는다 — [Spring 테스트 지원 정리](/dev/spring-test-support) 참고.

### 데이터 격리

컨테이너를 공유하면 테스트끼리 데이터가 섞일 수 있다.

| 방법 | 장단점 |
|---|---|
| 테스트 `@Transactional` 롤백 | 간단하지만 커밋 후 동작을 검증하지 못한다 |
| `@AfterEach`에서 삭제 / truncate | 실제 커밋을 검증할 수 있다, 정리 코드 필요 |
| `@Sql(scripts = "/cleanup.sql", executionPhase = AFTER_TEST_METHOD)` | SQL로 일괄 정리 |

### 다른 인프라

```java
@ServiceConnection
static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("apache/kafka:3.8.0"));

@ServiceConnection(name = "redis")
static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine").withExposedPorts(6379);
```

Redis의 TTL 동작, 분산 락, Kafka의 직렬화 · 컨슈머 그룹 동작처럼 **목으로는 의미가 없는 것**들을 실제로 검증할 수 있다.

---

## 비동기 결과 기다리기 — Awaitility

Kafka 컨슈머나 `@Async` 작업의 결과는 테스트 스레드와 **다른 스레드에서, 나중에** 반영된다.

```java
// 나쁜 예 — 너무 짧으면 실패, 너무 길면 테스트가 느려진다
kafkaTemplate.send("order-created", event);
Thread.sleep(3000);
assertThat(notificationRepository.count()).isEqualTo(1);
```

```java
// 좋은 예 — 조건이 만족되는 즉시 통과, 최대 시간만 지정
kafkaTemplate.send("order-created", event);

await().atMost(Duration.ofSeconds(10))
        .pollInterval(Duration.ofMillis(100))
        .untilAsserted(() ->
                assertThat(notificationRepository.count()).isEqualTo(1));
```

| 구분 | `Thread.sleep` | Awaitility |
|---|---|---|
| 대기 시간 | 항상 고정 시간 | 조건 만족 즉시 종료 |
| 불안정성 | 환경이 느리면 실패 (flaky) | 최대 시간 안에서 기다린다 |
| 의도 | 드러나지 않음 | "이 조건이 될 때까지"가 코드에 드러난다 |

"**이벤트가 한 번만 처리되는가**"처럼 일어나지 않아야 하는 것을 검증할 때는 `during()`으로 일정 시간 동안 조건이 계속 유지되는지 확인한다.

---

## 조합 예시 — 동시 요청에도 외부 API는 한 번만

캐시 미스 시 외부 API를 한 번만 호출하도록 만든 코드(single-flight)는 **동시성 문제**라서 단위 테스트로 검증하기 어렵다. 실제 Redis와 WireMock을 함께 쓰면 검증할 수 있다.

```java
@Test
void 같은_키에_동시_요청이_와도_외부_API는_한_번만_호출된다() throws Exception {
    stubFor(get(urlPathEqualTo("/forecast"))
            .willReturn(okJson("{ \"temp\": 3 }").withFixedDelay(500)));

    int threads = 20;
    ExecutorService executor = Executors.newFixedThreadPool(threads);
    CountDownLatch start = new CountDownLatch(1);

    List<Future<Weather>> futures = IntStream.range(0, threads)
            .mapToObj(i -> executor.submit(() -> {
                start.await();                          // 모두 준비된 뒤 동시에 출발
                return weatherService.get("seoul");
            }))
            .toList();

    start.countDown();
    for (Future<Weather> f : futures) {
        assertThat(f.get().temp()).isEqualTo(3);
    }

    verify(1, getRequestedFor(urlPathEqualTo("/forecast")));   // Redis 분산 락 덕분에 1회
}
```

| 구성 요소 | 역할 |
|---|---|
| Testcontainers Redis | 실제 분산 락 · 캐시 동작 |
| WireMock + 지연 | 외부 호출이 겹치는 시간 창을 만든다 |
| `CountDownLatch` | 스레드들이 동시에 출발하게 |
| WireMock `verify` | 실제 외부 호출 횟수 확인 |

---

## 정리

| 질문 | 답 |
|---|---|
| 외부 API 연동 코드는? | WireMock으로 요청 형식 · 응답 매핑 · 에러 · 지연 · 타임아웃 시나리오 |
| DB 쿼리 · 락은? | Testcontainers로 운영과 같은 DB |
| Redis · Kafka 동작은? | Testcontainers |
| 비동기 결과는? | Awaitility |
| 비즈니스 분기는? | Mockito 단위 테스트 |
| 기동 비용은? | 싱글톤 컨테이너 + `@ServiceConnection` + 컨텍스트 캐싱 |

---

## Reference

- [WireMock Docs — Simulating Faults](https://wiremock.org/docs/simulating-faults/)
- [WireMock Docs — Stateful Behaviour](https://wiremock.org/docs/stateful-behaviour/)
- [Testcontainers for Java](https://java.testcontainers.org/)
- [Testcontainers — Singleton Containers](https://java.testcontainers.org/test_framework_integration/manual_lifecycle_control/)
- [Spring Boot Reference — Testcontainers (Service Connections)](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Awaitility](https://github.com/awaitility/awaitility)
