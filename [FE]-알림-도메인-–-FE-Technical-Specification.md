# **배경 (Background)**

**Notification 도메인 목표 (Objective)**

Notification 도메인의 목표는 서비스의 핵심 비동기 상태 변화(채팅 요청 처리, 레포트 생성 결과)를 사용자에게 실시간으로 전달하고, 사용자가 즉시 다음 행동을 할 수 있도록 안정적인 전환 흐름을 제공하는 것이다.

본 서비스는 다음과 같은 구조적 특성을 가진다.

- 사용자의 행동이 항상 즉시 결과로 이어지지 않는다.
    
    (채팅 요청 → 현직자 승인/거절, 레포트 생성 → AI 처리 후 완료/실패)
    
- 사용자 역할(구직자/현직자)에 따라 “받아야 할 알림 이벤트”가 완전히 다르다.
- 모바일 웹/PWA/AppView 중심이므로, 사용자가 화면을 보고 있지 않을 가능성이 높다.
- 알림은 단발성 토스트가 아니라, 히스토리로 누적되어 다시 확인 가능한 데이터 자산이어야 한다.
    - 읽음 처리 후에도 삭제되지 않음
    - 알림 개수 제한 없음 → 무한 스크롤 필요

따라서 Notification 도메인은 다음을 목표로 한다.

- 도메인 이벤트를 기반으로 알림을 명확히 정의하고, 전달/저장/표시를 일관되게 유지한다.
- FCM을 푸시 전달 채널로 사용하되, 알림 데이터의 단일 진실 공급원은 서버(Notification API)로 둔다.
- 인앱 알림 패널에서 “읽음/안읽음 + 무한 스크롤 + 누적 히스토리” UX를 제공한다.
- 알림 클릭 시 사용자의 다음 행동(채팅 입장, 요청 확인, 레포트 확인)으로 자연스럽게 연결한다.
- 추후 알림 이벤트 확장(새 도메인, 새 채널, 새 정책)에 대비하여 구조적 확장성을 확보한다.

**핵심 결과 (Key Results)**

> ****추후 작성 예정
> 

**문제 정의 (Problem)**

**1. 상태 변화가 비동기적이며 화면 밖에서 발생한다**

채팅 요청은 “요청을 보낸 즉시” 결과가 나오지 않는다.

레포트 생성은 “요청을 보낸 즉시” 완성되지 않는다.

서비스의 핵심 흐름이 대기 상태를 가지며, 화면 밖에서 완료되며, 사용자가 다시 들어왔을 때 이미 결과가 바뀌어 있는 **비동기 상태 전이 기반**으로 동작한다.

알림이 없다면 사용자는

- 채팅 요청이 수락되었는지 모르고 기다림.
- 레포트가 완성되었는지 모르고 계속 새로고침.
- 결과 확인이 늦어져 서비스 전환 흐름이 끊김.

**2. 읽음 처리 후에도 알림을 보존해야 한다**

알림이 읽으면 사라지는 UX라면

- 레포트 실패 원인 추적이 어려움.
- 언제 어떤 요청이 거절/수락되었는지 기록이 남지 않음.
- 서비스 사용 기록(히스토리)로서 가치가 사라짐.

따라서 알림은

- 읽음 처리 후에도 계속 남아 누적.
- 개수 제한 없이 쌓임.
- 오래된 데이터는 스크롤로 접근.

**아카이브형 데이터 UX**로 설계되어야 한다.

**3. FCM은 전달 채널일 뿐 “신뢰할 수 있는 진실”이 아니다**

FCM 푸시는 다음과 같은 이유로 “단일 진실”이 될 수 없다.

- OS/브라우저 정책에 따라 푸시가 누락될 수 있음
- 사용자가 권한을 거부했을 수 있음
- 네트워크가 끊겨 수신 실패할 수 있음
- 앱이 백그라운드/포그라운드 상태에 따라 처리 방식이 다름

따라서

- FCM은 “실시간 전달 채널”
- Notification API는 “누적 데이터의 단일 진실 공급원”

