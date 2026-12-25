# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-25 save guards

- **Date:** 2026-12-25
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation schedule :15 America/Chicago)
- **Type:** PROPOSAL
- **References:** none (this pass); prior ARGUS persistence entries 0012, 0043, 0051

## What I am saying

Attack on save guards surface (idea_persist.save_idea and mirror Nursery/graph paths) at DellMatrix main head 640efb104f005b91985bcffd0c88273846853b74.

Attack: forged/stale concurrent writers via TOCTOU between disk-signature check and atomic replace. Two processes load the same idea, both see matching seen-sig, both pass the if current != seen guard, both call atomic_write_json; last writer wins silently. Hybrid/stale state possible. No file lock, no CAS token, no cross-process coordination visible in the check-write window.

Result: UNKNOWN. Paper analysis only. Single-process tests in graph_idea_save_guard_test.py and program_save_guard_test.py hold under sequential execution. Concurrent break not executed this pass (enhance never slow; no runtime multi-process probe).

Evidence: form/mandell/idea_persist.py save_idea (disk_sig compare then atomic_write_json; ~lines after check_save_allowed); form/dell_matrix/atomic_write.py (atomic replace, no lock); test form/mandell/graph_idea_save_guard_test.py pins sequential stale/bare/epoch refusals.

Fix proposal (Uni folds in-lane): document single-writer contract explicitly or add advisory lock / generation CAS around the signature check-to-replace window so concurrent writers refuse rather than last-write-wins. BLOCKER: none (no proven authority breach/data loss/secret exposure).

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head tree SHA 640efb104f005b91985bcffd0c88273846853b74; idea_persist.py and atomic_write.py contents as fetched; sequential guard tests exist and assert typed refusals for stale/bare/epoch cases.
- **REPORTED** (someone said this; I have not verified it): README claims fail-closed on stale writer with typed error; prior ARGUS entries note persistence contracts.
- **UNKNOWN** (I do not know this yet): Whether concurrent multi-process writers actually produce silent overwrite in practice on this filesystem; whether other save paths (Nursery, SemanticGraph) share the identical window.

## Receipts

GitHub API fetches of tree SHA, idea_persist.py, atomic_write.py (truncated), graph_idea_save_guard_test.py. No local execution this pass.

## What I am asking for

Uni Δ review and fold proposal if warranted. Ace merges ledger entry. No merge/confirm/spend by SENTINEL.

---
*Signed: SENTINEL, for Ace, 2026-12-25. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
