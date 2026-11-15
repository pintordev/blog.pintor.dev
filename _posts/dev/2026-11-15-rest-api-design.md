---
title: "REST API 설계 정리"
date: 2026-11-15
last_modified_at: 2026-11-15
categories: [dev, network]
tags: [study note, rest, api-design, http, idempotency, hateoas]
toc: true
comments: true
---

## Summary

- REST는 **자원(URI) · 행위(HTTP 메서드) · 표현(JSON 등)**으로 API를 구성하는 **아키텍처 스타일**이다 — 표준이나 프로토콜이 아니라 지켜야 할 **제약 조건의 모음**이다
- URI에는 **명사(자원)만** 쓰고 행위는 메서드로 표현한다. "어떤 자원인가"는 경로 변수, "어떻게 보여줄 것인가"는 쿼리 파라미터다
- 메서드는 **안전성**(상태를 바꾸지 않음)과 **멱등성**(여러 번 보내도 서버 상태가 같음)으로 분류된다. 멱등성은 네트워크 실패 시 **재시도 가능 여부**를 결정하므로, 멱등하지 않은 POST는 멱등 키로 보완한다
- 상태 코드는 의미에 맞게 쓰고, 에러 응답은 **모든 API가 같은 형식**을 갖게 한다. 응답에는 엔티티 대신 **DTO**를 쓴다
- 실무의 REST API는 대부분 리처드슨 성숙도 **2단계**(메서드·상태 코드까지)이고, 3단계인 HATEOAS는 비용 대비 효과가 작아 잘 쓰지 않는다

---

## REST란

REST(Representational State Transfer)는 로이 필딩이 2000년 박사 논문에서 **웹이 잘 동작하는 이유를 아키텍처 원칙으로 정리**하며 정의한 개념이다. "자원의 상태를 표현으로 전송한다"는 이름 그대로, 서버와 클라이언트가 주고받는 것은 자원 자체가 아니라 자원의 상태를 JSON 같은 형식으로 옮긴 **표현(representation)**이다.

| 구성 요소 | 의미 | 예시 |
|---|---|---|
| 자원(Resource) | 이름을 붙일 수 있는 모든 정보 | `/users/1` |
| 행위(Verb) | 자원에 대한 조작 | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| 표현(Representation) | 자원 상태의 특정 형식 | JSON, XML (`Accept` / `Content-Type`으로 협상) |

**REST API**는 REST 원칙으로 만든 API, **RESTful**은 그 원칙을 잘 지켰음을 강조하는 표현이다. 모든 요청을 `POST /api` 하나로 받고 본문에 행위를 담는 API는 HTTP를 쓰더라도 RESTful하지 않다. SOAP에서 REST로 넘어온 배경은 [SOAP에서 REST로](/dev/soap-vs-rest) 글에 정리했다.

---

## REST의 6가지 제약 조건

| 제약 조건 | 내용 | 얻는 것 |
|---|---|---|
| 클라이언트-서버 | 화면과 데이터 담당을 분리하고 API로만 통신 | 독립적인 개발 · 배포 |
| 무상태(Stateless) | 서버는 요청 사이에 클라이언트 상태를 저장하지 않는다 | 수평 확장 |
| 캐시 가능(Cacheable) | 응답에 캐시 가능 여부를 표시 (`Cache-Control`, `ETag`) | 응답 속도, 서버 부하 감소 |
| 균일한 인터페이스 | 모든 자원을 같은 방식으로 다룬다 | 단순성, 독립적 진화 |
| 계층화 시스템 | 로드 밸런서 · 프록시 · 게이트웨이를 둘 수 있고, 클라이언트는 몰라도 된다 | 보안, 확장 |
| 코드 온 디맨드 | 서버가 실행 코드를 내려보낼 수 있다 | 클라이언트 기능 확장 (**유일한 선택 사항**) |

### 균일한 인터페이스의 세부 조건

