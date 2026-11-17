---
title: "Wrapper Class, Primitive Type, String 정리"
date: 2026-11-17
last_modified_at: 2026-11-17
categories: [dev, java]
tags: [study note, computer science, java, wrapper-class, string]
toc: true
comments: true
---

## Summary

- 래퍼 클래스는 기본형을 객체로 감싸 제네릭·컬렉션에서 쓸 수 있게 해주는 다리 역할이다 — 제네릭은 타입 소거로 참조 타입만 다루기 때문에 기본형을 직접 담지 못한다
- `Integer` 캐싱(-128~127)과 `String` 리터럴 풀은 둘 다 "불변 객체라서 안전하게 재사용할 수 있다"는 같은 원리에서 나온 최적화다
- 오토박싱/언박싱은 편의 기능이지만, `null` 언박싱은 실무에서 가장 흔한 NPE 원인 중 하나다
- `String`이 불변인 이유는 보안, 캐싱(hashCode·String Pool), 스레드 안전성 세 가지 이점을 동시에 얻기 위해서다
- 그 불변성 때문에 문자열을 반복 연결하면 매번 새 객체가 생기므로, 가변 버퍼를 쓰는 `StringBuilder`(단일 스레드)/`StringBuffer`(동기화)로 대응한다

---

## Primitive Type vs Wrapper Class

| 기본형 | 래퍼 클래스 |
|---|---|
| `int` | `Integer` |
| `long` | `Long` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |
| `byte` | `Byte` |
| `short` | `Short` |
| `float` | `Float` |

**왜 래퍼 클래스가 필요한가?** `List<Integer>`, `Map<String, Integer>` 같은 제네릭 컬렉션은 객체만 담을 수 있고 기본형은 담지 못한다. 제네릭은 컴파일 이후 타입 파라미터 정보가 지워지는 타입 소거(Type Erasure)로 동작하는데, 이 소거된 자리를 채우는 기본 타입이 `Object`이기 때문에 애초에 참조 타입만 다룰 수 있는 구조다. 그래서 기본형을 컬렉션에 넣으려면 반드시 래퍼 클래스로 감싸야 한다.

```java
List<String> list1 = new ArrayList<>();
List<Integer> list2 = new ArrayList<>();
System.out.println(list1.getClass() == list2.getClass());  // true — 둘 다 그냥 ArrayList
```

타입 파라미터가 다른 두 리스트가 런타임에는 완전히 같은 클래스로 취급되는 것도 이 타입 소거 때문이다. (`List<String>.class`처럼 제네릭 타입 파라미터가 붙은 클래스 리터럴은 문법적으로 불가능하다 — 타입 소거의 방증이다.) Java 5에 제네릭이 도입될 때 이전 비제네릭 컬렉션 코드와 바이트코드 레벨에서 호환되도록, JVM 구조를 바꾸지 않고 컴파일러 단계에서만 타입 정보를 지우는 방식을 택했다.

---

## 오토박싱과 언박싱

컴파일러가 기본형을 대응하는 래퍼 클래스 객체로 자동 변환해주는 것이 오토박싱(Autoboxing), 반대로 래퍼 객체를 기본형으로 자동 변환하는 것이 언박싱(Unboxing)이다.

```java
int i = 10;
Integer boxed = i;              // 오토박싱 → 실제로는 Integer.valueOf(i)
Integer wrapped = 100;
int unboxed = wrapped;          // 언박싱 → 실제로는 wrapped.intValue()
```

`Integer`뿐 아니라 `Long.longValue()`, `Double.doubleValue()`, `Boolean.booleanValue()` 등 각 래퍼 클래스가 제공하는 `xxxValue()` 메서드가 언박싱에 쓰인다.

**성능 주의점**: 반복문에서 박싱/언박싱이 반복되면 불필요한 객체 생성 비용이 쌓인다.

```java
Long sum = 0L;
for (long i = 0; i < 1_000_000; i++) {
    sum += i;  // 매 반복마다 언박싱 → 덧셈 → 재박싱
}
```

이런 경우 `long sum = 0L;`처럼 기본형을 쓰는 게 성능상 유리하다.

### `null` 언박싱 — 가장 흔한 NPE 원인

```java
Map<String, Integer> map = new HashMap<>();

int value = map.get("missing") + 1;               // NullPointerException!

int safeValue = map.getOrDefault("missing", 0) + 1; // 안전
```

`Map.get()`이 키를 찾지 못하면 `null`을 반환하는데, 이걸 기본형에 대입하거나 연산에 쓰면 컴파일러가 `count.intValue() + 1`로 변환하는 과정에서 `null.intValue()` 호출이 실패해 NPE가 터진다.

