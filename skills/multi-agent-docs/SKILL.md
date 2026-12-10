---
name: multi-agent-docs
description: >-
  Set up, maintain, and hand off conflict-safe project documentation designed for
  multiple AI agents and human programmers working sequentially or in parallel.
  Use when bootstrapping a repo's docs structure (`docs/STATUS.md`, `docs/plans/`,
  `docs/adr/`, root `AGENTS.md`/`README.md`), starting a new feature/phase plan
  (`PLAN-NNNN`), writing handoff notes on completion, or recording an
  Architecture Decision Record (ADR).
---

# Multi-Agent & Multi-Developer Documentation Workflow

Keep documentation rigorous, isolated per task, and safe against merge conflicts
when multiple AI agents or human programmers work on the same repository.

## Language Rule

- Automatically match the language of the repository's existing documentation or
  the user's conversation (e.g., Indonesian if the repo/user uses Indonesian,
  English otherwise).
- Translate headings and placeholders from the templates in `./resources/` into
  the target language when generating files.

## Core Layout

```text
<repo-root>/
├── README.md                    # Stays at root (standard repo landing page)
├── AGENTS.md                    # Stays at root (auto-discovered by AI agents)
└── docs/
    ├── PRD.md                   # Product requirements / vision (optional)
    ├── STATUS.md                # Thin 1-row-per-plan index table
    ├── plans/
    │   ├── _TEMPLATE.md         # Standard PLAN-NNNN template
    │   └── 0001-<slug>.md       # 1 plan = 1 file = 1 branch + progress & handoff
    └── adr/
        ├── _TEMPLATE.md         # Standard Architecture Decision Record template
        └── 0001-<slug>.md       # Permanent architectural decisions ("Why")
```

---

## Workflow 1: Bootstrap Documentation Structure

Use when initializing a new project or reorganizing scattered markdown files.

1. Create `docs/plans/` and `docs/adr/`.
2. Move product/plan docs (e.g., `PRD.md`, `PLAN.md`) into `docs/` (`docs/PRD.md`,
   `docs/plans/0001-<slug>.md`). Keep `README.md` and `AGENTS.md` at the repo root.
   - If a monolithic `HANDOFF.md` exists, migrate its completed-phase details into
     the corresponding `docs/plans/NNNN-*.md` under `## Handoff Notes` and remove
     the redundant global `HANDOFF.md`.
3. Create `docs/STATUS.md` from [STATUS_TEMPLATE.md](./resources/STATUS_TEMPLATE.md).
4. Create `docs/plans/_TEMPLATE.md` from [PLAN_TEMPLATE.md](./resources/PLAN_TEMPLATE.md).
5. Create `docs/adr/_TEMPLATE.md` from [ADR_TEMPLATE.md](./resources/ADR_TEMPLATE.md).
6. Add or update the coordination section in root `AGENTS.md` using
   [AGENTS_COORD_SNIPPET.md](./resources/AGENTS_COORD_SNIPPET.md), tailoring the
   shared-hotspot filenames to the project's actual stack (e.g., Drizzle/Prisma/Alembic
   schema & migrations, route registry, `package.json` / `go.mod` / `pyproject.toml`).
7. Update links in `README.md`, `AGENTS.md`, and moved files so no relative links
   break.

---

## Workflow 2: Start a New Plan (`PLAN-NNNN`)

Use before beginning a new feature, refactor, or phase.

1. Read `docs/STATUS.md` to confirm:
   - No duplicate plan exists.
   - Every dependency listed in `Depends On` has status `Done` (or the required
     prerequisite stage is checked off).
