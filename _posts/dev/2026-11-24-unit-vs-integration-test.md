---
title: "단위 테스트와 통합 테스트 정리"
date: 2026-11-24
last_modified_at: 2026-11-24
categories: [dev, test]
tags: [study note, test, unit-test, integration-test, test-pyramid, test-double]
toc: true
comments: true
---

## Summary

- 단위 테스트와 통합 테스트를 나누는 기준은 크기가 아니라 **무엇을 격리하는가**다 — 단위 테스트는 **비즈니스 로직**을 외부 입출력에서 격리해 빠르게 검증하고, 통합 테스트는 **실제 구성 요소와 외부 시스템의 경계**(DB 스키마, 직렬화, 설정, 트랜잭션)를 검증한다
- 단위 테스트가 놓치는 버그는 대부분 **경계**에서 생긴다 — 쿼리 문법, 매핑, 제약 조건, 직렬화 형식, 트랜잭션 범위. 이는 목(Mock)으로는 절대 잡을 수 없다
- **테스트 피라미드**: 빠르고 싼 단위 테스트를 많이, 느리고 비싼 통합 · E2E 테스트는 핵심 시나리오 위주로 적게
- 목은 **내가 소유하지 않은 경계**(외부 API, 메시지 브로커)와 **느리거나 비결정적인 것**에 쓰고, 도메인 객체끼리의 협력까지 목으로 바꾸지 않는다 — 과도한 목은 구현에 결합된 깨지기 쉬운 테스트를 만든다
- 좋은 테스트는 **구현이 아니라 동작**을 검증한다. 커버리지는 하한선일 뿐, 단언 없는 테스트로도 100%를 만들 수 있다

---

## 테스트의 종류

| 종류 | 범위 | 속도 | 잡아내는 것 |
|---|---|---|---|
| 단위 테스트 | 클래스 · 메서드 하나의 로직 | ms 단위 | 계산 · 분기 · 규칙 오류 |
| 통합 테스트 | 여러 구성 요소 + 실제 인프라(DB, 브로커) | 초 단위 | 쿼리 · 매핑 · 설정 · 트랜잭션 · 직렬화 오류 |
| E2E 테스트 | 사용자 관점의 전체 흐름 (UI → API → DB) | 분 단위 | 시스템 전체 연결 오류 |

### 무엇을 격리하는가

```text
                 ┌─────────── 통합 테스트 범위 ───────────┐
요청 ──▶ Controller ──▶ Service ──▶ Repository ──▶ [ 실제 DB ]
                          │
                          └──▶ PaymentClient ──▶ [ 외부 결제 API ]

                ┌ 단위 테스트 범위 ┐
                │    Service      │  ← Repository, PaymentClient는 테스트 더블로 대체
                └─────────────────┘
```

단위 테스트는 "**이 로직이 맞는가**"를, 통합 테스트는 "**이것들이 함께 동작하는가**"를 묻는다.

---

## 단위 테스트

### 좋은 단위 테스트의 조건 — FIRST

| 조건 | 의미 |
|---|---|
| **F**ast | 빨라야 자주 돌린다 — 수천 개가 수 초 안에 |
| **I**ndependent | 테스트끼리 순서 · 상태에 의존하지 않는다 |
| **R**epeatable | 언제 어디서 돌려도 같은 결과 (시간 · 랜덤 · 네트워크에 의존 X) |
| **S**elf-validating | 성공 / 실패가 자동으로 판정된다 (로그를 눈으로 확인 X) |
| **T**imely | 프로덕션 코드와 함께 (또는 먼저) 작성한다 |

### 구조 — Given / When / Then

```java
@Test
void 쿠폰_할인율은_주문_금액에_적용된다() {
    // given
    Order order = new Order(10_000);
    Coupon coupon = Coupon.percent(10);

    // when
    int finalPrice = order.applyCoupon(coupon);

    // then
    assertThat(finalPrice).isEqualTo(9_000);
}
```

### 단위 테스트가 가장 빛나는 곳 — 도메인 로직

도메인 객체에 로직이 있으면 **외부 의존 없이** 테스트할 수 있다. 반대로 서비스에 모든 로직이 몰려 있으면 단위 테스트에 목이 잔뜩 필요해진다.

```java
// 로직이 도메인에 있으면 목 없이 테스트 가능
class StockTest {
    @Test
    void 재고보다_많이_차감하면_예외() {
        Stock stock = new Stock(5);
        assertThatThrownBy(() -> stock.decrease(6))
                .isInstanceOf(InsufficientStockException.class);
    }
}
```

