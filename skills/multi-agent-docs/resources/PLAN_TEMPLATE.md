# PLAN-NNNN — <Plan Title>

- ID: `PLAN-NNNN`
- Status: `Proposed` | `In Progress` | `Done` | `Superseded`
- Date: YYYY-MM-DD
- Updated: YYYY-MM-DD
- Baseline Revision: `<git-sha>` (`<branch>`)
- Depends On: `<e.g., PLAN-0001 (Stage 0) or —>`
- PR / Issue: —
- Shared Hotspots: `<list shared files like schema/migrations/routes/package.json, or "None">`
- Reference Docs:
  - `docs/PRD.md`
  - `docs/adr/0001-...md`
  - `AGENTS.md`

## Progress Summary

- [ ] **Stage 0** — <Foundation / prerequisites>
- [ ] **Stage 1** — <Core implementation step 1>
- [ ] **Stage 2** — <Core implementation step 2>
- [ ] **Stage 3** — <Integration, tests & cleanup>

---

## 1. Goal & Constraints

State the goal of this plan clearly.

**Mandatory invariants at every stage:**
- <Invariant 1 — e.g., API contract or security boundary that must never break>
- <Invariant 2 — e.g., test suite must pass at the end of every stage>
- <Invariant 3 — e.g., multi-tenant scoping / architectural rule from ADR>

---

## 2. Baseline (Current State)

| File / Component | Current State / Main Issues |
| :--- | :--- |
| `<path/to/file>` | <Summary of current state, limitations, or empirical facts> |

**Affected external callers / files owned:**
- `<path/to/caller-or-owned-file>`

---

## 3. Target Structure & Key Design Decisions

```text
<target folder/file tree or architecture flow>
```

**Key design decisions:**
1. ...
2. ...

---

## 4. Phased Execution Plan

### Stage 0 — <Stage Title>
**Target:** <Concrete outcome of Stage 0>

1. <Concrete step 1>
2. <Concrete step 2>
3. **Verification:** `<exact command(s) and expected result>`

---

### Stage 1 — <Stage Title>
**Target:** <Concrete outcome of Stage 1>

1. <Concrete step 1>
2. <Concrete step 2>
3. **Verification:** `<exact command(s) and expected result>`

---

## 5. PR Priority Order (If Executed Incrementally)

1. **PR 0:** Stage 0 (...)
2. **PR 1:** Stage 1 (...)

---

## 6. Handoff Notes *(Complete when Done)*

- **Completed Date:** YYYY-MM-DD
- **Key Artifacts Created / Modified:** ...
- **Final Verification Results:** ...
- **Notes / Follow-ups for Next Plan:** ...

---

## 7. Change History

| Date | Change | Reason |
| :--- | :--- | :--- |
| YYYY-MM-DD | Initial proposal `PLAN-NNNN` | <Why this plan was created> |
