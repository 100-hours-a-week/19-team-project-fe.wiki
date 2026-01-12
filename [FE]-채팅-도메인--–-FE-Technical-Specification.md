# **배경 (Background)**

**Chat 도메인 목표 (Objective)**

채팅 도메인은 구직자–현직자 간의 상담 요청, 승인/거절, 실시간 대화, 채팅 종료 후 후처리(평가/레포트)까지의 전체 흐름을 담당한다. 실시간 소통이 핵심인 기능이며, 구직자와 현직자라는 서로 다른 사용자 역할에 따라 행동 권한과 플로우가 명확히 분기되기 때문에, 채팅 도메인은 상태 전이와 역할 분기를 구조적으로 표현할 수 있는 설계를 목표로 한다.

- 요청 상태와 사용자 역할(구직자 / 현직자)에 따라 **명확히 분기된 UI와 로직 제공**
- 채팅 유형(탐색형 / 분석형)에 따른 **사전 요구 조건과 사후 처리의 일관된 처리**
- 실시간 기능임에도 **상태 책임을 명확히 분리**하여 유지보수성과 확장성 확보

**핵심 결과 (Key Results n)** 

 ****추후 작성 예정

**문제 정의(Problem)**

**1. 복잡한 상태 전이**

채팅은 단순 메시지 교환이 아니라 다음과 같은 상태 전이를 가진다.

[1단계] (구직자)요청 생성 → 대기 → 승인/거절

[2단계] (현직자)승인 후 채팅 진행

[3단계] 채팅 종료

[4단계] 채팅 유형에 따른 후처리 분기

- 탐색형: 종료 후 즉시 종료
- 분석형: (구직자) 평가 / (현직자) 레포트 제출 필수

이 상태들이 UI 컴포넌트 단위로 흩어질 경우 상태 불일치, 역할별 분기 로직 중복이 일어날 것으로 예상한다.

**2. 채팅 유형에 따른 사전·사후 처리 분기**

분석형 채팅의 경우

- 채팅 시작 전 → 이력서 + 공고 링크 필수
- 채팅 종료 후 → 구직자: 매너지수 평가/  현직자: 구직자 레포트 제출

이라는 명확한 규칙이 존재한다. 이 규칙이 컴포넌트 단위의 조건문으로 흩어질 경우, 도메인 규칙이 코드에 드러나지 않고 암묵적으로 숨겨질 위험이 있다.

**해결 방안(Solution)**

- 채팅 도메인을 요청 / 채팅 / 후처리의 3단계로 명확히 분리한다.
- 채팅 유형을 UI 옵션이 아닌 도메인 레벨 개념(ChatType) 으로 정의한다.
- 요청 상태와 채팅 세션 상태를 서로 다른 서버 상태로 관리한다.
- 역할 분기는 컴포넌트가 아닌 라우트 및 feature 단위에서 해결한다.

**참고 자료 (Documnet)**

- 추후 작성

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **1. 프레임워크 / 렌더링 구조**

### **1.1 Framework: Next.js (App Router) + React**

Chat 도메인은 실시간 기능과 강한 상태 분기를 동시에 가지므로, 라우트 단위에서 책임을 명확히 분리하는 구조가 중요하다.

Next.js App Router는 다음을 가능하게 한다.

- 요청 관리 페이지 / 채팅 페이지 / 후처리 페이지를 물리적으로 다른 라우트 트리로 분리
- 페이지 진입 시점에 사용자 역할과 채팅 상태를 기준으로 서버 단 접근 제어
- 채팅 페이지를 Client Component로 유지하면서도, 요청/후처리 페이지는 Server Component 중심으로 구성 가능

