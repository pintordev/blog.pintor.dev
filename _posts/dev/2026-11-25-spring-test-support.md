---
title: "Spring 테스트 지원 정리"
date: 2026-11-25
last_modified_at: 2026-11-25
categories: [dev, test]
tags: [study note, spring, test, spring-boot-test, mockmvc, slice-test]
toc: true
comments: true
---

## Summary

- Spring 테스트 지원의 핵심은 **필요한 만큼만 컨텍스트를 띄우는 것**이다 — `@SpringBootTest`는 전체를, **슬라이스 테스트**(`@WebMvcTest`, `@DataJpaTest` 등)는 특정 계층만 로드한다
- `@WebMvcTest` + `MockMvc`는 서버를 띄우지 않고 **요청 바인딩 · 검증 · 예외 처리 · 응답 직렬화 · 보안 필터**를 검증한다. 서비스는 `@MockitoBean`으로 대체한다
- `@DataJpaTest`는 JPA 관련 빈만 로드해 **쿼리 · 매핑 · 제약 조건**을 검증하고, 각 테스트를 트랜잭션으로 감싸 **롤백**한다
- Spring은 **테스트 컨텍스트를 캐시**한다. 설정이 같은 테스트는 컨텍스트를 재사용하지만, `@MockitoBean` 조합이나 프로퍼티가 다르면 새로 띄운다 — 테스트가 느려지는 주요 원인이다
- 테스트의 `@Transactional` 롤백은 편리하지만 **실제 커밋을 하지 않으므로** 커밋 후 이벤트, 다른 스레드에서의 조회, 지연 로딩 문제를 가린다

---

## 스프링 컨텍스트 없는 테스트부터

가장 빠른 테스트는 스프링을 **아예 띄우지 않는** 테스트다.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository orderRepository;
    @Mock PaymentClient paymentClient;
    @InjectMocks OrderService orderService;

    @Test
    void 결제가_실패하면_주문은_실패_상태가_된다() {
        given(orderRepository.findById(1L)).willReturn(Optional.of(new Order(1L, 10_000)));
        given(paymentClient.pay(any())).willThrow(new PaymentFailedException());

        Order result = orderService.pay(1L);

        assertThat(result.getStatus()).isEqualTo(OrderStatus.PAYMENT_FAILED);
    }
}
```

생성자 주입을 쓰면 스프링 없이도 의존성을 넣을 수 있다 — 생성자 주입을 권장하는 이유 중 하나다. 서비스 · 도메인 로직은 이렇게 테스트하고, **스프링이 관여하는 부분**(웹 바인딩, JPA, 설정)만 스프링 테스트로 검증한다.

---

## 테스트 어노테이션 한눈에 보기

| 어노테이션 | 로드 범위 | 주 용도 | 속도 |
|---|---|---|---|
| (없음) + Mockito | 스프링 없음 | 서비스 · 도메인 로직 | 가장 빠름 |
| `@WebMvcTest` | MVC 계층 (컨트롤러, `@ControllerAdvice`, 필터, 컨버터) | 요청 · 응답 · 검증 · 예외 처리 | 빠름 |
| `@DataJpaTest` | JPA (엔티티, Repository, `DataSource`) | 쿼리 · 매핑 · 제약 조건 | 보통 |
| `@JsonTest` | Jackson `ObjectMapper` | JSON 직렬화 형식 | 빠름 |
| `@RestClientTest` | `RestClient` / `RestTemplate` + `MockRestServiceServer` | 외부 HTTP 클라이언트 | 빠름 |
| `@DataRedisTest` | Redis 관련 빈 | Redis Repository | 보통 |
| `@SpringBootTest` | **전체 애플리케이션** | 여러 계층을 관통하는 통합 시나리오 | 느림 |

슬라이스 테스트는 `@SpringBootTest`처럼 컨텍스트를 띄우지만, **자동 구성(auto-configuration)과 컴포넌트 스캔을 해당 계층으로 제한**한다.

---

## @WebMvcTest와 MockMvc

### 무엇을 검증하나

```text
HTTP 요청 ─▶ Filter(보안) ─▶ DispatcherServlet ─▶ 바인딩 · @Valid ─▶ Controller
                                                                      │
              HTTP 응답 ◀─ HttpMessageConverter(JSON) ◀─ @ControllerAdvice ◀┘
```

컨트롤러 단위 테스트(`new OrderController(...)`)로는 이 흐름의 대부분을 검증할 수 없다. `@WebMvcTest`는 **실제 서블릿 컨테이너 없이** 이 흐름 전체를 실행한다.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper objectMapper;

    @MockitoBean OrderService orderService;

    @Test
    void 주문_생성_성공() throws Exception {
        given(orderService.create(any())).willReturn(new OrderResponse(1L, "CREATED"));

        mockMvc.perform(post("/api/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(new OrderRequest(10L, 2))))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", "/api/orders/1"))
                .andExpect(jsonPath("$.orderId").value(1))
                .andExpect(jsonPath("$.status").value("CREATED"));
    }

    @Test
    void 수량이_0이면_400과_필드_에러를_반환한다() throws Exception {
        mockMvc.perform(post("/api/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "productId": 10, "quantity": 0 }
                                """))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.code").value("INVALID_INPUT"))
                .andExpect(jsonPath("$.errors[0].field").value("quantity"));

        then(orderService).shouldHaveNoInteractions(); // 검증 실패 시 서비스까지 가지 않는다
    }
}
```

