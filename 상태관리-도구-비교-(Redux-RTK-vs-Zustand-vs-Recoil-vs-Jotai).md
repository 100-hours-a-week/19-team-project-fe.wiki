# 상태관리 도구 비교  
Redux / RTK vs Zustand vs Recoil vs Jotai

> 목적  
> 프로젝트에서 전역 상태 관리 도구를 선택할 때  
> **상태 책임, 구조적 차이, 성능 제어 방식, SSR/Next.js(App Router) 적합성** 관점에서 비교 정리한다.

---

## 목차

1. 전역 상태 vs 서버 상태  
2. 한눈에 비교 표  
3. 핵심 개념: Flux / Redux / Atom  
4. Redux / RTK  
5. Zustand  
6. Recoil  
7. Jotai  
8. 성능 제어 관점 비교  
9. Next.js(App Router) + SSR 관점  
10. 선택 가이드  
11. 권장 운영 원칙  

---

## 1. 전역 상태 vs 서버 상태

상태 관리 논의의 출발점은 “이 상태의 진실은 어디에 있는가”이다.

### 전역(클라이언트) 상태
- 서버와 직접 동기화되지 않음
- UI 동작과 직접 연결됨
- 새로고침 시 초기화되어도 문제 없는 경우가 많음

예시
- 모달 열림/닫힘
- 토스트 메시지
- 전역 로딩 상태
- 탭 / 필터 / 토글
- 로그인 여부(세션 플래그)

### 서버 상태(Server State)
- 서버 API 응답이 진실의 원천
- 비동기 흐름(loading / error / refetch)이 중요
- 캐싱과 동기화가 핵심

예시
- 게시글 목록
- 사용자 프로필
- 검색 결과
- 페이지네이션 데이터

> 권장  
> 서버 상태는 React Query / SWR  
> 전역(UI) 상태는 Redux / Zustand / Recoil / Jotai

---

## 2. 한눈에 비교 표

| 항목 | Redux / RTK | Recoil | Jotai | Zustand |
|---|---|---|---|---|
| 보일러플레이트 | 많음 (RTK로 감소) | 적음 | 적음 | 매우 적음 |
| 전역 구조 | 단일 Store 트리 | Atom 기반 | Atom 기반 | 자유로운 Store |
| 러닝 커브 | 높음 | 중간 | 낮음 | 낮음 |
| 성능 제어 | Selector 필수 | Atom 단위 자동 | Atom 단위 자동 | 선택적 구독 |
| SSR 연동 | 설정 필요 | 제한적 | 제한적 | 단순 |
| 번들 크기 | 큼 | 중간 | 작음 | 매우 작음 |
| 철학 | 예측 가능성 | React스러운 분산 | 전역 useState | UI 전역 Store |

---

## 3. 핵심 개념: Flux / Redux / Atom

### 3.1 Flux 패턴

```mermaid
flowchart TD
  V[View] --> A[Action]
  A --> D[Dispatcher]
  D --> S[Store]
  S --> V
````

* 단방향 데이터 흐름
* Dispatcher가 중앙에서 Action 분배
* Store 여러 개 가능
* 규모가 커질수록 의존성 관리가 어려움

---

### 3.2 Redux (Flux의 단순화 + 엄격화)

```mermaid
flowchart TD
  V[View] -->|dispatch| ST[Store]
  ST --> R[Reducer]
  R --> NS[New State]
  NS --> ST
  ST --> V
```

* Dispatcher 제거 (`dispatch`로 통합)
* 단일 Store
* Reducer는 순수 함수
* 상태 변경 경로가 하나 → 예측 가능성 극대화

---

### 3.3 Atom 모델 (Recoil / Jotai)

```mermaid
flowchart TD
  V1[View A] <-->|useAtom| A1[Atom]
  V2[View B] <-->|useAtom| A1
  A1 --> D1[Derived Atom / Selector]
  D1 --> V3[View C]
```

* 상태의 최소 단위 = Atom
* Action / Reducer / Dispatcher 개념 없음
* 전역 useState에 가까운 모델

---

## 4. Redux / RTK

### 4.1 언제 사용하는가

* 도메인 상태가 복잡한 경우
* 상태 변경 규칙과 추적이 중요한 경우
* 팀 단위 협업에서 구조 강제가 필요한 경우

### 4.2 장점: 예측 가능성

* 상태 변경은 dispatch(action)으로만 발생
* reducer는 순수 함수
* 동일 입력 → 동일 출력
* 디버깅 및 재현성 우수

### 4.3 단점: UI 상태에는 과함

* 단순 UI 상태에도 slice / reducer / selector 필요
* 설계 비용과 코드량 증가

---

### 4.4 RTK 예제 코드

#### store.ts

```ts
import { configureStore } from "@reduxjs/toolkit";
import authReducer from "./authSlice";

export const store = configureStore({
  reducer: {
    auth: authReducer,
  },
});
```

#### authSlice.ts

```ts
import { createSlice } from "@reduxjs/toolkit";

