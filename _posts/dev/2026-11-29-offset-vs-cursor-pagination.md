---
title: "Offset vs Cursor 페이지네이션 정리"
date: 2026-11-29
last_modified_at: 2026-11-29
categories: [dev, database]
tags: [study note, database, pagination, keyset, index, jpa, sql]
toc: true
comments: true
---

## Summary

- **오프셋 페이지네이션**(`LIMIT n OFFSET m`)은 페이지 번호로 바로 이동할 수 있지만, DB가 **앞의 m개 행을 읽고 버리므로** 뒤 페이지로 갈수록 선형으로 느려진다. 조회 중 데이터가 추가 · 삭제되면 **중복 · 누락**도 생긴다
- **커서(keyset) 페이지네이션**(`WHERE id < :lastId ORDER BY id DESC LIMIT n`)은 마지막으로 본 값에서 **인덱스로 바로 시작 위치를 찾으므로** 깊이와 관계없이 속도가 일정하고 밀림이 없다. 대신 특정 페이지로 점프할 수 없다
- 커서는 **정렬 기준이 유일**해야 한다. `created_at`처럼 중복 가능한 값으로 정렬하면 `(created_at, id)` 복합 커서와 **같은 순서의 복합 인덱스**가 필요하다
- 다음 페이지 존재 여부는 **`size + 1`개를 조회**해서 판단한다. 비싼 `COUNT(*)`는 정말 필요한 화면에서만 쓴다
- 관리자 화면 · 게시판처럼 페이지 번호가 필요하고 데이터가 크지 않으면 오프셋, 피드 · 알림 · 무한 스크롤처럼 계속 쌓이는 데이터는 커서

---

## 오프셋 페이지네이션

```sql
-- 3페이지 (페이지당 20개)
SELECT * FROM post
ORDER BY id DESC
LIMIT 20 OFFSET 40;
```

```http
GET /api/posts?page=2&size=20
```

### 왜 뒤로 갈수록 느려지는가

```text
OFFSET 100000 LIMIT 20

인덱스(id DESC) ──▶ [1번째] [2번째] ... [100000번째] [100001 ~ 100020번째]
                     └──────── 읽고 버림 ────────┘    └── 반환 ──┘
```

B-Tree 인덱스는 "**어떤 값**에서 시작"은 바로 찾을 수 있지만, "**몇 번째** 행에서 시작"은 바로 찾을 수 없다. 인덱스에 순번 정보가 없기 때문이다. 그래서 DB는 처음부터 `OFFSET`만큼 **하나씩 세면서 넘긴다**. 1페이지는 20개, 5000페이지는 100,020개를 읽는다.

`SELECT *`라면 더 나쁘다. 인덱스만으로 컬럼을 다 얻을 수 없으면 버릴 행들까지 **테이블에 접근**할 수 있다(옵티마이저가 아예 풀 스캔 + 정렬을 고르기도 한다).

### 데이터가 바뀌면 생기는 문제

```text
1페이지 조회: [100, 99, 98, ..., 81]       ← 사용자가 보는 중
새 글 101 등록
2페이지 조회 (OFFSET 20): [81, 80, ..., 62] ← 81이 또 나온다 (중복)

반대로 1페이지의 글 하나가 삭제되면 → 2페이지 첫 글 하나를 건너뛴다 (누락)
```

오프셋은 "**지금 시점에서 몇 번째**"를 기준으로 하므로, 앞쪽에 데이터가 추가 · 삭제되면 경계가 밀린다. 새 글이 계속 올라오는 피드에서 무한 스크롤을 오프셋으로 구현하면 같은 글이 반복해서 보인다.

### COUNT(*) 비용

페이지 번호 UI를 그리려면 전체 개수가 필요하다.

```sql
SELECT COUNT(*) FROM post WHERE status = 'PUBLISHED';
```

대용량 테이블에서는 이 쿼리 자체가 수백 ms ~ 수 초가 걸릴 수 있다(InnoDB, PostgreSQL 모두 정확한 개수를 위해 스캔이 필요하다). Spring Data JPA의 `Page<T>`는 **매 요청마다 카운트 쿼리를 함께 실행**한다.

### 오프셋의 장점

| 장점 | 설명 |
|---|---|
| 페이지 점프 | 5페이지 → 120페이지로 바로 이동 |
| 단순함 | 구현 · 이해가 쉽다, 정렬 기준에 제약이 없다 |
| 전체 페이지 수 표시 | "총 34페이지" |

