---
title: "무중단 배포 전략 정리"
date: 2026-12-09
last_modified_at: 2026-12-09
categories: [infra, deploy]
tags: [study note, deployment, zero-downtime, rolling-update, blue-green, canary, graceful-shutdown]
toc: true
comments: true
---

## Summary

- 무중단 배포의 본질은 **"새 버전이 준비된 뒤에 트래픽을 보내고, 구 버전은 처리 중인 요청을 끝낸 뒤에 내린다"**는 것이다 — 배포 전략보다 **헬스 체크 · 트래픽 전환 · graceful shutdown**이 먼저다
- **롤링**은 인스턴스를 조금씩 교체한다(추가 자원 적음, 롤백 느림, 신구 버전 공존). **블루그린**은 새 환경을 통째로 띄우고 트래픽을 한 번에 전환한다(즉시 롤백, 자원 2배). **카나리**는 일부 트래픽만 새 버전으로 보내 지표를 보고 점진 확대한다(위험 최소, 구성 복잡)
- 구 버전 종료 시 **로드 밸런서에서 먼저 빼고(드레이닝) → 처리 중인 요청 완료 → 종료** 순서를 지켜야 한다. 순서가 어긋나면 배포 때마다 502가 난다
- 신구 버전이 공존하는 동안 **DB 스키마와 API는 양쪽 모두와 호환**되어야 한다 — 컬럼 변경은 **확장 → 이전 → 축소(expand-contract)** 단계로 나눈다
- 서버 주소가 바뀌는 환경(ECS · 컨테이너)에서는 **서비스 디스커버리**와 프록시의 **DNS 재해석**을 챙겨야 한다. SSE · WebSocket 같은 장기 연결은 클라이언트 재연결을 전제로 설계한다

---

## 배포 중 장애가 나는 이유

```text
구 버전 종료 ─────────────┐
                          ├─▶ 이 틈에 들어온 요청 → 502 / Connection refused
새 버전 기동 (30초) ───────┘
```

| 원인 | 결과 |
|---|---|
| 새 버전이 **기동 중인데** 트래픽을 받음 | 커넥션 풀 · 캐시 준비 전 요청 실패 |
| 구 버전을 **처리 중인 요청이 있는데** 종료 | 진행 중이던 요청이 끊김 |
| 로드 밸런서가 **종료된 인스턴스로 계속** 보냄 | 헬스 체크 주기 동안 502 |
| 신구 버전이 **호환되지 않음** | 새 버전이 추가한 컬럼을 구 버전이 모름, API 응답 형식 불일치 |

어떤 배포 전략을 쓰든 이 네 가지를 해결해야 무중단이 된다.

---

## 기본기 1 — 준비된 인스턴스에만 트래픽

### Liveness vs Readiness

| 프로브 | 질문 | 실패 시 |
|---|---|---|
| Liveness | 프로세스가 **살아 있는가** (데드락 등으로 멈추지 않았나) | 재시작 |
| Readiness | 지금 **트래픽을 받을 준비**가 되었는가 | 로드 밸런서에서 제외 (재시작 X) |

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true      # /actuator/health/liveness, /actuator/health/readiness
  health:
    readinessstate:
      enabled: true
```

Spring Boot는 애플리케이션이 완전히 기동(`ApplicationReadyEvent`)된 뒤에 readiness를 `ACCEPTING_TRAFFIC`으로 바꾼다. 로드 밸런서의 헬스 체크를 **readiness 엔드포인트**에 연결하면, 새 인스턴스는 준비된 뒤에만 트래픽을 받는다.

### 워밍업

JVM은 기동 직후 JIT 컴파일 전이라 느리고, 커넥션 풀 · 캐시도 비어 있다. 기동 직후 트래픽이 몰리면 첫 요청들의 지연이 커진다. 커넥션 풀 최소 크기 설정, 캐시 사전 적재, 로드 밸런서의 **slow start**(새 인스턴스에 트래픽을 서서히 늘림)로 완화한다.

---

## 기본기 2 — Graceful Shutdown

```yaml
server:
  shutdown: graceful                       # 기본은 immediate
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s        # 처리 중인 요청을 기다리는 최대 시간
```

```text
SIGTERM 수신
  │
  ├─ 1. readiness → REFUSING_TRAFFIC (헬스 체크 실패 → LB가 제외)
  ├─ 2. 새 요청 수신 중단
  ├─ 3. 처리 중인 요청 완료까지 대기 (최대 30초)
  ├─ 4. 스레드 풀 · 커넥션 풀 · 컨슈머 정리 (@PreDestroy)
  └─ 5. 종료
