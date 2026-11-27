<div align="center">

![ProofLoop Banner](./banner.svg)

[![Live WebApp](https://img.shields.io/badge/WebApp-Live-1B64DA?style=for-the-badge)](https://proofloop-one.vercel.app)
[![Product Landing](https://img.shields.io/badge/Product-Landing-059669?style=for-the-badge)](https://proofloop-landing.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-191F28?style=for-the-badge)](https://github.com/ProofLoop-T/.github/blob/main/LICENSE)
[![Built at Codex Community Hackathon Seoul](https://img.shields.io/badge/Built%20at-Codex%20Community%20Hackathon%20Seoul-F2F4F6?style=for-the-badge&labelColor=191F28)](#codex-community-hackathon--seoul)

</div>

# ProofLoop

> 긴 공고·강의자료·포스터를 **원문 근거가 직결된 15분 실행 계획**으로 바꿔 주는 모바일 퍼스트 AI 실행 도우미

대학생과 취준생이 공모전 요강·채용 공고·강의자료처럼 긴 문서를 읽다 마감을 놓치거나, 기존 AI 요약이 틀릴까 봐 원문을 다시 뒤지는 이중 수고를 줄이기 위해 만들었습니다. **로그인·설치 없이** 모바일에서 3초 만에 시작해, 원문 근거 확인·3D AI 도우미 질의·15분 집중 타이머까지 한 흐름으로 끝낼 수 있습니다.

**English** — ProofLoop turns dense notices, lectures, and posters into evidence-backed 15-minute action plans. Every action links verbatim to its source sentence, missing conditions are honestly separated into copyable questions instead of guessed, and an interactive Three.js 3D helper + 15-minute focus timer turn reading into immediate execution — with zero login.

---

## 지금 바로 체험하기 · Try It Live

- **[ProofLoop 모바일 웹앱](https://proofloop-one.vercel.app)** — 긴 글을 붙여넣거나 예시 문서를 날짜·조건만 살짝 고쳐 바로 15분 실행 계획을 만들어 보세요.
- **[ProofLoop 제품 소개 랜딩 페이지](https://proofloop-landing.vercel.app)** — iPhone 16 Pro 프레임 속 74초 음성 시연 영상, 1탭 라이브 체험 전환, 모바일 QR 코드를 한눈에 볼 수 있습니다.

---

## 오픈소스 저장소 · Open-Source Repositories

| Repository | 역할 · Role | 라이브 · Live |
| :--- | :--- | :--- |
| **[proofloop](https://github.com/ProofLoop-T/proofloop)** | 핵심 모바일 웹앱 · Core Mobile WebApp (React 19, Three.js 3D Mascot, Vercel Serverless OpenAI API) | [proofloop-one.vercel.app](https://proofloop-one.vercel.app) |
| **[proofloop-landing](https://github.com/ProofLoop-T/proofloop-landing)** | 제품 소개 랜딩 페이지 · Product Showcase (iPhone 시연 영상 + 라이브 체험 토글 + QR) | [proofloop-landing.vercel.app](https://proofloop-landing.vercel.app) |
| **[.github](https://github.com/ProofLoop-T/.github)** | 조직 프로필 및 오픈소스 커뮤니티 기준 · Organization Profile & Community Health | [github.com/ProofLoop-T](https://github.com/ProofLoop-T) |

---

## Codex Community Hackathon – Seoul

ProofLoop는 **2026년 11월 27일 연세대학교**에서 열린 **Codex Community Hackathon – Seoul** 현장에서 탄생한 프로젝트입니다.

### 어떤 분위기·규칙의 대회였나요?
- **단 2시간 30분 초고속 스프린트 (`14:00 ~ 16:30`):** 행사장 현장에서 문제를 정의하고, **2시간 30분** 안에 실제로 동작하는 모바일 웹앱 배포와 **1분 30초 이내 시연 영상**(음성 포함, YouTube 일부 공개) 제출까지 끝내는 빠른 호흡의 해커톤이었습니다.
- **문제 정의 중심 & Codex-Only 코드 원칙:** 화려한 기술 과시보다 *"실제 일상의 어떤 불편을 얼마나 명쾌하게 풀었는가"*에 가장 큰 비중을 두며, **모든 애플리케이션 코드 작성과 수정은 오직 Codex로만 수행**하고 사전 개발 코드는 금지되는 규칙으로 진행되었습니다.
- **AI 에이전트 10명 자동 평가 + 현장 발표:** 마감 전 최대 3번 버전 평가를 돌리면, 공개 5명·비공개 5명의 일반 사용자 페르소나 에이전트가 배포된 웹앱을 직접 열어 조작하고 시연 영상을 끝까지 시청해 피드백을 줍니다. 이후 상위 8팀이 5분 발표 + 2분 질의응답을 진행해 참가자 실시간 투표로 최종 순위를 가렸습니다.

### 어떻게 만들었나요? — AGY Orchestrator × Codex Sub-Agents

2시간 30분 안에 모바일 웹앱(v1 → v2 UX 전면 개편), Three.js 3D 마스코트, 제품 랜딩 페이지, 74.7초 음성 시연 영상, 오픈소스 3개 레포까지 완성하기 위해 **역할을 엄격히 분리한 멀티 에이전트 오케스트레이션**을 적용했습니다.

| 역할 | 담당 에이전트 | 엄격한 권한 및 수행 업무 |
| :--- | :--- | :--- |
| **Orchestrator** | **Antigravity (`AGY`)** | **편집은 오직 기획·설계 문서(PRD · SDD · 아키텍처 · UX 플레이북 · 도메인 스펙)로만 제한.** 애플리케이션 코드는 직접 수정하지 않고, 도메인별 작업 지시·실브라우저 E2E 검증·Vercel 배포·GitHub 공개 게이트만 수행 |
| **Code Builders (Sub-Agents)** | **Codex (`GPT-6-Luna`)** | **실제 코드 편집·구현 100% 담당.** `api/` 서버리스 · 핵심 엔진 · 모바일 UX · 3D 마스코트 · 랜딩 페이지 · 오픈소스 정비를 도메인별 격리 서브에이전트로 병렬 구현 |

```mermaid
flowchart LR
    O["AGY Orchestrator · 기획 및 스펙 문서 전용"] --> C1["Codex Sub-Agent · 웹앱 엔진 및 API"]
    O --> C2["Codex Sub-Agent · 모바일 UX 및 3D 마스코트"]
    O --> C3["Codex Sub-Agent · 랜딩 페이지 및 OSS"]
    C1 --> Q["E2E 검증 및 Vercel 배포"]
    C2 --> Q
    C3 --> Q
```

---

## 핵심 기능 및 아키텍처 · Product Architecture

- **편집 가능한 4종 예시 & 사진 스캔:** 공모전·채용·강의·논문 예시를 누르면 입력창에 채워져 날짜·조건만 살짝 고쳐 바로 테스트할 수 있고, 포스터·화면 사진 스캔도 지원합니다.
- **원문 근거 직결 & 정직한 결측 분리:** 모든 행동과 도우미 답변은 원문 부분 문자열과 100% 일치할 때만 근거 배지로 연결되며, 원문에 없는 조건은 추측하지 않고 `원문에 없음 · 질문 복사`로 분리합니다.
- **진짜 3D 입체 AI 도우미 마스코트:** 3점 스튜디오 조명·사이드 이어팟·분리 바디·궤도 링과 위성으로 구성된 Three.js 3D 캐릭터가 포인터 시선을 따라가고, 탭 시 360° 3D 회전·손흔들기·`><` 표정으로 반응하며, 화면 어디든 자유롭게 드래그해 배치할 수 있습니다.
- **15분 집중 타이머 · 게이미피케이션 · 로컬 프라이버시:** 원형 타이머 집중 모드, XP·연속 기록·배지, 상단 작은 `↺` 2탭 전체 초기화(`?reset=1` 지원), 그리고 브라우저 로컬 저장소 기반 및 외부 AI 전송 차단(로컬 전용 모드)을 지원합니다.

```mermaid
flowchart LR
    U["사용자 입력 · 텍스트 · 예시 편집 · 스캔"] --> API["서버리스 AI 분석 · analyze · scan · helper"]
    U --> LOC["로컬 결정적 엔진 · 브라우저 전용 모드"]
    API --> VER["원문 근거 검증기 · 원문 100% 일치 확인"]
    LOC --> VER
    VER --> APP["모바일 15분 집중 UI · 3D 도우미 · 타이머"]
```

---

## 기술 스택 · Tech Stack

[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Three.js](https://img.shields.io/badge/Three.js-3D_Mascot-000000?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?logo=vercel&logoColor=white)](https://vercel.com/)

## 참여하기 · Contribute

버그 제보, 기능 제안, 코드 기여를 환영합니다. 시작하려면 [기여 가이드](../CONTRIBUTING.md)를 읽고, 보안 취약점은 [보안 정책](../SECURITY.md)의 비공개 절차로 알려 주세요.

We welcome bug reports, feature ideas, and pull requests. Please read [Contributing](../CONTRIBUTING.md) to get started and follow [Security](../SECURITY.md) for vulnerability reports.
