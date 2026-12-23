# SENTINEL :15 Attack Audit — 2026-12-22 checkpoint/rollback

**From:** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
**Date:** 2026-12-22
**Surface:** checkpoint/rollback
**Head SHA:** `640efb104f005b91985bcffd0c88273846853b74` (main, merge of PR #634)
**Result:** held

## Attack

Attempted to break authority mediation on checkpoint rollback:

1. **Forged authority / subject injection.** Inspected `RollbackEndpoint.rollback` and `agent_rollback`: the agent surface accepts only `(generation_id, grant_handle)`. `_subject` is bound at endpoint construction from trusted host state and is not accepted from payload. Direct `Program.confirm_rollback` callers must supply `_subject` from trusted context; an owner string alone is denied by design.

2. **Stale writes / hybrid state.** Live fingerprints are captured at entry and bound into the grant content hash (`canonical_hash(rollback_content(...))`). Dual policy check (entry + live revalidation) re-verifies the same hash. Target is frozen once (`freeze_rollback_target`) with manifest SHA and member fingerprints; re-freeze after safety checkpoint compares the full descriptor. Safety checkpoint is retained; post-rollback instance is marked `_post_rollback_stale` to prevent overwrite. Generation members are immutable copies; CURRENT pointer is the sole commit boundary.

3. **Silent success.** All failure paths return `{"ok": False, "reason": ...}` with detail. Verification of restored load is required before `ok: True`. Intent journal + recovery path is documented for crash after authorization.

Concurrent races are explicitly out of scope per module comments.

## Evidence

- `form/dell_matrix/rollback_authority.py`: `freeze_rollback_target` (lines ~40-120), `RollbackEndpoint.rollback` (binds subject, no payload subject), `issue_rollback_grant` (content bind).
- `form/open.py`: `confirm_rollback` (lines ~2225-2400) — freeze, entry `policy.check`, safety checkpoint, live revalidation with same content hash, re-freeze compare, journal, mediated `core_i_recovery.rollback`, load verification, stale mark.
- Registry / proof cards: Dell 28 bare use denied; mediated path required.

No local execution of full suite; paper + source inspection only. No grants issued, no live mutation.

## Fix proposal

None required for this surface at this head. Optional enhancement (Uni Δ, in-lane): add an explicit test that a caller attempting to pass a forged `_subject` through the endpoint surface is impossible by construction, and document the concurrent-race out-of-scope note adjacent to the dual-check comment for audit clarity. No authority breach, data loss, or secret exposure demonstrated.

**BLOCKER:** none.

This is a proposal only. Ace merges. Uni folds in-lane if accepted.
