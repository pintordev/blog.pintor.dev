---
title: "Docker 네트워크와 컨테이너 통신 정리"
date: 2026-11-28
last_modified_at: 2026-11-28
categories: [infra, container]
tags: [study note, docker, network, dns, docker-compose, timeout, troubleshooting]
toc: true
comments: true
---

## Summary

- 컨테이너는 **자기만의 네트워크 네임스페이스**를 가진다 — 컨테이너 안의 `localhost`는 호스트가 아니라 **그 컨테이너 자신**이다. "로컬에선 되는데 컨테이너에선 안 된다"의 가장 흔한 원인이다
- 기본 **bridge** 네트워크는 컨테이너에 사설 IP를 주고 NAT로 외부와 통신한다. 외부에서 들어오려면 **포트 매핑(`-p`)**이 필요하고, 앱은 `127.0.0.1`이 아니라 **`0.0.0.0`**에 바인딩해야 한다
- **사용자 정의 네트워크**(Compose 기본)에서는 Docker 내장 DNS가 **서비스 이름을 IP로 해석**한다 — 컨테이너끼리는 `db:5432`처럼 이름으로 통신한다
- 컨테이너에서 외부 호출이 실패하면 **계층별로** 좁힌다: 컨테이너 안에서 재현 → DNS → 라우팅 · 방화벽(보안 그룹 egress, NAT) → 프록시 → TLS(CA 인증서) → 타임아웃 설정
- **connect timeout**은 TCP 연결 수립 실패(방화벽 · 라우팅), **read timeout**은 연결 후 응답 지연(상대 서버 처리)이다 — 어느 쪽인지가 원인을 가른다

---

## 네트워크 네임스페이스

[컨테이너와 Docker](/infra/container-vs-docker)에서 봤듯이 컨테이너는 리눅스 네임스페이스로 격리된 프로세스다. 그중 **네트워크 네임스페이스**는 다음을 독립적으로 가진다.

| 자원 | 의미 |
|---|---|
| 네트워크 인터페이스 | 컨테이너만의 `eth0`, `lo` |
| IP 주소 | 컨테이너만의 사설 IP |
| 라우팅 테이블 | 패킷을 어디로 보낼지 |
| 포트 공간 | 컨테이너 A와 B가 둘 다 8080을 써도 충돌하지 않는다 |
| `localhost` (`lo`) | **그 컨테이너 자신** |

### localhost의 함정

```yaml
# application.yml — 로컬 개발에서는 잘 되던 설정
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/app
```

로컬에서 앱을 직접 실행하면 `localhost`는 내 PC이고, 거기서 MySQL이 돌고 있다. 그런데 앱을 컨테이너로 띄우면 `localhost`는 **앱 컨테이너 자신**이다. 앱 컨테이너 안에는 MySQL이 없으므로 `Connection refused`가 난다.

| 접속 대상 | 컨테이너 안에서 쓸 주소 |
|---|---|
| 같은 네트워크의 다른 컨테이너 | **서비스 이름** (`mysql:3306`) |
| 호스트 머신에서 실행 중인 프로세스 | `host.docker.internal` (Docker Desktop, Linux는 `--add-host=host.docker.internal:host-gateway`) |
| 외부 인터넷 | 도메인 그대로 (NAT를 거쳐 나간다) |

---

## 네트워크 드라이버

| 드라이버 | 동작 | 용도 |
|---|---|---|
| `bridge` (기본) | 호스트 안의 가상 스위치에 연결, 사설 IP + NAT | 단일 호스트의 일반적인 컨테이너 |
| `host` | 네임스페이스 분리 없이 **호스트 네트워크를 그대로** 사용 | 포트 매핑 오버헤드 제거, 네트워크 도구 (Linux 전용) |
| `none` | 네트워크 없음 (`lo`만) | 완전 격리가 필요한 작업 |
| `overlay` | 여러 호스트에 걸친 가상 네트워크 | Swarm, 멀티 호스트 |

### bridge 네트워크의 구조

```text
                         호스트
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  ┌──────────────┐        ┌──────────────┐                │
│  │ app 컨테이너   │        │ db 컨테이너    │                │
│  │ eth0          │        │ eth0          │                │
│  │ 172.18.0.2    │        │ 172.18.0.3    │                │
│  └──────┬───────┘        └──────┬───────┘                │
│         │ veth                  │ veth                    │
│    ┌────┴───────────────────────┴────┐                    │
│    │  bridge (docker0 / br-xxxx)      │  172.18.0.1       │
│    └────────────────┬────────────────┘                    │
│                     │ NAT (iptables MASQUERADE)            │
│                ┌────┴────┐                                │
│                │  eth0   │ 호스트 IP                        │
└────────────────┴─────────┴────────────────────────────────┘
                      │
                   인터넷
```

