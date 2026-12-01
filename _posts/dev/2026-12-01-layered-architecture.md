---
title: "계층형 아키텍처 정리"
date: 2026-12-01
last_modified_at: 2026-12-01
categories: [dev, design]
tags: [study note, architecture, layered-architecture, spring, hexagonal, design-principles]
toc: true
comments: true
---

## Summary

- 계층형 아키텍처는 코드를 **표현(Controller) · 비즈니스(Service) · 데이터 접근(Repository)**으로 나누고, **위에서 아래로만 의존**하게 하는 구조다 — 관심사 분리로 각 계층을 독립적으로 이해 · 테스트 · 교체할 수 있다
- 단점은 **단순 위임만 하는 코드**가 늘어나고, 서비스에 모든 로직이 몰려 **도메인 객체가 데이터 홀더로 전락**(빈약한 도메인 모델)하기 쉽다는 것이다. 또 비즈니스 계층이 영속성 계층에 의존하므로 **도메인이 DB 기술에 끌려간다**
- 계층별 책임: Controller는 **HTTP 입출력 변환과 형식 검증**, Service는 **유스케이스 흐름과 트랜잭션 경계**, 도메인 객체는 **비즈니스 규칙**, Repository는 **영속성**
- 서비스가 비대해지면 **규칙은 도메인 객체로**, 여러 서비스를 조율하는 흐름은 **파사드(애플리케이션 서비스)**로, 다른 도메인과의 결합은 **이벤트**로 분리한다
- 의존 방향을 뒤집어 도메인을 중심에 두는 것이 **헥사고날(포트와 어댑터) · 클린 아키텍처**다 — 복잡도에 맞게 선택하며, 단순한 CRUD에는 계층형으로 충분하다

---

## 계층형 아키텍처란

```text
┌───────────────────────────┐
│  Presentation (Controller) │  HTTP 요청 · 응답, 입력 형식 검증, DTO 변환
└─────────────┬─────────────┘
              ▼ 의존
┌───────────────────────────┐
│  Business (Service)        │  유스케이스 흐름, 트랜잭션, 도메인 규칙
└─────────────┬─────────────┘
              ▼ 의존
┌───────────────────────────┐
│  Persistence (Repository)  │  DB 접근, 쿼리
└─────────────┬─────────────┘
              ▼
           [ DB ]
```

| 규칙 | 의미 |
|---|---|
| 단방향 의존 | 상위 계층만 하위 계층을 안다. Repository가 Service를, Service가 Controller를 알면 안 된다 |
| 인접 계층만 호출 (엄격) | Controller가 Repository를 직접 호출하지 않는다 |
| 계층별 단일 관심사 | HTTP는 Controller에서 끝나고, SQL은 Repository 밖으로 나오지 않는다 |

엄격한 계층(바로 아래만 호출)과 완화된 계층(아래 어느 계층이든 호출)이 있는데, 스프링 애플리케이션은 보통 **엄격한 쪽**을 따른다. Controller → Repository를 허용하면 트랜잭션 경계와 비즈니스 규칙이 우회되기 쉽다.

---

## 계층별 책임

| 계층 | 해야 하는 일 | 하지 말아야 하는 일 |
|---|---|---|
| Controller | 요청 바인딩, **형식** 검증(`@Valid`), 인증 정보 추출, 응답 DTO · 상태 코드 결정 | 비즈니스 규칙, 트랜잭션, 엔티티 직접 반환 |
| Service | 유스케이스 흐름 조율, **트랜잭션 경계**, 권한 · 존재 여부 확인, 외부 연동 호출 | HTTP 개념(`HttpServletRequest`, 상태 코드), SQL 작성 |
| Domain (엔티티) | **비즈니스 규칙과 상태 변경** — 불변식 유지 | 다른 계층 의존 |
| Repository | 저장 · 조회, 쿼리 | 비즈니스 판단 |