## **2. 주요 페이지 / 컴포넌트 구조 (Chat Domain)**
### 시퀀스 다이어그램
| 다이어그램                                                                                                                                   | 다이어그램                                                                                                                                | 다이어그램                                                                                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/user-attachments/assets/f45930d4-8da8-48c4-b349-46b6522b5688" width="320" /><br/>End-to-End 전체 흐름          | <img src="https://github.com/user-attachments/assets/6ee61676-ba5e-49c0-afa1-2e2b0d031e82" width="320" /><br/>요청 목록 (/chat/requests) | <img src="https://github.com/user-attachments/assets/1c318c92-1bf3-4bba-b71b-93a7927efebb" width="320" /><br/>요청 상세 (/chat/request/[id]) |
| <img src="https://github.com/user-attachments/assets/5c6e034f-ed1f-4124-ac4f-53c6fb453193" width="320" /><br/>채팅방 (/chat/room/[roomId]) | <img src="https://github.com/user-attachments/assets/41bc8ab3-988b-46c1-955c-850583f89978" width="320" /><br/>리뷰 (구직자)               | <img src="https://github.com/user-attachments/assets/a5eff5cd-4952-43d6-aef9-9350ccde66e7" width="320" /><br/>피드백 (현직자)                  |
| <img src="https://github.com/user-attachments/assets/744fa795-4de0-4a4c-b0c7-47dcdd0ff42a" width="320" /><br/>완료 조건 (DIAGNOSIS)         |                                                                                                                                      |                                                                                                                                          |
### **2.1 페이지 (Pages)**

▶️ `/chat/requests` : 채팅 요청 현황 페이지

- **주요 기능**
    - 채팅 요청 리스트 조회
    - 사용자 역할에 따른 리스트 분기
- **역할별 동작**
    - 구직자: 내가 보낸 요청 리스트
    - 현직자: 내가 받은 요청 리스트
- **API 연동**
    - (구직자) `GET /api/v3/chat-requests/sent`
    - (현직자) `GET /api/v3/chat-requests/received`
- **데이터 로딩 시점**
    - 페이지 진입 시
- **상태**
    - 요청 상태: `PENDING | ACCEPTED | REJECTED`
- **에러 처리**
    - 네트워크 오류 → 토스트

▶️ `/chat/request/[id]` : 채팅 요청 상세 페이지

- **주요 기능**
    - 요청 상세 정보 확인
    - 채팅 유형 확인
    - (분석형) 이력서 / 공고 링크 확인
- **역할별 액션**
    - 현직자: 승인 / 거절
- **API 연동**
    - (현직자)`POST /api/v3/chat-requests/{request_id}/accept`
    - (현직자) `POST /api/v3/chat-requests/{request_id}/reject`
- **라우팅**
    - 승인 성공 → `/chat/room/[roomId]`
    - 거절 성공 → `/chat/requests`
- **에러 처리**
    - 이미 처리된 요청 → 토스트 + 뒤로 이동

▶️ `/chat/room/[roomId]` : 채팅 페이지

- **주요 기능**
    - 실시간 채팅
    - 채팅 종료
- **채팅 유형 처리**
    - 탐색형: 종료 시 바로 종료
    - 분석형: 종료 후 후처리 페이지로 이동
- **API 연동**
    - `GET   /api/v3/chat-rooms/{room_id}`
    - `GET /api/v3/chat-rooms/{room_id}/messages`
    - `PATCH /api/v3/chat-rooms/{room_id}/close`
- **에러 처리**
    - 종료된 채팅 접근 → 리다이렉트

▶️ `/chat/review/[roomId]` : 매너지수 평가 (분석형 / 구직자)

- **주요 기능**
    - 현직자에 대한 매너지수 평가 제출
- **API**
    - `POST /api/v3/chat-rooms/{room_id}/reviews`
- **라우팅**
    - 제출 완료 → 종료

▶️ `/chat/report/[roomId]` : 레포트 제출 (분석형 / 현직자)

- **주요 기능**
    - 구직자에 대한 분석 레포트 작성
- **API**
    - `POST /api/v3/chat-rooms/{room_id}/feedback`
- **라우팅**
    - 제출 완료 → 종료

## **3. 상태 관리 전략 (State Strategy)**

### **3.1 Client State (Zustand)**

Zustand는 채팅의 임시 UI 상태만 관리한다. (보류)

- 현재 roomId
- 메시지 입력값
- 채팅 UI 상태
- 모달 / 토스트

> 채팅 메시지, 요청 상태는 저장하지 않는다.
> 

### **3.2 Server State (TanStack Query)**

Chat 도메인의 단일 진실 공급원이다. (보류)

- 채팅 요청 리스트
- 요청 상세
- 채팅 세션 정보
- 채팅 메시지
- 평가 / 레포트

Mutation 이후 반드시 관련 Query를 invalidate한다.

### **3.3 실시간 상태 처리**

- WebSocket
- 수신 메시지는 Query cache 또는 local state로 반영
- 페이지 이탈 시 자동 정리

## **4. 컴포넌트 / 폴더 구조 (FSD 기반)**

