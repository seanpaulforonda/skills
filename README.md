# skills

A collection of reusable AI agent skills for coding, security auditing, and repository analysis. Compatible with Antigravity, Claude Code, Cursor, Codex, and other `SKILL.md` agents.

## Install

Using the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add seanpaulforonda/skills
```

Or install a specific skill:

```bash
npx skills add seanpaulforonda/skills --skill deadcode
npx skills add seanpaulforonda/skills --skill github-repo-explainer
```

## Available Skills

| Skill | Trigger / Use Case | Description |
| :--- | :--- | :--- |
| [`deadcode`](skills/deadcode/SKILL.md) | `/deadcode` | Universal dead code, unused logic, and redundancy auditor across any programming language. Scans for uncalled functions, unreachable branches, unused imports, duplicate rules, and abandoned commented-out code with a 4-phase evidence-first workflow. |
| [`github-repo-explainer`](skills/github-repo-explainer/SKILL.md) | Explain a GitHub repo or skill | Analyzes any GitHub repository, tool, or skill with direct, high-signal formatting, strict prompt-injection and destructive-script security guardrails, and an installation safety verdict (`SAFE`, `CAUTION`, `DANGEROUS`). |

## License

MIT License. Copyright (c) 2026 seanpaulforonda.