```java
Integer a = null;
boolean flag = true;
Integer result = flag ? a : 0;  // NullPointerException! — 결과를 Integer에 담는데도 터진다
```

삼항 연산자의 두 분기 타입이 `Integer`와 `int`로 다르면, 컴파일러는 식 전체의 타입을 **기본형 `int`로 통일**한다(binary numeric promotion). 그래서 `a`가 선택되는 순간 `a.intValue()`가 호출되고, `a`가 `null`이면 NPE가 발생한다. 결과를 `Integer` 변수에 받든 말든 상관없다. 두 분기의 타입을 `Integer`로 맞추면(`flag ? a : Integer.valueOf(0)`) 언박싱이 일어나지 않는다.

---

## Integer 캐싱

```java
Integer a = 127, b = 127;
System.out.println(a == b);  // true

Integer c = 200, d = 200;
System.out.println(c == d);  // false
```

오토박싱은 내부적으로 `Integer.valueOf()`를 호출하는데, 이 메서드는 자바 언어 명세(JLS)가 보장하는 **-128~127** 범위의 값에 대해 미리 만들어둔 캐시 객체를 재사용하는 플라이웨이트(Flyweight) 패턴을 쓴다. 127은 캐시된 동일 객체를 참조해 `==`가 true지만, 200은 범위를 벗어나 매번 새 `Integer` 객체가 생성되어 `==`(참조 비교)가 false다. 값 비교가 필요하면 항상 `equals()`를 써야 한다.

이 범위는 왜 하필 -128~127일까? 자주 쓰이는 작은 정수값(반복문 카운터, 상태 코드 등)을 매번 새로 생성하지 않고 재사용해 메모리와 GC 부담을 줄이려는 최적화이며, JLS가 최소한 이 범위는 캐싱하도록 강제해 JVM 구현체 간 일관된 동작을 보장한다.

**`Integer`만의 특별한 최적화가 아니다.** JLS는 다음 래퍼 타입에 대해서도 동일한 캐싱을 강제한다.

| 래퍼 타입 | 캐싱 범위 |
|---|---|
| `Byte`, `Short`, `Integer`, `Long` | -128 ~ 127 |
| `Character` | 0 ~ 127 |
| `Boolean` | `true`, `false` 전부 (`Boolean.TRUE`/`Boolean.FALSE`) |

반대로 `Float`와 `Double`은 **캐싱이 전혀 없다** — `Float.valueOf()`/`Double.valueOf()`는 항상 새 객체를 생성한다. 부동소수점 값은 근본적으로 정밀도 문제로 "같은 값"이라는 게 정수만큼 명확하지 않고(예: 반올림 오차), 애초에 `==`로 비교할 값이 아니라 캐싱의 이점이 크지 않기 때문이다.

```java
Double d1 = 1.0, d2 = 1.0;
System.out.println(d1 == d2);  // false — Double은 캐싱 대상이 아니라 항상 새 객체
```

---

## String

### 왜 불변인가

`String`이 불변으로 설계된 이유는 세 가지 이점을 동시에 얻기 위해서다.

1. **캐싱/재사용 가능**: 아래에서 다룰 String Pool과 `hashCode()` 캐싱이 모두 "값이 절대 바뀌지 않는다"는 전제 위에서 안전하다.
2. **스레드 안전성**: 생성 이후 상태를 바꾸는 연산 자체가 없으므로, 여러 스레드가 동시에 같은 `String`을 참조해도 레이스 컨디션이 발생할 조건이 성립하지 않는다.
3. **보안**: 파일 경로, 네트워크 주소, DB 커넥션 문자열처럼 민감한 값을 파라미터로 넘길 때, 만약 `String`이 가변이었다면 메서드 호출 이후 호출자가 그 값을 몰래 바꿔 보안 검증을 우회할 수 있다. 불변이므로 한 번 넘겨진 값은 이후에도 항상 같다고 신뢰할 수 있다.

### String Pool (String Constant Pool)

문자열 리터럴은 **String Pool**이라는 캐시 영역에 저장되고 재사용된다. Java 6까지는 PermGen에 있었지만, **Java 7부터는 힙(heap) 안**으로 옮겨져 일반 객체처럼 GC 대상이 된다.

```java
String a = "hello";
String b = "hello";
System.out.println(a == b);  // true — 같은 Pool 객체를 참조

String c = new String("hello");
System.out.println(a == c);  // false — new는 Pool과 무관하게 힙에 새 객체 생성
System.out.println(a == c.intern());  // true — intern()은 Pool에 등록된(혹은 등록할) 참조를 반환
```

