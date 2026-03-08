# 홈 초기 로딩 경로 재설계를 통한 번들 최적화 리포트

## Initial 번들 감소 + 트리 쉐이킹 구조 개선 + 3D 자산 경량화

---

# 1. 왜 이 작업을 시작했는가

페이지 로딩 속도는 사용자 행동에 직접적인 영향을 줍니다. 여러 성능 리서치 자료에서 공통적으로 확인되는 패턴이 있습니다.

* 페이지 로딩 **2초 이내** → 이탈률 약 **9%**
* 페이지 로딩 **5초 이상** → 이탈률 **30% 이상**

몇 초의 차이는 단순 체감 문제가 아니라 **실제 사용자 유지율과 전환에 영향을 주는 요소**입니다.

웹 애플리케이션이 느려지는 원인은 다양합니다.

대표적으로 다음과 같은 요소들이 있습니다.

* API 응답 지연
* 네트워크 환경
* 이미지 및 폰트 최적화
* 크리티컬 렌더링 패스
* JavaScript 번들 크기

이번 작업에서는 그중에서도 **JavaScript 번들 구조**에 집중했습니다.

그 이유는 동일한 용량의 리소스라도 **브라우저 처리 비용이 다르기 때문**입니다.

| 리소스        | 브라우저 처리 과정                        |
| ---------- | --------------------------------- |
| 이미지        | 다운로드 → 디코딩                        |
| JavaScript | 다운로드 → 파싱 → 컴파일 → 실행 → 런타임 메모리 점유 |

JavaScript는 다운로드 이후에도 **파싱, 컴파일, 실행** 과정을 거치기 때문에 브라우저 메인 스레드를 오래 점유하게 됩니다.

특히 초기 렌더 구간에서 JavaScript가 많으면 다음 지표에 영향을 줄 수 있습니다.

* **LCP (Largest Contentful Paint)**
* **TTI (Time to Interactive)**

따라서 이번 작업의 목표는 단순히 **전체 번들 크기를 줄이는 것**이 아니라

> **초기 렌더에 필요한 JavaScript만 남기고 나머지를 초기 로딩 경로에서 분리하는 것**

이었습니다.

---

# 2. 측정 방식과 기준

번들 최적화를 진행하기 전에 현재 상태를 먼저 측정했습니다.

분석에는 **Next.js Bundle Analyzer**를 사용했습니다.

```bash
ANALYZE=true pnpm exec next build --webpack
```
<img width="1219" height="799" alt="스크린샷 2026-03-08 오후 4 19 02" src="https://github.com/user-attachments/assets/d855d10b-7829-4190-bfa2-3a195653a52d" />



Next.js 16은 기본적으로 **Turbopack 기반 빌드**를 사용하지만
Analyzer와의 호환 문제로 **webpack 빌드 기준으로 측정**했습니다.

번들 분석에서 중요하게 본 지표는 **전체 번들(All)**이 아니라 **Initial**입니다.

| 지표      | 의미                            |
| ------- | ----------------------------- |
| Initial | 페이지 최초 진입 시 다운로드되는 JavaScript |
| All     | 전체 번들 총량                      |

코드 스플리팅 이후에는 전체 번들 크기가 크게 변하지 않을 수도 있습니다.

하지만 사용자가 홈 페이지에 처음 진입할 때 실제로 다운로드되는 JavaScript는 **Initial 영역**입니다.

따라서 이번 작업에서는 **Initial 번들 크기**를 핵심 KPI로 설정했습니다.

---

# 3. 발견된 문제

Bundle Analyzer 분석 결과, 홈 진입 시 다음과 같은 **대형 모듈**이 초기 번들에 포함되고 있었습니다.

* `three`
* `rapier`
* `lottie-react`
* `motion`

이 라이브러리들은 모두 **효과성 UI**에 사용되는 모듈이었습니다.

예를 들어 다음과 같은 기능에서 사용됩니다.

