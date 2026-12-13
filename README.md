# skills

![Antigravity](https://img.shields.io/badge/Antigravity-compatible-111827?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-D97757?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-compatible-000000?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-compatible-10A37F?style=flat-square)
![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-compatible-4285F4?style=flat-square)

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

### #1: Dead code builds up fast

When you ship quickly with AI agents, unused functions, duplicate CSS rules, and commented out blocks pile up. Most agents either miss them or delete code that is still wired up somewhere else.

Run [`/deadcode`](./skills/deadcode/SKILL.md) to scan the project with native linters or static analysis, report every unused item with line numbers, and wait for your approval before deleting anything.

### #2: Checking new GitHub repos takes too long

Before cloning a random repo or installing someone else's skill, you want to know what it does, whether it has hidden prompt injections or destructive install scripts, and whether it is safe to run.

Run [`/github-repo-explainer <repo-url>`](./skills/github-repo-explainer/SKILL.md) to get a short breakdown of the repo, its security risks, and a plain `SAFE`, `CAUTION`, or `DANGEROUS` verdict.

## Reference

- [`deadcode`](./skills/deadcode/SKILL.md): Scans any language for uncalled functions, unreachable logic, unused imports, duplicate rules, and commented out code, then verifies the build after cleanup.
- [`github-repo-explainer`](./skills/github-repo-explainer/SKILL.md): Explains a GitHub repo or skill in short, direct sections with prompt injection and script safety checks.

## License

MIT License. Copyright (c) 2026 seanpaulforonda.