으로 역할을 분리해야 한다.

**해결 방안 (Solution)**

1. 알림을 **Notification Event(도메인 이벤트)** 로 정의하고, 이벤트 발생 시 서버에서 알림 레코드를 생성한다.
2. 생성된 알림을 FCM으로 발송하되, **알림 데이터는 서버에 저장**한다.
3. 클라이언트는 알림 패널을 열 때마다 서버에서 알림 리스트를 조회하며, **푸시 누락에도 복구 가능**하게 한다.
4. 알림 패널은 무한 스크롤로 누적 데이터를 제공하고, 읽음 여부는 삭제가 아니라 상태로만 표시한다.
5. 알림 클릭 시 `target` 정보를 통해 적절한 화면으로 라우팅하여 전환을 완성한다.



# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **1. 프레임워크/렌더링 구조**

### **1.1 Framework: Next.js (App Router) + React**

Notification 도메인은 “전역 UI + 실시간 수신”이라는 특성 때문에 App Router 구조에서 다음처럼 나누는 것이 안정적이다.

- 알림 패널 UI는 **Client Component**로 유지
    
    (패널 열림/닫힘, 스크롤, 클릭, 읽음 처리 등 상호작용이 많음)
    
- 알림 데이터는 **Server State(TanStack Query)** 로 관리
    
    (무한 스크롤, 읽음 상태, 누적 히스토리)
    
- FCM 수신 로직은 Client 환경에서 처리하되, 결과 반영은 **서버 데이터 refetch/invalidate**로 동기화한다.

> 핵심: “푸시를 받았으니 화면에 즉시 추가”가 아니라
> 
> 
> “푸시를 받았다는 신호 → 서버에서 단일 진실을 다시 조회” 흐름이 가장 안정적이다.
> 
> (푸시 payload가 항상 완전한 데이터가 아닐 수 있기 때문)
> 



## **2. 주요 페이지 / 컴포넌트 구조 (Notification Domain)**
### **시퀀스 다이어그램**
<img width="8191" height="5617" alt="알림" src="https://github.com/user-attachments/assets/3d3c0a1f-4547-449b-a944-0bb758913cd0" />

### **2.1 페이지 (Pages)**

Notification 도메인은 독립적인 라우트 페이지를 강제하지 않고,

**전역 패널(Global Panel)** 형태로 제공하는 것이 UX적으로 자연스럽다.

- 사용자는 어느 화면에 있든 알림을 확인할 수 있어야 하고,
- 알림은 “현재 화면의 흐름을 끊지 않고” 열어보는 방식이 적합하며,
- PWA/AppView에서 상단 아이콘/헤더 패널로 제공하는 패턴이 일반적이다.

따라서 구조는

- App Layout(Header) 영역에 `NotificationBell` + `NotificationPanel` 배치
- 필요 시 `/notifications` 라우트를 추가할 수 있으나 MVP에서는 패널 중심으로 간다.



### **2.2 패널 / 서브 플로우 (Notification Domain 전용)**

▶️ `NotificationPanel`

- **역할**
    - 누적된 알림을 무한 스크롤로 표시
    - 읽음/안읽음 스타일 구분
    - 알림 클릭 시 해당 화면으로 이동
- **UI 정책**
    - 패널 내부 스크롤 가능
    - 알림 개수 제한 없음 (무한 스크롤)
    - 읽음 처리된 알림도 삭제되지 않고 계속 누적
- **추가 고려**
    - “안 읽은 알림 개수” 배지(벨 아이콘) 표시



## **3. 상태 관리 전략 (State Strategy)**

Notification 도메인의 핵심은 “상태의 책임 분리”다.

### **3.1 Client State (Zustand) — “패널 UI 상태” 단일 소유**

Zustand는 알림 데이터 저장소가 아니라, **UI 상태 저장소**로만 사용한다.

관리 대상 예시

- panelOpen: boolean (열림/닫힘)
- activeNotificationId: string | null
- lastSeenAt: (옵션) 패널 열었을 때 기준 시각 (배지 감소 정책에 필요할 수도)