```java
@RestController
@RequiredArgsConstructor
public class OrderController {
    private final OrderService orderService;

    @PostMapping("/api/orders/{id}/cancel")
    public ResponseEntity<Void> cancel(@PathVariable Long id, @AuthenticationPrincipal LoginUser user) {
        orderService.cancel(id, user.id());       // HTTP → 유스케이스 호출로 변환
        return ResponseEntity.noContent().build();
    }
}

@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;

    @Transactional
    public void cancel(Long orderId, Long memberId) {
        Order order = orderRepository.findById(orderId)
                .orElseThrow(() -> new OrderNotFoundException(orderId));
        order.cancelBy(memberId);                  // 규칙은 도메인에
    }
}

@Entity
public class Order {
    public void cancelBy(Long memberId) {
        if (!this.memberId.equals(memberId)) throw new NotOrderOwnerException();
        if (this.status == OrderStatus.SHIPPED) throw new AlreadyShippedException();
        this.status = OrderStatus.CANCELED;
    }
}
```

입력 검증을 계층별로 어떻게 나눌지는 [계층별 입력값 검증](/dev/input-validation-per-layer)에 정리했다.

---

## 장점

| 장점 | 설명 |
|---|---|
| 관심사 분리 | 한 계층을 이해할 때 다른 계층의 세부사항을 몰라도 된다 |
| 테스트 용이성 | 계층마다 하위 계층을 대체해 독립적으로 테스트 (`@WebMvcTest`, Mockito, `@DataJpaTest`) |
| 변경 영향 제한 | 응답 형식 변경은 Controller에서, 쿼리 변경은 Repository에서 끝난다 |
| 익숙함 · 협업 | 대부분의 개발자가 아는 구조 — 코드 위치를 예측할 수 있다 |
| 낮은 초기 비용 | 구조가 단순해 빠르게 시작할 수 있다 |

---

## 단점

### 1. 단순 위임 코드

```java
@Service
public class MemberService {
    public Member findById(Long id) {
        return memberRepository.findById(id).orElseThrow(); // Repository를 그대로 감싼 것뿐
    }
}
```

로직이 없는 조회 API에서도 계층을 하나씩 다 거쳐야 한다. 계층 하나를 추가할 때마다 이런 **통과 메서드**가 늘어난다.

### 2. 비대한 서비스와 빈약한 도메인 모델

```java
@Transactional
public void cancel(Long orderId, Long memberId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    if (!order.getMemberId().equals(memberId)) throw new NotOrderOwnerException();
    if (order.getStatus() == OrderStatus.SHIPPED) throw new AlreadyShippedException();
    order.setStatus(OrderStatus.CANCELED);
    // ... 수백 줄
}
```

"비즈니스 로직은 서비스에"라는 규칙을 기계적으로 따르면 **모든 규칙이 서비스에 모이고**, 엔티티는 getter/setter만 가진 데이터 홀더가 된다(Anemic Domain Model, 트랜잭션 스크립트). 같은 규칙이 여러 서비스에 중복되고, `setStatus()`가 열려 있어 어디서든 규칙을 우회할 수 있다.

### 3. 도메인이 영속성 기술에 의존

```text
Service ──▶ Repository(JPA) ──▶ DB
```

비즈니스 계층이 영속성 계층에 **의존**하므로, 의존 방향상 가장 중요한 비즈니스 로직이 **DB 기술의 세부사항**(JPA 엔티티, 지연 로딩, 트랜잭션)에 영향을 받는다. "DB부터 설계하고 그 위에 로직을 얹는" 데이터 중심 설계로 흐르기 쉽다.

### 4. 서비스 간 의존 얽힘

```text
OrderService ──▶ MemberService ──▶ CouponService ──▶ OrderService  (순환)
```

같은 계층 안에서 서비스끼리 서로 호출하기 시작하면 의존이 거미줄이 되고, 순환 참조가 생긴다.

---

## 보완 방법

