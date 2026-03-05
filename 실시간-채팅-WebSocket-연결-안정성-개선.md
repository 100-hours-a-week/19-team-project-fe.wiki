## 📌 요약 (TL;DR)

문제
실시간 채팅 WebSocket 연결 로직이 `useChatSocket` 훅 내부에 집중되어 있어 다음 문제가 발생할 수 있었습니다.

* 컴포넌트 동시 마운트 시 **중복 WS 연결**
* 화면 재마운트 시 **중복 구독**
* 메시지 burst 상황에서 **읽음 API 과호출**
* 네트워크 장애 시 **연결 복구 정책 부재**

해결

* `shared/ws` 계층에 **WebSocket 연결 관리 레이어 분리**
* `stompManager`에 **singleton 상태 + connectingPromise** 도입
* 구독을 **key 기반 Map으로 관리하여 중복 구독 자동 교체**
* `useChatSocket`에서 **지수 백오프 재연결 정책 적용**
* 읽음 처리 **debounce + unmount flush** 적용

결과
* **중복 연결 / 중복 구독 / 읽음 API 과호출 방지**
* 실시간 채팅의 **운영 안정성과 유지보수성 개선**

---

# 1) 📌 문제 배경

## 기존 구조

기존 실시간 채팅 구조에서는 `useChatSocket` 훅이 다음 책임을 모두 가지고 있었습니다.

* WebSocket 연결
* 토큰 확인 및 refresh
* STOMP subscribe
* 메시지 상태 동기화
* 읽음(last-read) API 호출

**하나의 훅이 네트워크 인프라 레벨 로직까지 담당**하고 있었습니다.

---

## ⚠️ 실제로 발생 가능한 문제

### 1️⃣ 중복 WebSocket 연결

여러 컴포넌트가 동시에 mount되면 각각 connect 시도

```ts
useChatSocket(chatId);
useChatSocket(chatId);
```

→ 동일 WS 서버에 **동시 연결 시도**

결과

* STOMP client 중복 생성
* 서버 connection 낭비
* 이벤트 중복 처리 위험

---

### 2️⃣ 중복 subscription

재마운트 시 unsubscribe 관리가 완벽하지 않으면

```
/topic/chat/1
/topic/chat/1
/topic/chat/1
```

같은 메시지를 **여러 번 수신**할 수 있음

---

### 3️⃣ 읽음(last-read) API 과호출

메시지 burst 상황

```
msg1
msg2
msg3
msg4
msg5
```

기존 구조

```
updateChatLastRead
updateChatLastRead
updateChatLastRead
updateChatLastRead
updateChatLastRead
```

→ **불필요한 API 호출 증가**

---

### 4️⃣ 네트워크 장애 시 복구 정책 부재

네트워크 끊김 상황

* reconnect 정책 없음
* 연결 실패 시 UI만 남고 socket dead

---

# 2) 🎯 목표

이번 개선의 핵심 목표는 다음과 같습니다.

### 1️⃣ WebSocket 연결 책임 분리

WS 연결 lifecycle을 **shared infrastructure layer**에서 관리

---

### 2️⃣ 단일 연결 보장

동시 연결 시도 발생 시

```
한 번만 connect 수행
```

---

### 3️⃣ 구독 중복 방지

동일 destination 구독은 **key 기반 관리**

---

### 4️⃣ 장애 자동 복구

네트워크 오류 발생 시

```
exponential backoff reconnect
```

---

### 5️⃣ 읽음 API 호출 안정화

읽음 처리를 **debounce**로 안정화

---

아래처럼 **“비교표 + 선택 근거(트레이드오프) + 실패 시나리오 + 운영 관점”**까지 넣으면 설계 섹션이 훨씬 설득력 있어집니다. 그대로 Wiki에 붙여도 되는 톤으로 정리해볼게요.

---

# 3) 🤔 설계 고민과 선택 (비교 분석)

## 고민 A) 훅에서 connect 직접 처리 vs 공통 WebSocket Manager

### 선택지 비교

| 항목                 | 훅에서 직접 connect                    | 공통 Manager(단일 진입점)                        |
| ------------------ | --------------------------------- | ----------------------------------------- |
| 동시 마운트(여러 화면/컴포넌트) | **중복 연결** 발생 가능 (race)            | `connectingPromise`로 **single-flight 보장** |
| 재마운트/화면 전환         | unsubscribe 누락 시 **중복 구독/메모리 누수** | key 기반 구독 관리로 **중복 자동 교체**                |
| 정책 변경(토큰/재시도/헤더 등) | 훅 수정 범위 큼 (파급 큼)                  | Manager만 수정 → **파급 최소화**                  |
| 운영 디버깅             | 상태가 컴포넌트에 흩어짐                     | 상태(`status`) 표준화 → **관측성↑**               |
| 테스트/검증             | UI/훅 단위 테스트에 묶임                   | Manager 단독 테스트 가능                         |

