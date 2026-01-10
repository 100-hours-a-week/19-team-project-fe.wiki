# Node.js 패키지 매니저 정리 (npm vs Yarn Classic/Berry vs pnpm)

## 목차

* [1. 패키지 매니저란](#1-패키지-매니저란)
* [2. Node.js 모듈 해석 규칙과 node_modules](#2-nodejs-모듈-해석-규칙과-node_modules)
* [3. 핵심 개념: 의존성 트리, hoisting, phantom dependency](#3-핵심-개념-의존성-트리-hoisting-phantom-dependency)
* [4. npm](#4-npm)
* [5. Yarn Classic (v1)](#5-yarn-classic-v1)
* [6. Yarn Berry / Yarn Modern (v2+)](#6-yarn-berry--yarn-modern-v2)
* [7. pnpm](#7-pnpm)
* [8. 비교표](#8-비교표)
* [9. 모노레포/워크스페이스 관점](#9-모노레포워크스페이스-관점)
* [10. CI 속도 최적화 포인트](#10-ci-속도-최적화-포인트)
* [11. 선택 가이드 (상황별 추천)](#11-선택-가이드-상황별-추천)
* [12. 부록: Mermaid 다이어그램 모음](#12-부록-mermaid-다이어그램-모음)

---

## 1. 패키지 매니저란

**패키지 매니저(Package Manager)** 는 프로젝트에서 사용하는 외부 라이브러리(패키지)를

* 설치/업데이트/삭제
* 의존성(Dependency) 트리를 해결(resolve)
* 동일한 설치 결과를 재현하기 위해 lockfile을 관리
* 스크립트 실행 환경(빌드/테스트/lint 등)을 제공

Node.js 생태계에서는 보통 아래 3요소를 중심으로 동작한다.

* `package.json`

  * 의존성 선언(`dependencies`, `devDependencies`, `peerDependencies`)
  * 실행 스크립트(`scripts`)
  * 패키지 메타데이터(name, version 등)
* Lockfile

  * **정확히 어떤 버전/해시/트리로 설치됐는지** 고정
  * npm: `package-lock.json`, Yarn: `yarn.lock`, pnpm: `pnpm-lock.yaml`
* 설치 결과물

  * 전통적 방식: `node_modules`
  * Yarn Berry 기본 방식: PnP(Plug’n’Play)로 `node_modules` 없이도 동작 가능

---

## 2. Node.js 모듈 해석 규칙과 node_modules

Node는 `import foo from "foo"` 또는 `require("foo")`를 만나면 대략 이런 순서로 모듈을 찾는다.

1. 현재 파일 기준으로 `./node_modules/foo` 탐색
2. 없으면 상위 디렉토리로 올라가 `../node_modules/foo` 탐색
3. 루트까지 반복

이 “**위로 올라가며 찾는**” 규칙 때문에 패키지 매니저가 `node_modules`를 어떻게 배치하는지가 중요해진다.
여기서 **hoisting**, **phantom dependency(유령 의존성)** 같은 문제가 발생한다.

---

## 3. 핵심 개념: 의존성 트리, hoisting, phantom dependency

### 3.1 의존성 트리(Dependency Tree)

프로젝트는 직접 의존성뿐 아니라 의존성이 또 다른 의존성을 갖는 **중첩 트리** 구조를 가진다.

* A가 react를 사용
* react가 내부적으로 X를 사용
  → A → react → X

### 3.2 Hoisting (Flat Hoisting)

**Hoisting**은 의존성 중복을 줄이고 접근을 빠르게 하기 위해, 가능한 많은 패키지를 루트 `node_modules` 최상단으로 끌어올리는 전략이다.

* npm, Yarn Classic(v1)은 전통적으로 **node_modules + hoisting** 기반 운영이 일반적이다.
* 장점: 중복 감소, 트리 깊이 얕아짐(경우에 따라 설치/탐색 효율)
* 단점: 의존성 경계가 흐려져 **유령 의존성**이 생기기 쉬움

### 3.3 Phantom Dependency (유령 의존성)

**유령 의존성**은 아래 조건을 만족하는 문제 상황이다.

* 내 프로젝트 `package.json`에 선언하지 않은 패키지 `X`를 코드에서 `import X`로 사용하고 있는데 우연히 hoisting 결과로 `node_modules` 최상단에 `X`가 존재해 “동작해버리는” 상태


> “선언(Manifest)에는 없는데, 설치 결과(Layout) 때문에 우연히 접근 가능한 의존성”

이 상태는 매우 취약하다. 의존성 트리 구조가 조금만 바뀌어도(import 경로가 달라져) 갑자기 깨진다.

#### 유령 의존성 예시 시나리오

* A는 `react`만 직접 의존
* `react`가 내부 의존성으로 `X`를 가짐
* hoisting 결과 `X`가 최상단으로 올라오면
  → A 코드에서 `import X`가 **“우연히 성공”**
* 이후 `react` 버전 변경/다른 패키지 추가/환경차이로 hoisting 결과가 바뀌면
  → 갑자기 `Cannot find module 'X'`로 터짐

---

## 4. npm

### 4.1 npm의 등장 배경(의도)

npm은 Node.js 패키지 생태계를 표준화하기 위해 등장했다.

* 패키지를 쉽게 설치/공유/배포할 수 있게 하자 (레지스트리 + CLI)
* 여러 버전의 동일 패키지를 한 프로젝트에서 사용할 수 있게 하자 (의존성 트리)
* 설치 방식을 통일하자 (표준 설치/실행)
* 패키지 메타데이터를 간소화/표준화하자 (`package.json`)
* 누구나 배포할 수 있게 하자 (오픈 생태계)

### 4.2 npm이 만든 표준 “3종 세트”

* `node_modules`: 설치 결과물
* `package.json`: 선언 + 스크립트 + 메타데이터
* `package-lock.json`: 설치 재현성(정확한 트리/버전 고정)

### 4.3 npm의 한계(전통적 구조 기준)

#### (1) 비효율적인 의존성 검색/대규모 I/O

`node_modules`가 커지면 파일 수가 폭발하고, 파일시스템 작업이 병목이 된다.
특히 CI, Windows, 대규모 모노레포에서 체감이 크다.

#### (2) 유령 의존성(hoisting의 부작용)

Flat hoisting 환경에서는 “직접 선언하지 않은 의존성”이 접근 가능한 상태가 생기며, 이는 유지보수/재현성 문제로 이어진다.

#### (3) 너무 무거운 node_modules

프로젝트가 여러 개거나(모노레포), 캐시 없이 반복 설치하면 패키지 중복이 쌓여 디스크 낭비가 커진다.

### 4.4 요약 포지션

* **npm은 기본(Default)**

  * 접근성, 호환성, 표준성
  * “일단 npm으로 시작”이 자연스러운 팀이 많음

---

## 5. Yarn Classic (v1)

### 5.1 Yarn Classic의 등장

Yarn(v1)은 “npm의 부족한 부분”을 개선하려는 목적에서 출발했다.

### 5.2 개선 포인트(대표)

* 병렬 처리로 설치 속도 개선
* lockfile을 적극 활용(`yarn.lock`)하여 재현성 개선
* 캐시 활용으로 재다운로드 최소화
* 의존성 해석/설치 경험(UX)을 더 예측 가능하게 개선

### 5.3 구조적 특징

* 기본적으로는 `node_modules` 기반 운영이 일반적이고
* hoisting 영향권에 있어 유령 의존성 이슈가 근본적으로 완전히 사라지진 않는다(설정/환경에 따라 완화 가능).

### 5.4 요약 포지션

* **Yarn(v1)은 최적화(Optimization)**

  * npm 대비 설치/운영 경험을 개선
  * 하지만 “node_modules + hoisting” 패러다임은 크게 유지

---

## 6. Yarn Berry / Yarn Modern (v2+)

Yarn Berry는 Yarn Classic의 “개선판” 수준이 아니라 **아키텍처 자체를 바꾼 세대**에 가깝다.

### 6.1 핵심: PnP(Plug’n’Play)

Yarn Berry의 대표 기능은 **PnP**다.

* 전통적 `node_modules` 폴더를 만들지 않거나 최소화하고
* `.pnp.cjs` 같은 매핑 정보를 기반으로
* “이 프로젝트는 어떤 패키지에 접근 가능한가”를 **명시적으로** 관리한다.

#### PnP의 효과

* 유령 의존성 같은 “우연한 접근”을 구조적으로 차단(원칙적으로)
* 거대한 `node_modules` 트리 탐색 비용 감소(환경에 따라 체감 차이)
* 의존성 경계를 더 엄격히 강제 → 잘못된 import를 빨리 발견

### 6.2 ZipFS / 캐시 중심 구조(자주 쓰는 형태)

Berry는 패키지를 `.yarn/cache` 등에 아카이브(zip) 형태로 저장하고, 이를 런타임에 참조하는 설계가 가능하다.
(구성 방식은 팀 정책/환경에 따라 달라질 수 있음)

### 6.3 Zero-Installs (옵션/전략)

Zero-Installs는 캐시 아카이브까지 저장소에 포함하여, “clone 후 바로 실행”에 가까운 경험을 노리는 전략이다.

* 장점: 온보딩, CI 속도에 도움(install 단계가 매우 단축될 수 있음)
* 단점: 저장소 크기 증가, 정책/플랫폼별 패키지 이슈 관리 필요

### 6.4 Linker 개념: PnP만 강제는 아님

Yarn Berry는 상황에 따라 **node_modules 방식(nodeLinker=node-modules)** 로도 운영 가능하다.

* PnP: 의존성 경계 엄격 / 유령 의존성 방지에 강함
* node-modules linker: 일부 도구/생태계 호환성 문제를 피하기 쉬움

> 결론: Yarn Berry는 “PnP가 기본값인 현대형 패키지 매니저”지만, 현실적인 호환을 위해 node_modules 운영도 선택 가능.

### 6.5 요약 포지션

* Yarn Berry는 “**아키텍처 혁신 + 엄격한 의존성 관리**”
* 팀/레거시 툴 체인과의 호환성 체크가 중요

---

## 7. pnpm


### 7.1 핵심: content-addressable storage + non-hoisted(기본)

pnpm은 패키지를 프로젝트마다 복사해서 쌓지 않는다.

* 실제 패키지는 **전역 store(콘텐츠 해시 기반)** 에 한 번 저장
* 각 프로젝트는 이를 **hard link/symlink** 로 연결
* 설치 결과는 “전통적 node_modules처럼 보이지만” 내부적으로 더 효율적인 링크 구조

### 7.2 pnpm이 주는 효과

#### (1) 디스크 절약

패키지를 한 번만 저장하고 공유하므로, 여러 프로젝트/모노레포에서 중복이 크게 줄어든다.

#### (2) 충돌 감소 & 의존성 경계 강화

pnpm은 의존성 구조가 더 엄격하게 드러나도록 설계되어,
“직접 선언하지 않은 패키지” 접근이 쉬운 환경을 줄인다.
→ 유령 의존성을 더 빨리 잡을 수 있음

#### (3) CI 속도 개선(체감 포인트)

store 캐시가 잘 잡히면 install 비용이 크게 줄 수 있다.
특히 모노레포/워크스페이스에서 효과가 큰 편.

### 7.3 요약 포지션

* **pnpm은 효율(Efficiency)**

  * 디스크/속도/모노레포/CI에서 강함
  * “node_modules 호환성”을 유지하면서도 구조적 개선을 가져감

---

## 8. 비교표

| 항목        | npm                     | Yarn Classic(v1)        | Yarn Berry(v2+)              | pnpm                         |
| --------- | ----------------------- | ----------------------- | ---------------------------- | ---------------------------- |
| 기본 포함     | ✅ (Node 설치 시)           | ❌                       | ❌                            | ❌                            |
| 기본 패러다임   | node_modules + hoisting | node_modules + hoisting | **PnP 기본**(node_modules도 가능) | store + link 기반 node_modules |
| 유령 의존성 위험 | 높음(환경에 따라)              | 높음(환경에 따라)              | **낮음(PnP)**                  | 낮음(구조적으로 완화)                 |
| 디스크 효율    | 보통~나쁨                   | 보통~나쁨                   | 환경/전략에 따라                    | **좋음**                       |
| 모노레포      | 가능                      | 강점(전통적으로 많이 사용)         | 매우 강력(단, 호환 체크)              | **매우 강력**                    |
| 도구 호환성    | 최상                      | 높음                      | PnP는 체크 필요(옵션으로 우회 가능)       | 높음                           |

---

## 9. 모노레포/워크스페이스 관점

### 9.1 왜 모노레포에서 문제가 커지나?

* 패키지 수 증가 → 의존성 중복 증가 → node_modules 폭발
* 설치/캐시/빌드 단계가 복잡해짐
* “내부 패키지 간 의존성 연결”이 빈번

### 9.2 pnpm이 특히 강력한 이유

* store 재사용으로 중복 설치 비용 급감
* workspace에서 패키지 간 링크가 빠르고 명확
* CI 캐시 전략과 궁합이 좋음(store 중심)

### 9.3 Yarn Berry가 강력한 이유

* PnP로 “node_modules 비용” 자체를 줄이거나 제거
* Zero-Installs를 선택하면 install 단계 체감이 크게 줄 수 있음
* 대신 툴 체인(PnP 지원 여부) 체크가 중요

---

## 10. CI 속도 최적화 포인트

### 공통 원칙

* lockfile을 “빌드 입력값”으로 취급 (lockfile 바뀌면 캐시 무효)
* Node 버전, OS, 아키텍처가 바뀌면 네이티브 모듈이 캐시를 깨는 경우가 있음

### npm

* 캐시(예: `~/.npm`) 활용
* `npm ci` 기반으로 재현성 강화(일반적으로 CI에서는 `install`보다 `ci` 선호)

### Yarn

* 캐시 디렉토리 활용
* Berry에서 Zero-Installs를 쓰면 “install 비용” 자체를 줄이는 전략 가능

### pnpm

* store 디렉토리 캐시가 핵심(가장 큰 체감 포인트)
* workspace 모노레포에서 store 캐시가 잘 먹으면 설치 단계가 빨라짐

---

## 11. 선택 가이드 (상황별 추천)

### 11.1 “일단 안정/표준/호환성”이 최우선

* ✅ npm
* 팀원이 많고, 다양한 툴 체인이 섞여 있고, 표준 선호가 강한 조직에 적합

### 11.2 “node_modules 호환성을 유지하면서 효율을 극대화”

* ✅ pnpm
* 모노레포/워크스페이스/CI 최적화 니즈가 큰 팀에 특히 추천

### 11.3 “의존성 경계를 아주 엄격하게 + 설치/실행 패러다임 개선”

* ✅ Yarn Berry(PnP)
* 단, IDE/툴 체인(PnP 대응) 체크와 팀 합의가 중요
* 호환이 빡세면 Berry에서도 node-modules linker로 타협 가능

### 11.4 한 줄 결론(너의 정리 확장)

* **npm은 기본**(표준/호환)
* **yarn(v1)은 최적화**(기존 패러다임 개선)
* **pnpm은 효율**(store+link로 구조적 비용 절감)
* **yarn berry는 패러다임 전환**(PnP로 의존성 경계를 강제)

---

## 12. 부록: Mermaid 다이어그램 모음

### 12.1 의도된 의존성 트리 (A → react → X)

```mermaid
graph TD
    A[Project A] -->|depends on| R[react]
    R -->|depends on| X[package X]
```

### 12.2 Flat Hoisting으로 인한 유령 의존성 발생

```mermaid
graph TD
    A[Project A] --> R[react]

    subgraph node_modules 
        R
        X[package X ]
    end

    A -.->|import 가능| X
```

### 12.3 트리 변경 시 깨지는 순간

```mermaid
graph TD
    A[Project A] --> R[react]

    subgraph node_modules
        R --> X[package X]
    end

    A -.->|import 실패 | X
```

### 12.4 pnpm: store + 링크 기반으로 경계 강화(개념도)

```mermaid
graph TD
    A[Project A] --> R[react]

    subgraph node_modules/.pnpm
        R --> X[package X]
    end

    A -.->|직접 의존 아니면 접근 어려움| X
```

### 12.5 Yarn Berry PnP: 접근 권한을 매핑으로 통제(개념도)

```mermaid
graph TD
    A[Project A] --> R[react]
    R --> X[package X]

    PNP[.pnp.cjs<br/>Dependency Map]

    PNP -->|allow| A --> R
    PNP -->|deny| A -.-> X
```

