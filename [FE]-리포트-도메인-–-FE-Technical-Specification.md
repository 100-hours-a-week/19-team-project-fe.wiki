<h1><strong>배경 (Background)</strong></h1>
<p><strong>Report 도메인 목표 (Objective)</strong></p>
<p>Report 도메인의 목표는 분석형 채팅 종료 이후, 구직자와 현직자의 상호작용 결과를 구조화된 레포트로 생성·보관·조회할 수 있도록 하는 것이다.</p>
<p>본 서비스에서 레포트는 단순한 결과물이 아니라, 분석형 채팅에서 수집된 정보(설문조사 응답, 이력서, 공고 링크), AI 분석을 통해 생성된 구조화된 인사이트, 이후 재조회·비교·누적 분석이 가능한 아카이브 자산 ****이라는 성격을 가진다.</p>
<p>따라서 Report 도메인은 다음을 목표로 한다.</p>
<ul>
<li>분석형 채팅 종료 이후의 후속 플로우를 명확히 분리</li>
<li>설문 → 생성 요청 → 생성 중 → 완료 → 아카이브 조회까지의 상태 전이를 안정적으로 관리</li>
<li>AI 레포트 생성이라는 비동기·지연 작업을 사용자에게 명확히 인지 가능하도록 표현</li>
<li>레포트가 일회성 결과물이 아니라, 지속적으로 누적되는 데이터 자산으로 관리될 수 있는 구조 설계</li>
</ul>
<p><strong>핵심 결과 (Key Results)</strong></p>
<blockquote>
<p>추후 작성 예정</p>
</blockquote>
<p><strong>문제 정의 (Problem)</strong></p>
<p><strong>1. 레포트 생성은 즉시 완료되지 않는 비동기 작업</strong></p>
<p>AI 레포트 생성은 다음과 같은 특성을 가진다.</p>
<ul>
<li>설문조사 응답 수집</li>
<li>이력서 / 공고 데이터 조합</li>
<li>AI 분석 및 텍스트 생성</li>
<li>결과 구조화 및 저장</li>
</ul>
<p>이 과정은 즉시 완료되지 않으며, 사용자는 “요청 → 대기 → 완료”라는 상태를 경험하게 된다.</p>
<p>이때 생성 상태를 명확히 관리하지 않으면</p>
<ul>
<li>사용자는 레포트가 생성 중인지 실패했는지 알기 어렵고</li>
<li>새로고침/페이지 이동 시 상태가 끊기며</li>
<li>완료된 레포트와 생성 중인 레포트가 섞여 UX 혼란이 발생한다.</li>
</ul>
<p><strong>2. 레포트는 단일 화면이 아닌 ‘누적 아카이브’ 자산</strong></p>
<p>레포트는 한 번 보고 끝나는 화면이 아니라,</p>
<ul>
<li>생성 중인 레포트</li>
<li>과거에 생성된 레포트들</li>
<li>동일한 템플릿을 기반으로 한 반복 조회</li>
</ul>
<p>가 핵심이다.</p>
<p>따라서 Report 도메인은</p>
<ul>
<li>“생성 페이지”뿐 아니라</li>
<li>“아카이브 리스트 + 상세 조회”까지 포함하는 독립 도메인으로 설계되어야 한다.</li>
</ul>
<p><strong>해결 방안 (Solution)</strong></p>
<ol>
<li>레포트 생성을 비동기 작업(Task) 으로 모델링한다.</li>
<li>생성 상태를 명확히 구분한다.
<ul>
<li><code>CREATING | COMPLETED | FAILED</code></li>
</ul>
</li>
<li>생성 중인 레포트도 아카이브 리스트의 일부로 노출한다.</li>
<li>레포트 템플릿을 고정하여, 생성 시점과 관계없이 일관된 조회 경험을 제공한다.</li>
</ol>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2><strong>1. 프레임워크 / 렌더링 구조</strong></h2>
<h3><strong>1.1 Framework: Next.js (App Router) + React</strong></h3>
<p>Report 도메인은 다음과 같은 성격을 가진다.</p>
<ul>
<li>설문조사 입력 → Client Interaction</li>
<li>레포트 생성 상태 조회 → Server State 중심</li>
<li>아카이브 리스트 / 상세 조회 → 정적에 가까운 UI</li>
</ul>
<p>이에 따라 다음 전략을 사용한다.</p>
<ul>
<li>설문 입력 페이지: Client Component</li>
<li>아카이브 / 상세 페이지: Server Component 중심</li>
<li>생성 상태는 Server State(TanStack Query)를 단일 진실로 유지</li>
</ul>
<h2><strong>2. 주요 페이지 / 컴포넌트 구조 (Report Domain)</strong></h2>
<P><strong>시퀀스 다이어그램</strong></p>
<li><strong>설문 제출 후 레포트 생성 Flow</strong></li>
<img src="https://github.com/user-attachments/assets/d7a2edb4-2719-48ad-9706-eaa0ed73ccfe" width="800" />
<h3><strong>2.1 페이지 (Pages)</strong></h3>
<p>▶️ <code>/reports/survey/[roomId]</code> : 레포트 생성 설문 페이지</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>분석형 채팅 종료 후 설문조사 입력</li>
<li>설문 완료 시 레포트 생성 요청</li>
</ul>
</li>
<li><strong>전제 조건</strong>
<ul>
<li>분석형 채팅</li>
<li>채팅 종료 상태</li>
<li>구직자 또는 현직자 (정책에 따라)</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>POST /reports</code></li>
</ul>
</li>
<li><strong>라우팅</strong>
<ul>
<li>제출 성공 → <code>/reports</code></li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>필수 설문 누락 → 필드 에러</li>
<li>중복 생성 시도 → 토스트</li>
</ul>
</li>
</ul>
<p>▶️ <code>/reports</code> : 레포트 아카이브 리스트</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>생성 중인 레포트 표시</li>
<li>과거 생성된 레포트 리스트 표시</li>
</ul>
</li>
<li><strong>UI 규칙</strong>
<ul>
<li>리스트 최상단: 생성 중(<code>CREATING</code>)</li>
<li>그 아래: 완료된 레포트(<code>COMPLETED</code>)</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>GET /reports</code></li>
</ul>
</li>
<li><strong>상태</strong>
<ul>
<li>레포트 생성 상태에 따른 UI 분기</li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>조회 실패 → 토스트</li>
</ul>
</li>
</ul>
<p>▶️ <code>/reports/[reportId]</code> : 레포트 상세 페이지</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>레포트 상세 조회</li>
<li>고정된 템플릿 기반 렌더링</li>
</ul>
</li>
<li><strong>전제 조건</strong>
<ul>
<li>상태가 <code>COMPLETED</code>인 레포트만 접근 가능</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>GET /reports/{reportId}</code></li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>생성 중 접근 → 안내 메시지</li>
<li>권한 오류 → 리다이렉트</li>
</ul>
</li>
</ul>
<h2><strong>페이지 × API 연동 요약</strong></h2>