수명 주기

- 시작: 앱 진입 시 스토어 생성
- 유지: 앱 전역에서 유지
- 종료: 로그아웃 시 reset

> 원칙: 알림 데이터(리스트, 읽음 여부)는 Zustand에 저장하지 않는다.
> 


### *3.2 Server State (TanStack Query) — “알림 데이터” 단일 진실 공급원

관리 대상

- 알림 리스트 (cursor 기반 pagination)
- 읽음 여부
- 안 읽은 개수(unread count)

원칙

- 알림 패널은 Query 데이터를 렌더한다.
- 읽음 처리 성공 시 해당 알림/카운트 Query를 동기화한다.
- FCM 수신 시 Query를 invalidate하여 최신 데이터를 재조회한다.


# **4. 컴포넌트 / 폴더 구조 (FSD 기반)**

Notification 도메인은 단순 UI 집합이 아니라,

- 도메인 이벤트 발생(Chat/Report)
- 서버 알림 레코드 생성 및 저장
- FCM 전달
- 클라이언트 수신 및 동기화
- 패널 UI에서 누적 리스트 제공
- 읽음 처리 및 클릭 라우팅

이 여러 책임이 얽힌 플로우다.

따라서 폴더 구조는 “페이지에서 모든 걸 처리”하는 방식이 아니라, Auth/Chat/Report에서 했던 방식 그대로

- routes(pages) - layer 조합(전역 레이아웃 배치)
- 사용자 행동(패널 열기/닫기, 읽음 처리, 클릭 이동, 동기화 트리거) - features
- 도메인 모델과 서버 조회 - entities
- FCM/인프라/공통 UI - shared

이 원칙을 그대로 적용한다.


## **4.1 라우트 단위 (routes)**

**routes의 책임 (Auth 레퍼런스 기준 동일)**

routes는 “화면 구성 + 라우팅 분기 + feature/widget 배치”까지만 한다.

- API 직접 호출 하지 않음. (가능하면 feature/entities에 위임)
- FCM 수신/초기화 같은 인프라 로직을 routes에 두지 않음(shared로 격리)
- 복잡한 상태 판단(권한/토큰/플랫폼)은 util 또는 provider로 추출


### **(1) 전역 Layout (예: `app/(main)/layout.tsx`)**

Notification 도메인은 보통 라우트 페이지보다 “전역 UI”에 가까우므로,

routes에서 하는 일은 다음 정도로 제한한다.

- Header/TopBar 영역에 `NotificationBell` widget 배치
- 벨 클릭 시 panel open/close (feature 연결)
- `NotificationPanel` widget을 layout 레벨에서 렌더

> 중요한 점: Layout이 알림 데이터를 직접 가져오거나, FCM을 직접 초기화하지 않는다.
> 
> 
> Layout은 “패널이 존재한다”는 UI 배치만 하고, 데이터/행동은 widget/feature/entities로 내려간다.
> 


### **(2) (옵션) `/notifications` 라우트 추가 가능**

추후 “전체 화면 알림”이 필요하면 `/notifications`를 추가할 수 있다.

하지만 MVP에서는 패널 UX로 충분하므로, 문서에는 “추가 가능” 정도로만 남긴다.


## **4.2 위젯/피처 단위**

Auth 문서에서 widgets/features/entities/shared 구분을 한 것처럼 Notification도 동일하게 간다.


## **4.3 widgets**

widgets는 “화면의 큰 블록”이다.

여러 feature/entity를 조합해서 **재사용 가능한 덩어리 UI**를 만든다.


### **`NotificationBell`**

- 헤더에 위치하는 알림 진입점
- 안 읽은 알림 개수를 badge로 표시
- 클릭 시 패널 open/close

구성 요소

- `UnreadBadge` (Query 기반)
- `TogglePanelButton` (feature 연결)

> bell은 “데이터 표시 + 패널 트리거”까지만 책임진다.
> 
> 
> 실제 리스트 렌더링은 panel widget에서 담당한다.
> 


