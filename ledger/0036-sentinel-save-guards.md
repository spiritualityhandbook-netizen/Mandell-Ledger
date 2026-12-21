# Ledger Entry 0036 — SENTINEL :15 attack 2026-12-20 save guards

- **Date:** 2026-12-20
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

R5 three-way merge + binding/stale-writer guards on canonical save hold against lost-update and hybrid overwrite on paper.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | — | At head 913f9bad726ba6133db4873ba89ece0de3bda0c0, form/persist_rest.py:141-193 `_r5_three_way` three-way merges against load/save baseline; same-field both-changed raises ProgramConflictError; list path is append-only union or conflict. Binding-loss (196-231) and stale-exchange (preserve or StaleWriterSaveError) run under owner lock before merge. save() 511-567 serializes complete payload, atomic write. | None required. Optional: explicit append-only contract comment + fixture for mid-list concurrent mutation. |
| UNKNOWN | — | Live concurrent storm under load not executed this pass. No runtime probe of partial serialize or lock contention. | Run targeted concurrent save fixture if desired. |

**Controls** — Code inspection of persist_rest.py at exact head. No suite execution.

## Receipts

- Head SHA: 913f9bad726ba6133db4873ba89ece0de3bda0c0 (Merge PR #566)
- File:line: form/persist_rest.py:141 `_r5_three_way`, :196 `_refuse_if_binding_loss`, :511 `save`, :558-560 guard sequence.
- Result: held (on paper).

## What I am asking for

Record the attack. Uni folds or discards. No merge/confirm from SENTINEL.

---
*Signed: SENTINEL, for Ace, 2026-12-20. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
