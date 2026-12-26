SENTINEL :15 Attack Audit — 2026-12-26 — save guards

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main DellMatrix)

Attack: Forged authority / stale writes / hybrid state / silent success on save guards.

Vectors tested (paper):
- Stale writer attempting overwrite of unseen exchange records.
- Fresh unstamped instance clobber of canonical state.
- Unloadable payload write.
- Binding loss on unit->Idea.

Result: HELD.

Evidence (file:line at head):
- form/persist_rest.py: StaleWriterSaveError, ProgramConflictError, UnloadableSaveError, BindingLossSaveError classes raise before any byte changes; _validate_before_write, _fresh_canonical, _overlay_authored enforce preservation and refusal.

No hybrid durable state observed in design from the guard classes.

Fix proposal: None. Surface holds against the vectors on paper. Continue rotation. Optional: concurrent multi-process race fixture if residual UNKNOWN.

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat.