- 컨테이너마다 **veth 쌍**(가상 랜선)이 만들어져 한쪽은 컨테이너의 `eth0`, 다른 쪽은 브리지에 연결된다
- 나가는 트래픽은 호스트 IP로 **NAT(SNAT)** 되어 나간다
- 들어오는 트래픽은 **포트 매핑(DNAT)**이 있어야 컨테이너까지 전달된다

---

## 포트 매핑

```bash
docker run -p 8080:8080 my-app          # 호스트 8080 → 컨테이너 8080 (모든 인터페이스)
docker run -p 127.0.0.1:8080:8080 my-app # 호스트의 localhost에서만 접근 가능
```

| 설정 | 의미 |
|---|---|
| `EXPOSE 8080` (Dockerfile) | "이 포트를 쓴다"는 **문서화**일 뿐 — 실제로 열지 않는다 |
| `-p 호스트:컨테이너` | 실제로 호스트 포트를 컨테이너로 연결 |

### 0.0.0.0에 바인딩해야 하는 이유

```text
앱이 127.0.0.1:8080에 바인딩    → 컨테이너의 lo에서만 수신
                                → 브리지를 통해 들어온 요청(eth0)은 받지 못한다
                                → 포트 매핑을 해도 "connection reset"

앱이 0.0.0.0:8080에 바인딩      → 모든 인터페이스에서 수신 → 정상
```

Spring Boot는 기본이 `0.0.0.0`이라 문제가 없지만, 개발 서버(Vite, Flask 등)는 기본값이 `127.0.0.1`인 경우가 많다.

---

## 컨테이너 간 통신과 내장 DNS

### 기본 bridge vs 사용자 정의 bridge

| 구분 | 기본 bridge (`docker0`) | 사용자 정의 bridge |
|---|---|---|
| 이름으로 통신 | X — IP로만 (`--link`는 레거시) | **O — 내장 DNS가 컨테이너 · 서비스 이름 해석** |
| 격리 | 모든 컨테이너가 한 네트워크 | 네트워크별로 격리 |
| 권장 | X | O |

Docker Compose는 프로젝트마다 **사용자 정의 네트워크를 자동으로 만든다**.

```yaml
services:
  app:
    image: my-app
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app   # 서비스 이름으로 접근
      SPRING_DATA_REDIS_HOST: redis
    depends_on:
      mysql:
        condition: service_healthy

  mysql:
    image: mysql:8.0
    # ports를 열지 않아도 같은 네트워크의 app은 접근 가능
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine
```

```text
app 컨테이너 → "mysql" 조회 → Docker 내장 DNS (127.0.0.11) → 172.18.0.3
```

- 컨테이너끼리는 **컨테이너 포트**로 통신한다 (`mysql:3306`). 호스트 포트 매핑과 무관하다
- DB에 `ports`를 열지 않으면 **외부에서는 접근 불가, 내부에서만 접근 가능** — 보안상 더 낫다
- `depends_on`은 시작 **순서**만 보장한다. DB가 "준비 완료"인지는 `condition: service_healthy` + `healthcheck`로 확인한다

---

## 컨테이너에서 외부 호출이 실패할 때

로컬에서는 외부 API 호출이 되는데, 컨테이너로 배포하자 타임아웃이 난다면 **계층별로** 좁힌다.

### 1. 컨테이너 안에서 재현

```bash
docker exec -it app sh
curl -v --max-time 5 https://api.external.com/health
```

호스트에서 되는지가 아니라 **컨테이너 안에서** 되는지를 봐야 한다. 경량 이미지에 `curl`이 없으면 `wget`이나 디버그용 컨테이너를 같은 네트워크에 붙인다(`docker run --rm -it --network container:app nicolaka/netshoot`).

### 2. DNS

```bash
nslookup api.external.com
dig api.external.com
cat /etc/resolv.conf
```

| 증상 | 원인 |
|---|---|
| 이름 해석 실패 | 컨테이너의 DNS 서버 설정, 사내 DNS만 해석 가능한 도메인 |
| 해석은 되는데 느림 | DNS 서버 응답 지연 — `curl -w '%{time_namelookup}'`로 측정 |
| 엉뚱한 IP | `/etc/hosts`, 사내 DNS의 split-horizon |

