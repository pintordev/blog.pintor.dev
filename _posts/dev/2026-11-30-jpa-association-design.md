---
title: "JPA 연관관계 설계 정리"
date: 2026-11-30
last_modified_at: 2026-11-30
categories: [dev, database]
tags: [study note, jpa, hibernate, ddd, aggregate, entity-design]
toc: true
comments: true
---

## Summary

- 연관관계가 많을수록 **객체 그래프를 따라 어디까지 로딩 · 변경되는지** 예측하기 어려워진다 — N+1, 의도치 않은 cascade, 순환 참조, 거대한 트랜잭션의 원인이다
- 기본은 **단방향 `@ManyToOne` + 지연 로딩**이다. 양방향(`@OneToMany(mappedBy)`)은 "그쪽에서 탐색하는 것이 정말 필요할 때"만 추가한다
- `@ManyToMany`는 조인 테이블에 속성을 추가할 수 없으므로 **중간 엔티티로 풀어** 두 개의 `@ManyToOne`으로 만든다
- DDD의 **애그리거트**로 경계를 정한다 — 경계 **안**은 객체 참조로 함께 저장 · 삭제하고, 경계 **밖**은 **ID로만 참조**한다. 한 트랜잭션은 한 애그리거트만 수정한다
- 애그리거트 간 일관성은 **도메인 이벤트**로 연결해 결과적 일관성을 허용하고, 여러 애그리거트를 합친 화면은 **별도의 조회 쿼리(읽기 모델)**로 만든다

---

## 연관관계가 많을 때 생기는 문제

```java
@Entity
public class Order {
    @ManyToOne Member member;
    @OneToMany(mappedBy = "order", cascade = ALL) List<OrderItem> items;
    @OneToOne(cascade = ALL) Delivery delivery;
    @ManyToOne Coupon coupon;
    @OneToMany(mappedBy = "order") List<Payment> payments;
    @OneToMany(mappedBy = "order") List<Review> reviews;
}

@Entity
public class Member {
    @OneToMany(mappedBy = "member") List<Order> orders;
    @OneToMany(mappedBy = "member") List<Review> reviews;
    @OneToMany(mappedBy = "member") List<Coupon> coupons;
}
```

| 문제 | 원인 |
|---|---|
| 의도치 않은 쿼리 · N+1 | 객체 그래프 어디서든 접근하다 지연 로딩 프록시가 줄줄이 초기화된다 |
| 즉시 로딩 폭발 | `@ManyToOne`, `@OneToOne`의 기본 fetch가 **EAGER** — 하나 조회에 조인이 연쇄 |
| cascade 사고 | `cascade = ALL`이 붙은 연관을 따라 의도치 않은 저장 · 삭제 |
| 순환 참조 | 엔티티를 JSON으로 직렬화하면 `Order → Member → orders → Order → ...` 무한 루프 |
| 거대한 트랜잭션 | 한 메서드에서 여러 엔티티를 그래프로 수정 → 락 범위 확대, 경합 |
| 변경 영향 범위 | 어떤 엔티티를 바꾸면 어디까지 영향을 주는지 파악하기 어렵다 |

N+1의 원인과 해결은 [JPA N+1 문제](/dev/jpa-n-plus-1-problem)에, 지연 로딩과 영속성 컨텍스트는 [JPA 영속성 컨텍스트](/dev/jpa-persistence-context)에 정리했다.

---

## 기본 원칙 1 — 단방향 @ManyToOne부터

```java
@Entity
public class Order {

    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)   // 기본값 EAGER를 반드시 LAZY로
    @JoinColumn(name = "member_id")
    private Member member;
}
```

테이블에서 외래 키는 항상 **N 쪽**(`orders.member_id`)에 있다. 이와 같은 방향인 `@ManyToOne` 단방향이 **테이블 구조와 가장 일치**하고 단순하다.

### 모든 연관은 LAZY로

