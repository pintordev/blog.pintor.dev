---
title: "API 응답 지연 진단 순서 정리"
date: 2026-11-23
last_modified_at: 2026-11-23
categories: [infra, monitoring]
tags: [study note, troubleshooting, latency, logging, thread-dump, slow-query, tracing]
toc: true
comments: true
---

## Summary

- 지연 장애는 **범위 → 규모 → 위치 → 원인** 순서로 좁힌다. 무엇이, 언제부터, 얼마나, 어디서 느린지 확인하기 전에 원인을 추측하지 않는다
- 첫 질문은 "**최근에 무엇이 바뀌었나**"다 — 배포, 설정 변경, 트래픽 패턴, 데이터 증가, 외부 의존성 변화가 대부분의 원인이다
- 로그는 **액세스 로그(응답 시간 · 상태 코드) → 애플리케이션 로그(구간별 시간 · 예외) → 슬로우 쿼리 로그 → 외부 호출 로그** 순으로 본다. 요청 ID로 서로 연결할 수 있어야 한다
- 지표는 **자원 포화**(스레드 풀 · 커넥션 풀 대기, GC, CPU 스로틀링)를 본다. 분산 추적은 느린 요청의 **구간별 시간**을 한눈에 보여준다
- **평균은 정상인데 p99만 튀는** 간헐적 지연은 GC pause, 풀 고갈, 캐시 스탬피드, 특정 쿼리의 플랜 변경, CPU 스로틀링을 의심하고, 스레드 덤프 · JFR · 트레이스로 검증한다

---

## 진단의 원칙

| 원칙 | 이유 |
|---|---|
| 추측보다 측정 | "DB 문제일 거야"로 시작하면 확증 편향에 빠진다 |
| 완화 먼저, 원인은 그다음 | 사용자 영향이 크면 롤백 · 스케일 아웃으로 출혈부터 막는다 |
| 한 번에 하나씩 바꾼다 | 여러 개를 동시에 바꾸면 무엇이 효과였는지 모른다 |
| 타임라인을 기록한다 | 사후 분석(포스트모템)의 재료, 원인과 증상의 선후 관계 판단 |

---

## 1단계: 범위 확인

| 질문 | 확인 방법 | 의미 |
|---|---|---|
| **어떤** 엔드포인트가 느린가? | 엔드포인트별 p95/p99 대시보드 | 특정 API만 → 그 API의 의존성 / 전부 → 공통 자원 (DB, 풀, 인프라) |
| **언제부터** 느린가? | 지연 그래프의 시작 시점 | 배포 · 설정 변경 · 배치 작업 시각과 대조 |
| **모든** 인스턴스에서 느린가? | 인스턴스별 지표 | 일부만 → 특정 노드 문제 (노이지 네이버, 디스크, GC) / 전부 → 공통 원인 |
| **모든** 사용자가 느린가? | 사용자 · 테넌트 · 파라미터별 분석 | 특정 사용자만 → 데이터 양 · 특정 조건 쿼리 |
| **최근에 무엇이 바뀌었나?** | 배포 이력, 설정 변경, 트래픽 그래프 | 시작 시점과 겹치는 변경이 1순위 용의자 |

"모든 API가 느리다"와 "주문 조회 API만 느리다"는 완전히 다른 방향의 진단으로 이어진다. 범위를 좁히는 것만으로 용의자의 절반 이상이 사라진다.

---

## 2단계: 규모 확인

- **p50 / p95 / p99**와 에러율을 본다. p50까지 오르면 전반적인 문제, p99만 오르면 간헐적 문제다
- **처리량 변화**를 본다. 트래픽이 늘어서 느려진 것인가, 트래픽은 그대로인데 느려진 것인가
- **에러율**과 함께 본다. 타임아웃 에러가 같이 오르면 어딘가에서 대기 중이다

평균만 보면 간헐적 문제를 놓친다 — [성능 지표 정리](/infra/performance-metrics) 참고.

---

## 3단계: 로그 — 어느 로그를 먼저 볼 것인가

### ① 액세스 로그

```text
2026-11-23T10:15:32.123 GET /api/orders/123 200 2843ms reqId=a1b2c3 userId=42
```

요청 단위로 **엔드포인트, 상태 코드, 응답 시간, 요청 ID**가 남는다. 느린 요청을 골라내고, 특정 파라미터 · 사용자에 몰려 있는지 본다.

### ② 애플리케이션 로그

```text
10:15:32.124 [reqId=a1b2c3] OrderService.getOrder start
10:15:32.130 [reqId=a1b2c3] OrderRepository.findById 6ms
10:15:34.950 [reqId=a1b2c3] DeliveryClient.getStatus 2820ms   ← 여기
10:15:34.966 [reqId=a1b2c3] OrderService.getOrder end
```

