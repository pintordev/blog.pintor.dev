---
title: "Cache Stampede와 single-flight 정리"
date: 2026-12-06
last_modified_at: 2026-12-06
categories: [dev, cache]
tags: [study note, cache, redis, cache-stampede, single-flight, thundering-herd, performance]
toc: true
comments: true
---

## Summary

- **캐시 스탬피드**는 인기 키가 만료되거나 비어 있는 순간, 동시에 들어온 요청들이 **모두 캐시 미스를 보고 원본(DB · 외부 API)으로 몰려가는** 현상이다 — 원본이 과부하로 느려지고, 느려진 만큼 미스 구간이 길어져 악순환이 된다
- **single-flight(요청 병합)**는 같은 키에 대한 동시 요청 중 **하나만 원본을 호출하고 나머지는 그 결과를 기다려 공유**하는 기법이다. 서버 한 대 안에서는 `ConcurrentHashMap` + `CompletableFuture`로, 여러 서버에 걸쳐서는 **분산 락**으로 구현한다
- 만료 자체를 다루는 방법도 있다 — **TTL에 무작위 값(jitter)**을 더해 동시 만료를 피하고, **만료 전에 확률적으로 미리 갱신**하거나(XFetch), **오래된 값을 반환하며 백그라운드에서 갱신**한다(stale-while-revalidate)
- 다른 실패 모드와 구분해야 한다 — **캐시 관통**(존재하지 않는 키로 계속 미스 → null 캐싱, 블룸 필터), **캐시 눈사태**(대량 동시 만료 · 캐시 서버 다운 → TTL 분산, 다중화, 서킷 브레이커)
- 선택 기준: 원본 호출이 **비싸고 느릴수록**, 키가 **뜨거울수록** single-flight · 사전 갱신의 가치가 크다

---

## 캐시 스탬피드란

```text
t=0     캐시 키 "weather:seoul" 만료
t=0.001 요청 1 → 미스 → 외부 API 호출 (1.5초 소요)
t=0.002 요청 2 → 미스 → 외부 API 호출
t=0.003 요청 3 → 미스 → 외부 API 호출
...
t=1.5   요청 1이 캐시 채움 — 그 사이 들어온 수백 개 요청이 이미 전부 원본을 호출했다
```

Cache-Aside 패턴(조회 → 미스면 원본 조회 → 캐시 저장)은 **미스 구간 동안 들어온 모든 요청이 원본으로 간다**는 약점이 있다. 이 구간의 길이는 원본 응답 시간과 같다.

| 조건 | 스탬피드가 심해지는 이유 |
|---|---|
| 원본이 느리다 (외부 API 1초+) | 미스 구간이 길어 더 많은 요청이 몰린다 |
| 키가 뜨겁다 (인기 상품, 메인 페이지) | 같은 순간 같은 키에 대한 요청이 많다 |
| 원본에 한계가 있다 (외부 API 레이트 리밋, DB 커넥션 풀) | 몰린 요청이 원본을 더 느리게 만든다 → 미스 구간이 더 길어진다 |

```text
원본 과부하 → 응답 지연 → 미스 구간 연장 → 더 많은 요청이 원본으로 → 원본 과부하 ...
```

**천둥 떼(thundering herd)** 문제라고도 부른다. 캐시 전반은 [로컬 캐시와 분산 캐시](/dev/local-vs-distributed-cache)에 정리했다.

---

## 해결 1 — single-flight (요청 병합)

> 같은 키에 대해 **이미 진행 중인 원본 호출이 있으면 새로 호출하지 않고 그 결과를 기다린다**

Go의 `singleflight` 패키지에서 이름이 왔다.

```text
요청 1 ──▶ 미스 → 원본 호출 시작 (leader)
요청 2 ──▶ 미스 → 진행 중인 호출이 있다 → 대기 ─┐
요청 3 ──▶ 미스 → 진행 중인 호출이 있다 → 대기 ─┤
                                              │
원본 응답 ──▶ 캐시 저장 ──▶ 요청 1, 2, 3 모두 같은 결과 반환
```

### 서버 한 대 안에서

