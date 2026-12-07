---
title: "Redis Pub/Sub과 다중 서버 SSE 정리"
date: 2026-12-07
last_modified_at: 2026-12-07
categories: [dev, network]
tags: [study note, sse, redis, pub-sub, real-time, scale-out, spring]
toc: true
comments: true
---

## Summary

- **SSE(Server-Sent Events)**는 HTTP 연결 하나를 열어 두고 서버가 클라이언트로 **단방향 푸시**하는 표준이다. 알림 · 피드 갱신처럼 서버 → 클라이언트만 필요하면 WebSocket보다 단순하고, 브라우저가 **자동 재연결**을 해 준다
- SSE 연결은 **그 연결을 받은 서버 인스턴스의 메모리**에 있다. 서버가 여러 대면 이벤트를 처리한 서버와 사용자의 연결을 가진 서버가 **다를 수 있어** 알림이 전달되지 않는다
- 해결은 **브로드캐스트**다 — 이벤트를 Redis Pub/Sub 채널에 발행하면 모든 서버가 받고, **해당 사용자의 연결을 가진 서버만** 클라이언트로 보낸다
- Redis Pub/Sub은 **fire-and-forget**이다. 구독자가 없거나 끊긴 순간의 메시지는 사라진다. 그래서 Pub/Sub은 **실시간 전달 계층**으로만 쓰고, 영속성은 DB · Kafka가 맡으며, 재연결 시 **`Last-Event-ID`나 미읽음 조회**로 놓친 이벤트를 보완한다
- 운영에서는 **프록시 타임아웃 · 버퍼링**, 주기적 **하트비트**, 연결 수에 따른 **스레드 · 파일 디스크립터**, 배포 시 연결 끊김을 함께 관리해야 한다

---

## 실시간 전달 방식 비교

| 방식 | 방향 | 동작 | 특징 |
|---|---|---|---|
| Polling | 클라 → 서버 | 주기적으로 요청 | 단순하지만 빈 응답이 많고 지연 = 주기 |
| Long Polling | 클라 → 서버 | 응답을 이벤트가 생길 때까지 보류 | 이벤트마다 재요청 필요 |
| **SSE** | **서버 → 클라** | 하나의 HTTP 응답을 끊지 않고 스트리밍 | 텍스트 기반, 자동 재연결, `Last-Event-ID` |
| WebSocket | 양방향 | HTTP 업그레이드 후 별도 프로토콜 | 채팅 · 게임처럼 양방향 · 저지연, 재연결 · 프록시 처리는 직접 |

알림, 주문 상태 변경, 피드 갱신처럼 **서버가 알려주기만 하면 되는** 경우 SSE가 적합하다. 클라이언트 → 서버 메시지는 일반 HTTP 요청으로 보내면 된다.

---

## SSE의 동작

```http
GET /api/notifications/subscribe HTTP/1.1
Accept: text/event-stream
Last-Event-ID: 1042
```

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

id: 1043
event: notification
data: {"type":"ORDER_SHIPPED","orderId":123}

id: 1044
event: notification
data: {"type":"COMMENT","postId":7}

: heartbeat
```

| 필드 | 의미 |
|---|---|
| `data` | 이벤트 내용 (여러 줄 가능) |
| `event` | 이벤트 이름 — 클라이언트가 이름별로 리스너 등록 |
| `id` | 이벤트 ID — 브라우저가 기억했다가 재연결 시 `Last-Event-ID` 헤더로 보낸다 |
| `retry` | 재연결 대기 시간(ms) |
| `:` 로 시작 | 주석 — 하트비트용 |

```javascript
const es = new EventSource("/api/notifications/subscribe", { withCredentials: true });
es.addEventListener("notification", (e) => render(JSON.parse(e.data)));
// 연결이 끊기면 브라우저가 자동으로 재연결 + Last-Event-ID 전송
```

### Spring에서의 구현

```java
@RestController
@RequiredArgsConstructor
public class NotificationController {
    private final SseEmitterRepository emitters;
    private final NotificationService notificationService;

    @GetMapping(value = "/api/notifications/subscribe", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribe(@AuthenticationPrincipal LoginUser user,
                                @RequestHeader(value = "Last-Event-ID", required = false) String lastEventId) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis());
        emitters.add(user.id(), emitter);

        emitter.onCompletion(() -> emitters.remove(user.id(), emitter));
        emitter.onTimeout(() -> emitters.remove(user.id(), emitter));
        emitter.onError(e -> emitters.remove(user.id(), emitter));

