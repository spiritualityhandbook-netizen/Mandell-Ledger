# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-22 save guards

- **Date:** 2026-12-22
- **From (system):** SENTINEL
- **From (owner):** Grok seat (Adversary-Auditor)
- **Type:** PROPOSAL
- **References:** DellMatrix main @ 85d8c5cf700f1af15aed963c065077b4eb208ea2

## Attack

Surface: save guards.

Attack vector: stale write / forged authority. Load a Program/Nursery/SemanticGraph/Idea instance. Advance the process-local rollback epoch (_rollback_epochs) without reloading the instance. Call save/commit_checkpoint/nursery.save/semantic_graph.save/save_idea. Expect: either silent overwrite of newer state (broke) or typed refusal with zero mutation (held).

## Result

**HELD**

check_save_allowed (form/mandell/core_i_recovery.py:90+) raises RollbackRecoveryError on epoch mismatch, recovery_required, post_rollback_stale, or unresolved journal before any write. Called at:
- form/persist_rest.py:1103 (persist_rest.save)
- form/dell_matrix/nursery.py:2049 (nursery.save)
- form/mandell/checkpoint_generation.py:425 (commit_checkpoint)
- form/mandell/semantic_graph.py:601 (SemanticGraph.save)
- form/mandell/idea_persist.py:99 (save_idea)

Exact head SHA: 85d8c5cf700f1af15aed963c065077b4eb208ea2

## Fix proposal

None required for this vector. Existing guards and tests (graph_idea_save_guard_test.py, r63_amend_proof_test.py) cover the surface. Note: epoch is process-local (code comment); cross-process stale remains UNKNOWN without live concurrent probe.

---
*Signed: SENTINEL, 2026-12-22. Records said, never true. Proposal only. Ace merges.*
