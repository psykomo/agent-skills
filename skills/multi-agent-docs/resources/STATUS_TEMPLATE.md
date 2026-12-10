# STATUS.md — Project Plan Status Board

> Keep this file thin (1 row per plan) to minimize merge conflicts. Put detailed specs, progress checkboxes, baseline tables, and handoff notes inside each `docs/plans/NNNN-<slug>.md`.

| ID | Plan | Status | Depends On | Owner / Branch | Shared Hotspots |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PLAN-0001` | [Plan 0001 Title](./plans/0001-slug.md) | `Proposed` | — | *(unclaimed)* | — |

---

## How to Pick Up Work

1. Pick a `Proposed` item whose `Depends On` entries are all `Done` (or whose required prerequisite stage is complete).
2. Create `docs/plans/NNNN-<slug>.md` from [docs/plans/_TEMPLATE.md](./plans/_TEMPLATE.md) on a new branch (`feat/NNNN-<slug>`).
3. Update its status row here to `In Progress` (or upon PR merge).
4. When verified, check off all stages and fill in **Handoff Notes** inside the plan file, then mark it `Done` here.