const authSlice = createSlice({
  name: "auth",
  initialState: { isLoggedIn: false },
  reducers: {
    login: (state) => {
      state.isLoggedIn = true;
    },
    logout: (state) => {
      state.isLoggedIn = false;
    },
  },
});

export const { login, logout } = authSlice.actions;
export default authSlice.reducer;
```

---

## 5. Zustand

### 5.1 언제 사용하는가

* UI 전역 상태 관리
* Next.js App Router 환경
* 보일러플레이트 최소화

### 5.2 핵심: 선택적 구독

```ts
const isLoggedIn = useAuthStore((s) => s.isLoggedIn);
```

* 필요한 상태만 구독
* 해당 값이 바뀔 때만 리렌더링

---

### 5.3 Zustand 예제 코드

```ts
import { create } from "zustand";

type AuthState = {
  isLoggedIn: boolean;
  login: () => void;
  logout: () => void;
};

export const useAuthStore = create<AuthState>((set) => ({
  isLoggedIn: false,
  login: () => set({ isLoggedIn: true }),
  logout: () => set({ isLoggedIn: false }),
}));
```

---

### 5.4 Zustand 구조

```mermaid
flowchart TD
  V[View] -->|useStore_selector| S[Store]
  V -->|call action| S
  S -->|set state| S
  S --> V
```

---

## 6. Recoil

### 6.1 특징

* Atom 기반 상태
* 상태를 컴포넌트처럼 조립
* 파생 상태(selector) 지원

### 6.2 Recoil 예제

```ts
import { atom } from "recoil";

export const isLoggedInState = atom({
  key: "isLoggedInState",
  default: false,
});
```

```ts
import { selector } from "recoil";

export const authTextState = selector({
  key: "authText",
  get: ({ get }) => (get(isLoggedInState) ? "로그인됨" : "로그아웃"),
});
```

---

### 6.3 Recoil 구조

```mermaid
flowchart TD
  V <-->|useRecoilState| A[Atom]
  A --> S[Selector]
  S --> V2[View]
```

---

## 7. Jotai

### 7.1 특징

* Recoil보다 더 미니멀
* 전역 useState에 가장 가까움

### 7.2 Jotai 예제

```ts
import { atom } from "jotai";

export const isLoggedInAtom = atom(false);

export const authTextAtom = atom(
  (get) => (get(isLoggedInAtom) ? "로그인됨" : "로그아웃")
);
```

---

### 7.3 Jotai 구조

```mermaid
flowchart TD
  V1[View] <-->|useAtom| A1[Atom]
  A1 --> D1[Derived Atom]
  D1 --> V2[View]
