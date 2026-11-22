---
title: "성능 지표 정리"
date: 2026-11-22
last_modified_at: 2026-11-22
categories: [infra, monitoring]
tags: [study note, performance, latency, throughput, percentile, slo, load-testing]
toc: true
comments: true
---

## Summary

- 성능은 **처리량(Throughput)**과 **지연 시간(Latency)** 두 축으로 본다. 둘은 리틀의 법칙(`L = λ × W`)으로 묶여 있고, 자원이 포화되기 시작하면 처리량은 멈추고 지연만 늘어난다
- 지연 시간은 **평균이 아니라 백분위수(p50/p95/p99)**로 본다. 평균은 소수의 매우 느린 요청(꼬리 지연)을 가린다. 요청 하나가 여러 호출로 이루어지면 꼬리 지연은 사용자 대부분이 겪는 문제가 된다
- 지표는 목적별 프레임워크로 고른다 — 서비스 관점은 **RED**(Rate, Errors, Duration), 자원 관점은 **USE**(Utilization, Saturation, Errors), 둘을 합친 것이 **4가지 골든 시그널**이다
- 무엇이 "느린지"는 **SLO**가 정한다. 목표 없이 최적화 지점을 정할 수 없다
- 최적화 지점은 부하를 단계적으로 올리며 **p95가 목표를 넘기 시작하는 지점**, 그때 **포화된 자원**으로 찾고, 같은 시나리오로 **재측정**해 효과를 검증한다

---

## 처리량과 지연 시간

| 지표 | 의미 | 단위 |
|---|---|---|
| 처리량 (Throughput) | 단위 시간당 처리한 요청 수 | RPS, TPS |
| 지연 시간 (Latency) | 요청 하나가 완료되기까지 걸린 시간 | ms |
| 동시성 (Concurrency) | 동시에 처리 중인 요청 수 | 개 |
| 에러율 | 전체 요청 중 실패 비율 | % |

**응답 시간(Response Time)**과 **지연 시간(Latency)**을 엄밀히 구분하기도 한다. 지연 시간은 요청이 처리되기를 **기다린** 시간, 응답 시간은 대기 + 처리 + 네트워크까지 클라이언트가 체감하는 전체 시간이다. 실무에서는 대부분 응답 시간을 latency라고 부른다.

### 리틀의 법칙

```text
L = λ × W
동시 요청 수 = 처리량 × 평균 응답 시간
```

| 상황 | 처리량 λ | 응답 시간 W | 필요한 동시성 L |
|---|---|---|---|
| 평상시 | 200 RPS | 0.1s | 20 |
| DB가 느려짐 | 200 RPS | 0.5s | 100 |

동시성 한도(스레드 풀, 커넥션 풀)가 50이라면 두 번째 상황에서는 200 RPS를 낼 수 없다. **응답 시간 증가가 처리량 하락으로 이어지는** 연결 고리다. 스레드 풀 크기와의 관계는 [스레드 풀 크기 산정](/dev/thread-pool-sizing)에 정리했다.

### 부하에 따른 변화

```text
처리량                                  지연 시간
  ▲        ┌──────────── 포화           ▲                    │
  │       /                             │                   /
  │      /                              │                  /
  │     /                               │       ──────────╯
  │    /                                │──────╯
  └──────────────────▶ 부하             └──────────────────▶ 부하
         ↑ 임계점                                ↑ 임계점
```

부하가 낮을 때는 부하를 올리면 처리량이 비례해서 오르고 지연은 거의 일정하다. **어떤 자원이 포화되는 순간**부터 처리량은 더 오르지 않고, 남는 요청은 큐에서 기다리므로 지연만 급격히 늘어난다. 이 꺾이는 지점이 시스템의 **실제 용량**이다.

---

## 평균이 아니라 백분위수

### 평균의 함정

```text
요청 100건의 응답 시간
- 95건: 50ms
- 5건 : 3,000ms (GC pause, 커넥션 대기)

평균 = (95 × 50 + 5 × 3000) / 100 = 197.5ms   ← "200ms면 괜찮네?"
p50  = 50ms
p95  = 50ms
p99  = 3,000ms                                  ← 100명 중 1명은 3초를 기다린다
```