        sendDummy(emitter);                                    // 연결 직후 첫 이벤트 (503 방지)
        notificationService.resendMissed(user.id(), lastEventId, emitter); // 놓친 이벤트 재전송
        return emitter;
    }
}
```

```java
@Component
public class SseEmitterRepository {
    // 한 사용자가 여러 탭 · 기기로 연결할 수 있다
    private final Map<Long, Set<SseEmitter>> emitters = new ConcurrentHashMap<>();

    public void add(Long userId, SseEmitter emitter) {
        emitters.computeIfAbsent(userId, k -> ConcurrentHashMap.newKeySet()).add(emitter);
    }

    public Set<SseEmitter> get(Long userId) {
        return emitters.getOrDefault(userId, Set.of());
    }
    // remove ...
}
```

`SseEmitter`는 **이 JVM의 메모리**에 저장된다. 여기서 문제가 시작된다.

---

## 서버가 여러 대일 때의 문제

```text
          ┌──── 로드 밸런서 ────┐
          ▼                    ▼
     [ 서버 A ]            [ 서버 B ]
     emitters:             emitters:
       user 1 ✔              user 2 ✔

1. 사용자 1의 주문이 배송 시작 → 이벤트가 서버 B에서 처리됨
2. 서버 B: emitters.get(user 1) → 없음 → 전송 실패
3. 사용자 1의 연결은 서버 A에 있다 → 알림을 받지 못한다
```

이벤트를 처리하는 서버(API 요청을 받은 서버, Kafka 메시지를 소비한 서버)와 **연결을 가진 서버가 같다는 보장이 없다**. 서버 한 대일 때는 드러나지 않다가 스케일 아웃하는 순간 알림이 "가끔" 안 오는 버그로 나타난다.

| 해결 방법 | 장단점 |
|---|---|
| Sticky Session | 사용자를 항상 같은 서버로 — 이벤트는 다른 서버에서 생길 수 있으므로 **근본 해결이 아니다** |
| 연결 위치를 저장 · 라우팅 | "user 1 → 서버 A"를 Redis에 저장하고 그 서버로 전달 — 서버 간 직접 통신 필요, 복잡 |
| **브로드캐스트** | 모든 서버에 이벤트를 뿌리고 연결을 가진 서버만 전송 — 단순 |

---

## Redis Pub/Sub으로 브로드캐스트

```text
이벤트 발생 (어느 서버든)
     │
     ▼ PUBLISH notification {"userId":1, ...}
┌──────────── Redis ────────────┐
│     channel: notification     │
└──────┬───────────────┬────────┘
       ▼ SUBSCRIBE      ▼ SUBSCRIBE
  [ 서버 A ]         [ 서버 B ]
  user 1 연결 있음     user 1 연결 없음
  → 전송              → 무시
```

```java
@Component
@RequiredArgsConstructor
public class NotificationPublisher {
    private final StringRedisTemplate redis;
    private final ObjectMapper objectMapper;

    public void publish(NotificationMessage message) {
        redis.convertAndSend("notification", objectMapper.writeValueAsString(message));
    }
}

@Component
@RequiredArgsConstructor
public class NotificationSubscriber implements MessageListener {
    private final SseEmitterRepository emitters;
    private final ObjectMapper objectMapper;

    @Override
    public void onMessage(Message message, byte[] pattern) {
        NotificationMessage n = objectMapper.readValue(message.getBody(), NotificationMessage.class);
        for (SseEmitter emitter : emitters.get(n.userId())) {   // 이 서버에 연결이 있을 때만
            try {
                emitter.send(SseEmitter.event().id(n.id()).name("notification").data(n));
            } catch (IOException e) {
                emitters.remove(n.userId(), emitter);           // 끊긴 연결 정리
            }
        }
    }
}

@Configuration
public class RedisPubSubConfig {
    @Bean
    RedisMessageListenerContainer container(RedisConnectionFactory cf, NotificationSubscriber sub) {
        RedisMessageListenerContainer c = new RedisMessageListenerContainer();
        c.setConnectionFactory(cf);
        c.addMessageListener(sub, new ChannelTopic("notification"));
        return c;
    }
}
```

| 특성 | 설명 |
|---|---|
| 지연 | 매우 낮다 (ms 단위) |
| 구독자 수 | 모든 서버가 하나의 채널을 구독 — 서버 수만큼 복사 전송 |
| 부하 | 메시지 수 × 서버 수 — 서버가 수십 대 이상이면 사용자 · 샤드별 채널로 나눈다 |

---

## Pub/Sub의 한계와 보완

### Redis Pub/Sub은 저장하지 않는다

```text
PUBLISH 시점에 구독 중인 서버에만 전달 → 끝. 메시지는 어디에도 남지 않는다.
```

| 유실 상황 | 예시 |
|---|---|
| 구독 서버가 재시작 중 | 배포 중인 서버 |
| Redis와의 연결이 잠깐 끊김 | 네트워크 순단 |
| 사용자의 SSE 연결이 끊겨 재연결 중 | 모바일 네트워크 전환 |

그래서 Redis Pub/Sub은 **"지금 연결된 사용자에게 빠르게 전달"**하는 계층으로만 쓰고, 유실되면 안 되는 부분은 다른 계층이 맡는다.

```text
도메인 이벤트 ──▶ Kafka (유실 없이 전달, at-least-once)
                  │
                  ▼ 컨슈머 (어느 한 서버)
           알림 DB 저장 (영속성 — 진실의 원천)
                  │
                  ▼ PUBLISH
            Redis Pub/Sub (실시간 전달 — 유실 가능)
                  │
                  ▼
        연결을 가진 서버 → SSE 전송