| 연관 | 기본 fetch | 권장 |
|---|---|---|
| `@ManyToOne` | EAGER | **LAZY** |
| `@OneToOne` | EAGER | **LAZY** |
| `@OneToMany` | LAZY | LAZY |
| `@ManyToMany` | LAZY | (사용 지양) |

EAGER는 "이 엔티티를 조회할 때는 **항상** 저것도 필요하다"는 선언인데, 그런 경우는 거의 없다. 필요할 때는 **fetch join이나 `@EntityGraph`로 쿼리마다** 결정한다.

---

## 기본 원칙 2 — 양방향은 필요할 때만

```java
@Entity
public class Member {
    @OneToMany(mappedBy = "member")
    private List<Order> orders = new ArrayList<>();
}
```

양방향은 테이블에 아무것도 추가하지 않는다. 외래 키는 여전히 `orders.member_id` 하나이고, 이를 **관리하는 쪽(연관관계의 주인)**은 `Order.member`다. `Member.orders`는 **읽기 전용 거울**일 뿐이다.

| 양방향의 비용 | 설명 |
|---|---|
| 양쪽 동기화 | `order.setMember(m)`과 `m.getOrders().add(order)`를 함께 해야 객체 상태가 맞는다 — 연관관계 편의 메서드 필요 |
| 순환 참조 | 직렬화, `toString()`, `equals/hashCode`에서 무한 루프 |
| 탐색 경로 증가 | 어디서든 그래프를 타고 다닐 수 있어 결합이 커진다 |

**"회원의 주문 목록"이 필요하다면 양방향 대신 쿼리로 해결할 수 있다.**

```java
List<Order> orders = orderRepository.findByMemberId(memberId);
```

컬렉션 하나에 수천 건이 쌓이는 관계(회원 → 주문)는 양방향으로 매핑해도 **전체를 로딩할 일이 없다** — 결국 페이징 쿼리로 조회한다. 양방향은 **부모와 생명주기를 같이 하는 소수의 자식**(주문 → 주문 항목)처럼 컬렉션으로 다루는 것이 자연스러운 경우에 쓴다.

---

## 기본 원칙 3 — @ManyToMany는 중간 엔티티로

```java
// 지양
@ManyToMany
@JoinTable(name = "member_product")
private List<Product> likedProducts;
```

| 문제 | 설명 |
|---|---|
| 속성 추가 불가 | "언제 좋아요를 눌렀는지" 같은 컬럼을 조인 테이블에 넣을 수 없다 |
| 숨겨진 쿼리 | 컬렉션 변경 시 조인 테이블 행을 **모두 삭제 후 재삽입**하는 쿼리가 나가기도 한다 (`List` 매핑) |
| 엔티티로 다룰 수 없음 | 조인 테이블 행을 직접 조회 · 페이징하기 어렵다 |

```java
@Entity
public class ProductLike {

    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Member member;

    @ManyToOne(fetch = FetchType.LAZY)
    private Product product;

    private LocalDateTime likedAt;   // 관계 자체의 속성
}
```

다대다는 사실 "**관계 자체가 하나의 개념**"인 경우가 많다(좋아요, 수강 신청, 팔로우). 중간 엔티티로 승격하면 속성을 갖고, 독립적으로 조회 · 페이징할 수 있다.

---

## 애그리거트 — 연관관계의 경계 정하기

### 애그리거트란

**함께 생성 · 변경 · 삭제되고, 하나의 단위로 일관성이 지켜져야 하는 객체 묶음**이다. 묶음의 대표 엔티티를 **애그리거트 루트**라 하고, 외부에서는 루트를 통해서만 내부를 변경한다.

