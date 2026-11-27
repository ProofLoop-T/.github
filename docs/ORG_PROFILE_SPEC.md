# ORG_PROFILE_SPEC.md — GitHub Organization `.github` Repository Spec

## Required Deliverables in `/home/pj/dev/ProofLoop-DotGithub`
1. **`.gitignore`** — ignores `.DS_Store`, `refs/`, `.env*`, `.omc/`, `.remember/`, `.serena/`, `*.log`.
2. **`profile/banner.svg`** — Crisp `1200×300` vector hero banner:
   - Clean `#191F28` rounded card canvas with subtle `#1B64DA` & `#059669` accent gradients, geometric check/link motif, crisp title `ProofLoop`, subtitle `Evidence-Backed 15-Min Mobile Action Planner`, and pill tags (`Zero Hallucination` · `Camera Scan` · `3D AI Helper` · `15-Min Focus`).
   - Uses system sans-serif fallback stack cleanly (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`) so GitHub SVG rendering stays crisp with zero missing font artifacts.
3. **`profile/README.md`** — GitHub Organization landing page:
   - Centered `![ProofLoop Banner](./banner.svg)`
   - Shields.io badges: Live WebApp (`proofloop-one.vercel.app`), Landing Page (`proofloop-landing.vercel.app`), License (`MIT`), Built at `Codex Community Hackathon Seoul`
   - **What is ProofLoop? (한국어 + English):** Crisp 3-line pitch explaining the problem (information overload & AI hallucination anxiety) and solution (verbatim quote grounding + honest missing-info separation + 15-minute focus loop + 3D AI helper).
   - **Try It Right Now:** Prominent links to WebApp (`https://proofloop-one.vercel.app`) & Product Landing Page (`https://proofloop-landing.vercel.app`).
   - **Open-Source Repositories Table:**
     - `proofloop` (Core Mobile WebApp)
     - `proofloop-landing` (Product Showcase Landing Page)
     - `.github` (Organization Profile & Community Health)
   - **Core Pillars (4 concise bullets):** Evidence-First Grounding · Honest Missing-Info Abstention · Camera Scan & 3D AI Helper · 15-Min Gamified Execution.
   - **High-Level Architecture (clean Mermaid `flowchart LR`):** User Input (Text / Camera / Samples) → Serverless Analysis (`/api/analyze`, `/api/scan`, `/api/helper`) + Deterministic Local Fallback → Grounding Verifier (`rawText.includes(exactQuote)`) → Mobile Focus UI & 3D Mascot.
   - **Tech Stack Badges & Quick Links.**
4. **`SECURITY.md`** — Server-only secret handling (`OPENAI_API_KEY` exclusively in Vercel env vars, never client-bundled), XSS-free rendering, responsible vulnerability reporting guide.
5. **`CODE_OF_CONDUCT.md`** — Clean Contributor Covenant summary.
6. **`CONTRIBUTING.md`** — How to open issues, submit PRs, and follow Evidence-First + zero-jargon UX standards.
7. **`LICENSE`** — MIT License (`Copyright (c) 2026 ProofLoop`).
8. **`.github/ISSUE_TEMPLATE/bug_report.md`** & **`.github/ISSUE_TEMPLATE/feature_request.md`** — Crisp GitHub issue templates with YAML frontmatter.
9. **`docs/HANDOFF.md`** — ≤ 20-line completion note with verification check confirming zero leaked secrets or internal hostnames (`pj-x99-pr9`, `/Volumes/`, `sk-proj-`).
