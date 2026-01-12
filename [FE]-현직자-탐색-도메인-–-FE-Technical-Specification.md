# 배경 (Background)

**도메인 목표 (Objective)**

**[1] SSR/SEO 전략과 CSR 상호작용 성능의 균형**

현직자 탐색 도메인은 “유입 → 탐색 → 신뢰 확보(후기/상세) → 행동(요청)”까지 이어지는 상위 퍼널 역할을 한다.

- **비회원에게도 탐색을 허용**하여 SEO 및 공유 링크 기반 유입을 만들고,
- 회원에게는 개인화 추천(기술 스택 기반)을 제공하여 탐색 효율과 전환율을 높이며,
- 프론트엔드 관점에서는 리스트/검색/상세/후기/요청 모달이라는 복합 UI를 성능 저하 없이 제공하는 것을 목표로 한다.

이 도메인은 “앱의 메인 가치(전문성 있는 현직자 탐색)”를 로그인 전에 보여줘야 하므로, SSR/SEO 전략과 CSR 상호작용 성능의 균형이 핵심 설계 포인트다.

**[2] SEO & Growth 의사결정**

탐색 도메인은 아래 이유로 비회원 접근이 필요하다.

**검색 엔진 인덱싱 대상 확보**

- `/experts`, `/experts/search?q=`, `/experts/[id]` 같은 페이지가 인덱싱되면
- “검색어 기반 랜딩 → 탐색 → 상세 → 행동” 흐름이 가능해진다.

공유 링크 UX

- 커뮤니티/지인 공유로 들어온 사용자가 로그인 화면에서 막히면 이탈률이 급증한다.
- 최소한 “상세 정보/후기”까지는 비회원이 읽을 수 있어야 신뢰를 만든다.

전환 시점 최적화

- “탐색”은 비회원 허용, “행동(요청/커피챗)”은 로그인 요구. → 가치를 체감한 뒤 로그인하도록 설계한다.

**핵심 결과 (Key Results n)** 

 ****추후 작성 예정

**문제 정의 (Problem)**

**1.  검색만으로는 첫 방문자를 잡기 어렵다**

검색은 “무엇을 찾는지 아는 사람”에게 유리하다. 하지만 첫 방문자는 검색어를 떠올리지 못해 이탈할 수 있다.

➡️ 해결방안: 검색창 아래 추천 리스트 제공

- 비회원: 매너지수 상위 or 랜덤 추천
- 회원: 기술 스택 유사도 기반 추천

**2. 리스트는 모바일에서 성능 병목이 가장 빠르게 드러난다**

- 스크롤 시 프레임 드랍
- 항목 증가에 따른 DOM 폭증
- 이미지/태그로 인한 레이아웃 쉬프트
- 검색 요청 폭발로 인한 네트워크 병목

➡️ 해결방안: 리스트 가상화 + 이미지/텍스트 렌더 제어 + 검색 debounce/cancel + 캐시

**3. 상세/후기/요청 모달이 얹히면 번들이 커진다**

탐색 화면 자체는 가볍지만, 상세 모달 + 후기 + 요청 폼(드롭다운/폼 검증)이 한 페이지에 같이 있으면 초기 JS가 무거워진다.

➡️ 해결: 후기 CSR 분리 + 모달 dynamic import + 행동 컴포넌트 lazy loading
➡️ 해결: 모달의 수 줄이기(별도의 페이지로 분리)

**참고 자료 (Documnet)**

- 추후 작성

# 1. 설계 및 기술 자료 (Architecture & Technical Documentation)

## 1. 렌더링 & SEO 전략

탐색 도메인은 “SEO 실험” 때문에 SSR을 고민해야 하는데, 모든 것을 SSR로 하면 오히려 성능/비용/복잡도가 증가한다.

따라서 **SEO에 기여하는 콘텐츠만 SSR로 제공**하고, 상호작용/무거운 데이터는 CSR로 분리한다.

### 1.1 SSR 적용 범위 (인덱싱 가치 기준)

