---
title: "Spring IoC/DI와 Bean 생명주기 정리"
date: 2026-11-14
last_modified_at: 2026-11-14
categories: [dev, spring]
tags: [study note, spring, ioc, di, bean, lifecycle]
toc: true
comments: true
---

## Summary

- **IoC(제어의 역전)**는 객체의 생성·연결·생명주기 관리를 개발자 코드가 아니라 컨테이너가 맡는 것이고, **DI(의존성 주입)**는 그 IoC를 구현하는 기법이다 — 스프링은 DI로 IoC를 실현한다
- 스프링 컨테이너(`ApplicationContext`)는 설정 방식(XML, `@Component`, `@Bean`)과 상관없이 모든 설정을 **`BeanDefinition`(빈 메타데이터)**으로 추상화한 뒤 이를 바탕으로 빈을 만든다
- 주입은 **생성자 주입**이 원칙이다 — `final`로 불변성을 지키고, 필수 의존성을 강제하며, 순환 참조를 기동 시점에 드러낸다
- 빈 생명주기는 **인스턴스화 → 의존성 주입 → 초기화 콜백 → 사용 → 소멸 콜백**이며, 초기화 전후에 끼어드는 **`BeanPostProcessor`**가 AOP 프록시를 만든다 — 그래서 컨테이너에 등록된 빈이 원본 객체가 아닐 수 있다
- 기본 스코프인 **싱글톤 빈은 여러 스레드가 공유**하므로 상태를 가지면 안 된다

---

## 제어의 역전(IoC)

### 라이브러리와 프레임워크

| 구분 | 라이브러리 | 프레임워크 |
|---|---|---|
| 제어 흐름 | 개발자 코드가 **직접 호출** | 프레임워크가 개발자 코드를 **호출** |
| 예시 | Jackson, Apache Commons | Spring, JUnit |
| 개발자의 역할 | 필요한 기능을 가져다 씀 | 정해진 구조에 코드를 채워 넣음 |

이 차이를 **할리우드 원칙**("Don't call us, we'll call you")이라고 부른다. 제어 흐름의 주도권이 개발자에서 프레임워크로 넘어가는 것, 이것이 곧 **제어의 역전(Inversion of Control)**이다. 자세한 비교는 [프레임워크와 라이브러리의 차이](/dev/framework-vs-library) 글에 정리했다.

### IoC가 없을 때

```java
public class OrderService {
    // 구현체를 직접 생성 — OrderService가 "무엇을 쓸지"까지 결정한다
    private final PaymentClient paymentClient = new KakaoPaymentClient();
}
```

`OrderService`가 `KakaoPaymentClient`라는 구체 클래스에 직접 묶인다. 결제사를 바꾸려면 `OrderService`를 수정해야 하고(OCP 위반), 테스트에서 가짜 결제 클라이언트로 바꿀 방법도 없다.

### IoC를 적용하면

```java
public class OrderService {
    private final PaymentClient paymentClient;

    // 무엇을 쓸지는 외부(컨테이너)가 결정해서 넣어준다
    public OrderService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }
}
```

`OrderService`는 `PaymentClient`라는 **역할(인터페이스)**에만 의존하고, 어떤 구현체를 쓸지는 외부가 정한다.

| 이점 | 설명 |
|---|---|
| 결합도 감소 | 비즈니스 로직에서 객체 생성·연결 코드가 사라진다 |
| 구현체 교체 | 호출하는 코드를 수정하지 않고 구현체를 바꿀 수 있다 |
| 테스트 용이성 | 생성자에 Mock/Fake를 넣어 단위 테스트할 수 있다 |

### IoC와 DI의 관계

IoC는 "제어권이 외부로 넘어간다"는 **넓은 원칙**이고, DI는 그 원칙을 구현하는 **한 가지 기법**(의존 객체를 외부에서 주입)이다. 템플릿 메서드 패턴이나 이벤트 콜백도 IoC의 다른 형태다.

---

## IoC 컨테이너와 빈

### 빈(Bean)

**스프링 IoC 컨테이너가 생성하고 관리하는 객체**를 빈이라 한다. `new`로 직접 만든 객체와는 다음이 다르다.

| 항목 | 빈 | `new`로 만든 객체 |
|---|---|---|
| 의존성 주입 | O | X |
| 초기화/소멸 콜백 | O | X |
| AOP 프록시 (`@Transactional`, `@Cacheable` 등) | O | X |

`new`로 만든 객체에 `@Transactional`을 붙여도 트랜잭션이 걸리지 않는 이유가 이것이다. 트랜잭션은 컨테이너가 씌운 프록시가 처리하는데, `new`로 만든 객체에는 프록시가 없다.

### BeanFactory와 ApplicationContext

