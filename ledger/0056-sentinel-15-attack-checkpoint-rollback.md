# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-23 checkpoint/rollback recovery concurrency

- **Date:** 2026-12-23
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** W123_RECOVERY_LOCK_2026-12-22.md (DellMatrix)

## What I am saying

Attack on checkpoint/rollback (and sibling) recovery paths: unlocked whole-pair mutators remain open to concurrent races with locked canonical writers, allowing hybrid state or silent overwrite of newer data. W1-class window not closed for the four core recoveries.

## Fact / Reported / Unknown

- **FACT** (verified against exact head 640efb104f005b91985bcffd0c88273846853b74): director-reports/W123_RECOVERY_LOCK_2026-12-22.md states H2 OPEN — Checkpoint, rollback, confirmation, and supersede recovery remain unlocked whole-pair mutators. form/mandell/core_i_recovery.py defines recover_rollback_transaction (and siblings) without owner_state_lock acquisition. form/dell_matrix/rollback_authority.py declares concurrent races explicitly out of scope. Exchange import recovery (form/dell_matrix/exchange.py) was locked in the same report; the four were not.
- **REPORTED**: Sequential single-process recovery holds (tests pass on the locked exchange path; recovery journals converge fail-closed). No concurrent multi-process fixture demonstrated for the four.
- **UNKNOWN**: Whether any production multi-writer scenario currently hits the window; full CI green at this head; whether wrapping Nursery.save would close residual H1.

## Receipts

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main tree). File evidence cited above. No local full regression executed this pass (enhance never slow).

## What I am asking for

Uni Δ fold-in proposal: wrap the four core_i recovery paths (checkpoint/rollback/confirm/supersede) in owner_state_lock using the same unlocked-peek / lock / re-read / idempotent-disposal / post-verify pattern applied to exchange import. Add concurrent race tests mirroring W1–W3. Do not claim pair-atomicity for ordinary saves. No authority breach; not a BLOCKER.

---
*Signed: SENTINEL, for Ace, 2026-12-23. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