페이지 | API | 호출 시점
-- | -- | --
/reports/survey/[roomId] | POST /reports | 제출
/reports | GET /reports | 진입
/reports/[reportId] | GET /reports/{id} | 진입


<h2><strong>3. 상태 관리 전략 (State Strategy)</strong></h2>
<h3><strong>3.1 Client State (Zustand)</strong></h3>
<p>Report 도메인에서 Zustand는 설문 입력 UI 상태만 관리한다.</p>
<ul>
<li>설문 답변 임시 값</li>
<li>UI 로딩 상태</li>
<li>제출 버튼 비활성화 상태</li>
</ul>
<blockquote>
<p>레포트 데이터 자체는 저장하지 않는다.</p>
</blockquote>
<h3><strong>3.2 Server State (TanStack Query)</strong></h3>
<p>Report 도메인의 단일 진실 공급원이다.</p>
<ul>
<li>레포트 리스트</li>
<li>레포트 생성 상태</li>
<li>레포트 상세 데이터</li>
</ul>
<p>레포트 생성은 mutation 이후 반드시 리스트 Query를 invalidate한다.</p>
<h2><strong>4. 컴포넌트 / 폴더 구조 (FSD 기반)</strong></h2>
<p>Report 도메인은 단순히 “레포트 화면을 보여주는 UI”가 아니라,</p>
<ul>
<li>설문 입력(폼)</li>
<li>AI 레포트 생성 요청(비동기 job)</li>
<li>생성 상태 추적(creating → completed/failed)</li>
<li>아카이브(누적 리스트)</li>
<li>상세 템플릿 렌더링(고정 템플릿)</li>
<li>채팅 도메인(분석형)과의 경계/진입 조건</li>
</ul>
<p>이 여러 책임이 얽힌 플로우다.</p>
<p>따라서 폴더 구조는 “페이지에서 모든 걸 처리”하는 방식이 아니라, Auth/Chat에서 했던 방식 그대로</p>
<ul>
<li>routes(pages) - layer 조합</li>
<li>사용자 행동(설문 제출/생성 요청/재시도/폴링 시작·중지) - features</li>
<li>도메인 모델과 서버 조회 - entities</li>
<li>AI 생성 상태/템플릿 렌더/공통 UI/인프라 - shared</li>
</ul>
<p>이 원칙을 그대로 적용한다.</p>
<h3><strong>4.1 라우트 단위 (routes)</strong></h3>
<p><strong>routes의 책임 (Auth 레퍼런스 기준 동일)</strong></p>
<p>routes는 “화면 구성 + 라우팅 분기 + feature/widget 배치”까지만 한다.</p>
<ul>
<li>API 직접 호출 하지 않음. (가능하면 feature/entities에 위임)</li>
<li>비동기 생성 상태 관리 로직 직접 들고 있지 않음. (feature로 분리)</li>
<li>복잡한 진입 조건 판단(분석형/종료 여부/권한)은 route guard/util로 추출</li>
</ul>
<h3><strong>(1) <code>/reports</code> — 레포트 아카이브 리스트</strong></h3>
<ul>
<li>레포트 도메인의 홈</li>
<li>생성 중인 레포트가 있으면 리스트 최상단에 “생성 중” 섹션으로 노출</li>
<li>그 아래에 과거 생성 완료 레포트들이 동일한 템플릿 카드 형태로 누적 표시</li>
</ul>
<p>routes 레벨에서 하는 일</p>
<ul>
<li><code>ReportArchivePage</code>는 단지
<ul>
<li><code>ReportArchiveList</code> widget을 배치하고</li>
<li>필터/정렬 같은 UI 조합만 담당</li>
</ul>
</li>
</ul>
<blockquote>
<p>“생성 중 상태를 어떻게 갱신하는지(폴링, 백오프, invalidate)”는 routes가 아니라 feature/entities로 내려간다.</p>
</blockquote>
<h3><strong>(2) <code>/reports/[reportId]</code> — 레포트 상세</strong></h3>
<ul>
<li>완료된 레포트는 고정 템플릿 기반으로 렌더</li>
<li>생성 중/실패 레포트 접근은 UI/라우팅 분기로 처리해야 함</li>
</ul>
<p>routes 레벨에서 하는 일</p>
<ul>
<li><code>ReportDetailPage</code>는
<ul>
<li>reportId 파라미터 검증</li>
<li><code>ReportTemplateView</code> widget 배치</li>
<li>접근 불가 상태(CREATING/FAILED)면 안내 UI 또는 <code>/reports</code>로 리다이렉트</li>
</ul>
</li>
</ul>
<h3><strong>(3) <code>/reports/survey/[roomId]</code> — 설문 입력 + 생성 요청 진입</strong></h3>
<ul>
<li>분석형 채팅 종료 후에만 들어올 수 있는 “입구” 페이지</li>
<li>설문 완료 후 <code>POST /reports</code>로 생성 요청</li>
</ul>
<p>routes 레벨에서 해야 할 일</p>
<ul>
<li>roomId 파라미터 검증</li>
<li>“분석형 + 채팅 종료 + 접근 권한” 만족 여부 확인(가능하면 서버에서)</li>
<li>만족 시 <code>ReportSurveyForm</code> widget 렌더</li>
<li>만족 실패 시 <code>/chat/requests</code> 또는 <code>/reports</code> 등 안전한 경로로 이동</li>
</ul>
<blockquote>
<p>이 페이지는 폼 입력이므로 Client Component 성격이 강하지만, “진입 조건 판단”은 Server에서 먼저 걸러주는 게 UX/보안적으로 안정적이다.</p>
</blockquote>
<h3><strong>4.2 위젯/피처 단위</strong></h3>
<p>Auth 문서에서 widgets/features/entities/shared 구분을 한 것처럼, Report도 동일하게 간다.</p>
<h3><strong>4.3 widgets</strong></h3>
<p>widgets는 “화면의 큰 블록”이다.</p>
<p>여러 feature/entity를 조합해서 <strong>재사용 가능한 덩어리 UI</strong>를 만든다.</p>
<h3><strong><code>ReportArchiveList</code></strong></h3>
<ul>
<li>생성 중 섹션 + 완료 섹션을 한 화면에 조합</li>
<li>내부에서 상태에 따라 하위 컴포넌트 선택
<ul>
<li><code>CreatingReportCard</code>(생성 중)</li>
<li><code>CompletedReportCard</code>(완료)</li>
<li><code>FailedReportCard</code>(실패 + 재시도 CTA)</li>
</ul>
</li>
</ul>
<blockquote>
<p>핵심은 “리스트라는 화면 단위 UI는 widget이 소유하고, 각 카드의 액션은 feature가 소유”하는 구조다.</p>
</blockquote>
<h3><strong><code>ReportTemplateView</code></strong></h3>
<ul>
<li>
<p>레포트 상세 템플릿 렌더 담당</p>
</li>
<li>
<p>레포트는 “매번 생성되지만 템플릿은 동일”하므로,</p>
<p>템플릿 렌더 로직을 widget로 캡슐화한다.</p>
</li>
</ul>
<p>구성 예:</p>
<ul>
<li>상단 요약(핵심 결론)</li>
<li>항목별 분석(설문 기반/이력서 기반/공고 기반)</li>
<li>추천 액션</li>
<li>참고 자료(입력 데이터 요약)</li>
</ul>
<blockquote>
<p>템플릿이 바뀌거나 버전이 늘어날 때, routes를 건드리지 않고 ReportTemplateView만 교체/확장할 수 있어야 한다.</p>
</blockquote>
<h3><strong><code>ReportSurveyForm</code></strong></h3>
<ul>
<li>
<p>설문 입력 UI의 큰 덩어리</p>
</li>
<li>
<p>React Hook Form + Zod를 사용한다면 widget에서 폼 전체를 잡고,</p>
<p>제출 버튼/제출 로직은 feature로 분리한다.</p>
</li>
</ul>
<h3><strong><code>ReportCreatingBanner</code></strong></h3>
<ul>
<li><code>/reports</code> 상단에 “현재 생성 중인 레포트가 있음”을 명확히 알리는 블록</li>
<li>생성 상태 갱신은 feature(폴링)와 연결</li>
</ul>
<h3><strong>4.4 features</strong></h3>
<p>features는 “사용자 행동 + mutation + UI 제어”를 포함한다.</p>
<p>Report 도메인의 행동은 아래처럼 명확하다.</p>
<h3><strong>(A) 설문/생성 단계</strong></h3>
<ul>
<li><code>submit-report-survey</code>
<ul>
<li>설문 유효성 검증(필수 응답)</li>
<li>제출 버튼 로딩/중복 클릭 방지</li>
</ul>
</li>
<li><code>create-report</code>
<ul>
<li><code>POST /reports</code> 실행</li>
<li>성공 시 <code>/reports</code>로 이동 및 리스트 invalidate</li>
<li>“이미 생성 중” 같은 상태 에러 처리</li>
</ul>
</li>
</ul>
<blockquote>
<p>설문 제출과 생성 요청이 API적으로 하나로 묶여있다면(feature 내부에서), UI적으로는 “설문 제출 버튼” 하나로 보이게 된다.</p>
<p>도메인적으로 중요한 건 “사용자 행동은 1회, 서버는 비동기 작업을 시작”이라는 점이다.</p>
</blockquote>
<h3><strong>(B) 생성 상태 추적 단계</strong></h3>
<ul>
<li><code>poll-report-status</code>
<ul>
<li>생성 중 레포트가 있을 때만 활성화</li>
<li>일정 주기로 <code>/reports</code> 또는 <code>/reports/{id}</code>를 refetch</li>
<li>완료되면 자동 중지</li>
</ul>
</li>
</ul>
<p>이 feature가 중요한 이유:</p>
<ul>
<li>“생성 중”은 사용자에게 계속 노출되는데,</li>
<li>이를 최신 상태로 바꾸는 책임을 페이지가 직접 가지면 (useEffect 난립) 구조가 무너짐</li>
<li>따라서 폴링/중지/백오프 같은 정책을 feature로 고립시킨다.</li>
</ul>
<h3><strong>(C) 실패 처리/재시도</strong></h3>
<ul>
<li><code>retry-report-generation</code>
<ul>
<li>실패한 report에 대해 재시도 요청(서버 정책에 따라 <code>POST /reports/{id}/retry</code> 또는 새 생성)</li>
<li>재시도 성공 시 상태를 CREATING으로 돌리고 리스트 invalidate</li>
</ul>
</li>
</ul>
<h3><strong>4.5 entities</strong></h3>
<p>entities는 “도메인 모델 + 서버조회(Query)”가 핵심이다.</p>
<h3><strong><code>report</code></strong></h3>
<ul>
<li>타입 정의(예시)
<ul>
<li><code>reportId</code></li>
<li><code>roomId</code></li>
<li><code>chatType</code> (ANALYZE 고정일 가능성)</li>
<li><code>status</code>: <code>CREATING | COMPLETED | FAILED</code></li>
<li><code>createdAt</code>, <code>completedAt</code></li>
<li><code>title</code>(요약용)</li>
<li><code>summary</code>(리스트 프리뷰)</li>
<li><code>templateVersion</code>(확장 대비)</li>
</ul>
</li>
<li>query
<ul>
<li><code>useReportsQuery({ status?, cursor?, sort? })</code></li>
<li><code>useReportDetailQuery(reportId)</code></li>
</ul>
</li>
</ul>
<blockquote>
<p>“아카이브 리스트에 생성 중이 뜬다”는 요구는, 결국 GET /reports가 CREATING 상태도 포함해서 내려오거나, 별도 엔드포인트로 “active job”을 알려줘야 안정적으로 구현된다.</p>
</blockquote>
<h3><strong><code>reportInput</code> (선택)</strong></h3>
<p>AI 레포트의 입력은 3종이므로, 도메인 개념을 분리해두면 좋다.</p>
<ul>
<li><code>surveyAnswers</code></li>
<li><code>resumeUrl</code> or <code>resumeId</code></li>
<li><code>jobPostUrl</code></li>
</ul>
<p>이를 entity로 두는 이유:</p>
<ul>
<li>설문이 복잡해질수록 “입력 스키마”가 도메인의 핵심이 됨</li>
<li>템플릿이 고정이라도 입력이 바뀌면 결과 구조가 바뀔 수 있음</li>
</ul>
<h3><strong>4.6 shared</strong></h3>
<p>shared는 “도메인 무관 인프라 + 공통 UI”다.</p>
<ul>
<li><code>shared/api</code>: fetcher, error mapper, auth header, pagination helper</li>
<li><code>shared/ui</code>: modal, toast, button, input, skeleton, empty-state</li>
<li><code>shared/lib</code>: debounce, time format, route guard util</li>
<li><code>shared/report-template</code>:
<ul>
<li>레포트 템플릿 렌더 공통 컴포넌트</li>
<li>템플릿 버전별 renderer(확장 대비)</li>
</ul>
</li>
<li><code>shared/async-job</code>:
<ul>
<li>“생성 중” 같은 비동기 작업 상태 표시 컴포넌트/유틸</li>
<li>(다른 도메인에도 재사용 가능)</li>
</ul>
</li>
</ul>
<blockquote>
<p>레포트 생성은 “비동기 job” 패턴이기 때문에, 후속 도메인(예: 추천서 생성, 요약 생성)이 생길 수 있다면 shared로 추상화를 준비해두는 가치가 크다.</p>
</blockquote>
<h2><strong>5. API 연동 방식 (API Integration)</strong></h2>
<p>Report 도메인 API는 <strong>비동기 생성(job) 기반</strong>으로 동작한다.</p>
<p>따라서 일반적인 CRUD 흐름이 아니라, <strong>“생성 요청 → 상태 추적 → 완료/실패”</strong> 전이를 전제로 프론트 연동을 설계한다.</p>
<h3>전체 흐름 요약</h3>
<ul>
<li>
<p><code>POST /reports</code> → <strong>레포트 생성 job 시작</strong></p>
</li>
<li>
<p><code>GET /reports</code> → <strong>아카이브 + 생성 상태 조회</strong></p>
</li>
<li>
<p><code>GET /reports/{reportId}</code> → <strong>단일 레포트 상태/결과 조회</strong></p>
</li>
<li>
<p>상태 전이:</p>
<p><code>CREATING → COMPLETED | FAILED</code></p>
</li>
</ul>
<h2><strong>5.1 레포트 생성 (Create) — 비동기 job 시작</strong></h2>
<h3>Endpoint</h3>
<pre><code>POST /reports