2. Determine the next sequential 4-digit ID (`NNNN`, e.g. `0002`).
3. Create `docs/plans/NNNN-<slug>.md` from `docs/plans/_TEMPLATE.md` including:
   - **Header metadata:** `ID` (`PLAN-NNNN`), `Status` (`Proposed` | `In Progress` | `Done`),
     `Date`, `Updated`, `Baseline Revision` (git commit hash + branch if available),
     `Depends On` (down to stage granularity when relevant), `PR / Issue`,
     `Shared Hotspots`, and `Reference Docs` (ADRs, PRD, `AGENTS.md`).
   - **Progress Summary (`## Progress Summary`):** Stage-by-stage checkbox list
     (`Stage 0`, `Stage 1`, ...) right at the top for instant visibility.
   - **Goal & Invariants:** Clear scope + mandatory invariants that must hold at
     every stage.
   - **Baseline:** Concrete table of existing files/components, current gaps or
     empirical facts, and external callers affected.
   - **Target Structure:** Directory tree / architecture diagram and key design
     decisions.
   - **Phased Execution Plan:** Numbered stages (`Stage 0`, `Stage 1`, ...) where
     each stage has a clear **Target**, concrete numbered steps, and an explicit
     **Verification** check.
   - **PR Split Order** (when executed across multiple PRs) & **Change History**
     table (`Date | Change | Reason`).
4. **Shared Hotspot Rule:** If the plan modifies database schema/migrations (e.g.,
   `schema.ts` + `drizzle/`, `prisma/schema.prisma`, `alembic/`), isolate schema
   changes in a prerequisite plan or `Stage 0` merged to `main` *before* parallel
   UI/API plans branch off.
5. Add or update the single summary row in `docs/STATUS.md`.

---

## Workflow 3: Close & Hand Off a Plan

Use when a plan's implementation and verification checks are complete.

1. Run the project's verification suite (from `AGENTS.md` or the plan's checklist).
2. Check off every completed stage in `## Progress Summary`, fill in
   `## Handoff Notes` (completion date, key artifacts, exact verification pass/fail
   results, known issues/follow-ups), and append a final entry to
   `## Change History`.
3. Update the plan's header `Status` to `Done` and `Updated` date, and update its
   single row in `docs/STATUS.md` to `Done`.
4. If the plan introduced a hard-to-reverse architectural choice, also run
   **Workflow 4 (Record ADR)**.

---

## Workflow 4: Record an Architecture Decision (ADR)

Use **only** for decisions that are costly or risky to reverse (auth model,
multi-tenancy, database/ORM choice, deployment/packaging constraints, licensing,
security invariants, major library trade-offs). Do **not** create ADRs for minor
UI tweaks or routine CRUD.

1. Check existing files in `docs/adr/` to pick the next 4-digit ID (`NNNN`).
2. Create `docs/adr/NNNN-<slug>.md` from `docs/adr/_TEMPLATE.md` covering:
   - **Header:** `Status` (`Proposed` | `Accepted` | `Deprecated` | `Superseded by ADR XXXX`), `Date`, and `Baseline Revision` (`git-sha` + `branch`).
   - **Context:** Concrete constraints and the architectural question to resolve.
   - **Decision:** Clear bold decision statement, `### What is decided` (concrete rules/invariants), and `### What this decision is NOT` (to prevent misinterpretation).
   - **Reasons:** Numbered technical justifications.
   - **Consequences:** Explicitly split into `Positive`, `Negative / risks`, and `Mitigation`.
   - **Alternatives Rejected:** Concise reason each alternative was rejected.
   - **Revisit Triggers:** Objective conditions under which this ADR should be reconsidered.
   - **References:** Related plans, docs, and exact code paths.
3. Reference the ADR from `AGENTS.md` and relevant `PLAN-NNNN` files under
   `Reference Docs`.

---

## Validation Checklist

Before finishing any workflow:
- Verify `AGENTS.md` and `README.md` remain at the repository root.
- Verify every relative markdown link in `AGENTS.md`, `README.md`, `docs/STATUS.md`,
  and modified plan/ADR files points to an existing path.
- Confirm `docs/STATUS.md` stays thin (1 row per plan, no long prose handoffs).
