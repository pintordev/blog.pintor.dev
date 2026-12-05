---
title: "Redis 분산 락 정리"
date: 2026-12-05
last_modified_at: 2026-12-05
categories: [dev, concurrency]
tags: [study note, redis, distributed-lock, redisson, concurrency, distributed-system]
toc: true
comments: true
---

## Summary

- `synchronized`, `ReentrantLock`은 **JVM 하나 안에서만** 동작한다. 서버가 여러 대면 공유 자원에 대한 상호 배제를 **모든 서버가 접근하는 외부 저장소**에서 해야 한다 — 이것이 분산 락이다
- Redis 분산 락의 기본은 **`SET key token NX PX ttl`** 한 명령이다. `NX`로 원자적 선점, **TTL**로 락을 가진 서버가 죽어도 풀리게, **소유자 토큰**으로 남의 락을 지우지 않게 한다
- 해제는 "토큰 확인 + 삭제"를 **Lua 스크립트로 원자적으로** 해야 한다. 실무에서는 대기 · 재시도 · TTL 자동 연장(watchdog)을 제공하는 **Redisson**을 많이 쓴다
- 근본적인 한계: **작업이 TTL보다 길어지거나 GC로 멈추면** 락이 풀린 뒤에도 작업을 계속해 두 서버가 동시에 실행할 수 있다. 정확성이 중요하면 **펜싱 토큰**이나 DB 제약으로 최종 방어선을 둔다
- 분산 락은 마지막 수단이다. **DB 행 락, 조건부 UPDATE, 유니크 제약**으로 해결되면 그쪽이 단순하고 안전하다

---

## 왜 분산 락이 필요한가

```java
@Service
public class CouponService {
    public synchronized void issue(Long couponId, Long memberId) { // JVM 안에서만 유효
        Coupon coupon = couponRepository.findById(couponId).orElseThrow();
        if (coupon.getRemaining() <= 0) throw new SoldOutException();
        coupon.decrease();
        // ...
    }
}
```

```text
서버 A (synchronized) ──┐
                        ├──▶ 같은 DB 행을 동시에 수정 → 재고 초과 발급
서버 B (synchronized) ──┘
```

`synchronized`는 **같은 JVM의 스레드끼리만** 막는다. 서버가 두 대면 각 서버 안에서는 직렬화되지만 서버끼리는 동시에 실행된다. 경쟁 상태의 기본은 [Race Condition 정리](/dev/race-condition)에 있다.

### 분산 락이 쓰이는 곳

| 용도 | 예시 |
|---|---|
| 중복 실행 방지 | 여러 서버의 스케줄러 중 하나만 실행, 같은 요청의 중복 처리 방지 |
| 비싼 작업 병합 | 캐시 미스 시 외부 API를 한 번만 호출 (single-flight) |
| DB 밖 자원 보호 | 외부 API 호출 순서, 파일 처리 |
| DB 부하 회피 | 경합이 극심해 DB 행 락 대기가 커넥션을 오래 잡는 경우 |

---

## 먼저 DB로 해결할 수 있는지

분산 락은 Redis라는 **새로운 의존성과 실패 모드**를 추가한다. 보호하려는 자원이 DB 행이라면 DB가 이미 강력한 도구를 갖고 있다.

| 방법 | 예시 | 적합한 경우 |
|---|---|---|
| 조건부 UPDATE | `UPDATE coupon SET remaining = remaining - 1 WHERE id = ? AND remaining > 0` | 단순 차감 — 영향 행 0이면 품절 |
| 비관적 락 | `SELECT ... FOR UPDATE` | 읽고 판단한 뒤 수정해야 할 때 |
| 낙관적 락 | `@Version` | 충돌이 드물 때 |
| 유니크 제약 | `UNIQUE (coupon_id, member_id)` | 1인 1매 같은 중복 방지 |

DB 락의 종류와 선택 기준은 [데이터베이스 락](/dev/database-lock)에 정리했다. 분산 락은 **보호 대상이 DB 행이 아니거나**(외부 API, 캐시 갱신, 스케줄 작업), DB 락으로는 부하가 감당되지 않을 때 쓴다.

---

## Redis로 락 구현하기

### 잘못된 구현 1: SETNX + EXPIRE

```text
SETNX lock:coupon:1 1      ← 성공
(여기서 서버 다운)
EXPIRE lock:coupon:1 10    ← 실행되지 않음 → 락이 영원히 남는다 (데드락)
```

두 명령 사이에 장애가 나면 TTL 없는 락이 남는다.