```java
@Component
@RequiredArgsConstructor
public class SingleFlight<K, V> {

    private final ConcurrentHashMap<K, CompletableFuture<V>> inFlight = new ConcurrentHashMap<>();

    public V execute(K key, Supplier<V> loader) {
        CompletableFuture<V> mine = new CompletableFuture<>();
        CompletableFuture<V> existing = inFlight.putIfAbsent(key, mine); // 원자적 선점

        if (existing != null) {
            return existing.join();               // 다른 요청이 호출 중 — 결과를 기다린다
        }
        try {
            V value = loader.get();               // leader만 원본 호출
            mine.complete(value);
            return value;
        } catch (Exception e) {
            mine.completeExceptionally(e);        // 대기자들에게도 실패 전파
            throw e;
        } finally {
            inFlight.remove(key, mine);           // 다음 미스 때 새로 호출할 수 있게
        }
    }
}
```

Caffeine의 `LoadingCache` / `AsyncLoadingCache`는 같은 키의 동시 로딩을 **자동으로 하나로 합쳐** 준다. 로컬 캐시라면 직접 구현할 필요가 없다.

```java
LoadingCache<String, Weather> cache = Caffeine.newBuilder()
        .expireAfterWrite(Duration.ofMinutes(10))
        .build(region -> weatherClient.fetch(region)); // 같은 키 동시 요청 → 로더 1회
```

Spring Cache의 `@Cacheable(sync = true)`도 같은 인스턴스 안에서 같은 키의 로딩을 동기화한다.

### 여러 서버에 걸쳐서 — 분산 락

서버가 10대면 로컬 single-flight로도 원본 호출이 최대 10번 일어난다. 외부 API의 레이트 리밋이 빡빡하거나 호출 비용이 크면 **서버 간에도** 병합해야 한다.

```java
public Weather get(String region) {
    String key = "weather:" + region;
    Weather cached = cache.get(key);
    if (cached != null) return cached;

    String lockKey = "lock:" + key;
    Optional<String> token = redisLock.tryLock(lockKey, Duration.ofSeconds(5));

    if (token.isPresent()) {
        try {
            Weather again = cache.get(key);           // 락 획득 사이에 누가 채웠을 수 있다
            if (again != null) return again;
            Weather fresh = weatherClient.fetch(region);
            cache.set(key, fresh, ttlWithJitter());
            return fresh;
        } finally {
            redisLock.unlock(lockKey, token.get());
        }
    }

    // 락을 못 잡았다 — 다른 서버가 갱신 중. 짧게 기다리며 캐시를 다시 본다
    for (int i = 0; i < 20; i++) {
        sleep(Duration.ofMillis(100));
        Weather filled = cache.get(key);
        if (filled != null) return filled;
    }
    return weatherClient.fetch(region);               // 끝내 못 채워지면 직접 호출 (폴백)
}
```

| 구현 포인트 | 이유 |
|---|---|
| 락 획득 후 **캐시 재확인** (double-check) | 락을 기다리는 사이 다른 서버가 이미 채웠을 수 있다 |
| 락 TTL | 락을 잡은 서버가 죽어도 다른 서버가 진행할 수 있게 — 원본 호출 p99보다 넉넉히 |
| 대기 상한 + 폴백 | 무한 대기 방지, 락 보유 서버가 실패해도 응답은 나간다 |
| 원본 호출이 멱등 | 락이 만료돼 두 서버가 동시에 호출하더라도 결과가 같다 — "효율" 목적의 락이라 허용 가능 |

락 구현의 세부사항은 [Redis 분산 락](/dev/redis-distributed-lock)에 정리했다. 로컬 single-flight와 분산 락을 **함께** 쓰면 서버 안에서 먼저 합치고, 서버 간에는 락으로 한 번 더 합쳐 Redis 락 요청 수도 줄일 수 있다.

---

## 해결 2 — 만료를 다루기

single-flight는 "미스가 났을 때" 원본 호출을 줄인다. 아예 **동시에 미스가 나지 않게** 하는 방법도 있다.

### TTL jitter

```java
Duration ttlWithJitter() {
    long base = Duration.ofMinutes(10).toMillis();
    long jitter = ThreadLocalRandom.current().nextLong(0, Duration.ofMinutes(2).toMillis());
    return Duration.ofMillis(base + jitter);   // 10 ~ 12분 사이로 분산
}
```

배치로 한꺼번에 캐시를 채우면 **한꺼번에 만료**된다. 만료 시각을 흩뿌려 미스가 한순간에 몰리지 않게 한다.

