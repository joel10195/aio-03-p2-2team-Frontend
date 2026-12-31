# Fesroam (페스로움) | Frontend

> 가고 싶은 축제에 함께 갈 사람을 찾고, 날씨까지 확인해 모임 일정을 짜 주는 AI 에이전트 서비스

**엔코아 AI 캠퍼스 · AIO 03기 · P2 Team 2 (삼각김박) · 2026.11.06–11.19**

[팀 제출용 통합 저장소](https://github.com/encore-ai-campus/aio-03-p2-team2) · [Backend](https://github.com/joel10195/aio-03-p2-2team-Backend) · [Frontend](https://github.com/joel10195/aio-03-p2-2team-Frontend)

- [서비스 배포 주소](https://aio-03-p2-2team-frontend.onrender.com/)
- [백엔드 API 문서](https://aio-03-p2-2team-backend.onrender.com/docs)
- [발표 자료](https://joel10195.github.io/aio-03-p2-ppt/)

이 저장소는 Fesroam 팀 프로젝트의 프론트엔드 개발 저장소입니다. 프로젝트 개요와 산출물은 팀 최종 제출본을 기준으로 정리했습니다. 배포 주소는 제출 당시 기록이며 현재 서비스 가동 여부를 보장하지 않습니다.

## 주요 기능
- **AI 동행 매칭**: 챗봇으로 날짜·시간·취향을 받아 함께 갈 동행 추천 → 모집글 작성
- **AI 모임 일정**: 참여자 가능 시간·운영시간·날씨를 조회해 일정 초안 생성 → 검증 실패 시 자가 성찰로 재생성 → 모임장 승인 후 재검증·확정
- **날씨 위험 대응**: 비 예보 시 진행 여부를 사용자에게 확인 → 대체 축제 추천
- 축제 탐색(TourAPI), 커뮤니티 모집글, 모임 채팅

## 시스템 구성 및 에이전트 흐름

```mermaid
flowchart LR
    UI[React / Vite] <-->|REST API| API[FastAPI]
    API <--> DB[(Supabase PostgreSQL / Auth)]
    API --> AG[LangGraph StateGraph]
    AG --> T[도구 선택 및 실행]
    T --> C[후보 생성]
    C --> V[독립 검증]
    V -->|오류| R[자가 성찰 및 수정]
    R --> T
    V -->|일정 검증 통과| A[모임장 승인]
    A -->|승인| RV[최신 정보 재검증]
    RV -->|정상| DB
    AG <--> DB
    T --> W[Open-Meteo / 축제 데이터]
```

위 구성도는 주요 일정 생성 흐름을 요약한 것입니다. 전체 14개 노드와 분기는 [에이전트 아키텍처 설계서](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/agent-architecture.md)를 참고하세요.

## 기술 스택

| 분야 | 기술 |
|---|---|
| Frontend | React 19, Vite, JavaScript, React Router |
| Backend | Python, FastAPI, Pydantic, uv |
| AI Agent | LangGraph, OpenAI Function Calling |
| Database / Auth | Supabase PostgreSQL, Supabase Auth, RLS |
| 외부 데이터 | TourAPI, Open-Meteo |
| 협업 및 배포 | GitHub, Git, Render |

## 김민철 (joel10195) 담당 역할

PM · AI 에이전트 개발 · 통합

- LangGraph 에이전트 설계 및 구현(노드, 도구, 자가 성찰)
- 프론트엔드·백엔드 PR 병합 및 검토, 제출 저장소 구성
- 참여 날짜 저장, TourAPI 운영시간 및 날씨 도구 연동
- 비로그인 홈 및 모집글 초안 유지 기능

전체 팀원의 역할과 기여는 [팀 최종 README](https://github.com/encore-ai-campus/aio-03-p2-team2)를 참고하세요.

## 제출 산출물
| 산출물 | 위치 |
|---|---|
| 에이전트 아키텍처 설계서 | [docs/agent-architecture.md](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/agent-architecture.md) |
| 에이전트 시험 결과 보고서 | [docs/agent-test-report.md](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/agent-test-report.md) |
| 성찰 OFF/ON 평가 결과(11/19 재실행) | [docs/agent-evaluation.json](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/agent-evaluation.json) |
| 실행 기록 원본 | [docs/runs/](https://github.com/encore-ai-campus/aio-03-p2-team2/tree/main/docs/runs/) (실제 매칭 1건 · 성찰 사례 1건) |
| 발표 자료 | [발표 자료 보기](https://joel10195.github.io/aio-03-p2-ppt/) |
| 발표 보충자료 | [docs/presentation-supplement.pdf](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/presentation-supplement.pdf) — 발표 자료에서 다루지 못한 성찰 OFF/ON 시험 결과·오류 수정 사례, 남은 한계와 개선 계획 (팀원별 기여는 통합 저장소의 README 참고) |

이전 시험 기록은 통합 저장소의 `backend/docs/agent-test-report.md`에 보존되어 있습니다. 최종본은 위 시험 결과 보고서를 참고하세요.

## 최종 제출 자료의 테스트 기록

| 대상 | 결과 |
|---|---|
| 백엔드 | 247 passed, 7 skipped |
| 프론트엔드 | 54 passed |
| 에이전트 | [성찰 OFF/ON 평가 결과](https://github.com/encore-ai-campus/aio-03-p2-team2/blob/main/docs/agent-evaluation.json) |

위 수치는 팀 최종 제출 README에 기록된 테스트 결과이며, 현재 개인 저장소에서 새로 실행한 결과는 아닙니다.

---

## 프론트엔드 개발 및 실행 가이드

페스로움의 React 프론트엔드입니다. 백엔드는 [Fesroam Backend](https://github.com/joel10195/aio-03-p2-2team-Backend) 저장소에서 관리합니다.

### 기술 스택

React 19, Vite 7, JavaScript, React Router 7, npm을 사용합니다. Node.js 22.12 이상이 필요합니다.

### 실행

이 레포의 루트에서 실행합니다.

```powershell
npm install
npm run dev
```

개발 주소는 `http://127.0.0.1:5173`입니다.

```powershell
npm test         # 상태·API 연결·화면 회귀 테스트 및 테스트 전용 규칙 검증
npm run build    # dist/ 생성
npm run preview  # 빌드 결과 미리보기
```

`index.html`은 Vite 진입 파일입니다. `src/main.jsx`가 React 앱을 연결하고, 실제 화면은 `src`의 컴포넌트가 렌더링합니다.

### 폴더 구조

```text
src/
├── main.jsx
├── app/
│   ├── App.jsx               # 화면 경로
│   ├── AppStateProvider.jsx  # 화면 상태·폼·localStorage·화면 이동
│   └── appState.js          # UI 기본값·저장 설정 복원·필터와 캘린더 액션
├── features/
│   ├── auth/
│   ├── festivals/
│   ├── matching/
│   ├── groups/
│   ├── chat/
│   ├── schedules/
│   └── alerts/
└── shared/
    ├── components/           # 버튼·카드·모달·레이아웃
    ├── lib/                 # API 클라이언트 등 공통 함수
    └── styles/app.css
tests/fixtures/              # 가상 축제·사용자·모임·규칙 기반 매칭 (테스트 전용)
tests/*.test.js
```

### 현재 구현 범위

- 반응형 스타일, React Router 화면 이동, 비로그인 축제 탐색
- 실제 축제 API 조회·검색·필터·캘린더
- 백엔드 챗봇 매칭·직접 조건 매칭·확인 후 모집글 생성
- 공개 댓글, 참여 신청·승인·거절·즉시 참여·정원 마감
- 참여자 채팅 화면, 메시지 입력, 시스템 공지
- 일정 충돌 검증·대안 생성·모임장 최종 승인
- 실제 날씨 확인·진행 여부 확인·대체 축제 추천, 개발용 악천후 시뮬레이션
- 필터·매칭 입력값의 localStorage 저장·복원

화면은 실제 백엔드 API를 사용합니다. 서버 오류나 빈 DB를 가상 축제·모임·추천으로 대체하지 않습니다. `?demo=1`과 `VITE_DEMO_MODE`로 사용자 화면을 가상 데이터로 바꾸는 기능은 제거했습니다. 테스트용 가상 데이터와 규칙은 `tests/fixtures`에만 유지합니다.

UI 저장 키는 `festamate_ui_v1`입니다. 이전 저장소에서는 필터와 매칭 입력값만 가져오며, 데모 축제 선택·모임·대화·추천 점수는 가져오지 않습니다. localhost/127.0.0.1 또는 포트가 다르면 저장 공간도 달라집니다. DB 데이터와 인증 세션은 이 UI 저장소에 포함되지 않습니다.

### 팀 개발과 문서 분담

화면은 각 `features/<기능>/pages`, 컴포넌트는 `components`에서 개발합니다. 공통 UI는 `shared/components`에 둡니다. API 호출은 기능별 `api`에서 관리하며, 화면 상태에 서버 엔티티의 가상 기본값을 추가하지 않습니다.

이 레포에는 **화면 구조·프론트엔드 실행법·UI 개발 문서**를 둡니다. 백엔드 실행·환경 변수·API 문서는 백엔드 레포에서, 전체 기획·역할 분담·일정은 팀 공용 문서에서 관리합니다. 실제 API가 추가되면 백엔드 `/docs`의 계약을 기준으로 연동합니다.

Rollup/esbuild는 Windows 네이티브 실행 정책을 고려해 공식 WASM 패키지의 npm alias/override를 사용합니다. `node_modules/`, `dist/`, 실제 `.env`는 Git에 포함하지 않습니다.