### 올바른 획득: SET NX PX

```text
SET lock:coupon:1 <token> NX PX 10000
```

| 옵션 | 의미 |
|---|---|
| `NX` | 키가 없을 때만 설정 — **원자적 선점** |
| `PX 10000` | 10초 후 자동 만료 — 락 보유자가 죽어도 결국 풀린다 |
| `<token>` | 락 보유자를 식별하는 **고유 값** (UUID) |

하나의 명령이므로 선점과 만료 설정이 원자적이다.

### 잘못된 구현 2: 그냥 DEL로 해제

```text
서버 A: 락 획득 (TTL 10초) → 작업이 12초 걸림
        10초 시점에 락 만료
서버 B: 락 획득
서버 A: 작업 끝 → DEL lock  ← 서버 B의 락을 지워버린다
서버 C: 락 획득 → B와 C가 동시에 실행
```

### 올바른 해제: 토큰 확인 + 삭제를 Lua로

```lua
-- KEYS[1] = 락 키, ARGV[1] = 내 토큰
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

"내 토큰인지 확인"과 "삭제"를 두 명령으로 나누면 그 사이에 락이 만료 · 재획득될 수 있다. Redis는 Lua 스크립트를 **원자적으로** 실행하므로 이 틈이 없다.

```java
public class RedisLock {
    private static final RedisScript<Long> UNLOCK = RedisScript.of("""
            if redis.call('GET', KEYS[1]) == ARGV[1] then
                return redis.call('DEL', KEYS[1])
            else
                return 0
            end
            """, Long.class);

    private final StringRedisTemplate redis;

    public Optional<String> tryLock(String key, Duration ttl) {
        String token = UUID.randomUUID().toString();
        Boolean ok = redis.opsForValue().setIfAbsent(key, token, ttl); // SET NX PX
        return Boolean.TRUE.equals(ok) ? Optional.of(token) : Optional.empty();
    }

    public void unlock(String key, String token) {
        redis.execute(UNLOCK, List.of(key), token);
    }
}
```

---

## Redisson

직접 구현하면 대기 · 재시도, TTL 연장, 재진입 같은 기능을 모두 만들어야 한다. Redisson은 이를 `java.util.concurrent.locks.Lock`과 비슷한 인터페이스로 제공한다.

```java
@Service
@RequiredArgsConstructor
public class CouponService {
    private final RedissonClient redisson;
    private final CouponIssuer couponIssuer;

    public void issue(Long couponId, Long memberId) {
        RLock lock = redisson.getLock("lock:coupon:" + couponId);
        boolean acquired = false;
        try {
            acquired = lock.tryLock(3, 10, TimeUnit.SECONDS); // 최대 3초 대기, 10초 후 자동 해제
            if (!acquired) throw new LockAcquisitionFailedException();
            couponIssuer.issue(couponId, memberId);           // 별도 빈의 @Transactional 메서드
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        } finally {
            if (acquired && lock.isHeldByCurrentThread()) lock.unlock();
        }
    }
}
```

| 기능 | 설명 |
|---|---|
| 대기 방식 | 스핀 락(계속 재시도) 대신 **Pub/Sub으로 해제 알림을 받아** 대기 — Redis 부하가 적다 |
| watchdog | `leaseTime`을 지정하지 않으면 **락을 쥔 동안 TTL을 자동 연장** (기본 30초, 10초마다 갱신). 서버가 죽으면 연장이 멈춰 만료된다 |
| 재진입 | 같은 스레드가 다시 획득 가능 (Hash에 획득 횟수 저장) |
| 그 밖의 락 | `FairLock`, `ReadWriteLock`, `Semaphore`, `MultiLock` |

`leaseTime`을 고정하면 watchdog이 동작하지 않는다. 작업 시간이 예측 가능하면 고정, 예측하기 어려우면 watchdog을 쓴다.

### 락과 트랜잭션의 순서

```text
잘못된 순서:  트랜잭션 시작 → 락 획득 → 작업 → 락 해제 → 커밋
                                             ↑ 이 틈에 다른 서버가 락을 얻어
                                               커밋 전 데이터를 읽는다

