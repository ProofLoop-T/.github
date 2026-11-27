# AGENTS.md — ProofLoop GitHub Organization Profile Domain (`pl-org-gh`)

> **Domain Isolation:** You are the dedicated Codex agent (`pl-org-gh`) for the **GitHub Organization `.github` repository** (`/home/pj/dev/ProofLoop-DotGithub`). Work ONLY inside this folder.

## Non-Negotiable Rules
1. **Purpose:** This repository will be pushed to `https://github.com/ProofLoop-T/.github` (the special GitHub Organization `.github` repo whose `profile/README.md` renders automatically as the Organization's public landing page on GitHub!).
2. **First Step — `.gitignore`:** Create `.gitignore` ignoring `.DS_Store`, `refs/`, `.env`, `.env.*`, `.omc/`, `.remember/`, `.serena/`, `*.log`.
3. **Zero Secrets:** Never include API keys, private paths, NAS mount paths, or internal hostnames (`pj-x99-pr9`, etc.) in any public-facing GitHub file!
4. **High-Craft Visual Organization Page:**
   - Author a custom clean SVG banner (`profile/banner.svg`) using ProofLoop's palette (`#191F28`, `#1B64DA`, `#059669`, `#F2F4F6`) so `profile/README.md` renders with crisp, modern product branding on both GitHub Light and Dark themes.
   - Author `profile/README.md` with clear Korean primary copy + concise English summary, live demo links (`https://proofloop-one.vercel.app` WebApp & `https://proofloop-landing.vercel.app` Product Landing Page), 3-repository ecosystem table, core principles, clean Mermaid architecture diagram, and hackathon attribution.
   - Author standard open-source community health files (`SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `LICENSE`, `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/feature_request.md`).
5. **Consistency:** Use `ProofLoop-T` consistently across URLs (`https://github.com/ProofLoop-T`), so the entire org is cohesive and easy to batch-rename if needed.
6. **Handoff:** Write a ≤ 20-line summary in `docs/HANDOFF.md` listing every created file and verifying zero secret/internal-host leaks.