같은 요청 ID로 묶어 **구간별 시간**을 비교한다. 예외가 있으면 스택 트레이스를 확인한다. 요청 ID를 MDC에 넣어 모든 로그 줄에 찍히게 해야 이 분석이 가능하다.

### ③ 슬로우 쿼리 로그

```sql
-- MySQL
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.5;

-- PostgreSQL
-- postgresql.conf: log_min_duration_statement = 500
SELECT query, calls, mean_exec_time, max_exec_time
FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;
```

느린 쿼리를 찾으면 `EXPLAIN ANALYZE`로 실행 계획을 확인한다 — 풀 스캔인가, 인덱스를 타는가, 예상 행 수와 실제 행 수가 크게 다른가.

### ④ 외부 호출 로그

외부 API 호출의 **응답 시간, 타임아웃, 재시도 횟수**를 본다. 재시도가 많으면 원래 1초짜리 호출이 3번 재시도로 3초 이상이 된다.

로그 레벨은 운영에서 INFO를 유지하고, 장애 시 **특정 패키지만 임시로 DEBUG**로 올린다(Actuator `/loggers`). 로그 체계 전반은 [로깅과 모니터링](/infra/logging-monitoring) 글에 정리했다.

---

## 4단계: 지표 — 어떤 자원이 포화되었나

| 순서 | 확인 대상 | 포화 신호 | 의심 원인 |
|---|---|---|---|
| 1 | 스레드 풀 | `tomcat.threads.busy`가 max에 붙음, 큐 증가 | 다운스트림이 느려서 스레드가 묶임 |
| 2 | DB 커넥션 풀 | `hikaricp.connections.pending` > 0 지속, 타임아웃 | 느린 쿼리, 트랜잭션 안의 외부 호출, 커넥션 누수 |
| 3 | JVM / GC | GC pause 시간 증가, 힙 사용률이 GC 후에도 높음 | 메모리 누수, 대량 객체 생성, 힙 부족 |
| 4 | CPU | 사용률 100%, 컨테이너 **CPU 스로틀링** | 무거운 연산, 무한 루프, limit 부족 |
| 5 | DB 서버 | CPU, 락 대기, 디스크 I/O | 인덱스 없는 쿼리, 락 경합, 대량 배치 |
| 6 | 네트워크 / 외부 | 외부 호출 지연, DNS 시간 | 외부 장애, DNS 문제, 연결 수립 지연 |

스레드 풀 포화는 대부분 **결과**다. "스레드가 부족하다"가 아니라 "**스레드가 무엇을 기다리느라 묶여 있는가**"를 찾아야 한다. 이때 스레드 덤프가 결정적이다.

---

## 5단계: 위치 특정 — 도구

### 분산 추적

```text
GET /api/orders/123  ──────────────────────────────────── 2843ms
 ├─ OrderController.getOrder  ──────────────────────────── 2840ms
 │   ├─ SELECT orders ... ▏ 6ms
 │   ├─ SELECT order_items ... ▏ 8ms
 │   └─ HTTP GET delivery-service/status ─────────────── 2820ms  ← 병목
```

OpenTelemetry · Zipkin · APM은 요청 하나가 거친 구간을 트리로 보여준다. 로그를 일일이 대조하지 않아도 **어느 구간이 느린지** 바로 보인다. 서비스 간 호출에는 `traceparent` 헤더로 트레이스 ID가 전파된다.

### 스레드 덤프

```bash
jstack <pid> > dump1.txt; sleep 5; jstack <pid> > dump2.txt; sleep 5; jstack <pid> > dump3.txt
```

```text
"http-nio-8080-exec-37" #85 daemon prio=5 WAITING
   java.lang.Thread.State: TIMED_WAITING (parking)
    at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:181)   ← 커넥션 대기
```

| 많이 보이는 상태 / 위치 | 의미 |
|---|---|
| `HikariPool.getConnection`에서 대기 | 커넥션 풀 고갈 |
| `SocketInputStream.read` | 외부 응답 대기 (DB 또는 HTTP) |
| `BLOCKED` + 같은 락 객체 | `synchronized` 락 경합 |
| 대부분 `RUNNABLE` + 같은 연산 코드 | CPU 바운드 — 무거운 연산 |

**한 번이 아니라 수 초 간격으로 여러 번** 뜬다. 같은 위치에 계속 머무는 스레드가 진짜 병목이다.

### 그 밖의 도구