**SSR로 제공해야 하는 것 (인덱싱/공유 가치가 큰 영역)**

- `/experts` 추천 리스트의 최소 콘텐츠(닉네임/태그 요약/짧은 소개)
- `/experts/search?q=` 검색 결과 리스트의 최소 콘텐츠
- `/experts/[id]` 상세 페이지의 프로필 요약(회사/직무/태그/소개)

**CSR로 분리하는 것 (무겁거나 최신성이 중요한 영역)**

- 후기 탭 및 후기 리스트
- 무한 스크롤 추가 페이지
- “요청하기/커피챗” 모달 및 폼 UI

> 핵심 원칙: “크롤러에게 보여줄 텍스트는 SSR, 사용자 상호작용/긴 리스트는 CSR”
> 

### 1.2 URL 설계 (SEO + 캐시 + 공유 안정성)

- `/experts` : 추천/탐색 메인
- `/experts/search?q=백엔드&sort=default&page=1`
    - 검색어(q), 정렬(sort), 페이지(page)가 URL에 존재해야 **인덱싱/공유/복원**이 가능
- `/experts/[expertId]`
    - 상세 페이지는 고유 URL로 존재해야 크롤링/공유 시 일관성이 생김

**“모달 기반 상세”를 쓰더라도 URL은 유지**

- 리스트에서 상세 클릭 시
    - 기본은 `/experts/[id]`로 라우팅
    - AppView 등 UX 상 모달이 필요하면
        - URL은 `/experts/[id]`로 바꾸되 UI는 overlay로 처리(히스토리 back 지원)

---

### 1.3 Metadata / OG / Robots

- `/experts`: `title="현직자 탐색 | Re-Fit"`
- `/experts/search?q=...`: `title="'{q}' 검색 결과 | Re-Fit"`
- `/experts/[id]`: `title="{닉네임} · {직무} | Re-Fit"`

OG(OpenGraph)는 최소한

- og:title, og:description
- og:url
- og:image(기본 이미지)

Robots 전략

- 검색어 페이지를 전부 인덱싱할지(노이즈 많음) vs 일부만 인덱싱할지(전략 필요)
    - 초기 실험 단계에서는 `index,follow`로 두고, 추후 로그 기반으로 노이즈 판단 후 정책 변경 가능

## 2. 주요 페이지 / 컴포넌트 구조
### **시퀀스 다이어그램**
<img width="580" height="810" alt="현직자 탐색" src="https://github.com/user-attachments/assets/64f53217-9cd1-4bb4-84c9-5136666b7329" />


### 2.1 페이지 (Pages)

▶️ `/experts` : 탐색 메인 (추천 + 검색 진입)

- 주요 기능
    - 상단 검색창(입력 + 검색 버튼)
    - 검색창 아래 추천 리스트 (회원/비회원 추천 기준이 다름)
    - 리스트 항목 클릭 → 상세(페이지/모달)
    - 추후) 하단 필터(태그/직무/경력) 확장 가능
- 추천 리스트 정책(중요: 서버/클라이언트 책임 분리)
    - 비회원 추천: 서버가 “매너지수 기준” 혹은 “랜덤” 결과 제공
    - 회원 추천: 서버가 사용자 프로필(tech stack) 기반으로 유사도 계산 후 결과 제공

→ 프론트는 “추천 로직”을 알 필요 없이 `GET /experts/recommend` 결과를 그대로 렌더링한다.

- **API 연동**
    - `GET /experts/recommend?strategy=top|random|match&limit=`
    - 비회원: `top` 또는 `random`
    - 회원: `match`
- **데이터 로딩 시점**
    - SSR 단계: 첫 추천 리스트를 서버에서 렌더해 HTML로 내려줌
    - CSR 단계: TanStack Query hydration 후 캐시로 재사용(깜빡임 방지)
- **에러 처리**
    - 추천 실패: empty state + “다시 시도”
    - 추천 결과 없음: “추천할 현직자가 없습니다”