```

---

## 8. 성능 제어 관점

### Redux / RTK

* 단일 Store
* Selector 설계가 성능의 핵심

```ts
useSelector((state) => state.auth.isLoggedIn);
```

### Zustand

* 선택적 구독이 기본
* 리렌더링 범위가 자연스럽게 제한됨

### Recoil / Jotai

* Atom 자체가 구독 단위
* 자동 분리

---

## 9. Next.js(App Router) + SSR

### 용어 정리: SSR / Hydration / RSC

* **SSR(Server-Side Rendering)**: 서버에서 React를 렌더링해서 HTML을 먼저 내려주는 방식
* **Hydration**: 서버가 만든 HTML에 클라이언트의 React가 “붙어서” 이벤트/상태를 활성화하는 과정

  * 서버 HTML과 클라이언트 첫 렌더 결과가 다르면 **hydration mismatch**가 날 수 있음
* **RSC(React Server Components)** / **Next.js App Router**:

  * 기본이 **Server Component**
  * 상태관리 라이브러리는 대부분 **Client Component에서만** 안정적으로 동작

---

### 1) Redux / RTK — “서버/클라이언트 Store 동기화(재수화) 필요”

Redux는 철학적으로 **앱의 전역 상태를 “단일 Store”에 모아 일관된 진실(Single Source of Truth)을 유지**하려고 함.

그런데 SSR에서는 Store가 **두 번** 생김.

1. 서버에서 요청을 처리할 때 **서버 Store 생성 → 렌더링**
2. 브라우저에서 앱이 시작할 때 **클라이언트 Store 생성 → hydration**

서버에서 렌더링할 때 사용했던 state가 클라이언트 초기 state와 다르면

* 서버가 만든 HTML 내용과 클라이언트 첫 렌더 결과가 달라지고 hydration mismatch, UI 깜빡임, 초기 화면 불일치가 발생할 수 있음

### 문제 상황

* SSR에서 로그인 상태, 언어/테마, 권한, 초기 데이터 등을 **Redux에 넣고 SSR 렌더에 반영**하려는 경우
* 요청마다 다른 값(쿠키 기반 토큰, 사용자 정보 등)이 들어가는 경우

### 그래서 “hydration 설계”가 필요함.

1. **요청(request)마다 서버에서 새로운 Store 생성**
   (서버는 여러 사용자 요청을 동시에 처리하므로 공유 Store면 위험)
2. 서버 렌더링이 끝난 후 **최종 state를 직렬화(serialize)** 해서 HTML에 포함
3. 클라이언트에서 Store 생성 시 **preloadedState로 재수화(rehydrate)**
   → 서버와 동일한 초기 state로 시작

> “SSR에서 Redux를 쓰려면, 서버에서 만든 초기 state를 클라이언트로 안전하게 전달하고, 똑같이 시작하도록 구성해야 한다”
> 이게 **SSR 연동 설정 필요**의 의미야.

### App Router에서 추가로 까다로운 이유

* App Router는 Server Component 중심이라, 전통적인 “페이지 단위 SSR + Redux 초기화” 패턴이 예전만큼 직관적이지 않음
* Redux Provider가 있는 영역은 결국 `"use client"`로 내려가야 해서
  “무엇을 서버에서 렌더하고 무엇을 클라이언트에서 렌더할지” 경계를 더 신경 써야 함

---

### 2) Zustand — “클라이언트 전용 상태로 분리 가능 → SSR 개입 최소화”

* 서버 렌더링 결과에 **영향 주지 않는 UI 상태/세션 플래그**만 관리
* **클라이언트에서만 필요하고** 새로고침 시 초기화되어도 괜찮은 상태를 대상으로 삼음

예:
* 모달 열림/닫힘
* 토스트 큐
* 로딩 플래그
* 사이드바 토글
* 클라이언트 전용 세션 플래그(정책에 따라)

### Next.js App Router에서의 운영 방식

* Zustand store를 사용하는 컴포넌트는 `"use client"`에서만 사용
* Server Component에는 import하지 않기
  (서버에서 store를 만들고 상태를 유지하려고 하지 않기)

이렇게 하면
* 서버는 서버대로 HTML을 만들고
* 클라이언트는 hydration 후 Zustand store를 생성해서 UI 동작만 담당

> Zustand는 “SSR과 상태를 동기화해야 하는 문제”를 애초에 만들지 않는 운영이 가능하다.
> 그래서 **SSR 개입 최소화**라고 표현함.

### 주의할 점(중요)

Zustand도 “SSR에 아예 쓸 수 없다”는 뜻은 아니야.
다만 **SSR에서 의미 있는 초기 상태를 맞추려는 순간**, Redux처럼:

* 초기 state 주입
* 요청별 스토어 인스턴스 분리
* hydration 일치
  같은 설계 고민이 생길 수 있음.

> Zustand는 “클라이언트 전용 UI 상태”로 범위를 제한해서 SSR 고민을 제거하는 방식이 가장 깔끔함.

---

# 3) Recoil / Jotai — “Provider 및 초기화 전략 필요 + Server Component에서 주의”

### Provider

Recoil은 기본적으로 `RecoilRoot`가 필요하고,
Jotai도 기본은 Provider 없이 쓸 수 있지만, 다음을 하려면 Provider 전략이 필요함.

* 요청별 스코프 분리(특히 SSR)
* 초기값 주입
* 트리 단위 상태 격리

이 계열은 **React 트리(컴포넌트 구조)와 상태 스코프가 강하게 결합**.

### 주의 사항

App Router에서 Server Component는

* 브라우저가 아니라 서버에서 실행됨
* “렌더 시점에만 존재”하고, 클라이언트 상태를 유지하지 않음

그런데 Recoil/Jotai의 atom 상태는 기본적으로

* 클라이언트 런타임의 React 트리에서 구독/갱신되는 모델.

따라서 Server Component에서

* atom을 직접 다루거나
* 서버에서 atom 상태를 만들어서 클라이언트와 연속성을 기대하면
  예상대로 동작하지 않거나, 설계가 복잡해질 수 있음.

### “초기화 전략 필요”의 구체적 의미

다음 중 하나를 정해야한다.

* 초기 atom 값을 어디서 세팅할지? (클라이언트 mount 시? 서버 데이터로부터?)
* 서버에서 내려준 값과 클라이언트 atom 값이 어떻게 일치할지?
* 라우트 이동 시 atom 유지 범위를 어떻게 둘지?
* atom을 전역으로 둘지, 특정 subtree에만 둘지?

> Atom 기반 상태는 “조각 단위로 관리”되는 대신
> “어디서 어떤 스코프로 살아있는지”를 팀이 정해줘야 한다.

### 간단한 결론

* Recoil/Jotai는 “React 트리에 붙어있는 전역 상태” 느낌이 강해서
* App Router에서 **Server/Client 경계**를 잘못 넘으면 설계가 급격히 복잡해질 수 있어
* 그래서 “Provider/초기화 전략이 필요하고, Server Component에서 주의”라고 정리하는 게 타당함

---

## 10. 선택 가이드

* **Redux / RTK**
  → 복잡한 도메인 상태, 예측 가능성이 최우선일 때

* **Zustand**
  → UI 전역 상태, Next.js App Router 환경

* **Recoil / Jotai**
  → 상태를 Atom 단위로 분산하고 싶을 때

---

## 11. 권장 운영 원칙

1. 서버 상태를 전역 상태에 넣지 말 것
2. 상태 책임을 명확히 분리할 것
3. 도구를 “역할에 맞게” 사용할 것

> Redux로 UI 상태를 억지로 관리하지 말고
> Recoil/Jotai로 도메인 로직을 만들지 말자.