| 검증 대상 | 확인 방법 |
|---|---|
| URL · HTTP 메서드 매핑 | `perform(post("/api/orders"))` |
| 요청 JSON → DTO 바인딩 | 필드명 · 타입 불일치 시 400 |
| `@Valid` 검증 | 400 + 필드 에러 응답 |
| `@ControllerAdvice` 예외 변환 | 서비스가 던진 예외 → 상태 코드 · 에러 형식 |
| 응답 직렬화 | `jsonPath`로 필드명 · 형식 |
| 헤더 | `Location`, `Content-Type` |

### @MockitoBean

`@MockitoBean`은 스프링 컨텍스트 안의 빈을 **Mockito 목으로 교체**한다. `@Mock`이 스프링과 무관한 객체를 만드는 반면, `@MockitoBean`은 컨테이너에 등록되어 **다른 빈에 주입**된다.

| 어노테이션 | 스프링 컨텍스트 | 용도 |
|---|---|---|
| `@Mock` (Mockito) | 무관 | 스프링 없는 단위 테스트 |
| `@MockitoBean` (Spring Framework 6.2+) | 컨텍스트의 빈을 교체 | 슬라이스 · 통합 테스트 |
| `@MockitoSpyBean` | 실제 빈을 Spy로 감싼다 | 일부 메서드만 대체 · 호출 검증 |

Spring Boot 3.4부터 기존 `@MockBean` / `@SpyBean`은 deprecated되었고, Spring Boot 4에서 제거되었다.

### 보안이 적용된 컨트롤러

`@WebMvcTest`는 Spring Security 필터 체인도 로드한다. 인증이 필요한 API는 테스트에서 사용자를 지정한다.

```java
@Test
@WithMockUser(roles = "ADMIN")
void 관리자는_주문을_삭제할_수_있다() throws Exception {
    mockMvc.perform(delete("/api/orders/1").with(csrf()))
            .andExpect(status().isNoContent());
}

@Test
void 인증되지_않으면_401() throws Exception {
    mockMvc.perform(get("/api/orders/1"))
            .andExpect(status().isUnauthorized());
}
```

---

## @DataJpaTest

```java
@DataJpaTest
class OrderRepositoryTest {

    @Autowired OrderRepository orderRepository;
    @Autowired TestEntityManager em;

    @Test
    void 회원의_최근_주문을_최신순으로_조회한다() {
        Member member = em.persist(new Member("kim"));
        em.persist(new Order(member, LocalDateTime.of(2026, 11, 1, 10, 0)));
        em.persist(new Order(member, LocalDateTime.of(2026, 11, 3, 10, 0)));
        em.flush();
        em.clear(); // 1차 캐시를 비워 실제 SELECT가 실행되게

        List<Order> result = orderRepository.findRecentByMemberId(member.getId(), PageRequest.of(0, 10));

        assertThat(result).extracting(Order::getOrderedAt)
                .containsExactly(
                        LocalDateTime.of(2026, 11, 3, 10, 0),
                        LocalDateTime.of(2026, 11, 1, 10, 0));
    }

    @Test
    void 같은_이메일로_두_번_가입하면_제약_위반() {
        em.persist(new Member("a@example.com"));
        assertThatThrownBy(() -> em.persistAndFlush(new Member("a@example.com")))
                .isInstanceOf(PersistenceException.class); // Hibernate의 ConstraintViolationException
    }
}
```

| 특징 | 내용 |
|---|---|
| 로드 범위 | 엔티티, Repository, `EntityManager`, `DataSource`, Flyway/Liquibase |
| 트랜잭션 | 각 테스트를 트랜잭션으로 감싸고 **끝나면 롤백** |
| 기본 DB | 내장 DB(H2)로 **교체** — 실제 DB를 쓰려면 `@AutoConfigureTestDatabase(replace = NONE)` + Testcontainers |
| SQL 로그 | `spring.jpa.show-sql=true`로 실제 쿼리 확인 |

### flush와 clear를 잊지 말 것

```java
em.persist(order);
orderRepository.findById(order.getId()); // SELECT 없이 1차 캐시에서 반환 — 쿼리를 검증하지 못한다
```

`persist` 후 바로 조회하면 [영속성 컨텍스트](/dev/jpa-persistence-context)의 1차 캐시에서 꺼내므로 **실제 쿼리가 실행되지 않는다**. `flush()`로 SQL을 DB에 반영하고 `clear()`로 캐시를 비워야 매핑과 쿼리를 제대로 검증할 수 있다. N+1 문제를 확인할 때도 마찬가지다.

---