### 확률적 조기 갱신 (XFetch)

만료 시각이 가까워질수록 **높은 확률로 미리 갱신**한다. 요청마다 주사위를 굴려 "지금 갱신할까"를 정하므로, 만료 전에 한두 요청이 먼저 갱신하고 나머지는 계속 캐시를 쓴다.

```text
갱신 조건:  now - (Δ × β × ln(rand())) ≥ expiry
  Δ   : 원본 재계산에 걸린 시간 (오래 걸릴수록 더 일찍 갱신)
  β   : 조절 계수 (보통 1)
  rand: (0, 1] 균등 분포 — ln(rand) ≤ 0 이므로 now보다 미래 시점과 비교하는 효과
```

락이 필요 없고 구현이 간단하다. 대신 "**언젠가 누군가는 미리 갱신한다**"는 확률적 보장이다.

### Stale-While-Revalidate

```text
캐시 값: { data, softExpiry: 10분, hardTTL: 30분 }

softExpiry 이전  → 그대로 반환
softExpiry 이후  → 오래된 값을 즉시 반환 + 백그라운드에서 한 요청만 갱신 (락 / single-flight)
hardTTL 이후     → 키가 사라짐 → 일반 미스 처리
```

사용자는 **약간 오래된 값**을 받지만 **기다리지 않는다**. 날씨, 랭킹, 상품 목록처럼 수 분의 지연이 허용되는 데이터에 잘 맞는다. Caffeine의 `refreshAfterWrite`가 이 방식이다.

### 사전 적재 (Warm-up) · 주기적 갱신

뜨거운 키 목록이 정해져 있다면 **만료를 기다리지 않고 스케줄러로 주기적으로 갱신**한다. 사용자 요청은 항상 캐시에서 읽는다. 배포 직후나 캐시 서버 재시작 후의 콜드 스타트도 미리 채워 둔다.

---

## 비슷한 문제와의 구분

| 문제 | 상황 | 대응 |
|---|---|---|
| **캐시 스탬피드** | 뜨거운 키 **하나**가 만료 → 동시 요청이 원본으로 | single-flight, 조기 갱신, stale-while-revalidate |
| **캐시 관통** (Penetration) | **존재하지 않는 키**로 요청 → 항상 미스 → 매번 원본 | **null(빈 값)도 짧게 캐싱**, 블룸 필터로 존재하지 않는 키 차단, 입력 검증 |
| **캐시 눈사태** (Avalanche) | **많은 키가 동시에** 만료 또는 **캐시 서버 다운** → 전체 트래픽이 원본으로 | TTL jitter, 캐시 다중화(복제 · 클러스터), 원본 앞 서킷 브레이커 · 레이트 리밋 |
| **핫 키** | 특정 키 하나에 요청이 집중돼 **캐시 노드 하나**가 과부하 | 로컬 캐시 추가(2단계 캐시), 키 복제 분산 |

---

## 선택 가이드

| 상황 | 추천 |
|---|---|
| 서버 한 대, 로컬 캐시 | Caffeine `LoadingCache` (자동 병합) + `refreshAfterWrite` |
| 여러 서버, 원본 호출이 비싸다 (유료 외부 API, 레이트 리밋) | 로컬 single-flight + Redis 분산 락 |
| 여러 서버, 약간 오래된 값 허용 | stale-while-revalidate 또는 XFetch |
| 뜨거운 키가 정해져 있다 | 스케줄러로 주기적 갱신 |
| 모든 경우 | TTL jitter, 원본 호출 타임아웃, 캐시 장애 시 폴백 |

효과는 **원본 호출 수와 미스 시 p99**로 확인한다. 부하 테스트에서 같은 키에 동시 요청을 보내고 원본 호출 횟수를 세면 된다 — WireMock의 호출 카운트를 쓰는 방법은 [외부 의존성 테스트](/dev/external-dependency-test)에 정리했다.

---

## Reference

- [Andrea Vattani et al. — Optimal Probabilistic Cache Stampede Prevention (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf)
- [Go — golang.org/x/sync/singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [Caffeine Wiki — Refresh](https://github.com/ben-manes/caffeine/wiki/Refresh)
- [Spring Framework Reference — Synchronized Caching (@Cacheable sync)](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html#cache-annotations-cacheable-synchronized)
- [RFC 5861 — HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