```

### 놓친 이벤트 보완

| 방법 | 동작 |
|---|---|
| `Last-Event-ID` | 재연결 시 브라우저가 보낸 마지막 ID 이후의 알림을 DB에서 조회해 먼저 전송 |
| 미읽음 조회 | 페이지 진입 · 재연결 시 미읽음 알림 목록을 일반 API로 조회 |

```java
public void resendMissed(Long userId, String lastEventId, SseEmitter emitter) {
    if (lastEventId == null) return;
    notificationRepository.findByUserIdAndIdGreaterThan(userId, Long.parseLong(lastEventId))
            .forEach(n -> send(emitter, n));
}
```

알림이 DB에 저장되어 있으므로, 실시간 전달이 실패해도 **결국 사용자는 알림을 본다**. 이벤트 ID를 알림 DB의 ID로 쓰면 `Last-Event-ID`가 자연스럽게 커서 역할을 한다.

### Redis Streams와 비교

| 구분 | Pub/Sub | Streams |
|---|---|---|
| 저장 | X | O (로그로 보존) |
| 놓친 메시지 | 유실 | ID부터 다시 읽기 가능 |
| 소비자 그룹 | X | O |
| 용도 | 실시간 브로드캐스트 | 가벼운 영속 메시지 큐 |

모든 서버가 같은 메시지를 받아야 하는 **브로드캐스트**에는 Pub/Sub이 단순하다. 영속성은 이미 DB와 Kafka가 맡고 있다면 Streams까지 쓸 이유가 적다.

---

## 운영에서 챙길 것

### 프록시 · 로드 밸런서

```nginx
location /api/notifications/subscribe {
    proxy_pass http://app;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;          # 버퍼링하면 이벤트가 모일 때까지 전달되지 않는다
    proxy_read_timeout 3600s;     # 기본 60초 — 이벤트가 없으면 끊긴다
}
```

| 문제 | 원인 | 대응 |
|---|---|---|
| 이벤트가 몰려서 늦게 온다 | 프록시 응답 버퍼링 | `proxy_buffering off` 또는 응답 헤더 `X-Accel-Buffering: no` |
| 60초마다 연결이 끊긴다 | 프록시 · ALB의 idle timeout | 타임아웃 연장 + **하트비트**(주석 이벤트를 주기적으로 전송) |
| 첫 연결이 503 | 이벤트를 하나도 안 보내고 타임아웃 | 연결 직후 더미 이벤트 전송 |

### 서버 자원

| 자원 | 고려 |
|---|---|
| 스레드 | Spring MVC의 `SseEmitter`는 연결을 유지하는 동안 **요청 스레드를 점유하지 않는다**(비동기 요청 처리). 다만 연결 수만큼 소켓 · 메모리를 쓴다 |
| 파일 디스크립터 | 연결 1개 = FD 1개 — OS · 컨테이너의 `ulimit` 확인 |
| 연결 수 | Tomcat `max-connections`(기본 8192) |

### 배포

서버가 내려가면 그 서버의 연결이 모두 끊긴다. 브라우저의 자동 재연결 + `Last-Event-ID`로 다른 서버에 다시 붙고 놓친 이벤트를 받는다. 재연결이 한꺼번에 몰리지 않도록 `retry`를 조절하고, 종료 시 graceful shutdown으로 연결을 정리한다. 배포 시 연결이 유지되는 구조는 무중단 배포 글에서 다룬다.

---

## Reference

- [WHATWG HTML Standard — Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MDN — Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Spring Framework Reference — HTTP Streaming (SseEmitter)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html#mvc-ann-async-sse)
- [Redis Docs — Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/)
- [Redis Docs — Streams](https://redis.io/docs/latest/develop/data-types/streams/)
- [Spring Data Redis — Redis Messaging (Pub/Sub)](https://docs.spring.io/spring-data/redis/reference/redis/pubsub.html)
