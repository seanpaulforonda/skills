# skills

An actively growing collection of reusable AI agent skills for coding, security auditing, and repository analysis. Compatible with Antigravity, Claude Code, Cursor, Codex, and other `SKILL.md` agents. More skills will be added over time.

## Install

### Using the skills CLI (Recommended)

Install all skills using the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add seanpaulforonda/skills
```

Or install a specific skill:

```bash
npx skills add seanpaulforonda/skills --skill deadcode
npx skills add seanpaulforonda/skills --skill github-repo-explainer
```

### Manual Install

Clone this repository and copy any skill folder from `skills/` into your agent's local skills directory (for example, `~/.gemini/config/skills/`, `~/.claude/skills/`, or `.cursor/skills/`):

```bash
git clone https://github.com/seanpaulforonda/skills.git
```

## Available Skills

| Skill | Trigger | Use Case | Description |
| :--- | :--- | :--- | :--- |
| [`deadcode`](skills/deadcode/SKILL.md) | `/deadcode` | Codebase cleanup | Scans any language for uncalled functions, unreachable logic, unused imports, and dead code. |
| [`github-repo-explainer`](skills/github-repo-explainer/SKILL.md) | `/github-repo-explainer`<br>`<repo-url>` | Repo & skill audits | Explains GitHub repos with direct formatting, security checks, and a safety verdict (`SAFE`, `CAUTION`, `DANGEROUS`). |

## Repository Structure

```text
skills/
├── deadcode/
│   └── SKILL.md
└── github-repo-explainer/
    └── SKILL.md
```

Each skill lives in its own folder under `skills/<skill-name>/` with a `SKILL.md` entry file.

## Adding a New Skill

1. Create a new folder: `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`, `license`, `metadata.author`).
2. Keep instructions portable (no hardcoded local paths, secrets, or host-specific tool names).
3. Add a row to the **Available Skills** table and update the **Repository Structure** tree in this README.

## License

MIT License. Copyright (c) 2026 seanpaulforonda.