## @SpringBootTest

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OrderFlowTest {

    @Autowired TestRestTemplate restTemplate;

    @Test
    void 주문_생성부터_조회까지() {
        ResponseEntity<OrderResponse> created =
                restTemplate.postForEntity("/api/orders", new OrderRequest(10L, 2), OrderResponse.class);
        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);

        ResponseEntity<OrderResponse> found =
                restTemplate.getForEntity("/api/orders/" + created.getBody().orderId(), OrderResponse.class);
        assertThat(found.getBody().status()).isEqualTo("CREATED");
    }
}
```

| `webEnvironment` | 동작 |
|---|---|
| `MOCK` (기본) | 서블릿 컨테이너 없이 Mock 환경 — `MockMvc`와 함께 (`@AutoConfigureMockMvc`) |
| `RANDOM_PORT` | **실제 내장 서버**를 랜덤 포트로 띄운다 — `TestRestTemplate`, `WebTestClient` |
| `NONE` | 웹 환경 없음 — 배치, 메시지 컨슈머 |

`RANDOM_PORT`에서는 테스트와 서버가 **다른 스레드**에서 실행된다. 테스트 메서드에 `@Transactional`을 붙여도 서버 쪽 처리는 그 트랜잭션에 참여하지 않으므로 **롤백되지 않는다**.

---

## 테스트 컨텍스트 캐싱

Spring TestContext Framework는 한 번 띄운 `ApplicationContext`를 **캐시하고 설정이 같은 테스트끼리 재사용**한다. 캐시 키는 다음 조합이다.

- 설정 클래스, 활성 프로필, 프로퍼티
- `@MockitoBean` / `@MockitoSpyBean`의 대상 조합
- 컨텍스트 커스터마이저 (`@DynamicPropertySource` 등)

```text
OrderServiceIntegrationTest   @MockitoBean PaymentClient           → 컨텍스트 A
MemberServiceIntegrationTest  @MockitoBean MailClient              → 컨텍스트 B (새로 띄움)
CouponServiceIntegrationTest  @MockitoBean PaymentClient, MailClient → 컨텍스트 C (또 새로)
```

`@SpringBootTest` 클래스마다 목 조합이 다르면 **매번 컨텍스트를 새로 띄워** 전체 테스트 시간이 급격히 늘어난다.

| 대응 | 방법 |
|---|---|
| 공통 베이스 클래스 | 통합 테스트용 추상 클래스에 목 · 설정을 모아 모든 통합 테스트가 상속 |
| `@DirtiesContext` 최소화 | 컨텍스트를 강제로 폐기한다 — 꼭 필요할 때만 |
| 슬라이스 우선 | 전체가 필요 없는 테스트는 슬라이스로 |

```java
@SpringBootTest
@ActiveProfiles("test")
public abstract class IntegrationTestSupport {
    @MockitoBean protected PaymentClient paymentClient;
    @MockitoBean protected MailClient mailClient;
}
```

---

## 테스트의 @Transactional — 편리함과 함정

테스트 메서드에 `@Transactional`을 붙이면 테스트가 끝날 때 **자동으로 롤백**되어 데이터 정리가 필요 없다. 하지만 다음을 가린다.

| 함정 | 이유 |
|---|---|
| 커밋 후 동작이 실행되지 않음 | `@TransactionalEventListener(phase = AFTER_COMMIT)`, Outbox 발행 등은 **커밋이 없으니** 실행되지 않는다 |
| 지연 로딩 예외가 숨겨짐 | 테스트 전체가 하나의 트랜잭션이라 영속성 컨텍스트가 계속 열려 있다 — 운영에서는 `LazyInitializationException`이 나는 코드가 테스트에선 통과 |
| 다른 스레드에서 데이터가 안 보임 | `@Async`, 다른 스레드는 커밋되지 않은 데이터를 볼 수 없다 |
| 서비스의 트랜잭션 경계를 검증하지 못함 | 서비스의 `@Transactional`이 빠져 있어도 테스트 트랜잭션 덕분에 동작한다 |

이런 동작을 검증할 때는 테스트에 `@Transactional`을 붙이지 않고, `@AfterEach`나 `@Sql`로 **직접 데이터를 정리**한다.

```java
@AfterEach
void tearDown() {
    orderRepository.deleteAllInBatch();
    memberRepository.deleteAllInBatch();
}
```

---

## 정리 — 무엇을 어떤 테스트로

| 검증 대상 | 도구 |
|---|---|
| 도메인 규칙, 서비스 분기 | JUnit + Mockito (스프링 없음) |
| 요청 바인딩, `@Valid`, 예외 응답, 보안 | `@WebMvcTest` + `MockMvc` + `@MockitoBean` |
| 쿼리, 매핑, 제약 조건 | `@DataJpaTest` (+ Testcontainers) |
| JSON 형식 | `@JsonTest` |
| 여러 계층을 관통하는 핵심 시나리오, 트랜잭션 · 이벤트 | `@SpringBootTest` (+ Testcontainers) |

---

## Reference

- [Spring Boot Reference — Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html)
- [Spring Framework Reference — MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)
- [Spring Framework Reference — Context Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html)
- [Spring Framework Reference — Bean Overriding in Tests (@MockitoBean)](https://docs.spring.io/spring-framework/reference/testing/annotations/integration-spring/annotation-mockitobean.html)
- [Spring Framework Reference — Transaction Management in Tests](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html)
