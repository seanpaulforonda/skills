<img src="banner.png" alt="Skills for AI-Assisted Designers and Developers" width="400" />

# Skills for AI-Assisted Designers and Developers

[![skills.sh](https://img.shields.io/badge/skills.sh-seanpaulforonda%2Fskills-000000?style=flat-square)](https://skills.sh/seanpaulforonda/skills)
![Antigravity](https://img.shields.io/badge/Antigravity-111827?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-10A37F?style=flat-square)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-4285F4?style=flat-square)

I built these skills because AI agents move fast, yet they keep forgetting the same practical details: leftover dead code, missing SEO and security checks, unlocked submit buttons, tiny mobile tap targets, and missing empty or error states.

Every skill here is a plain Markdown file (`SKILL.md`) you can drop into your project so your agent audits, builds, or applies those standards automatically on whatever you are working on.

## Why these skills?

Most AI agent skills either dump generic advice ("write clean code") or lock you into a specific framework. These skills are different:

* **Stack-agnostic**: Works across React, Next.js, Vue, plain HTML/CSS/JS, PHP, Python, and other stacks without requiring a specific library.
* **Concrete and verifiable**: Every check names exact thresholds, failure modes, and proof requirements (such as file paths, line numbers, and build checks) instead of vague best practices.
* **Lightweight plain Markdown**: Zero build steps, zero extra dependencies, and portable across Antigravity, Claude Code, Cursor, Codex, and Gemini CLI.

## Skills included

| Skill | Mode | When to use it |
| :--- | :--- | :--- |
| [`production-readiness`](./skills/production-readiness/SKILL.md) | Audit | Before launching a website or web app. |
| [`ui-ux-principles-and-standards`](./skills/ui-ux-principles-and-standards/SKILL.md) | Build&nbsp;+&nbsp;Review | While building or reviewing any component, page, or app. |
| [`frontend-optimization`](./skills/frontend-optimization/SKILL.md) | Build&nbsp;+&nbsp;Review | When optimizing assets, fonts, responsive CSS, 3D gating, forms, or client state. |
| [`backend-best-practices`](./skills/backend-best-practices/SKILL.md) | Build&nbsp;+&nbsp;Review | When building or auditing APIs, auth, Postgres/RLS, storage, or payment flows. |
| [`deadcode`](./skills/deadcode/SKILL.md) | Audit | When cleaning up dead code in any language or framework. |
| [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md) | Explain | Before installing or studying an unfamiliar GitHub repo or skill. |

## Installation

Install all skills with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills@latest add seanpaulforonda/skills
```

Or install a single skill:

```bash
npx skills@latest add seanpaulforonda/skills --skill production-readiness
npx skills@latest add seanpaulforonda/skills --skill ui-ux-principles-and-standards
npx skills@latest add seanpaulforonda/skills --skill frontend-optimization
npx skills@latest add seanpaulforonda/skills --skill backend-best-practices
npx skills@latest add seanpaulforonda/skills --skill deadcode
npx skills@latest add seanpaulforonda/skills --skill github-repo-explainer
```

### Gemini CLI

```bash
gemini skills install https://github.com/seanpaulforonda/skills.git --path skills
```

### Manual install

Clone the repo and copy any folder from `skills/` into your agent's local skills directory (such as `~/.gemini/config/skills/`, `~/.claude/skills/`, or `.cursor/skills/`):

```bash
git clone https://github.com/seanpaulforonda/skills.git
```

## Example prompts

Once installed, trigger a skill directly in your agent chat:

* **Launch audit:** `"Run production-readiness on this repo before I deploy."`
* **Build UI:** `"Use ui-ux-principles-and-standards to build a checkout modal."`
* **Review UI:** `"Review my pricing page using ui-ux-principles-and-standards."`
* **Optimize frontend:** `"Use frontend-optimization to check my images, fonts, forms, and responsive layout."`
* **Harden backend:** `"Review my API routes and payment handlers with backend-best-practices."`
* **Cleanup:** `"Run /deadcode on src/ and show me what can be removed safely."`
* **Inspect a repo:** `"Explain https://github.com/owner/repo with github-repo-explainer."`

## Reference

* [`production-readiness`](./skills/production-readiness/SKILL.md) — Audits your website or web app before launch across SEO, security, forms, links, and code quality with file level proof and a separate list for hosting checks.
* [`ui-ux-principles-and-standards`](./skills/ui-ux-principles-and-standards/SKILL.md) — Applies UX laws, the 5 UI states, button locks, accessibility, concentric border radius, and GPU safe motion when building or reviewing interfaces.
* [`frontend-optimization`](./skills/frontend-optimization/SKILL.md) — Optimizes browser performance, responsive CSS (`clamp()` and breakpoints), `.woff2`/`.webp`/`.svg` assets, 3D gating below `1100px`, forms, mobile uploads, caching, and UTC/local timestamps.
* [`backend-best-practices`](./skills/backend-best-practices/SKILL.md) — Enforces backend security, ownership checks, RLS, database normalization, pooling, private storage, safe account deletion, payment idempotency, and webhook recovery.
* [`deadcode`](./skills/deadcode/SKILL.md) — Scans any language for uncalled functions, unreachable logic, unused imports, duplicate rules, and commented out code, then verifies the build after cleanup.
* [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md) — Breaks down any GitHub repo or skill in short, direct sections with prompt injection and script safety checks.

## Contributing

These are living files I update as I build. If you spot a missing check or want to suggest an improvement, open an issue or pull request.

## License

MIT License. Copyright (c) 2026 [Sean Paul Foronda](https://github.com/seanpaulforonda).