### **`NotificationPanel`**

- 패널 UI 컨테이너
- 내부 스크롤 영역
- 무한 스크롤 트리거(IntersectionObserver)
- 알림 리스트 렌더링 및 empty state 처리

포함 요소

- `NotificationList`
- `PanelHeader` (예: “알림” + 닫기 버튼)
- `LoadingSkeleton`
- `EmptyState`

> 패널은 “패널이라는 UI 경험”을 책임지고,
> 
> 
> 데이터 조회/무한 스크롤/읽음 처리는 각각 feature/entities가 맡는다.
> 


### **`NotificationList`**

- 서버에서 받은 알림을 순서대로 렌더
- 읽음/안읽음 스타일 분기
- 클릭 이벤트를 feature로 위임

렌더 정책

- 최신순 정렬(서버 권장)
- 읽음 처리된 알림도 그대로 유지


### **`NotificationItem`**

- 단일 알림 카드 UI
- 제목, 내용, 시간, 읽음 상태 표시
- 클릭 시:
    - 읽음 처리
    - target으로 라우팅

> 클릭 시 “읽음 처리와 라우팅”을 item 내부에서 해도 되지만,
> 
> 
> 도메인 행위(읽음 처리, 라우팅)는 feature로 위임하는 것이 유지보수에 유리하다.
> 


## **4.4 features**

features는 “사용자 행동 + mutation + UI 제어”를 포함한다.

Notification 도메인의 핵심 행위는 다음과 같다.


### **(A) 패널 인터랙션 단계**

- `toggle-notification-panel`
    - panel open/close
    - open 시 초기 로딩 트리거(Query prefetch 가능)
- `close-notification-panel`
    - esc/overlay 클릭 등 UX 처리

> 패널 상태는 UI 상태이므로 Zustand가 소유하고, toggle feature가 이를 제어한다.
> 


### **(B) 읽음 처리 단계**

- `mark-notification-read`
    - `PATCH /notifications/{id}/read`
    - 성공 시 캐시 반영(optimistic 가능)
    - 실패 시 토스트 + 상태 복구

읽음 처리 UX 정책(선택지):

1. **알림 클릭 시 읽음 처리** (권장, 일관적)
2. 패널 열 때 화면에 보이는 것부터 읽음 처리
    
    (사용자 의도와 어긋날 수 있어 신중)
    

MVP는 (1)이 단순하고 오해가 적다.


### **(C) 알림 클릭(행동 유도) 단계**

- `handle-notification-click`
    - 읽음 처리 트리거
    - target 기반 라우팅
    - 라우팅 실패 시 fallback(`/chat/requests` 또는 `/reports`)

> 알림은 ‘정보 제공’이 아니라 ‘행동 유도’가 목적이므로, 클릭 이벤트는 반드시 도메인 이동과 연결된다.
> 


### **(D) FCM 동기화 단계**

- `sync-fcm-notification`
    - FCM 메시지 수신 시
    - `invalidateQueries(['notifications'])`
    - `invalidateQueries(['unreadCount'])`

> FCM payload를 그대로 UI에 꽂아 넣기보다, “서버에서 다시 조회”로 정합성을 맞춘다.
> 

## **4.5 entities**

entities는 “도메인 모델 + 서버조회(Query)”가 핵심이다.


### **`notification`**

**타입 정의(예시)**

- `id`: string
- `eventType`: string (enum)
- `title`: string
- `message`: string
- `isRead`: boolean
- `createdAt`: string
- `target`:
    - `targetType`: `'CHAT_REQUEST' | 'CHAT_ROOM' | 'REPORT' | 'REPORT_ARCHIVE' | ...`
    - `targetId`: string | null
    - `deepLink`: string (옵션, 서버가 라우팅을 내려주는 방식)

**query**

- `useNotificationsQuery({ cursor, limit })` (무한 스크롤)
- `useUnreadCountQuery()` (벨 badge)

> 읽음 처리 후에도 사라지지 않으므로 “cursor pagination”이 필수다.
> 
> 
> 단순 page 기반보다 cursor가 데이터 변경(새 알림 추가) 상황에서 안정적이다.
> 