</code></pre>
<h3>Request Payload</h3>
<pre><code class="language-json">{
  &quot;roomId&quot;: &quot;string&quot;,
  &quot;surveyAnswers&quot;: { ... },
  &quot;templateVersion&quot;: &quot;v1&quot; // optional
}

</code></pre>
<h3>입력 데이터 처리 원칙</h3>
<ul>
<li><code>roomId</code>는 <strong>분석형(DIAGNOSIS) 채팅 + 종료 상태</strong>여야 한다.</li>
<li>이력서 / 공고 데이터는
<ul>
<li>이미 <code>chatRequest</code> / <code>chatRoom</code>에 저장되어 있다는 전제 하에</li>
<li><strong>서버가 roomId 기반으로 결합</strong>한다.</li>
</ul>
</li>
<li>프론트는 설문 응답(<code>surveyAnswers</code>)만 전달하는 것을 기본으로 한다.</li>
</ul>
<blockquote>
<p>프론트에서 resumeUrl / jobPostUrl을 다시 전달하지 않음으로써</p>
<p>입력 데이터 불일치 및 중복 상태 관리 리스크를 줄인다.</p>
</blockquote>
<h3>Response (예시)</h3>
<pre><code class="language-json">{
  &quot;reportId&quot;: &quot;string&quot;,
  &quot;status&quot;: &quot;CREATING&quot;
}

