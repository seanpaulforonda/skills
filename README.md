<img src="banner.png" alt="Skills for AI Assisted Designers and Developers" width="400" />

# Skills for AI Assisted Designers and Developers

[![skills.sh](https://img.shields.io/badge/skills.sh-seanpaulforonda%2Fskills-000000?style=flat-square)](https://skills.sh/seanpaulforonda/skills)
![Antigravity](https://img.shields.io/badge/Antigravity-111827?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-10A37F?style=flat-square)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-4285F4?style=flat-square)

I built these skills because coding agents move fast, yet they keep missing the same practical details: leftover dead code, missing SEO and security checks, submit buttons that allow double clicks, small mobile tap targets, and missing empty or error states.

Every skill here is a plain Markdown file (`SKILL.md`) you can add to your project so your agent audits, builds, or applies these rules on whatever you are working on. Browse the full docs catalog at [skillsforagents.pages.dev](https://skillsforagents.pages.dev).

## Why these skills?

Most agent skills give vague advice or lock you into one framework. These skills stay practical and clear:

* **Works on any stack:** Runs on React, Next.js, Vue, plain HTML and CSS, PHP, and Python without locking you into one framework.
* **Clear rules with proof:** Every check names exact limits, what can break, and the exact file and line number to inspect.
* **Plain Markdown files:** No build tools or extra packages needed. Drop a skill folder into your agent directory and start using it across Antigravity, Claude Code, Cursor, OpenAI Codex, and Gemini CLI.

## Skills included

| Skill | Mode | When to use it |
| :--- | :--- | :--- |
| [`ui-ux-principles-and-standards`](./skills/ui-ux-principles-and-standards/SKILL.md) | Build + Review | While building or reviewing any component, form, modal, or page. |
| [`frontend-optimization`](./skills/frontend-optimization/SKILL.md) | Build + Review | When optimizing images, videos, fonts, scroll effects, responsive CSS, WebGL/3D, caching, or forms. |
| [`backend-best-practices`](./skills/backend-best-practices/SKILL.md) | Build + Review | When building or auditing APIs, auth, Postgres RLS, private storage, or payment webhooks. |
| [`deadcode`](./skills/deadcode/SKILL.md) | Audit | When cleaning up unused code in any language or framework. |
| [`production-readiness`](./skills/production-readiness/SKILL.md) | Audit | Before launching a website or web app. |
| [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md) | Explain | Before cloning or installing an unfamiliar GitHub repo or skill. |

## Installation

Install all skills with the official [skills CLI](https://github.com/vercel-labs/skills) (add `-g` to install globally for your user profile):

```bash
npx skills add seanpaulforonda/skills
```

Install for a specific AI agent:

```bash
# Claude Code (.claude/skills/ or ~/.claude/skills/)
npx skills add seanpaulforonda/skills -a claude-code

# OpenAI Codex (.agents/skills/ or ~/.agents/skills/)
npx skills add seanpaulforonda/skills -a codex

# Cursor (.agents/skills/ or ~/.cursor/skills/)
npx skills add seanpaulforonda/skills -a cursor

# Antigravity (.agents/skills/ or ~/.gemini/config/skills/)
npx skills add seanpaulforonda/skills -a antigravity
```

### Gemini CLI

Install directly with the built in Gemini CLI skills command:

```bash
gemini skills install https://github.com/seanpaulforonda/skills.git --path skills
```

### Install a single skill

```bash
npx skills add seanpaulforonda/skills --skill ui-ux-principles-and-standards
npx skills add seanpaulforonda/skills --skill frontend-optimization
npx skills add seanpaulforonda/skills --skill backend-best-practices
npx skills add seanpaulforonda/skills --skill deadcode
npx skills add seanpaulforonda/skills --skill production-readiness
npx skills add seanpaulforonda/skills --skill github-repo-explainer
```

### Manual install

Clone the repo and copy any folder from `skills/` into your agent's local skills folder (such as `~/.gemini/config/skills/`, `~/.gemini/skills/`, `~/.claude/skills/`, `~/.cursor/skills/`, or `~/.agents/skills/`):

```bash
git clone https://github.com/seanpaulforonda/skills.git
```

## Example prompts

Once installed, run a skill by typing a plain sentence in your agent chat:

* **Launch audit:** `"Run /production-readiness to audit this repo before I deploy."`
* **Build UI:** `"Use /ui-ux-principles-and-standards to build a checkout modal with inline validation."`
* **Optimize frontend:** `"Use /frontend-optimization on my images, fonts, forms, and responsive layout."`
* **Harden backend:** `"Review my API routes and payment handlers with /backend-best-practices."`
* **Cleanup:** `"/deadcode scan src/ and show me what can be removed safely."`
* **Inspect a repo:** `"Check github.com/owner/repo with /github-repo-explainer before I install it."`

## Reference

* [`ui-ux-principles-and-standards`](./skills/ui-ux-principles-and-standards/SKILL.md): Applies practical UX laws, all 5 UI states, button locks against double clicks, and GPU safe motion when building or reviewing screens. Adapts rules to your interface type and returns file and line cited findings in read only review mode.
* [`frontend-optimization`](./skills/frontend-optimization/SKILL.md): Optimizes responsive images, video delivery, `.woff2` fonts, scroll performance, WebGL lifecycles, HTTP caching, and form handling. Adapts rules to your frontend type and reports exact files and measurements in read only review mode.
* [`backend-best-practices`](./skills/backend-best-practices/SKILL.md): Checks API auth, resource ownership, input validation, Postgres row level security, private file storage, and payment webhooks. Detects your backend stack first so it skips unused checks and flags real security or billing risks with file and line proof.
* [`deadcode`](./skills/deadcode/SKILL.md): Scans any language for uncalled functions, unreachable code, unused imports, duplicate rules, and leftover commented blocks. Presents a read only report with line numbers and risk levels first, then runs build or syntax checks after approved cleanup.
* [`production-readiness`](./skills/production-readiness/SKILL.md): Runs a read only pre launch audit covering SEO metadata, security headers, exposed secrets, forms, 404 pages, and broken links. Groups findings by launch priority with exact file proof and lists separate hosting checks to verify outside the codebase.
* [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md): Reads any GitHub repository or skill file in short, plain sections so you understand what it does and how to run it fast. Audits for prompt injection, destructive scripts, and exposed secrets before giving a SAFE, CAUTION, or DANGEROUS verdict.

## Contributing

These are living files I update as I build. If you spot a missing check or want to suggest an improvement, open an issue or pull request.

## License

MIT License. Copyright (c) 2026 [Sean Paul Foronda](https://github.com/seanpaulforonda).