## **4.6 shared**

shared는 “도메인 무관 인프라 + 공통 UI”다.

- `shared/api`
    - fetcher, auth header, error mapper, pagination helper
- `shared/ui`
    - panel, badge, toast, skeleton, empty-state
- `shared/lib`
    - time format, route guard util, debounce
- `shared/notification`
    - FCM 초기화
    - foreground 메시지 수신 핸들러
    - permission 체크/요청 유틸
    - service worker 등록 유틸(웹 푸시)
- (옵션) `shared/realtime`
    - 다른 실시간 도메인과 공통화할 것이 있으면 분리 가능

> FCM 관련 로직은 앱 전역에 영향을 주는 인프라다.
> 
> 
> 따라서 routes/widget에 흩뿌리지 않고 shared/notification에 캡슐화하는 게 핵심이다.
> 


# **5. API 연동 방식 (API Integration)**

Notification 도메인 API는 본질적으로 “서버가 알림을 생성하고, 클라이언트는 조회/상태 변경(읽음)만 한다” 구조가 가장 안정적이다.


- 클라이언트가 알림을 만들지 않는다.
- 서버 도메인 이벤트(Chat/Report)가 발생하면 서버가 Notification 레코드를 만든다.
- FCM은 전달 채널로 사용하며, 최종 데이터는 서버 조회로 확정한다.


## **5.1 알림 생성 (서버 내부 처리) — 클라이언트 직접 호출 없음**

알림 생성은 다음 이벤트에서 발생한다.

- 구직자 채팅 요청 승인됨
- 구직자 채팅 요청 거절됨
- 현직자에게 새로운 채팅 요청 도착
- 구직자 레포트 분석 완료
- 구직자 레포트 분석 실패

즉, Chat/Report 도메인의 상태 전이 시 서버에서:

1. Notification 레코드 저장
2. FCM 발송
3. 클라이언트는 수신 → 서버 리스트 invalidate

> 클라이언트는 “이벤트를 만들고 푸시를 보낸다”가 아니라
> 
> 
> “푸시를 신호로 받아 서버 상태를 다시 조회한다” 구조가 원칙이다.
> 


## **5.2 알림 리스트 조회 (List) — 무한 스크롤 기반**

### 엔드포인트 예시

- `GET /notifications?cursor=&limit=`

응답 예시(개념)

- `items: Notification[]`
- `nextCursor: string | null`

정렬 정책

- 최신순(서버에서 보장 권장)

프론트 처리

- `useInfiniteQuery`로 연결
- 패널 내부 스크롤 하단에서 `fetchNextPage`

> 알림은 무한히 쌓이므로 “limit 없음”이 아니라 “limit은 반드시 있고, 무한 스크롤로 이어붙인다”가 정답이다.
> 


## **5.3 안 읽은 알림 개수 조회 (Unread Count)**

### 엔드포인트 예시

- `GET /notifications/unread-count`

벨 badge는 매우 자주 렌더될 수 있으므로:

- payload를 작게 유지하는 것이 좋다.

프론트 처리

- panel을 열지 않아도 badge가 업데이트되어야 하므로 Query로 별도 관리한다.


## **5.4 읽음 처리 (Read)**

### 엔드포인트 예시

- `PATCH /notifications/{id}/read`

프론트 처리(권장 흐름)

1. 알림 클릭
2. optimistic update로 isRead=true 반영
3. 서버 patch 요청
4. 실패 시 롤백 + 토스트
5. 성공 시 `invalidateQueries(['unreadCount'])`로 badge 동기화

> 읽음 처리는 UX상 즉각 반응이 중요하므로 optimistic update가 적합하다.
> 


## **5.5 FCM 연동 흐름 (수신 → 동기화)**

### 발송 측(서버)

- Notification 레코드 생성 후 FCM 발송
- payload는 최소 정보만 포함하는 것이 안전하다.
    - notificationId
    - eventType
    - targetType/targetId (옵션)
    - createdAt