테스트하기 어렵다는 것은 **설계 신호**다. 의존성이 많아 목이 10개 필요하다면 그 클래스의 책임이 너무 많다는 뜻이다.

---

## 테스트 더블

실제 객체 대신 테스트용으로 쓰는 객체를 통틀어 **테스트 더블**이라 한다 (영화의 스턴트 대역에서 온 말).

| 종류 | 동작 | 예시 |
|---|---|---|
| Dummy | 전달만 되고 쓰이지 않는다 | 파라미터 자리 채우기용 `null` 객체 |
| Stub | 정해진 값을 반환한다 | `given(repo.findById(1L)).willReturn(user)` |
| Fake | 간단하지만 실제로 동작하는 구현 | 메모리 `HashMap` 기반 Repository |
| Spy | 실제 객체를 감싸고 호출을 기록 · 일부만 대체 | `spy(realService)` |
| Mock | 호출 여부 · 인자를 **검증**한다 | `verify(mailer).send(any())` |

Stub은 **상태 검증**(결과 값이 맞는가), Mock은 **행위 검증**(이 메서드가 호출되었는가)에 쓴다. Mockito의 Mock · Stub · Spy는 [Mockito의 Mock, Stub, Spy](/dev/mockito-mock-stub-spy)에 정리했다.

### 고전파 vs 런던파

| 구분 | 고전파 (Classical, Detroit) | 런던파 (Mockist, London) |
|---|---|---|
| "단위"의 의미 | **동작의 단위** — 여러 클래스여도 된다 | **클래스 하나** |
| 협력 객체 | 실제 객체 사용, 공유 의존성(DB 등)만 대체 | 모든 협력 객체를 목으로 |
| 장점 | 리팩터링에 강하다 | 실패 위치가 정확하다, 설계를 바깥부터 이끈다 |
| 단점 | 실패 시 원인이 여러 클래스에 걸칠 수 있다 | 구현 세부사항에 결합 — 리팩터링하면 테스트가 깨진다 |

실무에서는 **도메인 객체끼리는 실제 객체로, 프로세스 외부 의존성(DB, 외부 API, 메시지 브로커)은 테스트 더블로** 하는 고전파 쪽 절충이 많이 쓰인다.

---

## 목을 언제 쓸 것인가

### 쓰는 경우

| 대상 | 이유 |
|---|---|
| 외부 API (결제, 메일, 지도) | 느리고, 비용이 들고, 통제할 수 없다 · 실패 케이스 재현이 어렵다 |
| 메시지 발행 | 부수 효과가 외부로 나간다 — "발행했는가"만 검증 |
| 시간 · 랜덤 | 비결정적 — `Clock`을 주입해 고정 |

### 쓰지 말아야 하는 경우

```java
// 과도한 목 — 구현을 그대로 다시 적은 테스트
@Test
void 주문_생성() {
    given(userRepository.findById(1L)).willReturn(Optional.of(user));
    given(productRepository.findById(10L)).willReturn(Optional.of(product));
    given(orderMapper.toEntity(any(), any())).willReturn(order);
    given(orderRepository.save(order)).willReturn(order);

    orderService.create(1L, 10L);

    verify(userRepository).findById(1L);
    verify(productRepository).findById(10L);
    verify(orderMapper).toEntity(user, product);
    verify(orderRepository).save(order);
}
```

이 테스트는 "**코드가 이렇게 생겼다**"를 검증할 뿐, 주문이 올바르게 만들어졌는지는 검증하지 않는다. 내부 구현을 조금만 바꿔도(매퍼를 없애는 등) 동작은 같은데 테스트가 깨진다. 반대로 쿼리가 틀려도 테스트는 통과한다.

| 신호 | 의미 |
|---|---|
| `verify`가 테스트의 대부분 | 결과가 아니라 구현을 검증하고 있다 |
| 리팩터링할 때마다 테스트가 깨진다 | 구현에 결합되어 있다 |
| 목 설정이 테스트 코드의 절반 이상 | 대상 클래스의 의존성이 너무 많거나, 통합 테스트로 검증해야 할 대상이다 |

**Repository를 목으로 대체한 서비스 테스트는 쿼리를 검증하지 못한다.** DB와의 상호작용이 핵심인 로직은 실제 DB로 통합 테스트하는 편이 훨씬 가치가 크다.

---

## 통합 테스트

### 통합 테스트만 잡을 수 있는 버그

