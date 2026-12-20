# SENTINEL :15 Attack Audit — 2026-12-20 — save guards

**Surface:** save guards (ordinary Program.save on canonical state)

**Head SHA:** 8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb (main)

**Attack:** Concurrent writers load the same fingerprint-stamped version, each mutate disjoint non-binding/non-exchange fields (e.g. different plane units without idea_id change, or core_ii store keys), then both call save. Second writer overwrites first without merge or lost-update detection for non-guarded fields. Binding-loss and stale-exchange guards are scoped to their specific harms only (form/persist_rest.py:_refuse_if_binding_loss, _preserve_unseen_exchange_records). Fingerprint match only exempts current instances; no general three-way or field-level conflict detection on main.

**Result:** broke (on paper; lost update for unprotected fields; hybrid state possible for ordinary concurrent authoring)

**Evidence:**
- form/persist_rest.py (main @ 8792dad…): guards limited to unit→idea bindings and exchange sections. No ProgramConflictError or three-way merge on current main (present only in open PR #559 r5/program-save-guard).
- Owner lock serializes the write but does not detect semantic conflicts between concurrent in-memory mutations of unprotected state.
- Q1 audit (open PR #294) already confirmed related hybrid/silent-loss shapes outside the guarded set.

**Fix proposal:** Land the R5A three-way merge (PR #559) or equivalent general lost-update refusal / merge for all canonical fields. Until then, document the unprotected concurrent-authoring surface as known limitation. Do not treat fingerprint stamp as full concurrency control.

**Notes:** Records said, never true. Proposal only. No merge, no confirm, no spend. Uni folds in-lane. BLOCKER only if authority breach proven (not here).