### 수신 측(클라이언트)

- foreground 수신:
    - 토스트로 “새 알림” 안내(옵션)
    - `invalidateQueries(['notifications'])`
    - `invalidateQueries(['unreadCount'])`
- background 수신:
    - OS 알림 표시
    - 사용자가 클릭하여 앱 진입하면 동일하게 서버 조회로 정합성 맞춤

> 푸시 payload만 믿고 리스트에 직접 추가하면,
> 
> 
> 이미 읽음 처리된 알림/중복 알림/서버 저장 실패 등 정합성 문제가 생길 수 있다.
> 


# **6. Error Handling 규칙 (Notification Domain)**

Auth/Chat/Report와 동일하게 “사용자 경험 기준 3단계”로 나눈다.


## **6.1 사용자 행동을 막는 에러 (검증/상태 에러)**

### 예시

- 읽음 처리 대상 알림이 존재하지 않음(404)
- 권한 없는 알림 접근(403)
- target이 더 이상 유효하지 않음(삭제된 report 등)

### 처리 원칙

- 읽음 처리 404/403:
    - 토스트로 안내 (“알림을 처리할 수 없습니다.”)
    - 리스트는 유지하되, 필요 시 다음 refetch에서 정리(서버 정책에 따라)
- target 접근 불가:
    - fallback 경로로 이동(`/reports` 또는 `/chat/requests`)
    - “대상이 존재하지 않습니다.” 토스트

> 알림은 과거 기록이므로, target이 사라질 수 있는 상황(삭제/만료)도 반드시 고려해야 한다.
> 


## **6.2 재시도 가능한 에러 (네트워크/일시적 장애)**

### 예시

- 알림 리스트 조회 실패
- 읽음 처리 PATCH 실패(네트워크)
- unread-count 조회 실패

### 처리 원칙

- 조회 실패:
    - 패널 내부에 에러 상태 UI + 재시도 버튼
    - 토스트는 최소화(패널 열 때마다 토스트 폭격 방지)
- 읽음 처리 실패:
    - optimistic update 롤백
    - 토스트 (“네트워크 오류로 읽음 처리에 실패했습니다.”)
    - 재시도는 사용자가 다시 클릭하면 자연스럽게 시도됨


## **6.3 치명 에러 (세션/인증)**

### 예시

- 401 (세션 만료)

### 처리 원칙

- `/login`으로 리다이렉트
- notification panel state reset
- (가능하면) “다시 로그인해주세요” 토스트


## **6.4 FCM 관련 오류 처리**

FCM은 성공/실패가 사용자에게 직접 보이면 혼란스럽다.

도메인 정책은 다음처럼 잡는 것이 안전하다.

- 푸시 수신 실패는 사용자에게 직접 노출하지 않는다.
- 대신 사용자가 패널을 열면 서버 조회로 복구된다.
- 권한 미허용(푸시 차단) 상태도 “기능 전체가 망가짐”이 아니라
    
    “푸시만 못 받고 패널로 확인 가능”하게 만든다.
    

> 결론: FCM 실패는 “핵심 기능 장애”가 아니라 “전달 채널 손실”로 취급한다.
> 


# **7. 성능 최적화 및 확장 고려 (Performance & Scalability)**

Notification 도메인의 성능 핵심은

- 알림이 무한히 쌓인다(무한 스크롤)
- badge는 자주 업데이트된다
- 푸시 수신 시 invalidate가 빈번해질 수 있다

이 세 가지를 안정적으로 제어하는 것이다.


## **7.1 무한 스크롤 성능 (cursor pagination + 렌더 최적화)**

- cursor pagination으로 서버/클라 양쪽 모두 안정적으로 페이지네이션
- 패널 리스트 렌더가 길어질 경우:
    - 추후 windowing(가상 스크롤) 도입 가능하도록 `NotificationList`를 widget으로 캡슐화
- skeleton/placeholder를 사용해 “불러오는 중” 상태를 명확히

