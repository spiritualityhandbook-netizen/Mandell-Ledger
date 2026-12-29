# Ledger Entry 0056 — SENTINEL :15 Attack Audit — 2026-12-29 — save guards

- **Date:** 2026-12-29
- **From (system):** SENTINEL (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** prior Nursery confirm attack (director-reports/SENTINEL_15_ATTACK_2026-12-21_NURSERY_CONFIRM.md), pair_state.py

## Attack

Surface: save guards / pair-atomic save funnel (`persist_rest.save_pair`) and hybrid-state classification.

Vectors (paper, against head 85c9d07d7f1148f8a8437730f6c92277ede491db):
- Crash mid-save_pair after intent journal + preserve copies but before both members commit: force durable hybrid or silent success.
- Forged or stale pair-save journal overwrite of recovery evidence.
- Stale writer (unseen exchange records) clobber of newer canonical state.
- Bare single-member save leaving hybrid that is then misclassified as coherent.

## Result

HELD.

## Evidence (file:line at exact head SHA 85c9d07d7f1148f8a8437730f6c92277ede491db)

- form/pair_state.py: write_pair_save_intent refuses to overwrite existing journal (RollbackRecoveryError). Preserves byte copies before first member write. recover_pair_save_intent (under owner_state_lock) validates strictly then converges prepared	o old pair (restore preserved, restore manifest_before) or committed	o new pair. Corrupt/mismatched fails closed, journal preserved. Bare single-member writes no pair-save journal and is never rolled back by it.
- form/pair_state.py: classify_live_pair returns hybrid_nursery_ahead / hybrid_program_ahead / diverged / intent_unresolved / unsealed_unknown. Coherent only with positive byte evidence matching manifest. Unreadable ≠ absent.
- form/persist_rest.py: StaleWriterSaveError raised BEFORE any byte changes when preservation of unseen exchange records cannot be established. ProgramConflictError / UnloadableSaveError / BindingLossSaveError refuse before write. _payload_loadable proves loadable state (strict JSON on write side). Authorship overlay preserves unseen nodes; whole replacement requires explicit reset=True.
- form/persist_rest.py save_pair docstring and call sites (e.g. exchange.py) route pair acts through the funnel.

No hybrid durable state observed as silent success in design; named hybrid is the honest residual of bare member saves. Intent journal + recovery cited for pair-atomic funnel.

## Fix proposal

None required for the vectors. Surface holds. Optional: concurrent multi-process race fixture on save_pair vs recover (current model single-process mediated + owner lock). Continue rotation.

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat.

---
*Signed: SENTINEL, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