Chat 도메인은 단순 UI 집합이 아니라 “요청 상태 머신 + 실시간 채팅 + 채팅 후처리”가 얽힌 플로우다.

따라서 폴더 구조는 “페이지에서 모든 걸 처리”하는 방식이 아니라, Auth 도메인에서 했던 것처럼

- routes(pages) - layer 조합
- 사용자 행동(승인/거절/요청/전송/종료/제출) - feature
- 도메인 모델과 서버 조회 - entities
- 실시간/인프라/공통 UI -  shared

이 원칙을 그대로 적용한다.

### **4.1 라우트 단위 (routes)**

**routes의 책임 (Auth 레퍼런스 기준 동일)**

routes는 “화면 구성 + 라우팅 분기 + feature/widget 배치”까지만 한다.

- API 직접 호출  하지 않음.(가능하면 feature/entities에 위임)
- 실시간 연결 로직 하지 않음. (feature or shared)
- 복잡한 상태 판단 하지 않음. (domain util / entities selector로 추출)

**(1) `/chat/requests`**

- **구직자/현직자 역할별로 리스트가 달라짐**
    - 구직자: 내가 보낸 요청
    - 현직자: 내가 받은 요청
- 하지만 routes 레벨에서는 “역할을 판별하고 컴포넌트를 갈아끼우는” 정도만 한다.

예:

- `ChatRequestsPage`에서 role을 확인
- `SentRequestsList` 또는 `ReceivedRequestsList` 위젯을 렌더

**(2) `/chat/request/[id]`**

요청 상세는 “승인/거절 액션이 존재”하므로, 상세 화면이지만 로직이 많다.

그래서 페이지는

- 요청 상세 데이터 조회(entities query hook 사용)
- 액션 버튼을 feature로 배치
- 승인/거절 성공 시 라우팅만 담당

**(3) `/chat/room/[roomId]`**

실시간 채팅은 반드시 “채팅 페이지에서만 연결을 유지”하는 구조가 안정적이다.

- routes는 roomId 파라미터 검증 + 화면 배치
- 실시간 연결(WS), 메시지 전송, 종료는 모두 feature로 분리

**(4) `/chat/review/[roomId]` (분석형/구직자)**

후처리 페이지는 “분석형에서만 존재”하고, 진입 조건도 “채팅 종료 + 분석형 + 구직자”가 맞아야 한다.

routes가 해야 할 일

- 진입 시 room 정보 조회
- 조건 불만족이면 리다이렉트
- 만족하면 review feature 렌더

**(5) `/chat/report/[roomId]` (분석형/현직자)**

review와 동일한 패턴.

- 진입 조건 검증(분석형 + 종료 + 현직자)
- report feature 렌더

### **4.2 위젯/피처 단위**

Auth 문서에서 widgets/features/entities/shared 구분을 한 것처럼, Chat도 동일하게 간다.

### **4.3 widgets**

widgets는 “화면의 큰 블록”이다.

여러 feature/entity를 조합해서 **재사용 가능한 덩어리 UI**를 만든다.

예시

### `ChatRequestsPanel`

- 상단 탭/필터 (대기/승인/거절)
- 리스트 렌더링 (entity data 기반)
- 리스트 아이템 클릭 시 상세 이동

### `ChatRoomLayout`

- 헤더(상대 프로필 + 채팅 타입 + 종료 버튼)
- 메시지 리스트
- 메시지 입력창

### `PostChatFlowGuard`

- 종료 이후 후처리로 보내야 하는지 판단해서
    - 탐색형이면 종료
    - 분석형이면 review/report로 라우팅 유도

> 핵심: “화면을 만들기 위한 큰 조합”은 widget로, “행동”은 feature로.
> 

### **4.4 features**

features는 “사용자 행동 + mutation + UI 제어”를 포함한다.

Chat 도메인의 핵심 행위는 아래처럼 명확하다.

**(A) 요청 단계**

- `send-chat-request`
    - 채팅 유형 선택 포함
    - 분석형이면 이력서/공고 링크 검증 포함
- `accept-chat-request`
- `reject-chat-request`

**(B) 채팅 단계**

- `connect-chat-stream` (WS/SSE 연결)
- `send-chat-message`
- `close-chat-room`

**(C) 후처리 단계(분석형)**

- `submit-review` (구직자)
- `submit-feedback` (현직자)

