## Multi-Agent & Multi-Developer Coordination

This repository is structured for safe parallel and sequential work across human developers and AI agents:

1. **1 Plan = 1 File = 1 Branch / PR (`PLAN-NNNN`):**
   - Author each feature, refactor, or phase in its own file at `docs/plans/NNNN-<slug>.md` using `docs/plans/_TEMPLATE.md` (with `Progress Summary`, `Baseline`, `Target Structure`, staged execution with per-stage verification, `Handoff Notes`, and `Change History`).
   - Record handoff notes at the bottom of that plan file (do not accumulate a single global handoff log).
2. **Thin Status Board (`docs/STATUS.md`):**
   - Check `docs/STATUS.md` before starting work to verify all `Depends On` plans/stages are `Done` and avoid duplicate effort.
   - Keep `docs/STATUS.md` concise (1 row per plan).
3. **Shared Hotspots Rule:**
   - Isolate database schema and migration changes into a prerequisite plan merged to `main` before parallel UI/API plans branch off, preventing migration ordering/journal conflicts.
   - Explicitly declare any edits to shared files (route registries, dependency manifests, config files) under `Shared Hotspots`.
4. **Architecture Decision Records (`docs/adr/`):**
   - Record hard-to-reverse architectural, security, or deployment decisions in `docs/adr/NNNN-<slug>.md` using `docs/adr/_TEMPLATE.md` so future contributors understand the "why" and preserve invariants.
