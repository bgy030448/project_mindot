<div align="center">

<img src=".github/readme/images/readme-banner.svg" alt="Mindot - 감정이 정리되지 않았어도, 한 문장으로 기록을 시작합니다" width="100%">

짧게 남긴 말과 글을 <b>AI가 상황·감정·생각으로 정리</b>하고, 사용자가 그 해석을 확인한 뒤<br>
<b>인지행동치료(CBT) 질문 방식</b>을 참고한 성찰과 반복 패턴 탐색으로 이어지는 감정 기록 PWA

[![시연 영상](https://img.shields.io/badge/시연_영상-YouTube-1c5ed0?style=for-the-badge)](https://youtu.be/8CSaI58M3b8)
[![원본 레포](https://img.shields.io/badge/원본_레포-JephyrWing/project__mindot-555555?style=for-the-badge)](https://github.com/JephyrWing/project_mindot)
[![로컬 실행](https://img.shields.io/badge/로컬_실행-docs-555555?style=for-the-badge)](.github/readme/local-setup.md)

| 기간 | 인원 | 내 역할 | 작업 기록 |
|:---:|:---:|:---:|:---:|
| 2026.08.04 – 09.29 · 8주 | 3인 (AI·아키텍처 1 · 백엔드 1 · 프론트엔드 1) | **Frontend · 기획 · UX** | 커밋 124 · PR 122 · 프론트 코드 80% |

[👤 내가 맡은 일](#me) · [🎬 시연](#demo) · [01 개요](#overview) · [02 시스템](#system) · [03 구현](#impl) · [04 검증](#qa) · [05 회고](#retro) · [👥 팀](#team)

</div>

> 팀 프로젝트 원본을 포크한 저장소입니다. 서비스 전체를 함께 설명하고, **내가 맡은 부분은 ✅로 표시**했습니다.

<br>

<a name="me"></a>
<h2 align="center">👤 내가 맡은 일</h2>

<p align="center">
  <img src=".github/readme/images/readme-myrole.png" alt="내가 맡은 일: 커밋 124개, 머지된 PR 122건, 프론트엔드 코드 80%, 추가한 코드 35,459줄, 세 가지 역할과 화면별 코드 기여 비율" width="100%">
</p>

<p align="center">팀의 <b>프론트엔드</b>를 맡아 기록부터 성찰·리포트까지의 화면을 만들고, <b>입력 → AI 제안 → 사용자 확인</b> 흐름을 화면 기준으로 설계했습니다.</p>

<p align="center">
  <img src=".github/readme/images/readme-mytimeline.png" alt="내 작업 흐름: 기본 화면(26) → 기록·목록·PWA(25) → AI 흐름 연결(20) → 리포트·케어(37) → 검색·패턴·테스트(16)" width="100%">
</p>

<details>
<summary><b>담당 업무 상세 보기</b></summary>

<br>

> 커밋·PR·코드 줄 수는 원본 저장소의 Git 기록(프로젝트 기간, 머지 커밋 제외)에서 집계했다.

#### 기획 · UX
AI·백엔드 담당자와 각 처리 결과를 화면에 어떻게 보여 주고, 사용자가 무엇을 선택할 수 있게 할지 함께 검토했다. 이용 단계마다 아래 기준으로 화면을 설계했다.

| 이용 단계 | 화면 설계 기준 |
|---|---|
| 처음 기록할 때 | 짧은 입력도 저장할 수 있는가 |
| AI가 내용을 정리했을 때 | AI의 제안과 사용자가 확정한 내용을 구분할 수 있는가 |
| 제안이 내 경험과 다를 때 | 내용을 수정하거나 거절하고 원문을 다시 확인할 수 있는가 |
| 이전 기록을 참고할 때 | 반복 패턴을 설명하는 근거 기록을 확인할 수 있는가 |
| 오류나 지연이 생겼을 때 | 입력한 내용의 저장 상태와 재시도 방법을 알 수 있는가 |

#### 프론트엔드 구현 ✅
| 영역 | 구현 내용 |
|---|---|
| 계정 | 로그인·회원가입(비밀번호 규칙·이메일 형식·필수 동의), 카카오·구글 로그인 콜백, 사이드바 인증 상태, 관리자 권한 메뉴 |
| 감정 기록 | 감정 떠올리기 → 짧게 기록하기 두 단계, 감정·강도·상황 선택, 1,000자 제한과 글자 수, 작성 중·저장 중·저장 완료·확인 필요 상태 |
| 기록 목록·상세 | 카드 목록·필터·정렬·원문 검색·페이지네이션, 의미 검색, AI 분석 결과 확인·수정·거절, 빠진 정보 보완 질문, 발생 시각 수정·삭제 |
| CBT 성찰 | 채팅 화면, 성찰 시작·중단·이어하기·최종 확정, "명확한 인지왜곡 없음" 분기, 인지왜곡 BEFORE/AFTER, 진행 중·완료 성찰 목록 |
| 패턴·인사이트 | 반복 패턴 목록·상세·근거 기록·피드백, 시간대·상황·관계별 감정 분포 화면 |
| 리포트 | 주간 요일별 평균 강도 그래프, 월간 날짜별 강도·초반/후반 비교·통계 분포, 기간·범위를 골라 PDF 저장 |
| 마음 돌봄 | 데일리 케어 추천, 3분 호흡(단계·회차·타이머), 1분 명상(단계별 음성 안내), 관련 기관 찾기(전국 지역·유형) |
| 안전·관리 | 위험 신호 안내, 관리자 화면(회원·안전 신호 조회), API 권한 오류 공통 안내 |
| PWA·공통 | 서비스 워커·앱 셸 오프라인 캐시·설치 안내·네트워크 상태, 화면 경로 27개 URL 라우팅·새로고침 복원, 모바일 반응형, 공개 안내 페이지 |

#### 테스트 · 품질
- 프론트엔드 Playwright 테스트 코드의 72%(3,663 / 5,091줄)를 작성했다.
- AI 분석 실패, CBT 질문 생성 실패, 임베딩 실패에 대해 사용자가 다시 시도할 수 있는 화면을 만들었다.
- 리포트의 모바일 표시와 접근성을 보완했다.

</details>

<br>

<a name="demo"></a>
<h2 align="center">🎬 시연 영상</h2>

<p align="center">
  <a href="https://youtu.be/8CSaI58M3b8"><img src="https://img.youtube.com/vi/8CSaI58M3b8/hqdefault.jpg" alt="Mindot 시연 영상" width="70%"></a>
</p>

<div align="center">

| [0:30](https://youtu.be/8CSaI58M3b8?t=30) | [0:50](https://youtu.be/8CSaI58M3b8?t=50) | [1:18](https://youtu.be/8CSaI58M3b8?t=78) | [4:00](https://youtu.be/8CSaI58M3b8?t=240) | [4:21](https://youtu.be/8CSaI58M3b8?t=261) | [4:32](https://youtu.be/8CSaI58M3b8?t=272) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 가입·로그인 | 간편 감정 기록 | CBT 성찰 | 감정 인사이트 | 반복 패턴 | 기록 목록 |
| [**5:00**](https://youtu.be/8CSaI58M3b8?t=300) | [**5:50**](https://youtu.be/8CSaI58M3b8?t=350) | [**6:18**](https://youtu.be/8CSaI58M3b8?t=378) | [**6:47**](https://youtu.be/8CSaI58M3b8?t=407) | [**7:07**](https://youtu.be/8CSaI58M3b8?t=427) | [**7:31**](https://youtu.be/8CSaI58M3b8?t=451) |
| 주간 리포트 | 월간 리포트 | 마음 돌봄 | 관련 기관 찾기 | 위험 신호 감지 | 관리자 |

</div>

<p align="center">영상에 나오는 화면은 모두 제가 구현에 참여한 화면입니다 ✅</p>

<br>

<a name="overview"></a>
<h2 align="center">01 · 프로젝트 개요</h2>

<p align="center">
  <img src=".github/readme/images/readme-principles.png" alt="기획 배경과 설계 원칙: 한 문장으로 시작, AI는 제안하고 사용자가 확정, 근거가 보이는 성찰" width="100%">
</p>

<p align="center">
  <img src=".github/readme/images/readme-results.png" alt="핵심 성과: 요구사항 87개 묶음 통과, 테스트 실행 사례 536개, CBT 대화 로직 Q2→Q14 개선, 서비스별 테스트 게이트 3개" width="100%">
</p>

<details>
<summary><b>기존 사고 기록 방식과 비교 보기</b></summary>

<br>

| 구분 | 기존 사고 기록지 | Mindot |
|---|---|---|
| 기록 시작 | 상황·감정·생각을 서식에 직접 작성 | **한 줄 글·음성**으로 시작, 원문 먼저 저장 |
| 정리 | 사용자가 직접 분류 | **AI가 초안 제안**, 사용자가 확인·수정·거절 |
| 성찰 | 혼자 질문에 답함 | **CBT 질문 대화**로 생각을 다시 살펴봄 |
| 회고 | 직접 다시 읽어야 함 | **반복 패턴 알림 · 주간/월간 리포트 · PDF** |
| 안전 | — | 위험 신호가 보이면 성찰을 멈추고 안전 안내 |

> Mindot은 자기기록·자기이해를 돕는 도구이며, 진단·치료·상담을 대신하지 않는다.

</details>

<br>

<a name="system"></a>
<h2 align="center">02 · 시스템 개요</h2>

<p align="center">
  <img src=".github/readme/images/readme-stack.png" alt="기술 스택: React PWA, Spring Boot 4.1, Spring AI, FastAPI, LangChain, LangGraph, OpenAI, PostgreSQL+pgvector, Redis, Docker, GitHub Actions, AWS EC2 및 요청 흐름" width="100%">
</p>

<details>
<summary><b>화면 구성 (27개 경로) 보기 ✅</b></summary>

<br>

| 구분 | 경로 |
|---|---|
| 기록 | `/records/new` · `/records` · `/records/:id` |
| 성찰 | `/cbt` · `/cbt/sessions/:id` · `/reflections` · `/reflections/open` · `/reflections/:id` |
| 인사이트 | `/insights/emotions` · `/insights/patterns` · `/insights/patterns/:id` |
| 리포트 | `/reports/weekly` · `/reports/monthly` |
| 마음 돌봄 | `/daily-care` · `/daily-care/breathing` · `/daily-care/meditation` · `/centers` |
| 계정 | `/login` · `/signup` · `/oauth/:provider/callback` · `/settings` |
| 안내 | `/` · `/about` · `/about/research` · `/terms` · `/privacy` |
| 관리 | `/admin` |

- 화면 상태 대신 URL로 화면과 대상 ID를 읽어, 새로고침하거나 주소를 공유해도 같은 화면으로 돌아온다.
- 브라우저는 FastAPI를 직접 부르지 않고 모든 요청을 Spring Boot로 보낸다. Access Token은 요구사항 정의서에 맞춰 `sessionStorage`에 둔다.

</details>

<br>

<a name="impl"></a>
<h2 align="center">03 · 서비스 구현</h2>

<p align="center">
  <img src=".github/readme/images/readme-features-mine.png" alt="핵심 기능 6가지와 화면 담당 표시: 감정 기록, AI 해석 확인, CBT 성찰 대화, 패턴·인사이트, 주간·월간 리포트, 안전·마음 돌봄·PWA" width="100%">
</p>

<details>
<summary><b>핵심 흐름 보기</b></summary>

<br>

#### ① 감정 기록 → AI 해석 확인 ✅

| 순서 | 화면에서 일어나는 일 |
|:---:|---|
| 1 | 감정을 떠올리고 한 줄로 적는다. 저장 상태(작성 중·저장 중·저장 완료·확인 필요)를 바로 보여 준다 |
| 2 | 원문이 먼저 저장되고, AI가 상황·감정·생각을 정리한 결과가 기록 상세에 나타난다 |
| 3 | 사용자는 제안을 확인·수정하거나 거절하고, 빠진 정보는 보완 질문에 답한다 |
| 4 | 분석이 실패하면 저장된 원문은 그대로 두고 다시 분석을 요청할 수 있다 |

#### ② CBT 성찰 대화 ✅ (질문 생성 AI는 팀)

| 순서 | 화면에서 일어나는 일 |
|:---:|---|
| 1 | 확인한 기록의 상세 화면에서 성찰 대화를 시작한다 |
| 2 | 질문에 답하며 대화를 이어 가고, 언제든 중단했다가 진행 중 목록에서 이어 한다 |
| 3 | 마지막에 인지왜곡 BEFORE/AFTER를 비교하고 결과를 확정한다. 명확한 인지왜곡이 없으면 다른 분기로 안내한다 |
| 4 | 대화 중 위험 신호가 감지되면 성찰을 멈추고 안전 안내를 먼저 보여 준다 |

#### ③ 돌아보기 ✅

| 기능 | 화면에서 일어나는 일 |
|---|---|
| 반복 패턴 | 비슷한 과거 기록에서 찾은 패턴과 그 근거 기록을 함께 보여 주고 피드백을 받는다 |
| 리포트 | 주간·월간 그래프로 감정 강도를 보고, 기간과 범위를 골라 PDF로 저장한다 |
| 마음 돌봄 | 감정에 맞춘 추천, 3분 호흡과 1분 명상, 관련 기관 찾기로 이어진다 |

</details>

<br>

<a name="qa"></a>
<h2 align="center">04 · 검증</h2>

<div align="center">

| 구분 | 도구 | 요구사항 항목 | 결과 |
|---|---|:---:|:---:|
| **Front** ✅ | Playwright | 33 | 전부 통과 |
| Back | JUnit (Testcontainers) | 37 | 전부 통과 |
| AI | Pytest | 17 | 전부 통과 |
| **합계** | | **87** | **전부 통과** |

</div>

- **2026-09-27 팀 테스트 보고서** 기준 87개 요구사항 항목이 모두 통과했고, 실행 사례는 536개(Playwright 259 · JUnit 152 · Pytest 114 · 인증 단위 11)다.
- 프론트엔드 Playwright 테스트 코드의 72%를 작성했다. `main`으로 가는 PR마다 세 서비스의 테스트가 GitHub Actions에서 돌고, 통과해야 배포된다.
- **AI 평가는 개선과 후퇴가 함께 나왔다.** Q14에서 회귀 평가와 기능 간 경계 처리 점수는 올랐지만, 긴 대화와 상태 전환 평가는 낮아졌다.
- **다음에 측정할 것:** 기록 확정 완료율, AI 제안 수정·거절률, 첫 기록 이후 재방문. 실제 이용 과정을 관찰한 기록은 아직 없다.

<br>

<a name="retro"></a>
<h2 align="center">05 · 발전 방향과 회고</h2>

<details open>
<summary><b>트러블슈팅</b></summary>

<br>

#### ① 새로고침하면 처음 화면으로 돌아감

| 구분 | 내용 |
|---|---|
| 문제 | 화면 전환을 컴포넌트 상태(`currentPage`)로만 관리해, 새로고침하면 보던 기록이나 진행 중인 성찰을 잃고 메인으로 돌아갔다 |
| 해결 | 주소에서 화면과 대상 ID를 읽는 라우터(`appRouter.js`)를 만들어 **27개 경로를 URL로 관리**하고, 새로고침해도 같은 기록·세션으로 복원되게 했다 |

#### ② AI가 실패하면 사용자가 막힘

| 구분 | 내용 |
|---|---|
| 문제 | AI 분석·CBT 질문 생성·임베딩은 외부 AI를 거치므로 실패할 수 있는데, 실패한 뒤 화면에서 이어 갈 방법이 필요했다 |
| 해결 | 기록의 저장 상태를 화면에 보여 주고, 단계별로 **실패 재처리·재시도 기능**을 두어 이미 저장된 원문을 다시 쓰지 않고 이어 가게 했다 |

#### ③ 로그인이 만료돼도 화면은 로그인 상태

| 구분 | 내용 |
|---|---|
| 문제 | 토큰 재발급이 실패해도 화면에는 로그인 상태와 보호된 화면이 그대로 남아 있었다 |
| 해결 | 재발급 실패 시 전역 인증 만료 이벤트를 보내 **로그인 상태와 보호 화면을 즉시 정리**하고, 권한 오류는 공통 안내 모달로 알렸다 |

#### ④ 오프라인에서는 안내만 나옴

| 구분 | 내용 |
|---|---|
| 문제 | 처음 만든 PWA는 네트워크가 끊기면 오프라인 안내 페이지만 보여 줬다 |
| 해결 | 서비스 워커에 **앱 셸 캐시**를 적용해 오프라인에서도 기본 화면이 열리게 하고, 네트워크 상태와 설치 안내를 함께 보여 줬다 |

</details>

<details>
<summary><b>배운 점</b></summary>

<br>

- **한 문제를 고친 수정이 다른 곳을 흔들 수 있다.** AI 평가에서 일부 점수가 오르고 일부는 내려가는 것을 보고, 좋아진 부분과 새로 점검할 부분을 함께 봐야 한다는 것을 배웠다.
- **AI 서비스에서는 사용자가 잘못된 해석을 바로잡는 절차가 중요하다.** 확인 버튼은 다음 화면으로 넘어가는 장치가 아니라, 이후의 성찰과 패턴 분석이 무엇을 근거로 할지 정하는 절차다.
- **정확성과 편의성의 균형.** 확인 절차가 정확성을 높이더라도 지나치게 복잡하면 사용자는 기록을 멈출 수 있다. 다음에는 해석을 바로잡을 수 있는 권한과 쉽게 마칠 수 있는 흐름을 함께 검증하고 싶다.

</details>

<br>

<a name="team"></a>
<h2 align="center">👥 팀 구성 · 일정</h2>

<p align="center">
  <img src=".github/readme/images/readme-team-mine.png" alt="팀 구성: 최진우(AI·아키텍처·인프라), 백가연(프론트엔드·기획·UX, 나), 김수현(백엔드·보안·DB)" width="100%">
</p>

<p align="center">
  <img src=".github/readme/images/readme-schedule.png" alt="원본 WBS 기준 일정: Sprint 0부터 Sprint 4까지 (2026-08-04 ~ 09-29)" width="100%">
</p>

<details>
<summary><b>CI/CD 파이프라인 보기</b></summary>

<br>

<p align="center">
  <img src=".github/readme/images/readme-cicd.png" alt="CI/CD 파이프라인: 병렬 테스트, 이미지 빌드, EC2 배포 단계와 이벤트별 테스트·배포 규칙" width="100%">
</p>

`main` 대상 PR과 push마다 Playwright · JUnit · Pytest가 병렬로 돌고, 모두 통과해야 Docker 이미지를 빌드해 EC2에 배포한다.

</details>
