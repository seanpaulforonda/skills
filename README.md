<img src="banner.webp" alt="Skills for AI-Assisted Designers and Developers" width="400" />

# Skills for AI-Assisted Designers and Developers

[![skills.sh](https://img.shields.io/badge/skills.sh-seanpaulforonda%2Fskills-000000?style=flat-square)](https://skills.sh/seanpaulforonda/skills)
![Antigravity](https://img.shields.io/badge/Antigravity-111827?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-10A37F?style=flat-square)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-4285F4?style=flat-square)

Reusable AI agent skills I build for my own work across coding, design, motion, and everyday workflows. They are plain Markdown files that work with any agent supporting `SKILL.md`, and I add new ones here whenever I build something worth sharing.

## Installation

Install all skills with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills@latest add seanpaulforonda/skills
```

Or pick a single skill:

```bash
npx skills@latest add seanpaulforonda/skills --skill deadcode
npx skills@latest add seanpaulforonda/skills --skill github-repo-explainer
npx skills@latest add seanpaulforonda/skills --skill production-readiness
npx skills@latest add seanpaulforonda/skills --skill ui-ux-principles-and-standards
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

## Why These Skills Exist

AI agents are fast, yet they repeat the same small mistakes unless you give them clear rules. They leave behind dead code, skim past security risks, pick generic design defaults, or guess when they should verify.

Each skill in this repo captures a repeatable workflow I want my agent to follow every time. They are small, editable Markdown files you can drop into any project, tweak to fit your own taste, and mix across coding, design, motion, or whatever you are building next.

## Reference

- [`deadcode`](./skills/deadcode/SKILL.md): Scans any language for uncalled functions, unreachable logic, unused imports, duplicate rules, and commented out code, then verifies the build after cleanup.
- [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md): Explains a GitHub repo or skill in short, direct sections with prompt injection and script safety checks.
- [`production-readiness`](./skills/production-readiness/SKILL.md): Runs a read only pre launch audit across SEO, security, forms, links, and code quality for web projects, backed by file level proof and a separate list for hosting checks.
- [`ui-ux-principles-and-standards`](./skills/ui-ux-principles-and-standards/SKILL.md): Applies UX laws, functional UI feedback standards, and performance safe motion rules when building or reviewing web and app interfaces.

## License

MIT License. Copyright (c) 2026 seanpaulforonda.