▶️ `/experts/search` : 검색 결과 리스트

- **주요 기능**
    1. 검색어 기반 결과 리스트
    2. 정렬 선택(기본/매너지수/경력 등)
    3. 페이징 or 무한 스크롤(최종 선택 필요하지만 성능 정책은 둘 다 대비)
    4. 결과 없음(empty state)

- **API 연동**
    - `GET /experts/search?q=&sort=&page=&size=`
    - 정렬 UI 변경 시 URL querystring 반영
        - URL 변경은 **상태 복원 + 공유 + SEO** 때문에 필수
- **데이터 로딩 시점**
    - SSR: 첫 페이지 결과는 서버에서 렌더
    - CSR: 다음 페이지부터는 무한 스크롤/버튼으로 로딩
    

▶️ `/experts/[expertId]` : 현직자 상세

- **주요 기능**
    1. 프로필 요약(닉네임, 회사, 직무, 태그, 소개)
    2. 탭: 상세정보 / 후기
    3. CTA: 피드백 요청하기 / 커피챗 요청하기
    4. 후기 더보기(선택)
- **API 연동**
    - `GET /experts/{id}` (SSR)
    - `GET /experts/{id}/reviews?page=` (CSR, 탭 진입 시점 로딩)
    
- **권한/전환 정책**
    - 비회원: 상세/후기 열람 가능
    - 비회원이 CTA 클릭: `/login?next=/experts/{id}`
    - 로그인 후 돌아오면 동일 expert 상세에서 CTA 재진입 가능

## **3. 상태 관리 전략 (State Strategy)**

현직자 탐색 도메인은 “읽기 위주”이지만, 상태가 없는 도메인은 아니다.

이 도메인이 관리하는 상태는 다음 3가지 축으로 나뉜다.

1. **탐색 상태** (추천 / 검색 / 페이지 위치)
2. **전환 상태** (비회원 → 회원, CTA 가능 여부)
3. **UI 상호작용 상태** (모달, 입력, 스크롤)

핵심 목표는 다음과 같다.

- **탐색 상태는 서버 상태로 고정**
- **URL이 상태의 단일 표현**
- **UI 상태는 언제든 버려도 안전**

### **3.1 Server State (TanStack Query) – 탐색의 단일 진실**

탐색 도메인의 데이터는 모두 서버가 진실이다.

### 관리 대상 (명확화)

- 추천 리스트 (전략별)
- 검색 결과 (query 기반)
- 전문가 상세 요약
- 후기 리스트
- CTA 가능 여부(로그인 상태에 따라 파생)

### Query Key (업데이트)

```tsx
// 추천 (전략은 서버가 결정)
['experts', 'recommend', { strategy, limit }]

// 검색 (URL = key)
['experts', 'search', { q, sort, page, size }]

// 상세
['expert', expertId]

// 후기 (CSR 전용)
['expertReviews', expertId, page]

```

### 핵심 규칙 (강조)

- SSR에서 사용한 query key는 CSR에서도 반드시 동일
- 리스트 → 상세 이동 시 invalidate 금지
- 검색 조건 변경은 URL 변경 = query key 변경

### **3.2 Client State – “버려도 되는 상태만”**

Client State는 **절대 도메인 판단을 가지지 않는다.**

### 허용 범위 (명시)

- 검색 input 값 (URL 반영 전)
- 정렬 드롭다운 UI 상태
- 모달 open / close
- debounce / abort controller
- intersection observer ref

### **3.3 URL = 탐색 상태 머신**

탐색 도메인은 **URL 기반 상태 머신**이다.

```
/experts
→ 추천 상태

/experts/search?q=백엔드
→ 검색 상태

/experts/search?q=백엔드&page=3
→ 탐색 진행 상태

/experts/123
→ 상세 상태

```

### 이 구조의 의미

- 브라우저 history = 탐색 히스토리
- back/forward = 상태 전이
- 공유 링크 = 동일한 상태 재현

## **4. 컴포넌트 / 폴더 구조 (FSD 기반)**