* 스플래시 화면 **3D 애니메이션**
* 회원가입 성공 **Confetti**
* 채팅 요청 성공 **Lottie 애니메이션**
* 텍스트 **모션 효과**

문제는 이 기능들이 **항상 필요한 기능이 아니라는 점**이었습니다.

하지만 코드 구조상 이 컴포넌트들이 **홈 초기 렌더 트리와 정적으로 연결**되어 있었기 때문에, 조건과 관계없이 항상 초기 번들에 포함되고 있었습니다.

즉,

> **기능은 조건부인데 번들은 조건부가 아니었습니다.**

---

# 4. 개선 전략

이번 작업의 전략은 명확했습니다.

> 기능을 제거하는 것이 아니라 **초기 로딩 경로에서 분리하는 것**

3D 애니메이션과 모션 효과는 그대로 유지하면서
**초기 엔트리에서만 분리**하는 방향으로 접근했습니다.

핵심 전략은 다음과 같습니다.

### 1️⃣ 제거가 아니라 “이탈”

라이브러리를 삭제하지 않았습니다.

UX도 축소하지 않았습니다.

다만 목표는 하나였습니다.

> **무거운 라이브러리를 초기 엔트리에서 이탈시키는 것**

즉,

* 초기 렌더 필수 코드
* 조건부 기능 코드

를 명확히 분리하는 것이 핵심이었습니다.

---

### 2️⃣ 동적 import 경계 재설계

이를 위해 **dynamic import 경계**를 다시 설계했습니다.

핵심 원칙은 다음과 같습니다.

* 정적 import 제거
* 상태 플래그가 true일 때만 `import()` 실행
* 모듈 로드 전 fallback UI 제공

정리하면 다음과 같은 흐름입니다.

```
조건부 UI
→ 조건부 import
→ 초기 번들에서 분리
```

---

# 5. 주요 구현 사례

## 5-1 lottie-react 정적 import 제거

### 수정 전

```tsx
import Lottie from 'lottie-react';
```

이 구조에서는 이벤트 발생 여부와 관계없이
`lottie-react`가 초기 번들에 포함됩니다.

---

### 수정 후

```tsx
useEffect(() => {
  if (!flag) return;

  import('lottie-react').then((mod) => {
    setLottie(() => mod.default);
  });
}, []);
```

### 결과

이벤트가 발생하지 않는 경우

* `lottie-react` 번들 다운로드 자체가 발생하지 않습니다.

---

## 5-2 motion BlurText 런타임 로딩

### 수정 전

```tsx
import { BlurText } from '@/shared/ui/blur-text';
```

---

### 수정 후

```tsx
useEffect(() => {
  import('@/shared/ui/blur-text').then((mod) =>
    setBlurText(() => mod.BlurText)
  );
}, []);
```

### 결과

* 초기 렌더에서는 **fallback 텍스트**
* 이후 모듈 로드 후 **모션 효과 적용**

motion 관련 모듈을 초기 번들에서 제외할 수 있었습니다.

---

## 5-3 SplashScreen 지연 로딩

### 수정 전

```tsx
import SplashScreen from './SplashScreen';
```

---

### 수정 후

```tsx
useEffect(() => {
  if (!shouldShow) return;

  import('./SplashScreen').then((mod) =>
    setSplashScreen(() => mod.default)
  );
}, [shouldShow]);
```

### 결과

스플래시가 표시되지 않는 세션에서는

* `three`
* `rapier`
* 관련 3D 렌더링 코드

가 **초기 로딩 경로에서 완전히 제외됩니다.**

---

# 6. 구조 리팩터링

## A. 초기 경로 분리 (가장 큰 효과)

배럴 export 구조를 정리하여 **초기 번들 의존성 전파를 차단**했습니다.

### splash-screen 배럴 정리

변경 전

```ts
export { default as SplashScreen } from './ui/SplashScreen';
export { default as SplashGate } from './ui/SplashGate';
```

변경 후

```ts
export { default as SplashGate } from './ui/SplashGate';
```

---

### home 배럴 정리