```text
BeanFactory               ← 빈 생성 · 조회 · DI (최상위 컨테이너 인터페이스)
   └─ ApplicationContext  ← + 메시지 소스(국제화), 이벤트 발행,
                              환경 설정(Environment), 리소스 로딩
```

실무에서 말하는 "스프링 컨테이너"는 거의 항상 `ApplicationContext`다. `BeanFactory`는 지연 로딩이 기본이지만, `ApplicationContext`는 기동 시점에 싱글톤 빈을 모두 미리 만든다.

### BeanDefinition — 설정 방식의 추상화

```text
 XML 설정        ─▶ XmlBeanDefinitionReader          ─┐
 @Component 스캔 ─▶ ClassPathBeanDefinitionScanner   ─┼─▶ BeanDefinition ─▶ 컨테이너
 @Bean 메서드    ─▶ ConfigurationClassPostProcessor  ─┘   (클래스, 스코프,
                                                          init/destroy 메서드,
                                                          lazy 여부 ...)
```

컨테이너는 설정이 XML인지 애노테이션인지 모른다. **설정 방식별 리더가 모두 `BeanDefinition`으로 변환**하고, 컨테이너는 `BeanDefinition`만 보고 빈을 만든다. 설정 방식이 달라도 동일하게 동작하는 이유다.

---

## 빈 등록 방식

| 방식 | 설명 | 사용 경우 |
|---|---|---|
| XML | `<bean>` 태그로 등록 | 레거시 시스템 |
| `@Component` (+ `@Service`, `@Repository`, `@Controller`) | 컴포넌트 스캔으로 자동 등록 | 직접 작성한 클래스 |
| `@Bean` | `@Configuration` 클래스의 메서드로 수동 등록 | 외부 라이브러리 객체, 생성 시 설정이 필요한 객체 |

```java
@Configuration
public class ClientConfig {

    @Bean
    public RestClient paymentRestClient() {
        // 외부 라이브러리 클래스 — 소스에 @Component를 붙일 수 없다
        return RestClient.builder()
                .baseUrl("https://api.payment.example")
                .build();
    }
}
```

등록 방식별 장단점은 [Spring Bean 등록 방법](/dev/spring-bean-registration) 글에 따로 정리했다.

### @Configuration과 CGLIB 프록시

```java
@Configuration
public class AppConfig {
    @Bean public A a() { return new A(b()); }
    @Bean public C c() { return new C(b()); }
    @Bean public B b() { return new B(); }
}
```

`b()`가 세 번 호출되지만 `B`는 하나만 생성된다. `@Configuration` 클래스는 **CGLIB으로 만든 서브클래스(프록시)**로 등록되고, 프록시가 `@Bean` 메서드 호출을 가로채 **이미 컨테이너에 있으면 그 빈을 반환**하기 때문이다. `@Configuration(proxyBeanMethods = false)`로 끄면 기동은 조금 빨라지지만, 메서드 간 직접 호출 시 매번 새 객체가 생긴다.

### 같은 타입의 빈이 둘 이상일 때

주입 시점에 `NoUniqueBeanDefinitionException`이 발생한다.

| 해결 | 의미 |
|---|---|
| `@Primary` | 기본으로 쓸 빈을 지정 |
| `@Qualifier("name")` | 주입 지점에서 이름으로 지정 (`@Primary`보다 우선) |
| `List<T>` / `Map<String, T>` 주입 | 같은 타입 빈 전부를 받아 전략 패턴처럼 선택 |

---

## 의존성 주입(DI)

### 세 가지 방식

```java
// 1. 생성자 주입 (권장)
@Service
@RequiredArgsConstructor
public class OrderService {
    private final PaymentClient paymentClient;
}

// 2. 세터 주입
@Service
public class OrderService {
    private PaymentClient paymentClient;

    @Autowired
    public void setPaymentClient(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }
}

// 3. 필드 주입
@Service
public class OrderService {
    @Autowired
    private PaymentClient paymentClient;
}
```

생성자가 하나뿐이면 `@Autowired`를 생략해도 된다(Spring 4.3+).

### 생성자 주입을 권장하는 이유

| 이유 | 설명 |
|---|---|
| 불변성 | 필드를 `final`로 선언할 수 있다 — 주입 이후 바뀌지 않는다 |
| 필수 의존성 보장 | 의존 객체 없이는 객체 자체를 만들 수 없다 — `null` 상태가 존재하지 않는다 |
| 순환 참조 조기 발견 | 기동 시점에 `BeanCurrentlyInCreationException`으로 드러난다 |
| 테스트 용이성 | 컨테이너 없이 `new OrderService(fakeClient)`로 바로 테스트할 수 있다 |
| 설계 신호 | 파라미터가 많아지면 눈에 띈다 — 책임이 너무 많다(SRP 위반)는 신호 |