리터럴로 문자열을 쓰면 컴파일러가 Pool에서 동일한 값을 찾아 재사용하지만, `new String(...)`은 명시적으로 힙에 새 객체를 만들라는 지시라 Pool을 거치지 않는다. `intern()`을 호출하면 그 문자열과 값이 같은 게 Pool에 있으면 그 참조를 반환하고, 없으면 Pool에 등록한 뒤 참조를 반환한다. `Integer` 캐싱과 원리는 완전히 같다 — "불변이라 안전하게 공유할 수 있는 값은, 값이 같으면 아예 객체도 공유해서 메모리를 아끼자"는 것이다.

### `hashCode()` 캐싱

`String`은 내부에 `hash`라는 필드를 두고, 최초로 `hashCode()`가 호출될 때만 계산해 캐싱해두고 이후엔 캐시값을 그대로 반환한다(lazy caching). 불변이므로 캐시가 무효화될 일이 없어 가능한 최적화이며, 같은 `String` 객체로 `hashCode()`를 반복 호출해도 실제 계산은 한 번만 일어난다. 이 덕분에 `String`은 `HashMap`의 키로 특히 유리하다 — 불변이라 삽입 후 `hashCode()`가 달라져 엔트리를 잃어버릴 위험이 없고, 캐싱 덕분에 반복 조회 비용도 낮다.

### String vs StringBuilder vs StringBuffer

`String`이 불변이라는 사실은 장점(캐싱, 스레드 안전성)이자 동시에 단점이다 — 문자열을 이어 붙일 때마다 매번 새 객체가 만들어진다.

```java
String s = "a";
s += "b";  // 실제로는 "a"와 "b"를 합친 새 String 객체를 만들어 s가 그 새 객체를 가리키게 함
s += "c";  // 또 새 객체 생성 — 반복문 안에서 이런 식이면 매번 O(n) 복사가 누적된다
```

이 문제를 해결하기 위한 게 **가변(mutable)** 문자열 클래스인 `StringBuilder`/`StringBuffer`다. 내부에 크기가 늘어날 수 있는 문자 배열을 가지고 있어, `append()` 호출 시 기존 버퍼에 이어 붙이기만 하고 새 객체를 만들지 않는다(버퍼가 꽉 차면 `ArrayList`처럼 배열을 재할당한다).

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| 가변성 | 불변 | 가변 | 가변 |
| 스레드 안전 | O (불변이라 자동으로 안전) | X | O (메서드 전체 `synchronized`) |
| 성능 | 반복 연결 시 느림 | 빠름 | `StringBuilder`보다 느림(동기화 오버헤드) |
| 도입 시기 | - | Java 5 | Java 1.0 (레거시에 가까움) |

`StringBuffer`는 `StringBuilder`보다 먼저 나온 클래스로, 모든 메서드가 `synchronized`라 스레드 안전하다. 하지만 대부분의 문자열 조작은 한 스레드 안에서만 이뤄지는 지역 변수 용도이기 때문에, 그런 상황에서 `StringBuffer`의 동기화는 아무 이득 없이 락 오버헤드만 발생시킨다. 그래서 Java 5부터 동기화를 뺀 `StringBuilder`가 추가됐고, **단일 스레드 환경(대부분의 경우)에서는 `StringBuilder`가 기본 선택**이다. 여러 스레드가 같은 버퍼 인스턴스를 공유하며 동시에 수정해야 하는 드문 경우에만 `StringBuffer`를 쓴다.

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);  // 새 객체를 만들지 않고 내부 버퍼에 이어붙임
}
String result = sb.toString();  // 마지막에 한 번만 불변 String으로 변환
```

**참고**: `String s = "a" + "b" + "c";`처럼 컴파일 시점에 상수만으로 이뤄진 연결은 컴파일러가 아예 `"abc"` 상수로 접어버린다(constant folding). 변수가 섞인 연결은 Java 8까지 컴파일러가 `StringBuilder` 코드로 바꿨고, **Java 9부터는 `invokedynamic` + `StringConcatFactory`**로 런타임에 최적의 연결 전략을 고른다(JEP 280). 그래서 한 줄짜리 `a + b + c`는 직접 `StringBuilder`를 쓸 필요가 없다.

하지만 반복문 안에서 `+=`로 누적하는 경우는 다르다. 연결 한 번 한 번이 **매 반복마다 새 `String`을 만드는** 별개의 연산이라, 어떤 컴파일러 최적화도 반복 사이의 복사를 없애주지 못한다(전체 O(n²)). 반복 연결이 필요하면 직접 `StringBuilder`를 선언해 재사용한다.

---

## Reference

- [Java Language Specification — Integer 캐싱 보장 범위](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html#jls-5.1.7)
- [Java SE 21 API — java.lang.String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [JEP 280 — Indify String Concatenation](https://openjdk.org/jeps/280)
- Joshua Bloch, *Effective Java 3rd Edition* — Item 17 (변경 가능성 최소화)