| 버그 | 예시 |
|---|---|
| 쿼리 오류 | JPQL 문법, 잘못된 조인, N+1 |
| 매핑 오류 | 컬럼명 불일치, enum 저장 방식, 연관관계 매핑 |
| 제약 조건 | 유니크 제약 위반, NOT NULL, FK |
| 트랜잭션 | 롤백 범위, 전파 속성, 커밋 후 이벤트 |
| 직렬화 | JSON 필드명, 날짜 형식, null 처리 |
| 설정 | 빈 등록 누락, 프로퍼티 바인딩, 보안 필터 순서 |

### 통합 테스트의 비용과 관리

| 비용 | 관리 방법 |
|---|---|
| 느리다 | 핵심 유스케이스 위주로, 슬라이스 테스트로 범위를 좁힌다 |
| 환경 의존 | Testcontainers로 실제 DB를 매번 같은 상태로 띄운다 |
| 데이터 격리 | 테스트마다 데이터를 정리한다 (롤백 또는 truncate) |
| 실패 원인 파악 | 실패 시 충분한 로그, 작은 범위의 시나리오 |

H2 같은 인메모리 DB는 빠르지만 운영 DB(MySQL, PostgreSQL)와 문법 · 기능 · 락 동작이 다르다. **운영과 같은 엔진으로 테스트해야 경계 버그를 잡는다.** 이 부분은 외부 의존성 테스트 글에서 더 다룬다.

---

## 테스트 피라미드

```text
              ▲
             /E2E\           적게 — 느리고 깨지기 쉽다, 핵심 사용자 흐름만
            /─────\
           / 통합   \         중간 — 경계 검증, 핵심 유스케이스
          /─────────\
         /   단위     \       많이 — 빠르고 싸다, 도메인 로직의 모든 분기
        /─────────────\
```

| 층 | 비중 | 실행 시점 |
|---|---|---|
| 단위 | 많이 | 저장할 때마다, 모든 PR |
| 통합 | 핵심 시나리오 | 모든 PR (CI) |
| E2E | 최소한 | 배포 전, 정기 실행 |

위로 갈수록 **실제 환경과 가까워 신뢰도는 높지만, 느리고 비싸고 실패 원인을 찾기 어렵다.** 아이스크림 콘(E2E가 가장 많은 역피라미드)은 피해야 할 안티패턴이다.

최근에는 "**테스팅 트로피**"처럼 통합 테스트의 비중을 더 키우자는 관점도 있다. Testcontainers로 통합 테스트가 충분히 빨라졌고, 비즈니스 로직이 얇은 CRUD 서비스에서는 단위 테스트보다 통합 테스트의 가치가 더 크기 때문이다. 정답은 서비스의 성격(로직이 복잡한가, 연동이 많은가)에 따라 달라진다.

---

## 좋은 테스트의 기준

### 구현이 아니라 동작을 검증한다

```java
// 구현을 검증 — 리팩터링에 약하다
verify(cache).put("user:1", user);

// 동작을 검증 — 결과가 맞는지만 본다
assertThat(userService.getUser(1L)).isEqualTo(user);
```

### 하나의 테스트는 하나의 동작을

테스트 이름만 보고 **무엇이 깨졌는지** 알 수 있어야 한다. `주문_테스트()`보다 `재고가_부족하면_주문이_실패한다()`가 낫다.

### 커버리지는 하한선

```java
@Test
void coverage만_올리는_테스트() {
    orderService.create(request); // 단언 없음 — 예외만 안 나면 통과
}
```

라인 커버리지 100%여도 **단언이 없으면** 아무것도 검증하지 않는다. 커버리지는 "테스트되지 않은 곳"을 찾는 도구로 쓰고, 핵심 도메인의 분기와 예외 경로가 검증되는지를 리뷰로 확인한다. 테스트의 품질을 보려면 **뮤테이션 테스트**(PIT) — 코드를 일부러 바꿨을 때 테스트가 실패하는지 — 가 더 정확하다.

---

## Reference

- [Martin Fowler — Unit Test](https://martinfowler.com/bliki/UnitTest.html)
- [Martin Fowler — Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
- [Martin Fowler — The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Kent C. Dodds — The Testing Trophy](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications)
- Vladimir Khorikov, *단위 테스트 (Unit Testing Principles, Practices, and Patterns)* — 2장 단위 테스트란 무엇인가, 5장 목과 테스트 취약성
- Robert C. Martin, *Clean Code* — 9장 단위 테스트 (FIRST)
