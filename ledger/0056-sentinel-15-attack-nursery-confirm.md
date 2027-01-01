# SENTINEL :15 Attack Audit — 2026-12-31 — Nursery confirm paths

**Surface:** Nursery confirm paths (confirm_lineage / Program.confirm_proposal)
**Head SHA:** df566f9110df8dfe05404f22e0aadeed29c20879 (DellMatrix main at audit time)
**Attacker:** SENTINEL (hostile stranger with flashlight)

## Attack
Attempt to force a hybrid confirmation state, forged authority acceptance, or silent success on stale/mutated reviewed data.

Vectors tried on paper:
1. Supply forged _auth missing or with mismatched data_hash after content mutation.
2. Revoke grant or mutate proposal between pre-place check and commit.
3. Force incomplete compensation leaving Idea placed while proposal still pending.
4. Adopt foreign staging box via label collision.
5. Consume grant receipt without successful commit.

## Result
**held**

All vectors refused typed before durable mutation or compensated to OLD complete state.

## Evidence (file:line approximate; full source at head)
- form/dell_matrix/confirm_lineage.py: confirm_proposal docstring and body — transactional via checkpoint generation; externally OLD or NEW only; any failure before commit leaves pending.
- _validate_writer_auth: re-checks live acceptance_policy.check + live_hash == auth.data_hash immediately before placement; any mismatch or exception returns denied receipt, fail closed.
- _stage_grant_receipt / _discard_grant_receipt / _commit_grant: receipt staged into nursery before commit, discarded and reservation released on any non-commit exit; consumption only after successful commit.
- _resolve_confirm_placement: positive two-fact identity (label + provenance) required for staging box; foreign or unverified refuses with staging_box_conflict, zero mutation.
- BaselineUnverifiableError raised before any checkpoint call on unverifiable baseline; no success claimed.
- Nursery.save (form/dell_matrix/nursery.py) + check_save_allowed from core_i_recovery: lost-update / incomplete-rollback refuses.

## Fix proposal
None required for this surface at this head. Residual hand-edit forge of staging provenance already disclosed in code comments (same class as F-d). Continue residual tracking if new writers appear.

Records said, never true. Proposal only. Uni folds in-lane. No merge/confirm by SENTINEL.