### 3. 네트워크 경로 — 클라우드에서 가장 흔한 원인

| 점검 대상 | 증상 |
|---|---|
| 보안 그룹 **egress** 규칙 | 443 아웃바운드가 막혀 있으면 connect timeout |
| **프라이빗 서브넷 + NAT 게이트웨이 없음** | 인터넷으로 나갈 경로가 없다 — connect timeout |
| ECS `awsvpc` 모드 태스크에 퍼블릭 IP 없음 | 퍼블릭 서브넷이어도 퍼블릭 IP가 없으면 나갈 수 없다 |
| 상대 서버의 IP 화이트리스트 | NAT 게이트웨이의 고정 IP를 등록해야 한다 |
| NACL | 응답 포트(임시 포트 범위)가 막힘 |

```bash
nc -zv api.external.com 443   # TCP 연결 자체가 되는가
```

### 4. 프록시

사내망이라면 외부 호출이 프록시를 거쳐야 할 수 있다. 호스트에는 설정되어 있지만 컨테이너에는 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` 환경 변수가 없는 경우가 있다. JVM은 이 환경 변수를 자동으로 읽지 않으므로 `-Dhttps.proxyHost` 등을 따로 지정해야 한다.

### 5. TLS

```text
javax.net.ssl.SSLHandshakeException: PKIX path building failed
```

경량 베이스 이미지에 **CA 인증서 번들이 없거나**, 사내 프록시가 자체 인증서로 TLS를 가로채는 경우다. `ca-certificates` 패키지 설치, 사내 루트 인증서를 JVM truststore에 추가한다.

```bash
openssl s_client -connect api.external.com:443 -servername api.external.com
```

### 6. 타임아웃 설정

| 타임아웃 | 의미 | 발생 상황 |
|---|---|---|
| **connect timeout** | TCP 연결(3-way handshake) 수립까지 대기 | 방화벽 · 라우팅 · NAT 문제, 상대 서버 다운 — 패킷이 **도달하지 못함** |
| **read (socket) timeout** | 연결 후 응답 데이터를 기다리는 시간 | 상대 서버 처리 지연 — 연결은 됐다 |
| 커넥션 풀 획득 timeout | 풀에서 커넥션을 얻기까지 | 풀 고갈 |

connect timeout이 나면 **네트워크 경로**를, read timeout이 나면 **상대 서버나 요청 내용**을 의심한다. 타임아웃을 설정하지 않으면 기본값이 무한대인 클라이언트도 있어, 외부 장애 시 스레드가 영원히 묶인다.

```java
@Bean
RestClient externalClient() {
    HttpComponentsClientHttpRequestFactory factory = new HttpComponentsClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofSeconds(2));
    factory.setReadTimeout(Duration.ofSeconds(5));
    return RestClient.builder()
            .baseUrl("https://api.external.com")
            .requestFactory(factory)
            .build();
}
```

---

## 정리 — 체크리스트

```text
컨테이너 → 다른 컨테이너
  □ localhost가 아니라 서비스 이름을 쓰는가
  □ 같은 사용자 정의 네트워크에 있는가
  □ 컨테이너 포트(호스트 포트 X)로 접근하는가
  □ 대상이 준비 완료(healthcheck) 상태인가

외부 → 컨테이너
  □ -p로 포트를 매핑했는가
  □ 앱이 0.0.0.0에 바인딩했는가
  □ 보안 그룹 ingress가 열려 있는가

컨테이너 → 외부
  □ 컨테이너 안에서 curl로 재현되는가
  □ DNS 해석이 되는가 (dig, nslookup)
  □ TCP 연결이 되는가 (nc -zv) — egress, NAT, 퍼블릭 IP
  □ 프록시 환경 변수가 필요한가
  □ TLS — CA 인증서가 있는가 (openssl s_client)
  □ connect / read timeout이 설정되어 있는가
```

---

## Reference

- [Docker Docs — Networking overview](https://docs.docker.com/engine/network/)
- [Docker Docs — Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker Docs — Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Docker Docs — Control startup order in Compose](https://docs.docker.com/compose/how-tos/startup-order/)
- [AWS Docs — Amazon ECS task networking (awsvpc)](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking-awsvpc.html)
- [nicolaka/netshoot](https://github.com/nicolaka/netshoot)