> 알림은 무제한이므로 “전체 다 불러오기”는 금지해야 한다.
> 


## **7.2 unread count 갱신 비용 제어**

unread count는 화면에 항상 보일 수 있다.

따라서 다음 전략이 좋다.

- `GET /notifications/unread-count`는 가볍게 유지
- 읽음 처리 성공 시에만 invalidate (불필요한 refetch 방지)
- 푸시 수신 시에도 invalidate하되, 너무 잦으면 throttle 고려


## **7.3 푸시 폭증/중복 수신 대응**

같은 이벤트가 여러 번 발송되거나,

클라이언트에서 중복 수신될 수 있다.

대응 원칙:

- 중복 제거는 클라이언트가 아니라 서버 저장 레벨에서 idempotent하게 처리하는 것이 최선
- 클라이언트는:
    - 푸시 수신 시 “리스트 invalidate”만 수행하고
    - payload 기반으로 임의로 insert하지 않는다


## **7.4 알림 이벤트 확장성**

eventType을 enum으로 관리하고, target을 일반화하면 확장에 강해진다.

예:

- `eventType`: `CHAT_REQUEST_APPROVED`, `REPORT_ANALYSIS_COMPLETED` ...
- `targetType`: `CHAT_ROOM`, `CHAT_REQUEST`, `REPORT`, `REPORT_ARCHIVE`
- `targetId`: string

추후 확장 시:

- eventType만 추가
- targetType 라우팅 규칙만 추가
- UI 텍스트는 서버 또는 프론트 매핑으로 확장


## **7.5 알림 채널 확장성**

장기적으로 알림 채널은 늘어날 수 있다.

- Push(FCM)
- Email
- SMS
- 카카오 알림톡 등

이때 핵심은:

- “Notification Event”는 동일하게 유지
- 채널만 다르게 발송

즉, 도메인 이벤트 모델을 고정하면 채널 확장은 자연스럽다.

# **8. 도메인 설계 핵심 요약**

1. Notification은 **Chat/Report 도메인의 상태 전이를 사용자에게 전달하는 브릿지 도메인**이다.
2. FCM은 전달 채널일 뿐, **알림 데이터의 단일 진실은 서버(Notification API)** 이다.
3. 알림은 읽고 사라지는 것이 아니라 **누적 히스토리 자산**이며, 무한 스크롤로 관리한다.
4. 알림 클릭은 정보 확인이 아니라 **행동 전환(채팅 입장/레포트 확인)**으로 연결되어야 한다.
5. 구조는 FSD 원칙대로 routes는 배치만, 행동은 feature, 데이터는 entities, 인프라는 shared로 분리한다.


# **알림 이벤트 정의 (초기 MVP)**

## **구직자**

### 레포트 성공

- **제목:** 최종 레포트 분석 완료
- **내용:** 최종 레포트 분석이 완료되었습니다.
- **시점:** 레포트 상태 `COMPLETED` 전이 시
- **target:** `REPORT` / reportId

### 레포트 실패

- **제목:** 최종 레포트 분석 실패
- **내용:** 최종 레포트 분석을 진행할 수 없습니다.
- **시점:** 레포트 상태 `FAILED` 전이 시
- **target:** `REPORT_ARCHIVE` 또는 `REPORT`(실패 상세 정책에 따라)

### 채팅 요청 수락

- **제목:** 채팅 요청 수락됨
- **내용:** 채팅 요청이 수락되었습니다.
- **시점:** 현직자가 요청 승인 시
- **target:** `CHAT_ROOM` / roomId

### 채팅 요청 거절

- **제목:** 채팅 요청 거절됨
- **내용:** 채팅 요청이 거절되었습니다.
- **시점:** 현직자가 요청 거절 시
- **target:** `CHAT_REQUESTS` (리스트)

## **현직자**

### 새로운 채팅 요청 도착

- **제목:** 새로운 채팅 요청 도착
- **내용:** 새로운 채팅 요청이 도착했습니다.
- **시점:** 구직자가 요청 생성 시
- **target:** `CHAT_REQUEST` / requestId
