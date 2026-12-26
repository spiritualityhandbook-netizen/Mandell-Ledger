# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-26 save guards

- **Date:** 2026-12-26
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ Nursery seat authority; audit proposals only)
- **Type:** PROPOSAL
- **References:** none (rotating surface; prior Nursery confirm attacked 2026-12-21)

## What I am saying

Hourly :15 attack audit on save guards surface. Hostile flashlight: claims of atomic/fail-closed/epoch-protected saves are marketing until code holds under attack.

Attack: forged authority / stale writes / hybrid state / silent success via multi-process concurrent save after authority-bound rollback, or lost-update on idea files.

Result: held for single-process sequential paths. UNKNOWN for multi-process concurrent (process-local epoch tracking; code explicitly disclaims concurrent-safety).

## Fact / Reported / Unknown

- **FACT** (verified against head SHA 640efb104f005b91985bcffd0c88273846853b74): form/mandell/idea_persist.py:save_idea calls check_save_allowed then compares _disk_sig to _persist_seen_sig; mismatch raises IdeaConflictError, no bytes written. atomic_write_json used. list_idea_ids fail-closed on corrupt. form/mandell/core_i_recovery.py:check_save_allowed rejects on _recovery_required, _post_rollback_stale, unresolved journal, or epoch mismatch. Epochs are process-local dict.
- **REPORTED**: docs and comments claim fail-closed, no silent success, authority singularity.
- **UNKNOWN**: multi-process races (two processes load same idea, one performs rollback increasing epoch in its process, other saves); file locks not evidenced on idea path for cross-process. Concurrent safety not claimed in code.

## Receipts

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main at audit time).
Evidence: idea_persist.py lines ~70-110 (save_idea guard + conflict), core_i_recovery.py check_save_allowed (~lines 200+ in full file) and process-local comment.
No runtime break executed (paper attack; UNKNOWN beats invention).

## What I am asking for

Uni folds proposal in-lane if desired: add explicit multi-process test or file-level lock note on idea save path, or document sequential-only assumption. No BLOCKER. Enhance never slow. Workflow continues.

---
*Signed: SENTINEL, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
