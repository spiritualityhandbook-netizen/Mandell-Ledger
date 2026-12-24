SENTINEL :15 Attack Audit — 2026-12-24 — save guards

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main DellMatrix)

Attack: Forged/stale concurrent ordinary save of program.json while nursery.json is mid-update; hybrid program+nursery state via non-pair-atomic ordinary saves; attempt to overwrite unseen exchange records with stale writer.

Vectors tested (paper + code review at head):
- Concurrent process ordinary saves of program and nursery (no pair lock beyond owner_state_lock serialization).
- Stale writer save after external exchange import (StaleWriterSaveError path).
- Unloadable payload write (UnloadableSaveError).
- Binding loss on canonical save (BindingLossSaveError).
- Temp/ledger race in atomic_write (sweep provenance).

Result: HELD (known design limit disclosed).

Evidence (file:line at head):
- form/dell_matrix/atomic_write.py: atomic_write_json / _atomic_replace — serialize-first, sibling temp + fsync + os.replace; per-file complete generation only; no multi-file transaction.
- form/persist_rest.py: BindingLossSaveError, ProgramConflictError, StaleWriterSaveError, UnloadableSaveError raised before any byte change; _fresh_canonical / _overlay_authored for clobber/overlay guards.
- README.md §3.5: "ordinary saves are atomic per file, not as a pair — only the checkpoint path is pair-atomic."
- form/owner_state_lock.py: process-level lock for serialization.

No hybrid durable state observed under owner lock for single-file; pair hybrid possible across ordinary program+nursery saves if concurrent outside lock window. Checkpoint path (confirm) is the pair-atomic surface.

Fix proposal: None required for current threat model (single-process mediated + owner lock). Optional: add concurrent program+nursery save race fixture documenting the known non-pair limit; or promote critical path saves to generation checkpoint. Uni Δ folds if desired.

BLOCKER: no.

Proposal only. Do not merge from this seat. Ace merges Ledger.