탐색 도메인은 “탐색 → 신뢰 → 전환 유도”의 흐름을 가진다.

따라서 구조의 핵심은

> 페이지 중심이 아닌 **탐색 흐름 중심**
> 

### **4.1 routes – 탐색 단계의 조합기**

routes는 **상태를 판단하지 않는다.**

단지 “어떤 단계의 탐색인가”만 결정한다.

### **`/experts` – 탐색 시작점**

- 추천 데이터 SSR
- 로그인 여부 판별 (전략 파라미터 전달)
- 추천 리스트 widget 배치
- 검색 진입 UI 배치

추천 전략 판단하지 않음.

데이터 조합 로직하지 않음.

### **`/experts/search` – 탐색 진행 상태**

- URL query 파싱
- page=1 결과 SSR
- infinite scroll widget 배치
- empty state / error state 배치

> 이 페이지는 “검색 결과 화면”이 아니라 “탐색이 진행 중인 상태다.
> 

### **`/experts/[expertId]` – 신뢰 확보 단계**

- 현직자 요약 SSR
- 후기 탭 CSR 분리
- CTA 클릭 시 전환 가드만 수행

### **4.2 widgets – 탐색 화면의 블록**

widgets는 “탐색 단계를 시각화하는 블록”이다.

### **`ExpertsRecommendList`**

- 카드 리스트
- skeleton
- empty state

> 추천 리스트는 “전략”이 아니라 “탐색의 시작점”이다.
> 

### **`ExpertsSearchResultList`**

- 결과 리스트
- infinite scroll
- no-result 안내

> 이 widget은 pagination 전략을 내부에 숨긴다.
> 

### **`ExpertDetailLayout`**

- 프로필 요약
- 탭 구조 (상세 / 후기)
- CTA 영역

> “상세 페이지”가 아니라 “신뢰 형성 레이아웃”이다.
> 

### **4.3 features – 탐색 중 사용자 행동**

features는 “탐색을 진전시키는 행동”이다.

### (A) 탐색 행동

- `search-experts`
- `change-sort`
- `load-more-experts`

→ URL 변경 + query refetch만 담당

### (B) 전환 행동

- `open-request-modal`
- `redirect-login-with-next`

> 탐색 도메인의 전환은
> 
> - “요청 생성”이 아니라 “진입 허용/차단”이다.

### (C) 후기 탐색

- `load-reviews`
- `paginate-reviews`

### **4.4 entities – 탐색 도메인의 모델**

### `expert`

```tsx
{
  id
  nickname
  company
  job
  careerLevel
  skills[]
  introduction
  mannerScore
}

```

### `expertReview`

```tsx
{
  reviewId
  expertId
  score
  comment
  createdAt
}

```

### **4.5 shared – 탐색 인프라**

- `shared/api` – fetcher, auth, error normalize
- `shared/ui` – card, skeleton, modal
- `shared/lib`
    - debounce
    - url builder
    - intersection observer

## **5. API 연동 방식**

탐색 도메인은 **읽기 API만 소유**한다.

### **5.1 탐색 API**

```
GET /api/v3/experts
GET /api/v3/experts?q=&sort=&page=&size=

```

- SSR: 첫 페이지
- CSR: 이후 페이지

### **5.2 상세 / 후기**

```
GET /api/v3/experts/{id}
GET /api/v3/experts/{id}/reviews

```

- 상세: SSR
- 후기: CSR

## **6. Error Handling**

추후 작성 예정

## **7. 성능 최적화**

추후 작성 예정

## **8. 도메인 설계 핵심 요약 (업데이트)**

1. 탐색 도메인은 **상태 머신을 가진 읽기 도메인**이다.
2. URL이 탐색 상태의 단일 표현이다.
3. SSR은 “신뢰 형성용 텍스트”에만 사용한다.
4. 탐색 도메인은 전환을 **완결하지 않는다.**
5. Chat 도메인과의 경계가 명확해야 구조가 무너지지 않는다.