```text
┌──── Order 애그리거트 ─────────┐     ┌── Member 애그리거트 ──┐
│  Order (루트)                  │     │  Member (루트)        │
│   ├── OrderItem               │ ID  │                       │
│   ├── OrderItem               │ ──▶ │                       │
│   └── ShippingAddress (값 객체) │     └───────────────────────┘
│                               │
│   productId ─────────────────────▶ ┌── Product 애그리거트 ──┐
└───────────────────────────────┘     │  Product (루트)        │
                                      └────────────────────────┘
```

| 판단 질문 | Order와 OrderItem | Order와 Member |
|---|---|---|
| 함께 생성되는가? | O — 주문하면 항목도 생긴다 | X — 회원은 먼저 있다 |
| 함께 삭제되는가? | O | X — 주문을 지워도 회원은 남는다 |
| 하나의 규칙으로 묶이는가? | O — "총액 = 항목 합계" | X |
| 동시에 수정되어야 하는가? | O | X |
| 결론 | **같은 애그리거트** | **다른 애그리거트** |

### 경계 안: 객체 참조 + cascade

```java
@Entity
public class Order {

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(Long productId, int price, int quantity) {
        items.add(new OrderItem(this, productId, price, quantity));
        validateTotalPrice();   // 불변식을 루트가 지킨다
    }
}
```

애그리거트 내부는 **생명주기가 같으므로** cascade와 `orphanRemoval`이 자연스럽다. 외부에서 `OrderItem`을 직접 수정하지 않고 루트의 메서드를 통해서만 바꾼다.

### 경계 밖: ID 참조

```java
@Entity
public class Order {
    private Long memberId;     // Member 객체가 아니라 ID

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items;
}

@Entity
public class OrderItem {
    @ManyToOne(fetch = FetchType.LAZY)
    private Order order;       // 같은 애그리거트 — 객체 참조

    private Long productId;    // 다른 애그리거트 — ID 참조
    private int price;         // 주문 시점의 가격을 복사해 둔다
}
```

| 장점 | 설명 |
|---|---|
| 로딩 범위가 명확 | `Order`를 조회해도 `Member`, `Product`는 절대 따라오지 않는다 |
| 실수로 다른 애그리거트를 수정할 수 없음 | `order.getMember().changeName()` 같은 코드가 불가능 |
| 트랜잭션 범위가 작다 | 한 트랜잭션 = 한 애그리거트 → 락 경합 감소 |
| 분리가 쉽다 | 나중에 회원 서비스를 별도 DB · 서비스로 분리해도 `memberId`만 있으면 된다 |

`OrderItem.price`처럼 **주문 시점의 상품 정보를 복사**해 두는 것도 중요하다. 상품 가격이 바뀌어도 과거 주문의 금액은 바뀌면 안 된다 — 객체 참조로 `product.getPrice()`를 쓰면 이 규칙이 깨진다.

| 단점 | 대응 |
|---|---|
| 조회 시 객체 탐색 불가 (`order.getMember().getName()`) | 조회 전용 쿼리 · DTO 프로젝션 |
| DB 외래 키 제약을 걸지 않으면 참조 무결성을 앱이 관리 | ID 참조여도 FK 제약은 걸 수 있다 — 선택의 문제 |

---

## 애그리거트 간 일관성 — 도메인 이벤트

"주문이 완료되면 재고를 차감하고 포인트를 적립한다"처럼 여러 애그리거트가 함께 바뀌어야 할 때, 한 트랜잭션에서 모두 수정하면 경계가 무너진다.

```java
// 한 트랜잭션에서 세 애그리거트를 수정 — 락 범위가 커지고 결합된다
@Transactional
public void complete(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.complete();
    stockService.decrease(order.getItems());   // Product 애그리거트
    pointService.earn(order.getMemberId(), order.getTotalPrice()); // Member 애그리거트
}
```

```java
// 주문 애그리거트만 수정하고 이벤트를 발행
@Transactional
public void complete(Long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.complete();
    eventPublisher.publishEvent(new OrderCompletedEvent(order.getId(), order.getMemberId(), order.getTotalPrice()));
}

@Component
public class PointEventHandler {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderCompletedEvent event) {
        pointService.earn(event.memberId(), event.totalPrice()); // 별도 트랜잭션
    }
}
```