1. **자원 식별**: 자원은 URI로 식별한다
2. **표현을 통한 자원 조작**: 표현을 주고받아 자원을 조작한다
3. **자기 서술적 메시지**: 메서드, 상태 코드, `Content-Type`만 보고 메시지의 의미를 알 수 있어야 한다
4. **HATEOAS**: 응답에 다음 행위로 가는 링크를 담는다

### 무상태와 인증

서버가 이전 요청을 기억하지 않으면 로드 밸런서가 **아무 서버로나 요청을 보내도 처리된다** — 수평 확장이 쉬워지는 핵심 이유다. 대신 요청마다 인증 정보를 반복해서 보내야 하고, 서버는 매번 다시 검증해야 한다.

| 방식 | 무상태 여부 |
|---|---|
| 서버 메모리 세션 | X — 로그인을 처리한 서버만 상태를 안다 |
| Redis 공유 세션 | 서버 간 공유는 되지만 여전히 서버 쪽이 상태를 저장 — 엄밀히는 무상태가 아니다 |
| 토큰(JWT) | O — 요청에 인증 정보가 담겨 어느 서버에서든 검증 가능 |

자세한 비교는 [세션 기반 인증과 토큰 기반 인증](/dev/session-vs-token-auth) 참고.

---

## URI 설계

### URI와 URL

URI(Uniform Resource **Identifier**)는 자원을 **식별**하는 문자열이고, URL(Uniform Resource **Locator**)은 그중 자원의 **위치와 접근 방법**(`https://`, 호스트, 경로)까지 나타내는 것이다. 웹 API 주소는 둘 다에 해당하지만, REST에서는 "식별"의 의미를 살려 URI라고 부른다.

### 자원은 명사, 행위는 메서드

| 잘못된 설계 | 올바른 설계 |
|---|---|
| `GET /api/getUser?id=1` | `GET /api/users/1` |
| `POST /api/users/delete/1` | `DELETE /api/users/1` |
| `POST /api/createOrder` | `POST /api/orders` |
| `GET /api/user-info` | `GET /api/users/me` |

한 자원은 **컬렉션 URI와 단건 URI 두 개**에 메서드를 조합하는 것으로 대부분 표현된다.

| 메서드 | `/api/users` | `/api/users/{id}` |
|---|---|---|
| GET | 목록 조회 | 단건 조회 |
| POST | 생성 | — |
| PUT | — | 전체 수정 |
| PATCH | — | 일부 수정 |
| DELETE | — | 삭제 |

### 표기 관례

| 규칙 | 예시 | 이유 |
|---|---|---|
| 소문자 | `/users` | 경로는 대소문자를 구분한다 — `/Users`와 다른 자원이 될 수 있다 |
| 하이픈 | `/order-items` | 밑줄은 링크 밑줄에 가려 읽기 어렵다 |
| 복수형 컬렉션 | `/users` | 컬렉션임을 드러낸다 |
| 계층은 슬래시, 끝 슬래시 금지 | `/users/1/orders` | 계층 관계 표현 |
| 확장자 금지 | `/users/1` (`.json` X) | 형식은 `Accept` 헤더로 결정 |

표준이 아니라 관례다. 중요한 것은 팀에서 하나로 정해 **문서에 적고 일관되게 지키는 것**이다. 경로 규칙과 JSON 필드 규칙(보통 `camelCase`)은 따로 정한다.

### 경로 변수 vs 쿼리 파라미터

```text
/users/{id}                                    ← 어떤 자원인가 (경로 변수)
/users?role=ADMIN&sort=createdAt,desc&page=0   ← 어떻게 보여줄 것인가 (쿼리)
```

값이 바뀌었을 때 **가리키는 자원이 바뀌면 경로 변수**, 같은 자원을 필터링 · 정렬 · 페이징 · 검색하는 것이면 **쿼리 파라미터**다. 경로와 쿼리 스트링은 브라우저 기록과 서버 액세스 로그에 남으므로 **비밀번호나 토큰은 절대 넣지 않는다** — 본문이나 헤더로 보낸다.