</code></pre>
<h3>프론트 처리 규칙</h3>
<ol>
<li>생성 성공 토스트 표시</li>
<li><code>/reports</code>로 이동</li>
<li><code>invalidateQueries(['reports'])</code></li>
<li>생성 중 레포트가 존재하므로 <code>poll-report-status</code> feature 활성화 조건 충족</li>
</ol>
<h3>중복 생성 정책 (명세 기준)</h3>
<ul>
<li>동일 <code>roomId</code>에 대해
<ul>
<li><strong>CREATING 상태의 레포트는 최대 1개</strong></li>
</ul>
</li>
<li>중복 생성 요청 시:
<ul>
<li><code>409 Conflict</code> 반환</li>
</ul>
</li>
<li>프론트는:
<ul>
<li>기존 생성 중 레포트가 있음을 안내</li>
<li><code>/reports</code>로 유도</li>
</ul>
</li>
</ul>
<h2><strong>5.2 아카이브 리스트 조회 (List) — 생성 중 포함</strong></h2>
<h3>Endpoint</h3>
<pre><code>GET /reports?cursor=&amp;status=&amp;sort=

</code></pre>
<h3>Response 개념</h3>
<ul>
<li><code>CREATING | COMPLETED | FAILED</code> 상태의 레포트 모두 포함</li>
<li>서버에서 다음 정렬 규칙을 보장한다.</li>
</ul>
<h3>정렬 규칙 (서버 책임)</h3>
<ol>
<li><code>CREATING</code> 상태 레포트 최상단</li>
<li>그 외 레포트는 <code>createdAt DESC</code></li>
</ol>
<blockquote>
<p>프론트는 정렬 로직을 가지지 않고 그대로 렌더링한다.</p>
</blockquote>
<h3>프론트 처리</h3>
<ul>
<li><code>CREATING</code> 상태가 하나라도 존재하면
<ul>
<li><code>poll-report-status</code> feature 활성화</li>
</ul>
</li>
<li>상태별 카드 UI 분기
<ul>
<li>CREATING: 생성 중 표시</li>
<li>COMPLETED: 상세 이동 가능</li>
<li>FAILED: 실패 표시 + 재시도 CTA</li>
</ul>
</li>
</ul>
<h2><strong>5.3 레포트 상세 조회 (Detail)</strong></h2>
<h3>Endpoint</h3>
<pre><code>GET /reports/{reportId}