평균은 "대부분은 매우 빠르고 일부는 매우 느린" 분포를 **존재하지 않는 중간값**으로 뭉개버린다. 대부분의 응답 시간 분포는 오른쪽으로 긴 꼬리를 가지므로 평균은 실제 경험을 잘 나타내지 못한다.

### 백분위수

| 지표 | 의미 | 용도 |
|---|---|---|
| p50 (중앙값) | 요청의 절반이 이보다 빠르다 | 일반적인 사용자 경험 |
| p95 | 95%가 이보다 빠르다 | 대부분의 사용자에 대한 SLO |
| p99 | 99%가 이보다 빠르다 | 꼬리 지연 — 타임아웃 · 장애 징후 |
| p99.9 | 999/1000이 이보다 빠르다 | 대규모 서비스, 핵심 경로 |
| max | 가장 느린 요청 | 이상치 (노이즈가 크다) |

### 꼬리 지연이 중요한 이유

**1. 팬아웃에서 증폭된다.** 요청 하나가 내부 서비스 여러 개를 호출하고 모두 기다려야 한다면,

```text
각 서비스의 p99 = 1초 (1% 확률로 느림)
요청 하나가 100개 서비스를 호출 → 하나라도 느릴 확률 = 1 - 0.99^100 ≈ 63%
```

개별 서비스에서는 1%의 문제가 사용자 요청 기준으로는 63%의 문제가 된다.

**2. 가장 활발한 사용자가 겪는다.** 요청을 많이 보내는 사용자일수록 느린 요청을 만날 확률이 높다. 데이터가 많은 VIP 고객의 요청이 더 느린 경우도 많다.

**3. 장애의 전조다.** 풀 고갈, GC, 락 경합은 평균보다 p99에 먼저 나타난다.

### 백분위수 집계 시 주의

백분위수는 **평균을 낼 수 없다**. 서버 A의 p99와 서버 B의 p99를 평균해도 전체의 p99가 아니다. 전체 백분위수가 필요하면 **히스토그램**(구간별 개수)을 모아서 계산해야 한다. Micrometer는 `publishPercentileHistogram`으로 히스토그램 버킷을 내보내고, Prometheus는 `histogram_quantile()`로 집계한다.

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms, 300ms, 1s
```

```promql
histogram_quantile(0.99,
  sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m])))
```

---

## 무엇을 볼 것인가 — 지표 프레임워크

### RED — 서비스(요청) 관점

| 지표 | 의미 | 예시 |
|---|---|---|
| **R**ate | 초당 요청 수 | `http_server_requests` count rate |
| **E**rrors | 실패 요청 수 · 비율 | 5xx 비율 |
| **D**uration | 응답 시간 분포 | p50 / p95 / p99 |

API 서버, 마이크로서비스처럼 **요청을 처리하는 것**에 적용한다. "사용자가 지금 괜찮은가"에 답한다.

### USE — 자원 관점

| 지표 | 의미 | 예시 |
|---|---|---|
| **U**tilization | 자원이 바쁜 시간 비율 | CPU 사용률, 커넥션 풀 사용률 |
| **S**aturation | 처리하지 못하고 대기 중인 양 | 스레드 풀 큐 길이, 커넥션 대기 수, CPU run queue |
| **E**rrors | 자원 수준의 오류 | 커넥션 획득 타임아웃, 디스크 오류 |

CPU, 메모리, 디스크, 스레드 풀, 커넥션 풀처럼 **자원**에 적용한다. "병목이 어디인가"에 답한다. 사용률(U)보다 **포화도(S)**가 더 직접적인 신호다 — 사용률 100%여도 대기가 없으면 문제가 아니고, 사용률 70%여도 대기가 쌓이면 문제다.

### 4가지 골든 시그널 (Google SRE)

| 시그널 | 대응 |
|---|---|
| Latency | RED의 Duration (성공 · 실패를 **구분해서** — 빠르게 실패하는 요청이 평균을 낮추는 착시 방지) |
| Traffic | RED의 Rate |
| Errors | RED의 Errors |
| Saturation | USE의 Saturation |

### 백엔드 서버의 지표 예시

| 계층 | 지표 |
|---|---|
| 요청 | RPS, 에러율, p95/p99 (엔드포인트별) |
| 애플리케이션 | 스레드 풀 활성 수 · 큐 길이 · 거부 수, 캐시 히트율 |
| JVM | 힙 사용량, GC 횟수 · **일시 정지 시간**, 스레드 수 |
| DB | 커넥션 풀 사용률 · 대기 수, 쿼리 지연, 슬로우 쿼리 수, 락 대기 |
| 외부 의존성 | 호출 지연 · 에러율 · 타임아웃 수 (의존성별) |
| 인프라 | CPU, 메모리, 네트워크 I/O, 컨테이너 CPU 스로틀링 |

---

## SLI, SLO, SLA

| 용어 | 의미 | 예시 |
|---|---|---|
| SLI (Indicator) | 측정하는 지표 | "300ms 이내에 성공한 요청의 비율" |
| SLO (Objective) | 내부 목표 | "30일 동안 SLI ≥ 99.5%" |
| SLA (Agreement) | 고객과의 계약 (위반 시 보상) | "월 가용성 99.9% 미만 시 크레딧 지급" |

SLO가 있어야 "느리다"를 정의할 수 있다. 모든 API를 1ms라도 빠르게 만드는 것은 목표가 아니다. **SLO를 넘는 엔드포인트, 넘기 시작하는 부하 수준**이 최적화 대상이다.

**에러 버짓**: SLO 99.5%면 0.5%만큼 실패가 "허용"된다. 버짓이 남아 있으면 기능 출시에, 소진되면 안정화에 집중하는 의사결정 기준이 된다.

---

## 최적화 지점을 찾는 과정

### 1. 목표 정의

"주문 API p95 300ms 이하, 에러율 0.1% 이하, 목표 처리량 500 RPS"처럼 **숫자로** 정한다.

### 2. 단계적 부하 테스트

```javascript
// k6 — 단계적으로 부하를 올리며 임계점을 찾는다
import http from 'k6/http';

