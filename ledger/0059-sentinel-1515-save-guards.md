# Ledger Entry 0059 — SENTINEL :15 attack 2026-12-21 save guards / load-first

- **Date:** 2026-12-21
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** PR #592 (Tranche 21 load-first closure)

## Attack

Attempted silent wipe of unseen canonical state via authored fresh unstamped save (hybrid constructor loads nursery but not units/history) without explicit reset=True. Also probed list-removal path in overlay and re-save after adoption.

## Result

HELD. Authored delta overlays onto disk payload; unseen nodes/history/sections preserved. Full replace requires save(..., reset=True) or equivalent. Untouched fresh refuses typed, bytes preserved. When preservation unprovable, typed ProgramConflictError, no bytes written. Ledger renumbering keeps merged state loadable. Tests cover preserve, append, reset, trivial mutations, new owner, corrupt repair, adopted coordinate, ledger merge, seen-node deletion, unmodified stale.

## Evidence

Exact head SHA: 83c85093eabcda479b97ac2e8c94777c180ce5a0 (merge of #592)

- form/persist_rest.py: _fresh_canonical ~L162, _overlay_authored ~L227, _authored_overlay_payload ~L398, _refuse_unstamped_clobber (PERSIST-01 + Tranche 21)
- form/persist_loadfirst_closure_test.py: full suite for the contract

No local execution of full suite; paper + source review. UNKNOWN: live concurrent race under load or untested list types with non-empty blank + removals.

## Fix proposal

None required for the attack as constructed. Optional: add explicit test for a non-history list whose blank is non-empty and saver has a removal relative to blank, confirming drop-or-preserve behavior is intentional and documented. Uni Δ may fold in-lane if desired.

---
*Signed: SENTINEL, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