각 feature는 다음을 포함한다.

- UI 컴포넌트(버튼/폼)
- mutation hook (TanStack Query)
- 성공/실패 처리(토스트/라우팅/캐시 무효화)
- 필요한 최소한의 로컬 상태(loading/disabled)

### **4.5 entities**

entities는 “도메인 모델 + 서버조회(Query)”가 핵심이다.

### `chatRequest`

- 타입 정의
    - id, senderId, receiverId
    - status(PENDING/ACCEPT/REJECTED)
    - chatType('EXPLORATION' | 'DIAGNOSIS’)
    - resumeUrl, jobPostUrl(분석형에서만)
    - createdAt, updatedAt
- query
    - `useChatRequestsQuery(role, filters)`
    - `useChatRequestDetailQuery(requestId)`

### `chatRoom`

- 타입
    - roomId
    - requestId
    - participants
    - status(ACTIVE/ENDED)
    - chatType
    - endedAt
- query
    - `useChatRoomQuery(roomId)`

### `chatMessage`

- 타입
    - messageId
    - roomId
    - senderId
    - content
    - createdAt
- query
    - `useChatMessagesQuery(roomId, cursor)` (페이징)

### `feedback`

- 타입
    - roomId
    - author(expert)
    - content, tags, score 등
- query
    - `useFeedbackQuery(roomId)` (제출여부 확인용)

### `review`

- 타입
    - roomId
    - score
    - comment(optional)
- query
    - `useReviewQuery(roomId)` (제출여부 확인용)

### **4.6 shared**

shared는 “도메인 무관 인프라 + 공통 UI”다.

- `shared/api` : fetcher, error mapper, auth header 처리
- `shared/realtime` : ws client or sse client (연결/해제/이벤트)
- `shared/ui` : modal, toast, button, input, skeleton
- `shared/lib` : debounce, time format, guard util

> 실시간 연결 구현이 바뀌어도(WS → SSE), Chat 도메인은 feature/entities 레벨에서만 영향을 받도록 shared/realtime로 캡슐화하는게 핵심이다.
> 
- 구직자 입장에서는 “대기 상태(PENDING)”가 추가됨
- 즉시 `/chat/requests`로 이동하거나, 상세로 이동

## **5. API 연동 방식 (API Integration)**

Chat 도메인 API는 Auth처럼 “축이 2개”가 아니라 **3개의 명확히 분리된 축**으로 구성된다.

1. **요청(Request) 축** – 채팅 시작을 위한 승인 프로세스
2. **채팅(Room / Message) 축** – 실시간 채팅 세션 관리
3. **후처리(Post-Chat) 축** – 채팅 종료 이후의 역할별 처리 (DIAGNOSIS 전용)

이 세 축이 섞일 경우

요청 상태와 채팅 상태, 후처리 완료 여부가 뒤엉켜 유지보수 난이도가 급상승하므로

**반드시 리소스 단위로 분리하여 연동한다.**

## **5.1 채팅 요청(Request) API**

### **역할**

- 채팅을 시작하기 위한 **승인 기반 프로세스**를 표현
- 채팅방(Chat Room)은 **요청이 승인된 이후에만 생성**
- 요청 상태와 채팅 세션의 생명주기를 명확히 분리

### **엔드포인트 (API 명세 기준)**

### **채팅 요청 생성**

```
POST /api/v3/chat-requests
```

**payload**

- receiverId (현직자 userId)
- chatType: `EXPLORATION | DIAGNOSIS`
- DIAGNOSIS인 경우
    - resumeUrl
    - jobPostUrl

> 프론트에서 chatType이 DIAGNOSIS일 경우
> 
> 
> resume / jobPost 사전 검증 필수
> 

### **보낸 요청 목록 조회 (구직자)**

```
GET /api/v3/chat-requests/sent
```

### **받은 요청 목록 조회 (현직자)**

```
GET /api/v3/chat-requests/received
```

- 요청 상태
    - `PENDING | ACCEPTED | REJECTED`

### **채팅 요청 수락**

```
PATCH /api/v3/chat-requests/{request_id}/accept
```

- 요청 상태 → `ACCEPTED`
- 채팅방 생성
- roomId 반환

### **채팅 요청 거절**

```
PATCH /api/v3/chat-requests/{request_id}/reject

```

- 요청 상태 → `REJECTED`
- 채팅방 생성 하지 않음

### **프론트 연동 포인트**

- 요청 생성 성공
    - 구직자 요청 리스트에 `PENDING` 항목 추가
- 요청 수락 성공
    - 현직자: 즉시 `/chat/room/{roomId}` 진입 가능
    - 구직자: 요청 상태 `ACCEPTED`로 동기화 (알림/리스트)
- 요청 거절 성공
    - 요청 리스트에서 `REJECTED` 상태 반영

## **5.2 채팅(Room / Message) API**

### **역할**

- 승인된 요청을 기반으로 생성된 **채팅 세션 관리**
- 메시지는 실시간으로 수신하지만,
    - 초기 로딩
    - 스크롤 복원
    - 재진입
        
        은 **REST API 기반 히스토리 조회**로 처리
        

### **엔드포인트**

### **채팅방 정보 조회**

```
GET /api/v3/chat-rooms/{room_id}

```

- 반환 정보
    - roomId
    - requestId
    - participants
    - status: `ACTIVE | CLOSED`
    - chatType: `EXPLORATION | DIAGNOSIS`
    - endedAt

> /chat/room/[roomId] 진입 시 필수 호출
> 
> 
> CLOSED 상태면 접근 차단 또는 후처리 라우팅
> 

### **메시지 목록 조회**

```
GET /api/v3/chat-rooms/{room_id}/messages?cursor=

```

- 초기 메시지 로딩
- 무한 스크롤 (과거 메시지)
- 새로고침 / 재접속 복원

### **메시지 전송**

```
POST /api/v3/chat-rooms/{room_id}/messages

```

- 실시간 전송 실패 대비 REST API
- optimistic update + 실패 시 rollback

### **채팅방 종료**

```
PATCH /api/v3/chat-rooms/{room_id}/close

```

- 결과
    - room status → `CLOSED`
    - 메시지 전송 불가
    - chatType이 `DIAGNOSIS`인 경우 후처리 단계로 이동

### **실시간 이벤트 (WS / SSE)**

- `MESSAGE_CREATED`
- `ROOM_CLOSED`

> 요청 상태 동기화는 실시간 이벤트가 아니라
> 
> 
> REST invalidate 전략으로 처리
> 

## **5.3 후처리(Post-Chat) API (DIAGNOSIS 전용)**

### **역할**

- 분석형 채팅(DIAGNOSIS)의 **완결 조건**
- 채팅 종료 이후에도 역할별 후처리가 남아 있음

### **기본 규칙**

- `EXPLORATION`
    - 채팅 종료 시 플로우 완전 종료
    - 후처리 API 없음
- `DIAGNOSIS`
    - 채팅 종료 후 역할별 후처리 필수
        - 구직자 → 리뷰 작성
        - 현직자 → 피드백(레포트) 작성

### **엔드포인트**

### **리뷰 작성 (구직자 → 현직자)**

```
POST /api/v3/chat-rooms/{room_id}/reviews

```

### **피드백 작성 (현직자 → 구직자)**

```
POST /api/v3/chat-rooms/{room_id}/feedback

```

### **피드백 조회**

```
GET /api/v3/chat-rooms/{room_id}/feedback

```

- 피드백 제출 여부 확인
- 구직자 열람 용도

---

### Post-Status API 관련 (백엔드와 논의)

- 설계상 필요하지만

```
GET /chat-rooms/{roomId}/post-status
```

- **현재 API 명세에는 없음**

### 프론트 처리 방식

- 리뷰 제출 여부 → 리뷰 작성 성공 여부로 판단
- 피드백 제출 여부 → `GET /feedback` 결과로 판단

> 추후 백엔드에 post-status API 추가 시
> 
> 
> 가장 먼저 대체 가능하도록 구조 유지
> 

## **5.4 Query / Mutation 캐시 전략**

### **요청(Request)**

```tsx
['chatRequests', role, status]
```

- accept / reject 성공 시

```tsx
invalidateQueries(['chatRequests'])
invalidateQueries(['chatRequestDetail', requestId])
```

### **채팅 메시지**

- 실시간 수신

```tsx
setQueryData(['chatMessages', roomId], updater)
```

- 메시지마다 invalidate 하지 않음.

### invalidate 수행 시점

- 최초 room 진입
- 실시간 재연결
- 명시적 새로고침

### **채팅 종료 후**

```tsx
invalidateQueries(['chatRoom', roomId])
invalidateQueries(['chatRequests'])
```

### **후처리 Mutation 후**

- 리뷰 제출 성공

```tsx
invalidateQueries(['chatRoom', roomId])
```

- 피드백 제출 성공

```tsx
invalidateQueries(['feedback', roomId])
```

## **6. Error Handling 규칙 (Chat Domain)**

### **6.1 사용자의 행동을 막는 에러 (검증/상태 에러)**

예시

- 분석형인데 resumeUrl 없음
- 이미 처리된 요청을 accept 시도
- 종료된 room에 메시지 전송

처리 원칙

- 가능한 경우 **필드 단위 에러**로 매핑
- 상태 충돌(409 등)은 토스트 + 화면 안전한 상태로 복귀

예

- “이미 승인/거절된 요청입니다” → 상세에서 리스트로 이동

### **6.2 재시도 가능한 에러 (네트워크/일시적 서버 장애)**

예시

- 메시지 전송 실패
- 요청 리스트 조회 실패

처리 원칙

- 토스트 + CTA 복구
- 메시지 전송은 “전송 실패 상태 표시 + 재전송 버튼”이 UX적으로 안정적

### **6.3 치명 에러 (권한/세션/접근 불가)**

예시

- 다른 사람 roomId 접근
- 로그인 만료
- 요청/채팅 리소스 403

처리 원칙

- `/login` 리다이렉트 또는 접근 거부 페이지
- 해당 도메인 store reset (채팅 입력/연결 상태 제거)

## **7. 성능 최적화 및 확장 고려 (Performance & Scalability)**

Chat은 성능 이슈가 직접적으로 생긴다. 

- 메시지가 누적되고
- 실시간 이벤트가 많고
- 모바일 환경에서 렌더링 비용이 바로 체감되기 때문

### **7.1 메시지 렌더링 비용 제어**

- 메시지 리스트는 단순 map 렌더링을 계속하면 대화가 길어질수록 프레임 드랍이 발생할 수 있다.

대응

- 최소한의 “무한 스크롤 + 페이지네이션(cursor)”로 히스토리 분리
- 필요 시 windowing(가상 스크롤) 도입 가능하도록 구조 준비
    
    → `ChatMessageList`를 widget로 캡슐화해두면 교체가 쉬움
    

### **7.2 실시간 연결 범위 최소화**

원칙

- 실시간 연결은 **`/chat/room/[roomId]`에서만 유지**
- requests 페이지나 상세에서 실시간을 항상 연결하지 않는다

이유

- 모바일에서 백그라운드/포그라운드 전환이 잦음
- 불필요한 연결은 배터리/데이터/불안정성을 증가시킴

### **7.3 TanStack Query와 실시간의 충돌 방지**

실시간 메시지를 받을 때마다 `invalidateQueries`를 호출하면 캐시 갱신 폭이 커져 성능이 나빠질 수 있다.

권장

- 수신 메시지는 query cache에 `setQueryData`로 append
- 서버 재조회는 “특정 이벤트(재연결, room enter, end)”에만 수행

## **8. 도메인 설계 핵심 요약**

1. **Chat은 “메시지 기능”이 아니라 “상태 머신”이다.**
    
    요청(PENDING/ACCEPTED/REJECTED)과 채팅(ACTIVE/ENDED)은 다른 수명 주기이므로 반드시 분리한다.
    
2. **채팅 유형(ChatType)은 도메인 규칙의 중심이다.**
    
    탐색형/분석형에 따라 “사전 조건(이력서/공고)”과 “사후 처리(평가/레포트)”가 달라지므로
    
    UI 옵션이 아니라 모델/라우팅/가드의 기준으로 삼는다.
    
3. **Server State는 Query, Client State는 UI 보조로만.**
    
    요청/룸/메시지/후처리 제출 여부는 서버가 단일 진실이어야 한다.
    
    Zustand는 연결/입력/모달 같은 “클라이언트 전용 상태”에만 사용한다.
    
4. **실시간은 “연결 범위”와 “캐시 반영 방식”이 핵심이다.**
    
    연결은 room에서만, 반영은 invalidate가 아니라 setQueryData 기반으로 점진 업데이트한다.
    
5. **후처리(분석형)는 독립 단계로 설계한다.**
    
    지금은 평가/레포트지만, 미래 확장을 위해 “post-chat workflow”로 추상화해두면 확장이 쉽다.