필드 주입은 `final`을 쓸 수 없고, 리플렉션(컨테이너) 없이는 주입할 방법이 없어 단위 테스트가 어렵다. 세터 주입은 **선택적 의존성**이나 런타임에 바꿔야 하는 의존성에만 제한적으로 쓴다.

### 순환 참조

```text
A의 생성자 → B 필요
B의 생성자 → A 필요
→ 어느 쪽도 먼저 만들 수 없다 → 기동 실패
```

세터/필드 주입은 객체를 먼저 만든 뒤 주입하므로 순환이 숨겨질 수 있다. Spring Boot 2.6부터는 순환 참조를 **기본적으로 금지**한다(`spring.main.allow-circular-references=false`).

해결은 설계를 고쳐 의존 방향을 끊는 것이 원칙이다.

- 공통 로직을 별도 클래스로 추출해 A, B가 모두 그것에 의존하게 한다
- 이벤트(`ApplicationEventPublisher`)로 직접 호출 관계를 끊는다
- `@Lazy`로 프록시를 주입해 우회할 수 있지만, 설계 문제를 숨기는 임시방편이다

---

## 빈 스코프

| 스코프 | 인스턴스 | 소멸 콜백 |
|---|---|---|
| singleton (기본) | 컨테이너당 1개 | O |
| prototype | 조회할 때마다 새로 생성 | **X** — 생성·주입까지만 관리 |
| request | HTTP 요청당 1개 | O |
| session | HTTP 세션당 1개 | O |
| application | `ServletContext`당 1개 | O |

### 싱글톤은 stateless로

싱글톤 빈 하나를 **여러 요청 스레드가 동시에 공유**한다. 인스턴스 필드에 요청별 데이터를 저장하면 스레드끼리 값이 섞인다.

```java
@Service
public class PriceService {
    private int discount; // 모든 요청이 공유하는 필드 — 경쟁 상태 발생

    public int calculate(Order order) {
        discount = order.getCoupon().getRate(); // 스레드 A가 쓴 값을
        return order.getPrice() - discount;     // 스레드 B가 덮어쓸 수 있다
    }
}
```

요청별 값은 지역 변수나 파라미터로 다루고, 필드에는 **불변 의존성**만 둔다. 경쟁 상태 자체는 [Race Condition 정리](/dev/race-condition)에 정리했다.

### 싱글톤 안의 프로토타입

싱글톤이 프로토타입 빈을 주입받으면, 싱글톤 생성 시점에 **한 번만** 주입되어 계속 같은 인스턴스를 쓴다. 사용할 때마다 새 인스턴스가 필요하면 조회 시점을 늦춰야 한다.

```java
@Service
@RequiredArgsConstructor
public class ReportService {
    private final ObjectProvider<ReportBuilder> builderProvider;

    public Report create() {
        ReportBuilder builder = builderProvider.getObject(); // 호출마다 새 프로토타입
        return builder.build();
    }
}
```

`ObjectProvider` 외에 `jakarta.inject.Provider`, `@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)`도 같은 문제를 푼다. request 스코프 빈을 싱글톤에 주입할 때도 같은 방식이 필요하다.

### 스프링 싱글톤 vs GoF 싱글톤

| 구분 | GoF 싱글톤 패턴 | 스프링 싱글톤 |
|---|---|---|
| 범위 | 클래스로더당 1개 | 컨테이너당 1개 |
| 구현 | private 생성자 + static 접근 | 평범한 클래스, 컨테이너가 관리 |
| 테스트 | 전역 상태라 교체 어려움 | DI로 쉽게 교체 |

---

## 빈 생명주기

### 전체 흐름

```text
컨테이너 생성
  │
  ├─ 1. BeanDefinition 등록 (설정 읽기)
  │
  ├─ 2. 인스턴스화 (생성자 호출)
  ├─ 3. 의존성 주입 (세터 · 필드)
  ├─ 4. Aware 콜백 (BeanNameAware, ApplicationContextAware ...)
  ├─ 5. BeanPostProcessor#postProcessBeforeInitialization
  ├─ 6. 초기화 콜백
  │      @PostConstruct → afterPropertiesSet() → initMethod
  ├─ 7. BeanPostProcessor#postProcessAfterInitialization  ← AOP 프록시 생성
  │
  ├─ 8. 사용
  │
  └─ 9. 소멸 콜백 (컨테이너 종료 시)
         @PreDestroy → destroy() → destroyMethod
```

싱글톤 빈은 기본적으로 **기동 시점(eager)**에 모두 만들어진다. 설정 오류나 순환 참조가 기동할 때 바로 드러나고 첫 요청 지연이 없는 대신, 기동 시간이 길어진다. `@Lazy`를 붙이면 처음 사용될 때 생성된다.

### 초기화 · 소멸 콜백