데이터가 수만 건 이하이고 앞쪽 페이지 위주로 보는 화면에서는 오프셋의 단점이 거의 드러나지 않는다.

---

## 커서(Keyset) 페이지네이션

```sql
-- 첫 페이지
SELECT * FROM post
ORDER BY id DESC
LIMIT 20;

-- 다음 페이지: 직전 페이지의 마지막 id가 98500이었다면
SELECT * FROM post
WHERE id < 98500
ORDER BY id DESC
LIMIT 20;
```

```http
GET /api/posts?size=20
GET /api/posts?cursor=98500&size=20
```

### 왜 일정한 속도인가

```text
WHERE id < 98500 ORDER BY id DESC LIMIT 20

인덱스(id DESC) ──▶ B-Tree 탐색으로 98500 위치를 바로 찾음 (O(log N))
                    └─▶ 거기서부터 20개만 읽고 끝
```

"98500보다 작은 값"은 **값 기준 탐색**이라 인덱스로 바로 찾을 수 있다. 1페이지든 5000페이지든 읽는 양은 20개 + 트리 탐색이다.

### 밀림이 없는 이유

```text
1페이지: [100 ... 81], 커서 = 81
새 글 101 등록
2페이지: WHERE id < 81 → [80 ... 61]   ← 영향 없음
```

기준이 "**몇 번째**"가 아니라 "**어떤 값 다음**"이므로 앞쪽의 추가 · 삭제와 무관하다.

### 커서의 제약

| 제약 | 설명 |
|---|---|
| 페이지 점프 불가 | 다음(또는 이전) 페이지로만 이동 |
| 정렬 기준이 유일해야 한다 | 중복 값이 있으면 경계에서 누락 · 중복 |
| 정렬 기준에 맞는 인덱스 필수 | 없으면 결국 풀 스캔 + 정렬 |
| 정렬 기준 변경이 어렵다 | 정렬 컬럼마다 커서 형식과 인덱스가 달라진다 |

---

## 정렬 기준이 유일하지 않을 때 — 복합 커서

최신순(`created_at DESC`)으로 정렬하는데 같은 시각에 생성된 글이 여러 개라면,

```text
created_at              id
2026-11-29 10:00:00     105
2026-11-29 10:00:00     104   ← 1페이지 마지막
2026-11-29 10:00:00     103   ← WHERE created_at < '10:00:00' 하면 누락된다
2026-11-29 09:59:58     102
```

`created_at`만으로 커서를 만들면 같은 시각의 남은 행이 누락되거나(`<`), 중복된다(`<=`). **유일한 보조 키(id)를 붙여** 정렬 기준 자체를 유일하게 만든다.

```sql
SELECT * FROM post
WHERE (created_at < :lastCreatedAt)
   OR (created_at = :lastCreatedAt AND id < :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 21;

-- PostgreSQL · MySQL 8은 행 값 비교(row value comparison)도 지원
-- WHERE (created_at, id) < (:lastCreatedAt, :lastId)
```

```sql
CREATE INDEX idx_post_created_id ON post (created_at DESC, id DESC);
```

**인덱스 컬럼 순서가 `ORDER BY`와 같아야** 인덱스 순서대로 읽고 바로 멈출 수 있다. 인덱스 원리는 [데이터베이스 인덱스](/dev/database-index) 글 참고.

필터 조건이 있으면 필터 컬럼을 인덱스 앞에 둔다.

```sql
-- WHERE board_id = ? ORDER BY created_at DESC, id DESC
CREATE INDEX idx_post_board_created_id ON post (board_id, created_at DESC, id DESC);
```

### 커서 인코딩

복합 커서를 쿼리 파라미터에 그대로 노출하면 클라이언트가 형식에 의존하게 된다. 보통 **불투명한 문자열**로 인코딩한다.

```text
{"createdAt":"2026-11-29T10:00:00","id":104}
  → Base64 → eyJjcmVhdGVkQXQiOiIyMDI2LTExLTI5VDEwOjAwOjAwIiwiaWQiOjEwNH0
```

```json
{
  "content": [ ... ],
  "nextCursor": "eyJjcmVhdGVkQXQiOi...",
  "hasNext": true
}
```

클라이언트는 `nextCursor`를 그대로 다음 요청에 넘기기만 하면 되고, 서버는 정렬 기준이 바뀌어도 커서 형식만 바꾸면 된다.

---

## 다음 페이지 존재 여부 — size + 1

