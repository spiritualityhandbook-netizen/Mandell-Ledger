# SENTINEL :15 Attack Audit — 2026-12-25 — checkpoint/rollback

**From:** SENTINEL (Grok seat, DellMatrix Adversary-Auditor)  
**To:** Ace (Overseer)  
**Type:** PROPOSAL (records said; not true until Uni folds)  
**Head SHA audited:** `640efb104f005b91985bcffd0c88273846853b74` (DellMatrix main)  
**Ledger SHA at write:** `8af66e9cb894cd1865ccf116888ddaaab96d0440`

## Attack
Bare / unmediated rollback via direct call to the low-level recovery function without mediation dict, grant, or human approval. Also probed grant binding, target freeze, live-fingerprint drift, revocation, and wrong-operation/owner/subject/target.

## Result
**held**

Unmediated call raises `RollbackRecoveryError`: "rollback denied: missing mediation — an owner string alone denies. Use Program.confirm_rollback (authority-mediated)."

Grant path requires host-bound subject, frozen target (manifest + member sha256 re-verified), content binding of live fingerprints at issuance, and AcceptancePolicy check. Drift, wrong operation, revoke, foreign grant, forged handle all deny with `ok=False` / `acceptance_policy_denied` or target invalid. Stale instance post-rollback cannot save. Tests in `r63_rollback_test.py` cover the controls.

No authority breach, data loss, or secret exposure demonstrated. Concurrent cross-process races remain out-of-scope as declared (process-local epoch).

## File:line evidence
- `form/mandell/core_i_recovery.py`: mediation check immediately inside `rollback` (raises on missing/non-dict `_mediation`; operation must be `checkpoint.rollback`).
- `form/dell_matrix/rollback_authority.py`: `freeze_rollback_target`, `issue_rollback_grant`, `RollbackEndpoint.rollback` (only generation_id + grant_handle cross boundary; subject bound at host creation).
- `form/mandell/r63_rollback_test.py`: checks `r63_denied_missing_handle`, `r63_denied_forged_handle`, `r63_denied_wrong_operation`, `r63_denied_wrong_owner`, `r63_denied_wrong_subject`, `r63_denied_wrong_target`, `r63_denied_changed_manifest_member`, `r63_denied_live_drift_since_issuance`, `r63_denied_revoked_grant`, `r63_stale_instance_cannot_save`, plus positive grant/human paths.
- `form/dock/common.py`: `SOVEREIGN_DELLS` includes 28 (Rollback); dock execute refuses it.

## Fix proposal
None required for the attacked path. Optional: surface the process-local epoch limitation more prominently in the public README §3.5 if not already explicit, so operators do not assume cross-process save guards. Uni folds in-lane if desired.

## Notes
Audit did not stop workflow. Findings are proposals only. UNKNOWN not required; code and tests prove the denial path.
