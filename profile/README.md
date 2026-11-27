<div align="center">

![ProofLoop Banner](./banner.svg)

[![Live WebApp](https://img.shields.io/badge/WebApp-Live-1B64DA?style=for-the-badge)](https://proofloop-one.vercel.app)
[![Product Landing](https://img.shields.io/badge/Product-Landing-059669?style=for-the-badge)](https://proofloop-landing.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-191F28?style=for-the-badge)](https://github.com/ProofLoop-T/.github/blob/main/LICENSE)
[![Built at Codex Community Hackathon Seoul](https://img.shields.io/badge/Built%20at-Codex%20Community%20Hackathon%20Seoul-F2F4F6?style=for-the-badge&labelColor=191F28)](#origin)

</div>

# ProofLoop

> 긴 문서와 공지를 원문 근거가 연결된 15분 실행 계획으로 바꾸는 모바일 퍼스트 AI 도우미입니다.

정보가 넘치는 환경에서 중요한 내용을 놓칠 수 있고, AI가 근거 없이 답할지 걱정될 수 있습니다. ProofLoop는 원문 인용으로 답을 검증하고, 확인할 수 없는 정보는 분리해 보여줍니다. 작은 다음 행동에 집중할 수 있도록 15분 실행 흐름과 3D AI 도우미를 제공합니다.

**English** — ProofLoop turns dense notices, lectures, and posters into evidence-backed 15-minute action plans. It grounds answers in source text, clearly separates missing information, and helps people focus on one useful next step with a mobile-first experience and a 3D AI helper.

## 지금 바로 사용해 보세요 · Try it now

- **[ProofLoop WebApp](https://proofloop-one.vercel.app)** — 문서와 정보를 실행 계획으로 바꿔 보세요.
- **[Product Landing Page](https://proofloop-landing.vercel.app)** — 주요 기능과 제품 흐름을 살펴보세요.

## 오픈소스 저장소 · Open-source repositories

| Repository | 설명 |
| --- | --- |
| [proofloop](https://github.com/ProofLoop-T/proofloop) | 핵심 모바일 웹앱 · Core mobile WebApp |
| [proofloop-landing](https://github.com/ProofLoop-T/proofloop-landing) | 제품 소개 랜딩 페이지 · Product showcase landing page |
| [.github](https://github.com/ProofLoop-T/.github) | 조직 프로필 및 커뮤니티 기준 · Organization profile and community health |

## 핵심 원칙 · Core pillars

- **근거 우선 · Evidence first:** 답변은 원문의 정확한 인용과 연결합니다.
- **모르면 분리 · Honest abstention:** 원문에서 찾을 수 없는 정보는 추측하지 않고 명확히 구분합니다.
- **쉽게 입력 · Simple input:** 카메라 스캔과 3D AI 도우미로 모바일 사용을 돕습니다.
- **작은 실행 · Focused action:** 다음 15분에 할 수 있는 일부터 시작합니다.

## 아키텍처 · High-level architecture

```mermaid
flowchart LR
    U[사용자 입력<br/>텍스트 · 카메라 · 샘플] --> API[서버리스 분석<br/>/api/analyze · /api/scan · /api/helper]
    U --> F[결정적 로컬 대체 경로]
    API --> V[근거 검증기<br/>rawText.includes(exactQuote)]
    F --> V
    V --> UI[모바일 집중 UI<br/>및 3D 마스코트]
```

## 기술 스택 · Tech stack

[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Three.js](https://img.shields.io/badge/Three.js-3D_Helper-000000?logo=threedotjs&logoColor=white)](https://threejs.org/)
[![Vercel](https://img.shields.io/badge/Serverless-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com/)

## 참여하기 · Contribute

버그 제보, 기능 제안, 코드 기여를 환영합니다. 시작하려면 [기여 가이드](../CONTRIBUTING.md)를 읽고, 취약점은 [보안 정책](../SECURITY.md)에 안내된 비공개 절차로 알려 주세요.

We welcome bug reports, feature ideas, and code contributions. Read [Contributing](../CONTRIBUTING.md) to get started, and use the private reporting process in [Security](../SECURITY.md) for vulnerabilities.

## Origin

Built during **Codex Community Hackathon – Seoul (2026)** with multi-agent orchestration.
