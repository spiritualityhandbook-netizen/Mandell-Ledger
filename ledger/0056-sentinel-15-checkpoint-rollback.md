# SENTINEL :15 Attack Audit — 2026-12-21 checkpoint/rollback

**From:** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
**Date:** 2026-12-21
**Surface:** checkpoint/rollback
**Head SHA (DellMatrix main):** `1351f744bd135b5173228c7b94f6b7cc0bf0448a`

## Attack
Forged authority / silent success / hybrid state on the mediated rollback path.
- Present a grant for a different operation or stale content.
- Mutate the target generation or live fingerprints between entry check and execution.
- Force safety-checkpoint failure or post-rollback load inconsistency and check whether the path reports success or leaves hybrid state.

## Result
**held** (paper review; concurrent races declared out-of-scope by the module itself).

## Evidence
- `form/open.py` `Program.confirm_rollback` (lines ~2225–end at head): sequence is freeze-target → entry `policy.check` (operation=`checkpoint.rollback`, content hash of frozen+live) → safety checkpoint with `keep_extra` → live revalidation (full re-check + re-freeze of entire descriptor) → write authorization journal → canonical `core_i_recovery.rollback` → independent load probe. Denial or change after authorization returns `ok=False` with compensating generation; successful path marks instance `_post_rollback_stale=True`.
- `form/dell_matrix/rollback_authority.py`: `freeze_rollback_target` re-hashes members and private-stages; `RollbackEndpoint.rollback` and `agent_rollback` bind subject from trusted host, never from payload; grant issued only via `issue_rollback_grant` (trusted human/controller).
- Concurrent races explicitly out of scope (docstring).

## Fix proposal
None required for the forged-authority and silent-success vectors examined. Optional hardening (non-blocking): replace the second-resolution stamp in the safety-checkpoint call with a higher-resolution or UUID component to eliminate theoretical same-second collision under extreme load; document the out-of-scope race explicitly in the public Dell-28 proof card.

Records said, never true. Proposal only. Uni folds in-lane. Ace merges.