</code></pre>
<h3>상태별 처리 규칙</h3>
<ul>
<li><code>COMPLETED</code>
<ul>
<li>고정 템플릿 기반 상세 렌더링</li>
</ul>
</li>
<li><code>CREATING</code>
<ul>
<li>생성 중 안내 UI</li>
<li>polling 유지</li>
</ul>
</li>
<li><code>FAILED</code>
<ul>
<li>실패 안내 UI</li>
<li>재시도 CTA 제공</li>
</ul>
</li>
</ul>
<blockquote>
<p>상세 페이지는 상태 조회의 단일 진실 공급원으로 사용한다.</p>
</blockquote>
<h2><strong>5.4 생성 상태 갱신 전략 — Polling 기반</strong></h2>
<p>Report 도메인은 <strong>실시간 통신(WS/SSE)을 사용하지 않는다.</strong></p>
<h3>Polling 정책</h3>
<ul>
<li><code>/reports</code> 또는 <code>/reports/{id}</code> 조회 결과에
<ul>
<li><code>CREATING</code> 상태가 존재할 때만 polling 시작</li>
</ul>
</li>
<li>polling 간격은 점진적 증가(backoff)</li>
</ul>
<p>예시:</p>
<ul>
<li>0 ~ 30초: 3초</li>
<li>30 ~ 90초: 5초</li>
<li>90초 이후: 10~15초</li>
</ul>
<h3>Polling 종료 조건</h3>
<ul>
<li>상태가 <code>COMPLETED</code>로 전이</li>
<li>상태가 <code>FAILED</code>로 전이</li>
<li>페이지 이탈 또는 앱 background 전환</li>
</ul>
<blockquote>
<p>polling 로직은 routes가 아닌</p>
<p><strong><code>poll-report-status</code> feature가 단독으로 소유</strong>한다.</p>
</blockquote>
<h2><strong>5.5 Mutation 이후 캐시 동기화 규칙</strong></h2>
<h3>레포트 생성 성공</h3>
<pre><code class="language-tsx">invalidateQueries(['reports'])