| 판단 | 방법 |
|---|---|
| 즉시 일관성이 **반드시** 필요 (재고가 음수가 되면 안 된다) | 같은 트랜잭션 — 또는 애그리거트 경계를 다시 검토 |
| 잠시 어긋나도 괜찮다 (포인트 적립, 알림) | 도메인 이벤트 → 결과적 일관성 |

`AFTER_COMMIT` 리스너는 커밋 후 실행되므로, 리스너가 실패하거나 서버가 죽으면 **이벤트가 유실**될 수 있다. 유실되면 안 되는 이벤트는 **Transactional Outbox 패턴**으로 보완한다 — 별도 글에서 정리한다.

---

## 조회는 따로 — 읽기 모델

ID 참조로 쓰기 모델을 단순하게 만들면, 여러 애그리거트를 합친 화면은 **조회 전용 쿼리**로 만든다.

```java
public record OrderSummary(Long orderId, String memberName, int totalPrice, LocalDateTime orderedAt) {}

@Query("""
        SELECT new com.example.order.OrderSummary(o.id, m.name, o.totalPrice, o.orderedAt)
        FROM Order o JOIN Member m ON o.memberId = m.id
        WHERE o.orderedAt >= :from
        ORDER BY o.orderedAt DESC
        """)
List<OrderSummary> findSummaries(@Param("from") LocalDateTime from, Pageable pageable);
```

연관관계 매핑이 없어도 JPQL의 **`ON` 절 조인**(Hibernate 5.1+)으로 엔티티끼리 조인할 수 있다. 엔티티를 조회해서 DTO로 변환하는 대신 **필요한 컬럼만 DTO로 바로 조회**하면 지연 로딩 문제 자체가 없다.

| 구분 | 쓰기 모델 | 읽기 모델 |
|---|---|---|
| 목적 | 규칙(불변식)을 지키며 상태 변경 | 화면에 필요한 데이터를 빠르게 |
| 형태 | 엔티티, 애그리거트 | DTO, 프로젝션, 뷰, 캐시 |
| 연관 | 최소한 (ID 참조) | 조인 자유롭게 |

조회 요구가 매우 복잡하거나 트래픽이 크면 읽기 모델을 **별도 테이블 · 캐시로 미리 만들어 두는**(역정규화, CQRS) 방향으로 확장한다 — [역정규화](/dev/denormalization) 참고.

---

## 정리 — 연관관계 설계 체크리스트

```text
□ 모든 @ManyToOne / @OneToOne에 fetch = LAZY
□ 기본은 단방향 @ManyToOne, 양방향은 꼭 필요할 때만
□ @ManyToMany 대신 중간 엔티티
□ cascade · orphanRemoval은 같은 애그리거트 안에서만
□ 다른 애그리거트는 ID로 참조
□ 한 트랜잭션은 한 애그리거트만 수정, 나머지는 도메인 이벤트
□ 여러 애그리거트를 합친 화면은 조회 전용 쿼리 · DTO 프로젝션
□ 엔티티를 API 응답으로 직접 직렬화하지 않는다
```

---

## Reference

- [Hibernate ORM User Guide — Associations](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#associations)
- [Vaughn Vernon — Effective Aggregate Design](https://www.dddcommunity.org/library/vernon_2011/)
- [Martin Fowler — DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)
- [Vlad Mihalcea — The best way to map a @OneToMany relationship](https://vladmihalcea.com/the-best-way-to-map-a-onetomany-association-with-jpa-and-hibernate/)
- 김영한, *자바 ORM 표준 JPA 프로그래밍* — 6장 다양한 연관관계 매핑
- 최범균, *도메인 주도 개발 시작하기* — 3장 애그리거트
