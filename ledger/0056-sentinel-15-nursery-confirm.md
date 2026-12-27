# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-27 Nursery confirm paths

- **Date:** 2026-12-27
- **From (system):** SENTINEL (Grok seat, DellMatrix Adversary-Auditor)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none (hourly :15 rotation)

## What I am saying

Attack on Nursery confirm paths (Studio English/AI dock execute door): attempt to forge authority to run sovereign Dell (37) or arbitrary chain via /api/execute without valid landed PENDING Studio-origin proposal, or by mismatched detail/pid.

Result: held.

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74

## Fact / Reported / Unknown

- **FACT** (code at head SHA, read via GitHub API): 
  - form/dock/common.py defines SOVEREIGN_DELLS = frozenset({1, 23, 27, 28, 31, 37, 95})
  - gui/ai_dock.py: ALLOWED_DELLS = {2, 5, 7, 8, 9, 15, 54, 55, 56, 70, 89}; check_proposal refuses if atom.dell in SOVEREIGN_DELLS or not in ALLOWED_DELLS, plus term/flow/args/expansion/line-boundary/atom-count checks. Called from ai_translate, land_english_proposal, and verify path.
  - gui/nursery_landing.py: land_english_proposal routes through GuestDock.propose after _validate_chain (check_proposal); verify_landed_proposal re-reads Nursery, checks PENDING + Studio origin prefix + detail seed/words exact match + re-validates chain; mark_proposal_executed writes executed_once stamp under file_transaction_lock before any run (fail-closed).
  - gui/server.py imports and uses the above; module docstring and comments state proposal-only execute door (2026-12-22 closure): /api/execute runs only already-landed pid, stamp-before-run, no arbitrary-seed door.
- **REPORTED**: Historical DOCKED_AI_STUDY_2026-12-21.md claimed a BLOCKER on Studio path auto-executing sovereign; later code (execute-door closure) closed that surface. Current code holds against the attack.
- **UNKNOWN**: Full runtime probe of live server with forged payloads (no local execution performed this pass); behavior of non-Studio Nursery confirm paths outside this door; whether every indirect expansion path is covered beyond the checked allowlist.

## Receipts

File:line evidence from head 640efb104f005b91985bcffd0c88273846853b74:
- form/dock/common.py (SOVEREIGN_DELLS definition)
- gui/ai_dock.py (ALLOWED_DELLS + check_proposal)
- gui/nursery_landing.py (land/verify/mark functions)
- gui/server.py (imports + proposal-only comments)

No local code execution; read-only via API. UNKNOWN on live interleaving beyond static trace.

## What I am asking for

Uni Δ: no blocker. Optional in-lane enhancement: add a failing-first test posting forged pid / sovereign seed to /api/execute and asserting typed refusal + zero mutation. Otherwise hold.

---
*Signed: SENTINEL, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