```

### 로드 밸런서와의 순서 문제

```text
SIGTERM과 "LB에서 제외"는 동시에 시작되지만, LB가 이를 알아채는 데 시간이 걸린다
(헬스 체크 주기, 디스커버리 전파 지연)

  t=0   SIGTERM → 앱이 새 요청 거부 시작
  t=0~5 LB는 아직 모름 → 요청을 계속 보냄 → 502
```

그래서 종료 **전에 잠깐 기다리는 시간**을 둔다.

| 환경 | 설정 |
|---|---|
| Kubernetes | `preStop` 훅에서 `sleep 10` — 그동안 Endpoints에서 제거가 전파된다, `terminationGracePeriodSeconds`는 preStop + 요청 처리 시간보다 길게 |
| AWS ALB | 타깃 그룹 **deregistration delay**(연결 드레이닝) — 제외 후 기존 연결이 끝날 때까지 대기 |
| ECS | 컨테이너 `stopTimeout` — SIGTERM 후 SIGKILL까지의 시간 |

`kill -9`(SIGKILL)는 이 모든 과정을 건너뛴다. 배포 도구가 SIGTERM을 보내고 충분히 기다리는지 확인한다.

---

## 배포 전략

### 롤링 업데이트 (Rolling Update)

```text
시작:   [v1] [v1] [v1] [v1]
1단계:  [v2] [v1] [v1] [v1]    ← 하나씩(또는 일정 비율씩) 교체
2단계:  [v2] [v2] [v1] [v1]
3단계:  [v2] [v2] [v2] [v1]
완료:   [v2] [v2] [v2] [v2]
```

| 장점 | 단점 |
|---|---|
| 추가 자원이 거의 없다 | 배포 중 **신구 버전 공존** — 호환성 필수 |
| ECS · K8s의 기본 전략, 설정이 단순 | 롤백도 롤링이라 **느리다** |
| | 문제가 있는 버전이 점점 퍼진다 |

```yaml
# Kubernetes Deployment
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1          # 원하는 개수보다 최대 1개 더 띄울 수 있다
    maxUnavailable: 0    # 준비된 인스턴스 수가 줄지 않게
```

`maxUnavailable: 0`이면 새 인스턴스가 **readiness를 통과한 뒤에** 구 인스턴스를 내린다. ECS에서는 `minimumHealthyPercent: 100`, `maximumPercent: 200`이 같은 의미다.

### 블루그린 (Blue-Green)

```text
                 ┌──▶ [Blue v1] [v1] [v1]   ← 현재 운영
로드 밸런서 ──────┤
                 └ ─ ▶ [Green v2] [v2] [v2]  ← 새 버전을 미리 띄우고 검증