배럴 export 제거

* SignupConfetti
* HomeGuardToast

이 컴포넌트들은 **조건부 이벤트 UI**이기 때문에 초기 번들에서 분리했습니다.

---

### 결과 (`app/page Initial`)

| 구분         |      변경 전 |      변경 후 |     감소 |
| ---------- | --------: | --------: | -----: |
| statSize   | 853,596 B | 408,681 B | -52.1% |
| parsedSize | 255,588 B | 138,103 B | -46.0% |
| gzipSize   |  85,900 B |  47,789 B | -44.4% |

---

## B. 트리 쉐이킹 유도 리팩터링

### BlurText motion 구조 변경

변경 전

```tsx
import { motion } from 'motion/react';
```

변경 후

```tsx
import { LazyMotion, domAnimation, m } from 'motion/react';
```

---

### Radix namespace import 제거

변경 전

```tsx
import * as Dialog from '@radix-ui/react-dialog';
```

변경 후

```tsx
import {
  Root as DialogRoot,
  Portal as DialogPortal,
  Overlay as DialogOverlay,
  Content as DialogContent
} from '@radix-ui/react-dialog';
```

---

### 결과

Initial 번들은 큰 변화 없이 유지되었습니다.

| 구분     | 이전        | 이후        |
| ------ | --------- | --------- |
| stat   | 408,681 B | 408,785 B |
| parsed | 138,103 B | 138,348 B |
| gzip   | 47,789 B  | 47,920 B  |

의미

* 구조 안정성 개선
* 번들러 최적화 여지 확보

---

## C. Splash 3D 자산 경량화


1. `card.glb` 대체 자산 제작/적용  
- 기존 `card.glb`를 더 가벼운 호환 버전 `card.safe-compat.glb`로 교체 가능한 형태로 준비  
- 코드에서 로드 경로를 기존 파일에서 새 파일로 변경

```ts
// before
const cardGLB = '/assets/lanyard/card.glb';

// after
const cardGLB = '/assets/lanyard/card.safe-compat.glb';
```

2. 텍스처 포맷 최적화 (`png → webp`)  
- `lanyard.png`를 `lanyard.webp`로 변환해 용량 절감  
- 코드 로드 경로를 `png`에서 `webp`로 변경

```ts
// before
const lanyard = '/assets/lanyard/lanyard.png';

// after
const lanyard = '/assets/lanyard/lanyard.webp';
```

3. 결과 검증  


| 자산                 |      변경 전 |      변경 후 |     감소 |
| ------------------ | --------: | --------: | -----: |
| card.glb           | 183,620 B | 122,828 B | -33.1% |
| lanyard.png → webp |   7,527 B |   3,522 B | -53.2% |

총 **약 64.8KB 감소**

---

# 7. 최종 결과 요약

### A/B/C 기여도 요약

| 작업                 | 효과                |
| ------------------ | ----------------- |
| **A. 초기 경로 분리**    | Initial 번들 대폭 감소  |
| **B. 트리 쉐이킹 리팩터링** | 구조 최적화 (수치 변화 미미) |
| **C. 3D 자산 경량화**   | 정적 리소스(All) 감소    |

---

# 8. 핵심 성과

### Initial 번들

```
206.55 KB → 94.96 KB
```

약 **54% 감소**

---

# 9. 결론

이번 작업은 단순한 번들 크기 감소 작업이 아니라

> **초기 렌더 경로 자체를 재설계한 작업**

이었습니다.

그 결과

* 초기 JavaScript 다운로드
* 브라우저 파싱 비용
* 메인 스레드 점유 시간

을 모두 줄일 수 있었고,

**홈 초기 진입 번들을 절반 이하로 줄이는 성과**를 얻었습니다.

앞으로 기능을 추가할 때도 다음 질문을 기준으로 설계할 예정입니다.

> 이 기능은 **초기 렌더에 반드시 필요한가?**

만약 그렇지 않다면

> **import 시점 역시 함께 설계되어야 합니다.**

---

