# Agent Skills

A curated collection of reusable [Agent Skills](https://skills.sh) designed to work across AI coding agents (Antigravity, Claude Code, Codex, Cursor, Gemini CLI, and other `SKILL.md`-compatible tools).

## Quick Install

Install a specific skill:

```bash
npx skills add psykomo/agent-skills --skill multi-agent-docs
```

Or install all skills in this repository:

```bash
npx skills add psykomo/agent-skills
```

## Available Skills

| Skill | Description | Path |
| :--- | :--- | :--- |
| **`multi-agent-docs`** | Conflict-safe project documentation workflow (`docs/STATUS.md`, `docs/plans/NNNN-*.md`, `docs/adr/NNNN-*.md`, root `AGENTS.md`/`README.md`) for multiple AI agents and human developers working sequentially or in parallel. | [`skills/multi-agent-docs`](./skills/multi-agent-docs/SKILL.md) |

---

## `multi-agent-docs` Highlights

- **1 Plan = 1 File = 1 Branch (`PLAN-NNNN`):** Isolates feature/phase specs, progress checkboxes, baseline tables, per-stage verification, handoff notes, and change history in `docs/plans/NNNN-<slug>.md` to eliminate merge conflicts.
- **Thin Status Board (`docs/STATUS.md`):** One row per plan with explicit dependencies and shared hotspots.
- **Rigorous ADRs (`docs/adr/NNNN-<slug>.md`):** Captures *what is decided*, *what is NOT decided*, numbered reasons, *positive / risks / mitigation*, rejected alternatives, and *revisit triggers*.
- **Shared Hotspots Discipline:** Separates database schema/migration plans from parallel UI/API work to prevent migration journal collisions.
- **Language-Adaptive:** Automatically matches the language of your repository or conversation.

## License

[MIT](./LICENSE)