전환: 트래픽을 Green으로 한 번에
롤백: 트래픽을 Blue로 다시 (Blue는 아직 살아 있다)
```

| 장점 | 단점 |
|---|---|
| **즉시 롤백** — 트래픽만 되돌리면 된다 | 전환 중 **자원이 2배** |
| 전환 전에 운영과 같은 환경에서 검증 가능 | DB는 하나를 공유 — 스키마 호환 필요 |
| 신구 버전이 같은 트래픽을 나눠 받지 않는다 | 전환 순간 Green의 캐시 · 커넥션이 차갑다 |

AWS CodeDeploy의 ECS 블루그린, ALB 리스너 규칙 전환, K8s Service 셀렉터 변경 등으로 구현한다.

### 카나리 (Canary)

```text
1단계:  v1 ████████████████████ 95%     v2 █ 5%     → 에러율 · 지연 비교
2단계:  v1 ████████████████ 75%         v2 █████ 25%
3단계:  v1 ████████ 50%                 v2 ████████ 50%
완료:   v2 ████████████████████ 100%
이상 감지 시 → v2 0%로 즉시 되돌림
```

광산의 카나리아처럼 **일부 사용자만 먼저 새 버전에 노출**해 문제를 조기에 발견한다.

| 장점 | 단점 |
|---|---|
| 문제가 있어도 **영향 범위가 작다** | 트래픽 비율 제어 인프라 필요 (가중치 라우팅, 서비스 메시) |
| **실제 운영 트래픽**으로 검증 | 버전별 지표를 비교할 관측 체계 필요 |
| 지표 기반 **자동 승격 · 롤백** 가능 | 배포 시간이 길다, 신구 공존 |

| 비교 | 롤링 | 블루그린 | 카나리 |
|---|---|---|---|
| 추가 자원 | 적음 | 2배 (전환 동안) | 적음 ~ 중간 |
| 롤백 속도 | 느림 | **즉시** | 빠름 (비율만 되돌림) |
| 신구 버전 공존 | O | 거의 X | O |
| 위험 노출 | 점진적으로 전체 | 전환 순간 전체 | **일부만** |
| 구성 복잡도 | 낮음 | 중간 | 높음 |

---

## 신구 버전 공존 — 호환성

롤링과 카나리는 물론 블루그린도 **DB는 공유**하므로, 배포 중에는 v1과 v2가 같은 스키마를 동시에 쓴다.

### DB 스키마: expand-contract

`user.name` 컬럼을 `nickname`으로 바꾸는 경우, 한 번에 바꾸면 v1이 즉시 깨진다.

| 단계 | 스키마 | 애플리케이션 |
|---|---|---|
| 1. 확장 (expand) | `nickname` 컬럼 **추가** (nullable) | — |
| 2. 이중 쓰기 배포 | | v2: `name`, `nickname` **둘 다 쓰고**, `name`에서 읽음 |
| 3. 데이터 이전 | 기존 행의 `name` → `nickname` 복사 (배치) | |
| 4. 읽기 전환 배포 | | v3: `nickname`에서 읽음, 둘 다 씀 |
| 5. 쓰기 정리 배포 | | v4: `nickname`만 씀 |
| 6. 축소 (contract) | `name` 컬럼 **삭제** | |

각 단계의 앱은 **바로 이전 버전과 같은 스키마에서 함께 동작**할 수 있다. 번거롭지만 어느 단계에서든 롤백할 수 있다.

| 안전한 변경 | 위험한 변경 |
|---|---|
| nullable 컬럼 추가, 테이블 추가, 인덱스 추가(온라인) | 컬럼 삭제 · 이름 변경 · 타입 변경, NOT NULL 추가 |

대형 테이블의 DDL은 락을 오래 잡을 수 있으므로 DB별 온라인 DDL 지원 여부를 확인한다.

### API · 메시지

- 응답에 필드 **추가**는 안전, 삭제 · 의미 변경은 버전을 올린다 — [REST API 설계](/dev/rest-api-design) 참고
- 메시지 스키마도 마찬가지 — 새 컨슈머는 구 메시지를, 구 컨슈머는 새 메시지를 처리할 수 있어야 한다 (모르는 필드 무시)

---

## 서버 주소가 바뀌는 환경

ECS · K8s에서 새 태스크(Pod)는 **새 IP**를 받는다. 로드 밸런서가 자동으로 타깃을 관리하면 문제없지만, Nginx를 직접 앞에 둘 때는 함정이 있다.

```nginx
upstream app {
    server app.internal:8080;   # Nginx는 시작(reload) 시점에 한 번만 DNS를 해석해 IP를 고정한다
}
```

```text
배포 → 새 태스크 IP 10.0.1.25 / 구 태스크 10.0.1.12 종료
Nginx는 여전히 10.0.1.12로 프록시 → 502
```

| 해결 | 방법 |
|---|---|
| 런타임 DNS 재해석 | `resolver` + 변수로 `proxy_pass` (요청마다 TTL 기준 재해석), Nginx Plus의 `resolve` |
| 주소 변경 감지 후 reload | 서비스 디스커버리(AWS Cloud Map 등)를 감시하는 스크립트가 upstream을 갱신하고 `nginx -s reload` |
| 관리형 로드 밸런서 | ALB 타깃 그룹이 태스크 등록 · 해제를 자동 처리 |
| Kubernetes Service | ClusterIP가 **고정된 가상 IP**를 제공 — Pod IP 변경과 무관 |

`nginx -s reload`는 **graceful**하다. 새 워커가 새 설정으로 시작하고, 구 워커는 기존 연결을 끝낼 때까지 유지된다.

---

## 장기 연결 (SSE, WebSocket)

요청-응답은 몇 초면 끝나지만, SSE · WebSocket 연결은 몇 시간씩 유지된다. graceful shutdown이 이 연결들이 끝나기를 기다릴 수는 없다.

| 대응 | 설명 |
|---|---|
| 클라이언트 재연결 전제 | SSE `EventSource`는 자동 재연결, WebSocket은 재연결 로직 구현 |
| 놓친 이벤트 보완 | `Last-Event-ID`, 미읽음 조회로 끊긴 동안의 이벤트 전달 |
| 재연결 폭주 방지 | 서버가 연결을 끊을 때 재연결 지연에 jitter |
| 드레이닝 시간 | 연결을 끊기 전 마지막 이벤트를 전달할 시간 확보 |

다중 서버 환경의 SSE는 [Redis Pub/Sub과 다중 서버 SSE](/dev/redis-pubsub-sse)에 정리했다.

---

## 롤백 준비

| 항목 | 내용 |
|---|---|
| 롤백 기준 | 에러율, p99 지연, 핵심 비즈니스 지표가 임계를 넘으면 — 배포 전에 정해 둔다 |
| 롤백 방법 | 이전 이미지 태그로 재배포 (이미지는 불변 태그로 관리 — `latest` 금지) |
| DB | 스키마 변경을 expand-contract로 하면 앱만 되돌려도 된다 |
| 기능 플래그 | 코드는 배포하되 기능은 끈 상태로 — 배포와 릴리스를 분리 |
| 관측 | 배포 시점을 대시보드에 표시해 지표 변화와 대조 |

---

## 정리 — 무중단 배포 체크리스트

```text
□ readiness 헬스 체크 — 준비된 인스턴스에만 트래픽
□ graceful shutdown — server.shutdown=graceful, 처리 중 요청 완료 대기
□ LB 제외 → 대기 → 종료 순서 (preStop sleep, deregistration delay)
□ maxUnavailable 0 (또는 minimumHealthyPercent 100)
□ DB 스키마 · API · 메시지가 신구 버전 모두와 호환 (expand-contract)
□ 주소가 바뀌는 환경에서 프록시의 DNS 재해석 · 디스커버리
□ 장기 연결은 클라이언트 재연결 + 놓친 이벤트 보완
□ 불변 이미지 태그, 롤백 기준과 절차를 배포 전에 정의
```

---

## Reference

- [Martin Fowler — BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)
- [Danilo Sato — CanaryRelease](https://martinfowler.com/bliki/CanaryRelease.html)
- [Martin Fowler — ParallelChange (expand-contract)](https://martinfowler.com/bliki/ParallelChange.html)
- [Kubernetes Docs — Deployments (Rolling Update)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Docs — Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Spring Boot Reference — Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)
- [AWS Docs — Amazon ECS deployment types](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-types.html)
- [NGINX Docs — Controlling NGINX Processes at Runtime](https://nginx.org/en/docs/control.html)