올바른 순서:  락 획득 → 트랜잭션 시작 → 작업 → 커밋 → 락 해제
```

락의 범위가 트랜잭션을 **감싸야** 한다. 서비스 메서드에 `@Transactional`을 붙이고 그 안에서 락을 잡으면 커밋 전에 락이 풀린다. 위 예시처럼 락을 잡는 메서드와 `@Transactional` 메서드를 **다른 빈으로 분리**한다(같은 클래스 내부 호출은 프록시를 거치지 않는다).

---

## 분산 락의 한계

### 1. 락이 만료됐는데 작업은 계속된다

```text
서버 A: 락 획득 (TTL 10초) → GC Stop-the-world 15초 → 깨어나서 DB 쓰기
                                   ↑ 10초에 락 만료
서버 B:              락 획득 → DB 쓰기
→ A와 B가 둘 다 "내가 락을 가졌다"고 믿고 쓴다
```

GC pause, 네트워크 지연, 느린 외부 호출로 **락 보유자가 자신의 락이 만료된 것을 모를 수 있다**. watchdog도 프로세스 전체가 멈추면 연장하지 못한다.

### 2. Redis 장애와 복제 지연

```text
서버 A: 마스터에 락 획득
마스터: 복제 전에 다운 → 레플리카가 마스터로 승격 (락 정보 없음)
서버 B: 새 마스터에 락 획득 → 둘 다 락 보유
```

Redis 복제는 비동기이므로 페일오버 시 락이 사라질 수 있다.

### Redlock

여러 개의 **독립된** Redis 마스터(보통 5개)에 락을 요청해 **과반수에서 획득**하면 성공으로 보는 알고리즘이다. 노드 하나의 장애에는 견디지만, Martin Kleppmann은 "**타이밍 가정(시계, GC, 네트워크 지연)에 의존하므로 정확성을 보장하지 못한다**"고 비판했다. 효율 목적이라면 단일 Redis로 충분하고, 정확성이 목적이라면 Redlock으로도 부족하다는 것이 핵심 논지다.

### 펜싱 토큰 (Fencing Token)

```text
락 서비스: 락을 줄 때마다 증가하는 번호를 함께 준다
  서버 A ← 토큰 33          (GC로 멈춤)
  서버 B ← 토큰 34 → 저장소에 쓰기 (토큰 34 기록)
  서버 A 깨어남 → 토큰 33으로 쓰기 시도 → 저장소가 거부 (33 < 34)
```

저장소가 **마지막으로 본 토큰보다 작은 요청을 거부**하면, 락이 만료된 뒤 늦게 도착한 쓰기를 막을 수 있다. DB에서는 버전 컬럼으로 비슷하게 구현할 수 있다.

```sql
UPDATE resource SET data = ?, fence = :token WHERE id = ? AND fence < :token;
```

### 목적에 따른 판단

| 락의 목적 | 락이 가끔 실패하면 | 대응 |
|---|---|---|
| **효율** — 중복 작업을 줄이고 싶다 (캐시 갱신, 외부 API 호출 병합) | 같은 작업이 두 번 실행될 뿐 — 결과는 같다 | 단일 Redis + TTL로 충분, 작업을 **멱등**하게 |
| **정확성** — 절대 동시에 실행되면 안 된다 (재고, 잔액) | 데이터가 틀어진다 | 락은 1차 방어, **DB 제약 · 조건부 UPDATE · 펜싱 토큰**을 최종 방어선으로 |

분산 락만으로 정확성을 보장하려 하지 말고, **락이 뚫려도 데이터가 틀어지지 않는 구조**를 함께 둔다.

---

## 운영 체크리스트

```text
□ SET NX PX로 원자적 획득 (SETNX + EXPIRE 분리 금지)
□ 고유 토큰 + Lua로 소유자 확인 후 해제
□ TTL은 작업의 p99 소요 시간보다 넉넉하게, 또는 watchdog
□ 락 획득 대기 시간 상한 (무한 대기 금지) — 실패 시 빠르게 응답
□ 락 범위가 트랜잭션을 감싸게 (락 → 트랜잭션 → 커밋 → 해제)
□ finally에서 해제, isHeldByCurrentThread 확인
□ 락 키는 보호 대상 단위로 세분화 (lock:coupon:{id}) — 전역 락 금지
□ 정확성이 중요하면 DB 제약 · 펜싱 토큰으로 최종 방어
□ Redis 장애 시 동작 결정 (요청 거부 or 락 없이 진행)
```

---

## Reference

- [Redis Docs — Distributed Locks with Redis](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- [Redis Docs — SET command](https://redis.io/docs/latest/commands/set/)
- [Martin Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Redisson Docs — Locks and Synchronizers](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/)
- Martin Kleppmann, *데이터 중심 애플리케이션 설계* — 8장 분산 시스템의 골칫거리 (펜싱 토큰)