| 방식 | 초기화 | 소멸 | 특징 |
|---|---|---|---|
| 애노테이션 | `@PostConstruct` | `@PreDestroy` | Jakarta 표준 — 스프링 비종속, **권장** |
| 인터페이스 | `InitializingBean` | `DisposableBean` | 스프링 인터페이스에 코드가 결합된다 |
| `@Bean` 속성 | `initMethod` | `destroyMethod` | 코드를 수정할 수 없는 외부 라이브러리에 유용 |

`@Bean`의 `destroyMethod`는 기본값이 `(inferred)`라서 `close()`나 `shutdown()` 메서드가 있으면 자동으로 호출된다.

**왜 생성자가 아니라 초기화 콜백인가?** 세터/필드 주입을 쓰면 생성자 실행 시점에는 의존성이 아직 없다. 생성자 주입이라도 "객체 생성"과 "무거운 초기화(외부 연결, 캐시 워밍업)"를 분리하는 편이 책임이 명확하다.

```java
@Component
@RequiredArgsConstructor
public class RegionCache {
    private final RegionRepository regionRepository;
    private Map<String, Region> cache;

    @PostConstruct
    void warmUp() {
        cache = regionRepository.findAll().stream()
                .collect(Collectors.toMap(Region::getCode, r -> r));
    }

    @PreDestroy
    void clear() {
        cache.clear();
    }
}
```

### BeanPostProcessor — 빈 바꿔치기

`BeanPostProcessor`는 초기화 전후에 끼어들어 빈을 조작하거나 **다른 객체로 바꿔서 반환**할 수 있는 확장 포인트다.

| 후처리기 | 역할 |
|---|---|
| `CommonAnnotationBeanPostProcessor` | `@PostConstruct`, `@PreDestroy` 처리 |
| `AutowiredAnnotationBeanPostProcessor` | `@Autowired`, `@Value` 주입 |
| `AnnotationAwareAspectJAutoProxyCreator` | `@Transactional`, `@Aspect` 대상에 **AOP 프록시 생성** |

`postProcessAfterInitialization`에서 원본 대신 프록시를 반환하면 **컨테이너에는 프록시가 빈으로 등록**된다. 주입받은 객체를 `getClass()`로 찍어 보면 `OrderService$$SpringCGLIB$$0` 같은 이름이 나오는 이유다. 같은 클래스 내부 호출에 `@Transactional`이 적용되지 않는 문제도 여기서 나온다 — [스프링 AOP 정리](/dev/spring-aop) 참고.

---

## 생명주기에서 흔히 놓치는 함정

| 함정 | 이유 | 대응 |
|---|---|---|
| `@PostConstruct` 안의 `@Transactional`이 동작하지 않음 | 프록시는 초기화 **이후**에 만들어지고, 콜백은 원본 객체에서 실행된다 | `ApplicationReadyEvent` 리스너 등 컨테이너 준비 후 시점 사용 |
| 프로토타입 빈의 `@PreDestroy`가 호출되지 않음 | 컨테이너는 생성·주입까지만 관리 | 사용하는 클라이언트가 직접 정리 |
| 소멸 콜백이 실행되지 않음 | `kill -9` 등 강제 종료 시에는 종료 훅이 돌지 않는다 | `SIGTERM`으로 graceful shutdown, 외부 자원은 타임아웃 · lease로 방어 |
| `getBean()` 직접 호출 (서비스 로케이터) | 의존성이 시그니처에 드러나지 않고 컨테이너에 결합된다 | 생성자 주입 사용 |

```java
@Component
@RequiredArgsConstructor
public class InitialDataLoader {
    private final CategoryService categoryService; // @Transactional 메서드 보유

    @EventListener(ApplicationReadyEvent.class)
    public void load() {
        categoryService.initDefaults(); // 프록시를 거치므로 트랜잭션 적용
    }
}
```

---

## 정리 — 컨테이너가 빈을 준비하는 흐름

1. 설정 정보(XML, 컴포넌트 스캔, `@Bean`)를 읽어 `BeanDefinition`으로 등록한다
2. `BeanFactoryPostProcessor`가 `BeanDefinition`을 조작할 기회를 갖는다 (예: `${}` 플레이스홀더 치환)
3. 싱글톤 빈을 인스턴스화하고 의존성을 주입한다
4. Aware 콜백 → 후처리기 before → 초기화 콜백 → 후처리기 after(프록시 생성)
5. 완성된 빈(또는 프록시)이 컨테이너에 등록되어 사용 가능해진다
6. 컨테이너 종료 시 싱글톤 빈의 소멸 콜백이 실행된다

---

## Reference

- [Spring Framework Reference — The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Framework Reference — Customizing the Nature of a Bean](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html)
- [Spring Framework Reference — Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- [[Spring Framework] - IoC/DI, Bean Lifecycle](https://eomoff.dev/7)
- 김영한, *스프링 핵심 원리 - 기본편* — 빈 생명주기 콜백, 빈 스코프