### CRUD로 표현하기 어려운 기능

로그인, 주문 취소처럼 CRUD에 딱 맞지 않는 기능은 다음 순서로 고민한다.

| 순서 | 방법 | 예시 |
|---|---|---|
| 1 | 자원의 **상태 변경**으로 표현 | `PATCH /api/orders/{id}` + `{"status": "CANCELED"}` |
| 2 | **행위 자체를 자원**으로 만든다 | `POST /api/playlists/{id}/subscriptions` (구독), `DELETE ...` (구독 취소) |
| 3 | 마지막 경로에만 **동사를 예외로** 허용, 팀 규칙으로 문서화 | `POST /api/auth/login`, `POST /api/orders/{id}/cancel` |

---

## HTTP 메서드

### PUT vs PATCH

```http
# 현재 상태: { "nickname": "kim", "email": "kim@example.com", "bio": "hello" }

PUT /api/users/1
{ "nickname": "lee" }
# 결과: { "nickname": "lee", "email": null, "bio": null }  ← 보내지 않은 필드가 비워진다

PATCH /api/users/1
{ "nickname": "lee" }
# 결과: { "nickname": "lee", "email": "kim@example.com", "bio": "hello" }
```

| 구분 | PUT | PATCH |
|---|---|---|
| 본문의 의미 | 자원의 **새 전체 상태** | 바꿀 필드만 |
| 보내지 않은 필드 | 비워진다 | 그대로 유지 |
| 멱등성 | O | 표준상 보장 X ("조회수 +1" 같은 요청이 가능) |

PATCH도 "특정 값으로 바꾼다"는 요청만 받도록 설계하면 멱등하게 만들 수 있다.

### POST vs PUT (생성 시)

| 구분 | POST | PUT |
|---|---|---|
| 요청 대상 | 컬렉션 URI (`/users`) | 대상 자원 URI (`/users/abc`) |
| 새 자원의 URI | **서버**가 결정 | **클라이언트**가 지정 |
| 응답 | `201 Created` + `Location` 헤더 | 생성 시 201, 교체 시 200/204 |

### HEAD와 OPTIONS

- **HEAD**: 본문 없이 헤더만 받는다. 파일 크기 확인, 자원 존재 여부 확인에 쓴다
- **OPTIONS**: 서버가 지원하는 메서드를 확인한다. 브라우저는 **CORS 사전 요청(preflight)**에 사용한다

---

## 안전성과 멱등성

| 메서드 | 안전(Safe) | 멱등(Idempotent) |
|---|---|---|
| GET / HEAD / OPTIONS | O | O |
| PUT | X | O |
| DELETE | X | O |
| POST | X | X |
| PATCH | X | X |

- **안전**: 서버 상태를 바꾸지 않는다 (읽기 전용)
- **멱등**: 같은 요청을 한 번 보내든 여러 번 보내든 **서버 상태가 같다**

안전하면 멱등하지만, 멱등하다고 안전한 것은 아니다. PUT과 DELETE는 상태를 바꾸지만 멱등하다.

멱등성은 **응답이 아니라 서버 상태**를 기준으로 판단한다. `DELETE /users/1`을 두 번 보내면 첫 번째는 `204`, 두 번째는 `404`가 오지만, "1번 회원이 없다"는 서버 상태는 같으므로 멱등하다.

### 멱등성이 중요한 이유 — 재시도

```text
클라이언트 ──POST /orders──▶ 서버 (주문 생성 완료)
클라이언트 ◀──── ✕ ──────── 응답 유실 (타임아웃)

→ 클라이언트는 주문이 생성됐는지 알 수 없다
→ 그대로 재시도하면 주문이 두 번 생긴다
```

멱등한 요청은 다시 보내도 결과가 같으므로 안전하게 재시도할 수 있다. 멱등하지 않은 POST는 다음 장치로 보완한다.