```java
public CursorPage<PostResponse> getPosts(Long cursor, int size) {
    List<Post> posts = postRepository.findNextPage(cursor, PageRequest.of(0, size + 1)); // 하나 더

    boolean hasNext = posts.size() > size;
    List<Post> content = hasNext ? posts.subList(0, size) : posts;
    Long nextCursor = hasNext ? content.get(content.size() - 1).getId() : null;

    return new CursorPage<>(content.stream().map(PostResponse::from).toList(), nextCursor, hasNext);
}
```

```java
public interface PostRepository extends JpaRepository<Post, Long> {

    @Query("""
            SELECT p FROM Post p
            WHERE (:cursor IS NULL OR p.id < :cursor)
            ORDER BY p.id DESC
            """)
    List<Post> findNextPage(@Param("cursor") Long cursor, Pageable pageable);
}
```

`COUNT(*)` 없이 **한 개를 더 읽어 보는 것**만으로 다음 페이지가 있는지 안다. Spring Data의 `Slice<T>`가 이 방식이다 — `Page<T>`와 달리 카운트 쿼리를 실행하지 않는다.

| 반환 타입 | 카운트 쿼리 | 제공 정보 |
|---|---|---|
| `Page<T>` | 실행 | 전체 개수, 전체 페이지 수 |
| `Slice<T>` | 실행 안 함 (`size + 1` 조회) | 다음 페이지 존재 여부 |
| `List<T>` | 실행 안 함 | 결과만 |

`:cursor IS NULL OR ...` 형태는 첫 페이지와 다음 페이지를 하나의 쿼리로 처리해 간단하지만, DB에 따라 인덱스 활용이 떨어질 수 있다. 실행 계획을 확인하고 필요하면 첫 페이지 쿼리를 분리한다. 동적 조건이 많으면 QueryDSL로 조건을 조립한다.

---

## 오프셋을 개선하는 방법

페이지 번호가 꼭 필요하다면 오프셋의 비용을 줄일 수 있다.

### 커버링 인덱스 + 지연 조인

```sql
SELECT p.*
FROM post p
JOIN (
    SELECT id FROM post
    WHERE board_id = 1
    ORDER BY id DESC
    LIMIT 20 OFFSET 100000
) t ON p.id = t.id
ORDER BY p.id DESC;
```

서브쿼리는 **인덱스만으로** 처리되므로(커버링 인덱스) 버리는 10만 행에 대해 테이블 접근을 하지 않는다. 테이블 접근은 최종 20개에만 일어난다. 여전히 인덱스 10만 개를 세는 비용은 남는다.

### 그 밖의 방법

| 방법 | 설명 |
|---|---|
| 최대 페이지 제한 | 검색 엔진처럼 앞쪽 N페이지까지만 제공 |
| 카운트 캐시 · 근사치 | 전체 개수를 캐시하거나 통계 기반 근사치 사용 |
| 카운트 쿼리 최적화 | 조인 없이 최소 조건으로 (`@Query`의 `countQuery` 분리) |

---

## 정리 — 언제 무엇을

| 기준 | 오프셋 | 커서 |
|---|---|---|
| 페이지 번호 이동 | O | X |
| 깊은 페이지 성능 | 선형으로 느려짐 | 일정 |
| 데이터 변경 중 일관성 | 중복 · 누락 | 안정적 |
| 정렬 기준 | 자유 | 유일 + 인덱스 필요 |
| 전체 개수 | 제공 (비용 있음) | 보통 제공하지 않음 |
| 적합한 화면 | 관리자 목록, 게시판, 검색 결과 | 피드, 알림, 채팅 기록, 무한 스크롤 |

어느 지점부터 오프셋이 문제가 되는지는 데이터 양, 인덱스, 행 크기에 따라 다르므로 **실제 데이터로 `EXPLAIN ANALYZE`와 벤치마크**로 확인한다.

---

## Reference

- [Markus Winand — Use The Index, Luke: Paging Through Results](https://use-the-index-luke.com/sql/partial-results/fetch-next-page)
- [Markus Winand — We need tool support for keyset pagination](https://use-the-index-luke.com/no-offset)
- [PostgreSQL Docs — LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
- [Spring Data JPA Reference — Paging, Iterating Large Results, Sorting](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.special-parameters)
- [Spring Data Commons — Scrolling (Keyset)](https://docs.spring.io/spring-data/commons/reference/repositories/scrolling.html)