### 핵심 리스크 비교(장애 상황)

* **훅 방식의 대표 실패 케이스**

  * A화면 + B화면이 거의 동시에 mount
    → 둘 다 `connect()` 호출
    → 서버 입장: connection 2개, 클라 입장: 구독 2개(또는 꼬임)
    → 메시지 중복 처리 / 읽음 과호출 / disconnect 시 cleanup 꼬임 가능

* **Manager 방식에서의 해결 포인트**

  * “연결 시도” 자체를 전역에서 한 번만 허용
  * 연결 이후 구독/해지의 일관된 정책을 강제

### 선택 근거(결론)

공통 Manager는 **“중복 연결/구독”을 구조적으로 막는 선택**입니다.
훅은 UI 라이프사이클에 종속되기 때문에 장애/경합 상황에서 안정성을 확보하기 어렵고, 운영/디버깅 관점에서도 상태가 분산됩니다.

---

## 고민 B) reconnect 전략: 고정 interval vs 지수 백오프

### 선택지 비교

| 항목          | 고정 interval 재시도                      | 지수 백오프(상한 포함)               |
| ----------- | ------------------------------------ | --------------------------- |
| 장애 구간 트래픽   | 일정 간격으로 계속 때림 → **요청 폭주 위험**         | 시간이 늘어남 → **서버/네트워크 보호**    |
| 장애 감지 후 복구  | 운 좋으면 빨리 붙음                          | 초반은 빠르게, 길어지면 완만하게          |
| 다수 유저 동시 장애 | 전원이 같은 주기로 재시도 → **thundering herd** | 재시도 빈도 완화(필요시 jitter 추가 가능) |
| 구현 단순성      | 단순                                   | 약간 복잡하지만 패턴으로 고정 가능         |
| 운영 안정성      | 장애가 길면 비용 증가                         | 장애가 길수록 비용/부하 감소            |

### 실제 장애 시나리오로 비교

* **고정 1초 재시도**

  * 장애가 5분이면 사용자 1명당 300회 reconnect 시도
  * 활성 유저 1,000명이라면 “연결 시도 이벤트”가 30만 회
  * WS 핸드셰이크/인증/subscribe까지 묶이면 체감 부하가 큼

* **지수 백오프(1→2→4→8→10s 상한)**

  * 초반은 빠르게 복구 시도(UX 보호)
  * 장애가 길수록 재시도 빈도 감소(운영 보호)

### 선택 근거(결론)

지수 백오프는 “**짧은 장애는 빠르게 복구 + 긴 장애는 트래픽 폭주 방지**”를 동시에 만족합니다.
(추가 개선 여지: 다수 유저 동시 재시도 완화를 위해 `±random jitter`를 넣으면 더 좋음)

---

## 고민 C) 읽음 처리: 즉시 전송 vs debounce(+flush)

### 선택지 비교

| 항목                | 즉시 전송                        | debounce + 마지막 flush            |
| ----------------- | ---------------------------- | ------------------------------- |
| burst 메시지(연속 수신)  | **API 과호출** (N개 메시지 = N번 호출) | window 내 **1회 호출로 압축**          |
| 서버 부하/비용          | 높음                           | 낮음                              |
| 읽음 최신성(정확히 즉시 반영) | 가장 빠름                        | 최대 debounce 시간만큼 지연 가능          |
| 화면 이탈/언마운트        | 즉시라 안전                       | flush 없으면 유실 위험 → **flush로 해결** |
| 실패 재시도 전략         | 호출이 많아 실패/중복 관리 어려움          | 호출이 적어 실패 관리 쉬움                 |

### “왜 debounce + flush 조합인가?”

* debounce만 하면:

  * 사용자가 메시지 보고 바로 뒤로가기/탭 이동하면 타이머가 실행되기 전에 unmount
  * 마지막 읽음이 서버에 반영되지 않을 수 있음

* 그래서 **unmount flush**가 필수:

  * “호출량 최적화”와 “데이터 유실 방지”를 동시에 달성

### 선택 근거(결론)