| 문제 | 보완 |
|---|---|
| 비대한 서비스 | **규칙은 도메인 객체로** 옮긴다 — 서비스는 "조회 → 도메인에 위임 → 저장" 흐름만 |
| 여러 엔티티에 걸친 규칙 | **도메인 서비스** (상태 없는 규칙 객체) |
| 여러 서비스를 조율하는 유스케이스 | **파사드 / 애플리케이션 서비스** 한 층을 두고, 하위 서비스끼리는 서로 호출하지 않는다 |
| 다른 도메인과의 결합 | **도메인 이벤트**로 연결 — 직접 호출 대신 "일어난 일"을 알린다 |
| 복잡한 조회 | **조회 전용 Repository / 쿼리 서비스** 분리 (CQRS의 가벼운 형태) |
| 패키지 구조 | 계층별(`controller/`, `service/`) 대신 **도메인별**(`order/`, `member/`)로 나누고 그 안에 계층을 둔다 |

```text
계층별 패키지                도메인별 패키지
├── controller/             ├── order/
│   ├── OrderController     │   ├── OrderController
│   └── MemberController    │   ├── OrderService
├── service/                │   ├── Order
│   ├── OrderService        │   └── OrderRepository
│   └── MemberService       └── member/
└── repository/                 ├── MemberController
    ├── OrderRepository         └── ...
    └── MemberRepository
```

도메인별 패키지는 **함께 바뀌는 코드가 한곳에** 모이고, 패키지 간 의존을 보면 도메인 간 결합이 드러난다. 나중에 모듈이나 서비스로 분리하기도 쉽다.

---

## 의존 방향 뒤집기 — 헥사고날 아키텍처

계층형의 3번 단점(도메인이 영속성에 의존)을 해결하는 방법이 **의존성 역전**이다.

```text
          계층형                          헥사고날 (포트와 어댑터)

Controller                          [Web Adapter]   [Kafka Adapter]
    ▼                                       │            │
 Service                                    ▼            ▼
    ▼                                ┌──── 입력 포트 (UseCase) ────┐
Repository(JPA)                      │                            │
    ▼                                │     도메인 + 애플리케이션     │
   DB                                │                            │
                                     └──── 출력 포트 (인터페이스) ──┘
                                              ▲            ▲
                                              │ 구현        │ 구현
                                     [JPA Adapter]  [외부 API Adapter]
```

| 개념 | 설명 |
|---|---|
| 포트 | 도메인이 정의한 **인터페이스** — 입력 포트(유스케이스), 출력 포트(`LoadOrderPort`, `SaveOrderPort`) |
| 어댑터 | 포트를 외부 기술로 연결 — 웹 컨트롤러, JPA 구현체, 외부 API 클라이언트 |
| 의존 방향 | **모든 의존이 도메인을 향한다** — JPA 어댑터가 도메인의 포트를 구현 |

도메인은 JPA도, 스프링 MVC도 모른다. DB를 바꾸거나 메시지 입력을 추가해도 도메인은 그대로다. [SOLID](/dev/solid)의 DIP를 아키텍처 수준에 적용한 것이다.

### 무엇을 선택할까

| 구분 | 계층형 | 헥사고날 / 클린 |
|---|---|---|
| 초기 비용 | 낮다 | 높다 — 포트 · 어댑터 · 매핑 코드 |
| 도메인 보호 | 약하다 | 강하다 |
| 기술 교체 | 영향이 비즈니스까지 | 어댑터만 교체 |
| 적합한 경우 | CRUD 위주, 작은 팀, 빠른 개발 | 복잡한 도메인 규칙, 외부 연동이 많고 오래 유지할 시스템 |

아키텍처는 정답이 아니라 **복잡도에 대한 투자**다. 로직이 단순한데 헥사고날을 적용하면 매핑 코드만 늘어난다. 계층형으로 시작하되 **도메인에 규칙을 두고, 의존 방향을 의식하는 것**만으로도 대부분의 문제를 피할 수 있다.

---

## Reference

- [Martin Fowler — Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
- [Martin Fowler — Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html)
- [Alistair Cockburn — Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- Mark Richards, *Software Architecture Patterns* — Chapter 1 Layered Architecture
- Tom Hombergs, *만들면서 배우는 클린 아키텍처 (Get Your Hands Dirty on Clean Architecture)*
- Robert C. Martin, *클린 아키텍처* — 22장 클린 아키텍처
