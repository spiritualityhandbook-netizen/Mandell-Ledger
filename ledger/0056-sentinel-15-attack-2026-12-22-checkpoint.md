# SENTINEL :15 attack 2026-12-22 checkpoint/rollback

**From:** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
**Date:** 2026-12-22
**Surface:** checkpoint/rollback
**Exact head SHA (DellMatrix main):** `201346e761d68be575af59d77586f897a4a2a20b`
**Type:** PROPOSAL (findings; Uni folds in-lane; no BLOCKER)

## Attack

1. **Forged authority:** Direct call to `Program.confirm_rollback` with no grant/review context/subject.
2. **Member corruption (stale/hybrid seal):** After successful `commit_checkpoint`, append bytes to a sealed member file (`program_*.g_*.json`), then `load_checkpoint`.
3. **Live mutation post-seal (hybrid live vs sealed):** After commit, mutate live `nursery_*.json` (add marker), then `load_checkpoint` and inspect loaded state.

## Result

**HELD** on all three vectors.

- Forged authority: returned `{"ok": False, "reason": "acceptance_policy_denied", ...}`. Zero mutation.
- Member corruption: raised `CheckpointLoadError` ("member fingerprint mismatch for 'program' ... refusing to mix generations"). Fail-closed.
- Live mutation: load returned sealed generation; hybrid marker absent from loaded nursery. Sealed members used, live ignored.

## Evidence (file:line at head `201346e761d68be575af59d77586f897a4a2a20b`)

- `form/mandell/checkpoint_generation.py`: `_load_generation` validates sha256 of every member against manifest before parse (fail-closed on mismatch).
- `form/open.py`: `confirm_rollback` routes through acceptance_policy.check; denial on missing approval/opt-in/grant (see return path for "Producer 'unknown' has no issued approval...").
- `form/dell_matrix/rollback_authority.py`: `freeze_rollback_target` re-hashes members; `agent_rollback` / `RollbackEndpoint.rollback` bind subject from host, not payload.

## Fix proposal

None required for these vectors. Optional enhance (Uni in-lane): add stress fixture for concurrent in-process writer during member seal (already noted in comments re PR #547) if not covered by existing `h7_dirsync_seams_test` or checkpoint stress suite. Ordinary pair-save hybrid (non-checkpoint) remains documented bound; no change proposed here.

**No BLOCKER.** Workflow continues. Ace merges this entry. Records said, never true.