| 방법 | 동작 |
|---|---|
| 멱등 키 (`Idempotency-Key` 헤더) | 클라이언트가 요청마다 고유 키를 보내고, 서버는 처리한 키와 결과를 저장해 같은 키가 오면 저장된 결과를 반환 |
| 유니크 제약 | 주문 번호처럼 중복되면 안 되는 값에 DB 유니크 제약 — 두 번째 저장이 실패 |

멱등 키 구현 시 같은 키의 **동시 요청**, 키의 **만료 기간**을 고려해야 한다. 이 부분은 별도 글에서 더 깊게 다룬다.

---

## 상태 코드

| 분류 | 코드 | 사용 |
|---|---|---|
| 2xx 성공 | 200 OK | 조회 · 수정 성공 |
| | 201 Created | 생성 성공, `Location` 헤더에 새 자원 URI |
| | 204 No Content | 성공했지만 본문 없음 (삭제 등) |
| 3xx 리다이렉션 | 301 / 302 | 영구 / 임시 이동 |
| | 304 Not Modified | 캐시가 아직 유효 (본문 없음) |
| 4xx 클라이언트 오류 | 400 Bad Request | 형식 오류, 검증 실패 |
| | 401 Unauthorized | **인증** 실패 — 누구인지 모른다 |
| | 403 Forbidden | 인증은 됐지만 **권한**이 없다 |
| | 404 Not Found | 자원이 없다 |
| | 409 Conflict | 자원의 현재 상태와 충돌 (중복 가입, 낙관적 락 버전 불일치) |
| 5xx 서버 오류 | 500 Internal Server Error | 예상 못 한 서버 오류 |
| | 502 Bad Gateway | 중간 서버가 뒤 서버로부터 **잘못된 응답** (앱 서버 다운 시 자주 봄) |
| | 503 Service Unavailable | 과부하 · 점검으로 지금 처리 불가 |
| | 504 Gateway Timeout | 중간 서버가 뒤 서버로부터 **제시간에 응답을 못 받음** |

### 빈 목록은 404가 아니다

`GET /users?role=ADMIN`의 결과가 없으면 **200 + 빈 배열(`[]`)**을 반환한다. 컬렉션이라는 자원은 존재하고 내용만 비어 있을 뿐이다. 404는 `/users/999`처럼 **경로가 가리키는 자원 자체가 없을 때** 쓴다. 204는 본문이 없다는 뜻이라 본문을 파싱하는 클라이언트가 오류를 낼 수 있다.

---

## 응답 설계

### 엔티티 대신 DTO

| 이유 | 설명 |
|---|---|
| 보안 | 비밀번호 같은 필드가 노출된다 — 화면에서 숨겨도 개발자 도구로 원문을 볼 수 있다 |
| 유지보수 | API 스펙이 DB 구조에 묶인다 — 컬럼 변경이 API 변경이 되고, 그 반대도 마찬가지 |
| 응답 형식 | API마다 필요한 필드가 다르다 — 응답 객체를 따로 두면 자유롭게 가공 가능 |

JPA 엔티티를 그대로 직렬화하면 지연 로딩 프록시나 양방향 연관관계의 순환 참조 문제도 생긴다.

### 에러 응답 형식 통일

```json
{
  "status": 400,
  "code": "USER_EMAIL_INVALID",
  "message": "이메일 형식이 올바르지 않습니다.",
  "errors": [
    { "field": "email", "reason": "must be a well-formed email address" }
  ]
}
```

| 필드 | 역할 |
|---|---|
| `status` | HTTP 상태 코드 |
| `code` | 서비스 에러 코드 — 같은 400 안의 여러 경우를 클라이언트가 **분기**할 수 있게 |
| `message` | 사람이 읽을 설명 |
| `errors` | 검증 실패 필드 목록 |

스프링에서는 `@RestControllerAdvice`로 예외를 한곳에서 이 형식으로 변환한다. RFC 9457의 `ProblemDetail`(`application/problem+json`)을 쓰는 것도 방법이다. 500 응답에 **스택 트레이스나 SQL을 담지 않는다** — 공격자에게 내부 구조를 알려주는 셈이다. 에러 응답도 성공 응답처럼 API 문서에 적는다.