export const options = {
  stages: [
    { duration: '2m', target: 50 },
    { duration: '2m', target: 100 },
    { duration: '2m', target: 200 },
    { duration: '2m', target: 400 },
  ],
  thresholds: {
    http_req_duration: ['p(95)<300', 'p(99)<1000'],
    http_req_failed: ['rate<0.001'],
  },
};

export default function () {
  http.get('https://staging.example.com/api/orders?page=0');
}
```

| 부하 유형 | 목적 |
|---|---|
| 부하 테스트 (Load) | 예상 트래픽에서 목표를 만족하는가 |
| 스트레스 테스트 (Stress) | 어디서 무너지는가 — 임계점 찾기 |
| 스파이크 테스트 (Spike) | 갑작스러운 급증에 버티는가 |
| 내구성 테스트 (Soak) | 장시간 유지 시 메모리 누수 · 커넥션 누수는 없는가 |

### 3. 임계점과 포화 자원 찾기

- **p95가 목표를 넘기 시작하는 부하**, **에러율이 오르기 시작하는 부하**를 기록한다
- 그 시점에 **포화된 자원**(USE)을 찾는다 — CPU 100%? 커넥션 대기? 스레드 풀 큐? GC 시간?
- 분산 추적으로 느린 요청의 **구간별 시간**을 비교한다 (DB 쿼리인지, 외부 API인지)

### 4. 조정 후 같은 조건으로 재측정

| 측정 항목 | 변경 전 | 변경 후 |
|---|---|---|
| 임계 처리량 | 180 RPS | 420 RPS |
| 200 RPS 시 p95 | 850ms | 120ms |
| 병목 자원 | 커넥션 풀 대기 | CPU |

변경은 **한 번에 하나씩**, 측정은 **같은 시나리오 · 같은 데이터 · 같은 환경**에서 해야 효과를 비교할 수 있다. 병목 하나를 없애면 다음 병목이 드러나는 것이 정상이다.

---

## Reference

- [Google SRE Book — Monitoring Distributed Systems (Four Golden Signals)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE Book — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)
- [Tom Wilkie — The RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
- [Jeffrey Dean, Luiz André Barroso — The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
- [Micrometer Docs — Histograms and Percentiles](https://docs.micrometer.io/micrometer/reference/concepts/histogram-quantiles.html)
- [k6 Docs — Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