</code></pre>
<ul>
<li>생성 중 카드가 즉시 아카이브 상단에 노출되어야 함</li>
</ul>
<h3>재시도 성공</h3>
<pre><code class="language-tsx">invalidateQueries(['reports'])
invalidateQueries(['reportDetail', reportId])

</code></pre>
<h3>설문 페이지 → 생성 성공</h3>
<ul>
<li>리다이렉트(<code>/reports</code>)</li>
<li>즉시 <code>invalidateQueries(['reports'])</code></li>
</ul>
<blockquote>
<p>“생성 중 UI가 즉시 보인다”는 것이 UX 핵심이다.</p>
</blockquote>
<h2><strong>6. Error Handling 규칙 (Report Domain)</strong></h2>
<p>Auth/Chat과 동일하게 “사용자 경험 기준 3단계”로 나눈다.</p>
<h3><strong>6.1 사용자 행동을 막는 에러 (검증/상태 에러)</strong></h3>
<h3>예시</h3>
<ul>
<li>설문 필수 응답 누락</li>
<li>roomId가 분석형이 아님</li>
<li>채팅이 아직 종료되지 않음</li>
<li>이미 해당 roomId로 생성 중 레포트가 존재(중복 생성)</li>
</ul>
<h3>처리 원칙</h3>
<ul>
<li>설문 누락: <strong>필드 하단 에러 메시지</strong> (RHF setError 매핑)</li>
<li>도메인 상태 불일치(예: 409, 422):
<ul>
<li>토스트 + 안전한 경로로 이동(<code>/reports</code> 또는 <code>/chat/room/{id}</code>)</li>
</ul>
</li>
</ul>
<blockquote>
<p>특히 “채팅 종료 전에는 설문을 할 수 없다”는 규칙은</p>
<p>클라이언트에서 막더라도 서버에서 반드시 재검증해야 한다.</p>
</blockquote>
<h3><strong>6.2 재시도 가능한 에러 (네트워크/일시적 장애)</strong></h3>
<h3>예시</h3>
<ul>
<li>설문 제출/생성 요청 중 네트워크 오류</li>
<li>리스트 조회 실패</li>
<li>폴링 중 일시적 실패</li>
</ul>
<h3>처리 원칙</h3>
<ul>
<li>토스트 + CTA 복구</li>
<li>폴링 실패는 즉시 중단하지 말고:
<ul>
<li>일정 횟수까지 재시도</li>
<li>연속 실패 시 “새로고침/다시 시도” 안내</li>
</ul>
</li>
</ul>
<blockquote>
<p>레포트 생성은 길어질 수 있으므로, 폴링 실패를 “생성 실패”로 오해시키면 안 된다.</p>
<p>“조회 실패”와 “생성 실패”는 분리해서 표현해야 한다.</p>
</blockquote>
<h3><strong>6.3 치명 에러 (권한/세션/리소스 접근 불가)</strong></h3>
<p>BE - API 명세서 참고</p>
<h3>예시</h3>
<ul>
<li>로그인 만료(401)</li>
<li>다른 사용자 reportId 접근(403)</li>
<li>존재하지 않는 reportId(404)</li>
</ul>
<h3>처리 원칙</h3>
<ul>
<li>401: <code>/login</code> 리다이렉트</li>
<li>403: 접근 거부 UI 또는 <code>/reports</code>로 이동 + 토스트</li>
<li>404: “삭제되었거나 존재하지 않음” 안내 + <code>/reports</code>로 이동</li>
</ul>
<h3><strong>6.4 AI 생성 실패(FAILED) 처리 원칙</strong></h3>
<p>AI 생성 실패는 네트워크 오류와 성격이 다르다.</p>
<p>사용자 입장에서는 “내가 뭘 잘못했나?”로 느낄 수 있기 때문에:</p>
<ul>
<li>실패 상태는 <strong>리스트에서도 명확히 표시</strong></li>
<li>실패 사유(가능하면)와 함께 “재시도” CTA 제공</li>
<li>재시도는 “새 report 생성”인지 “기존 report 재시도”인지 정책을 통일</li>
</ul>
<p>예:</p>
<ul>
<li><code>FAILED</code> 카드에
<ul>
<li>“생성 실패”</li>
<li>“다시 시도” 버튼(feature)</li>
<li>“입력 데이터 확인” 링크(설문/이력서/공고)</li>
</ul>
</li>
</ul>
<h2><strong>7. 성능 최적화 및 확장 고려 (Performance &amp; Scalability)</strong></h2>
<p>Report 도메인의 성능 핵심은 “렌더링 무게”보다 <strong>비동기 상태 갱신 비용과 아카이브 누적</strong>이다.</p>
<h3><strong>7.1 Polling 비용 제어 (백오프 + 조건부 실행)</strong></h3>
<p>무작정 2~3초마다 계속 refetch하면:</p>
<ul>
<li>모바일 데이터/배터리 비용 증가</li>
<li>서버 부하 증가</li>
<li>사용자가 오래 두면 불필요한 요청 폭증</li>
</ul>
<p>따라서 다음 정책이 필요하다.</p>
<ul>
<li><strong>CREATING 상태가 있을 때만 polling</strong></li>
<li>polling interval은 고정이 아니라 <strong>점진적 증가(backoff)</strong>
<ul>
<li>0~30초: 3초</li>
<li>30~90초: 5초</li>
<li>90초~: 10~15초</li>
</ul>
</li>
<li>완료/실패 시 즉시 stop</li>
<li>앱이 background로 가면 stop(visibility change) 후 복귀 시 재개</li>
</ul>
<p>이 정책은 <code>poll-report-status</code> feature가 소유해야 한다.</p>
<h3><strong>7.2 아카이브 리스트 누적 확장 (Pagination / Infinite Scroll)</strong></h3>
<p>레포트는 누적 자산이므로 사용 시간이 길어질수록 리스트가 길어진다.</p>
<p>대응:</p>
<ul>
<li>서버 pagination(cursor) 기반</li>
<li>리스트는 무한 스크롤 또는 “더보기” 버튼</li>
<li>Query cache는 페이지 단위로 관리</li>
</ul>
<p>추가로:</p>
<ul>
<li>“생성 중”은 pagination과 무관하게 상단 고정 섹션으로 분리</li>
<li>완료 리스트만 pagination 적용하면 UX가 깔끔해진다.</li>
</ul>
<h3><strong>7.3 상세 템플릿 렌더링 최적화</strong></h3>
<p>레포트 상세는 길고 구조가 많아질 수 있다.</p>
<ul>
<li>템플릿 섹션별 컴포넌트 분리(요약/강점/리스크/추천 등)</li>
<li>섹션이 많아지면 dynamic import로 지연 로딩 고려</li>
<li>이미지/표가 있다면 skeleton과 함께 로딩</li>
</ul>
<p>하지만 핵심은:</p>
<blockquote>
<p>템플릿 렌더링 로직이 페이지에 흩어지지 않고 ReportTemplateView 안에 집중되어야 한다.</p>
</blockquote>
<h3><strong>7.4 템플릿/AI 모델 변경에 대한 확장성</strong></h3>
<p>AI 레포트는 시간이 지나면:</p>
<ul>
<li>템플릿이 바뀌거나</li>
<li>항목이 늘어나거나</li>
<li>모델이 바뀔 가능성이 높다.</li>
</ul>
<p>따라서 도메인에 <strong>templateVersion</strong> 개념을 두는 것이 안정적이다.</p>
<ul>
<li>report 데이터에 <code>templateVersion</code></li>
<li>프론트는 <code>ReportTemplateRendererV1</code>, <code>V2</code>처럼 분기 가능</li>
<li>과거 레포트도 “생성 당시 템플릿” 그대로 열람 가능</li>
</ul>
<p>이게 없으면:</p>
<ul>
<li>템플릿 변경 순간 과거 레포트 렌더가 깨질 수 있다.</li>
</ul>
<h3><strong>7.5 다른 생성형 기능으로의 재사용(도메인 확장)</strong></h3>
<p>레포트 생성 패턴은 향후</p>
<ul>
<li>자기소개서 생성</li>
<li>포트폴리오 피드백 생성</li>
<li>면접 예상 질문 생성</li>
</ul>
<p>등으로 확장될 수 있다.</p>
<p>그럴 때를 대비해,</p>
<ul>
<li>
<p><code>shared/async-job</code></p>
</li>
<li>
<p><code>shared/report-template</code></p>
<p>같은 추상화를 도입해두면 같은 패턴을 재사용할 수 있다.</p>
</li>
</ul>
<h2><strong>8. 도메인 설계 핵심 요약</strong></h2>
<ol>
<li>레포트는 <strong>비동기 생성 자산</strong>이다.</li>
<li>생성 상태는 UI에서 명확히 드러나야 한다.</li>
<li>생성 중 레포트도 아카이브의 일부다.</li>
<li>AI 결과는 고정된 템플릿으로 표현한다.</li>
<li>Report 도메인은 Chat 도메인의 후속이지만, <strong>독립된 수명 주기</strong>를 가진다.</li>
</ol>
<!-- notionvc: eb052a61-3c81-478b-a2c9-3700891cf3a9 -->