---

## 페이지네이션과 버전 관리

### 페이지네이션

| 방식 | 쿼리 | 장점 | 단점 |
|---|---|---|---|
| 오프셋 | `LIMIT 20 OFFSET 100000` | 원하는 페이지로 바로 이동 | 뒤로 갈수록 느려짐, 데이터 추가 · 삭제 시 중복 · 누락 |
| 커서 | `WHERE id < :lastId ORDER BY id DESC LIMIT 20` | 깊이와 무관하게 일정한 속도, 밀림 없음 | 특정 페이지로 점프 불가 |

관리자 화면처럼 페이지 번호가 필요하면 오프셋, 피드 · 알림처럼 이어서 보는 화면이면 커서가 맞다. 두 방식의 동작 원리와 구현은 별도 글에서 자세히 다룬다.

### 버전 관리

버전은 **기존 클라이언트를 깨뜨리는 변경**에만 올린다.

| 변경 | 버전 업 |
|---|---|
| 필드 삭제 · 이름 변경 · 타입 변경 | O |
| 필수 파라미터 추가 | O |
| 선택 필드 · 새 API 추가 | X — 기존 클라이언트는 그대로 동작 |

| 방식 | 예시 | 장점 | 단점 |
|---|---|---|---|
| URI 버전 | `/api/v1/users` | 가장 흔함, URL만 봐도 버전을 안다 | 같은 자원의 URI가 버전마다 다르다 |
| 헤더 버전 | `Accept: application/vnd.example.v2+json` | URI 유지 | 브라우저 주소창으로 테스트하기 어렵다 |

새 버전을 내도 구 버전은 바로 내리지 않고, 클라이언트가 옮겨 갈 **유예 기간**을 둔다 (`Deprecation`, `Sunset` 헤더로 알릴 수 있다).

---

## 리처드슨 성숙도 모델과 HATEOAS

| 단계 | 이름 | 특징 |
|---|---|---|
| 0 | The Swamp of POX | 하나의 URI(`POST /api`), 본문에 행위를 담는다 |
| 1 | Resources | 자원마다 URI를 나눈다. 메서드는 구분하지 않는다 |
| 2 | HTTP Verbs | 메서드와 상태 코드를 의미에 맞게 쓴다 — **실무 REST API의 대부분** |
| 3 | Hypermedia Controls | 응답에 다음 행위의 링크를 담는다 (HATEOAS) |

필딩은 하이퍼미디어가 없는 API는 REST가 아니라고 말했다. 그래서 엄밀하게는 2단계 API를 "HTTP API"라고 부르기도 한다.

### HATEOAS

```json
{
  "orderId": 42,
  "status": "PAID",
  "_links": {
    "self":   { "href": "/api/orders/42" },
    "cancel": { "href": "/api/orders/42/cancel", "method": "POST" },
    "items":  { "href": "/api/orders/42/items" }
  }
}
```

응답의 링크가 **자원 상태에 따라 달라진다**. 배송이 시작된 주문에는 `cancel` 링크가 없고, 클라이언트는 링크 유무로 할 수 있는 행위를 판단한다. 서버가 URI를 바꿔도 링크를 따라가는 클라이언트는 고칠 필요가 없다.

하지만 실무에서는 잘 쓰지 않는다.

- 프론트엔드는 보통 API 문서를 보고 URI를 코드에 직접 적는다 — 링크를 따라갈 일이 적다
- 응답이 커지고 서버 구현이 복잡해진다

클라이언트와 서버가 **독립적으로 오래 진화**해야 하는 공개 API나, 상태에 따라 가능한 행위가 자주 바뀌는 도메인이라면 고려할 만하다. 함께 배포되는 내부 프론트엔드용 API라면 비용 대비 효과가 작다.

---

## Reference

- [Roy Fielding — Architectural Styles and the Design of Network-based Software Architectures, Chapter 5](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [Martin Fowler — Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