읽음은 “정확히 0.1초 단위로 즉시 반영되어야 하는 데이터”라기보다
**최종 일관성이 중요한 상태**라서, debounce가 UX 손실 없이 비용/부하를 크게 줄여줍니다.
그리고 flush를 붙이면 **이탈 순간 유실 리스크도 제거**됩니다.

---

# 4) 🛠 구현 상세

# 4-1) WebSocket 연결 책임 분리

기존

```
useChatSocket
 ├ connect
 ├ token 처리
 ├ subscribe
```

개선

```
useChatSocket
   ↓
ensureWsConnected
   ↓
stompManager
```

---

### ensureWsConnected

```ts
export async function ensureWsConnected(): Promise<void> {
  if (stompManager.isConnected()) return;
  await stompManager.connect(wsUrl);
}
```

핵심

```
훅은 연결 세부 구현을 몰라도 됨
```

---

# 4-2) stompManager Singleton 구조

```ts
type InternalState = {
  client: Client | null;
  status: 'idle' | 'connecting' | 'connected' | 'disconnecting' | 'disconnected' | 'error';
  connectingPromise: Promise<void> | null;
  subscriptions: Map<string, StompSubscription>;
};
```

---

### 연결 병합 로직

```ts
if (st.client?.connected) return;

if (st.connectingPromise) {
  return st.connectingPromise;
}

st.connectingPromise = new Promise(...);
```

효과

* **동시 연결 시도 병합**
* WebSocket 연결 **single-flight 보장**

---

# 4-3) 구독 중복 방지

구독을 key 기반으로 관리

```ts
const existing = st.subscriptions.get(key);

if (existing) {
  existing.unsubscribe();
  st.subscriptions.delete(key);
}

const subscription = st.client.subscribe(destination, ...);

st.subscriptions.set(key, subscription);
```

효과

* 동일 구독 자동 교체
* 화면 재마운트 시 **중복 이벤트 방지**

---

# 4-4) useChatSocket 단순화

기존

```ts
let token = readAccessToken();

if (!token) {
  const refreshed = await refreshAuthTokens().catch(() => false);
  if (refreshed) token = readAccessToken();
}

await stompManager.connect(...);
```

개선

```ts
await ensureWsConnected();
```

---

### reconnect 정책

```ts
const delay = Math.min(1000 * 2 ** retryCountRef.current, 10_000);

retryCountRef.current += 1;

retryTimerRef.current = setTimeout(connect, delay);
```

---

# 4-5) 읽음 처리 debounce

```ts
pendingReadIdRef.current = messageSeq;

if (readTimerRef.current) return;

readTimerRef.current = setTimeout(() => {
  const pendingId = pendingReadIdRef.current;

  if (!pendingId || pendingId === lastSentReadIdRef.current) return;

  updateChatLastRead({
    chatId,
    last_read_seq: pendingId,
  });
}, 2500);
```

---

### unmount 시 flush

```ts
if (pendingId && pendingId !== lastSentReadIdRef.current) {
  updateChatLastRead({
    chatId,
    last_read_seq: pendingId,
  });
}
```

효과

* 읽음 상태 유실 방지

---

# 5) 🔁 로직 흐름

```mermaid
flowchart TD
A[메시지 수신] --> B{WS 연결 상태}

B -->|미연결| C[ensureWsConnected]
C --> D[stompManager.connect]

D --> E{connectingPromise 존재}

E -->|예| F[기존 연결 공유]
E -->|아니오| G[새 연결 생성]

G --> H[연결 성공]

H --> I[subscribeChat]

I --> J[메시지 dedupe]

J --> K[pendingReadId 갱신]

K --> L[2.5초 debounce]

L --> M[updateChatLastRead]

B -->|연결 실패| N[exponential backoff reconnect]
```

---

# 6) 📌 결과

이번 개선으로 다음 효과를 얻었습니다.

### 1️⃣ 연결 안정성 향상

* 중복 WebSocket 연결 제거
* reconnect 자동 복구

---

### 2️⃣ 이벤트 중복 방지

* subscription key 관리

---

### 3️⃣ API 호출 안정화

* 읽음 debounce

---

### 4️⃣ 유지보수성 향상

WebSocket 인프라가

```
component → infrastructure layer
```

로 분리됨

---

# 7) ⚖️ 트레이드오프

## 장점

* 연결 안정성 향상
* 네트워크 장애 자동 복구
* 중복 이벤트 방지
* API 호출량 감소

---

## 고려사항

* singleton manager 도입으로 **global state 관리 필요**
* reconnect 정책이 과도하면 서버 부하 가능
* debounce 시간 설정이 UX에 영향 가능

