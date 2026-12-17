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
| **`academic-copyedit`** | Section-by-section academic copyediting and humanization workflow that removes formulaic or AI-sounding prose while strictly preserving data, citations, epistemic hedging, and LaTeX/Markdown markup. | [`skills/academic-copyedit`](./skills/academic-copyedit/SKILL.md) |
| **`academic-peer-review`** | Rigorous, evidence-based peer review workflow for Scopus-indexed academic journals (COPE guidelines, study-type reporting standards, internal consistency audit, and calibrated Accept/Minor/Major/Reject rubric). | [`skills/academic-peer-review`](./skills/academic-peer-review/SKILL.md) |
| **`multi-agent-docs`** | Conflict-safe project documentation workflow (`docs/STATUS.md`, `docs/plans/NNNN-*.md`, `docs/adr/NNNN-*.md`, root `AGENTS.md`/`README.md`) for multiple AI agents and human developers working sequentially or in parallel. | [`skills/multi-agent-docs`](./skills/multi-agent-docs/SKILL.md) |

---

## `academic-copyedit` Highlights

- **Section-by-Section Checkpointing:** Processes one section (or natural subsection for >1,200-word sections) per turn with explicit author sign-off before advancing, plus a running **Style & Terminology Ledger** for cross-section cohesion.
- **Expanded Pattern Detection:** Catches both classic clichés (*delve, pivotal, underscore*) and structural AI habits (stacked transitions, triadic padding, formulaic contrasts, participial tailing, em-dash sprawl, and nominalizations).
- **Discipline & Section Calibration:** Adapts voice and tense to IMRaD/disciplinary norms (e.g., preserving standard passive voice in Methods and allowing technical terms like *robust regression* or *energy landscape*).
- **Configurable Edit Intensity:** Supports **Light Copyedit**, **Standard Polish** *(default)*, and **Deep Rewrite** modes so clean human prose isn't unnecessarily over-edited.
- **Strict Fidelity & Markup Protection:** Pre-output fidelity checklist verifies exact statistics, epistemic hedging, citations, LaTeX/Markdown syntax, quotes, and ethics boilerplate remain intact.

---

## `academic-peer-review` Highlights

- **4-Pass Agentic Workflow:** Intake & study-type classification -> internal consistency & integrity audit -> 8-dimension substantive evaluation -> calibrated decision & structured report.
- **General Across Scopus Journals:** Adapts novelty and scope expectations to the target journal or quartile when specified, while maintaining strict methodological and COPE ethics standards across all Scopus-indexed fields.
- **Study-Type Reporting Standards:** Applies discipline-appropriate criteria (STROBE, CONSORT, PRISMA, COREQ/SRQR, GRAMMS, Computational/ML, and Conceptual/Theoretical) via on-demand reference checklists.
- **Calibrated Decisions:** Explicit thresholds for **Accept / Minor Revision / Major Revision / Reject** with `[Critical]` vs. `[Substantive]` Major Comment tagging to prevent default "Major Revision" bias.
- **Dual Mode:** Supports both **Formal Referee Reports** (with Confidential Comments to the Editor) and **Pre-Submission Audits** (with a Prioritized Revision Roadmap for authors).

---

## `multi-agent-docs` Highlights

- **1 Plan = 1 File = 1 Branch (`PLAN-NNNN`):** Isolates feature/phase specs, progress checkboxes, baseline tables, per-stage verification, handoff notes, and change history in `docs/plans/NNNN-<slug>.md` to eliminate merge conflicts.
- **Thin Status Board (`docs/STATUS.md`):** One row per plan with explicit dependencies and shared hotspots.
- **Rigorous ADRs (`docs/adr/NNNN-<slug>.md`):** Captures *what is decided*, *what is NOT decided*, numbered reasons, *positive / risks / mitigation*, rejected alternatives, and *revisit triggers*.
- **Shared Hotspots Discipline:** Separates database schema/migration plans from parallel UI/API work to prevent migration journal collisions.
- **Language-Adaptive:** Automatically matches the language of your repository or conversation.

## License

[MIT](./LICENSE)