| 도구 | 용도 |
|---|---|
| JFR (Java Flight Recorder) | 낮은 오버헤드로 운영 중 CPU · 할당 · 락 · I/O 프로파일링 |
| GC 로그 (`-Xlog:gc*`) | GC 빈도와 pause 시간 |
| `EXPLAIN ANALYZE` | 쿼리 실행 계획과 실제 시간 |
| `dig`, `curl -w` | DNS 해석 시간, 연결 · TLS · 첫 바이트까지 시간 분리 |

```bash
curl -o /dev/null -s -w 'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://api.example.com/health
```

---

## 간헐적 p99 지연 — 가설과 검증

평균은 정상인데 p99만 간헐적으로 튀는 경우가 가장 어렵다. 다음 가설을 순서대로 검증한다.

| 가설 | 메커니즘 | 검증 |
|---|---|---|
| GC 일시 정지 | Stop-the-world 동안 모든 요청이 멈춘다 | GC 로그의 pause 시간과 p99 급증 시각 대조 |
| 풀 고갈 | 순간적인 몰림으로 스레드 · 커넥션 대기 | `pending` 지표, 스레드 덤프 |
| 캐시 스탬피드 | 인기 키 만료 순간 요청이 한꺼번에 DB · 외부 API로 | 캐시 미스율 급증 시각, 만료 주기와 지연 주기 대조 |
| 쿼리 플랜 변경 / 락 대기 | 통계 변화로 플랜이 바뀌거나 배치 작업과 락 경합 | 슬로우 쿼리 로그, 락 대기 지표, 배치 스케줄 대조 |
| 외부 의존성 꼬리 지연 | 외부 API의 p99 자체가 높다 | 외부 호출 구간의 트레이스 분포 |
| CPU 스로틀링 | 컨테이너가 CPU limit을 넘으면 주기 단위로 멈춘다 | `container_cpu_cfs_throttled_seconds_total` |
| 노이지 네이버 | 같은 호스트의 다른 워크로드가 자원 점유 | 특정 인스턴스에만 발생하는지 확인 |
| DNS | DNS 응답 지연, JVM DNS 캐시 설정 | `dig`로 해석 시간 측정 |

재현이 어려우면 **p99 알림이 울린 시점의 트레이스 샘플링 비율을 높이고**, 인스턴스별로 나눠 본다. 특정 인스턴스에만 몰리면 해당 노드 문제, 고르게 퍼지면 공통 원인이다.

---

## 6단계: 완화와 근본 수정

| 구분 | 조치 | 예시 |
|---|---|---|
| 즉시 완화 | 롤백 | 최근 배포가 원인이면 가장 빠르다 |
| | 스케일 아웃 | 트래픽 증가가 원인일 때 |
| | 타임아웃 단축 · 서킷 브레이커 | 느린 외부 의존성이 전체를 끌어내리지 않게 |
| | 기능 차단 (feature flag) | 문제 기능만 끈다 |
| 근본 수정 | 쿼리 튜닝 · 인덱스 추가 | `EXPLAIN` 기반 |
| | 트랜잭션 범위 축소 | 트랜잭션 안의 외부 호출 제거 → 커넥션 점유 시간 단축 |
| | 캐시 · 스탬피드 방지 | single-flight, 만료 시각 분산 |
| | 풀 분리 (벌크헤드) | 느린 의존성 전용 스레드 풀 |

수정 후에는 **같은 지표로 효과를 확인**하고, 같은 문제를 더 빨리 감지할 수 있도록 **알림과 대시보드를 보강**한다. 이 과정을 포스트모템으로 남긴다.

---

## 정리 — 진단 순서 체크리스트

```text
1. 범위    어떤 API? 언제부터? 모든 인스턴스? 최근 변경은?
2. 규모    p50/p95/p99, 처리량, 에러율
3. 로그    액세스 로그 → 애플리케이션 로그(요청 ID) → 슬로우 쿼리 → 외부 호출
4. 지표    스레드 풀 → 커넥션 풀 → GC → CPU(스로틀링) → DB → 외부
5. 위치    분산 추적, 스레드 덤프(여러 번), JFR
6. 조치    완화(롤백 · 스케일 · 타임아웃) → 근본 수정 → 재측정 → 알림 보강
```

---

## Reference

- [Brendan Gregg — The USE Method](https://www.brendangregg.com/usemethod.html)
- [Google SRE Book — Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Oracle — Java Flight Recorder](https://docs.oracle.com/en/java/javase/21/jfapi/)
- [PostgreSQL Docs — pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [MySQL Docs — The Slow Query Log](https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html)
- [OpenTelemetry Docs — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)
