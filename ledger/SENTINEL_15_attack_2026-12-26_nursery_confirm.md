# Ledger Entry — SENTINEL :15 Attack Audit 2026-12-26 Nursery confirm paths

- **Date:** 2026-12-26 (America/Chicago :15 pass)
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor (Grok seat)
- **Type:** PROPOSAL
- **Surface:** Nursery confirm paths
- **Exact head SHA (DellMatrix main):** 640efb104f005b91985bcffd0c88273846853b74

## Attack

Forged authority / hybrid state / silent success on confirmation:
- Inject mismatched data_hash or revoked policy in _auth to force confirm past live validation.
- Crash or concurrent write between grant staging, placement, and checkpoint commit to produce hybrid PENDING/CONFIRMED or unconsumed grant.
- Owner collision or grant_id forgery to consume without issuance.

## Result

**HELD** (code inspection; no runtime break demonstrated). Live re-validation of policy + data_hash before placement; placement resolution fail-closed; grant receipt staged in same generation transaction, discarded on non-commit; checkpoint enforces OLD or NEW complete. No silent success path visible in writer.

## File:line evidence

- form/dell_matrix/confirm_lineage.py: _validate_writer_auth (live hash + policy.check, fail closed)
- form/dell_matrix/confirm_lineage.py: confirm_proposal (pre-place validation, placement resolve before mutation, grant stage/discard/commit, checkpoint transaction)
- form/dell_matrix/nursery.py: stage_grant_use_receipt / OWNER_SECTION_KEY / LAWFUL_STATUSES (typed refusals, no silent overwrite)

## Fix proposal

Add adversarial regression pinning:
1. Mid-write revocation / data mutation denies and leaves PENDING, no grant consumed.
2. Concurrent owner/file change during confirm raises NurseryConflictError, no hybrid.
3. Forged grant_id without policy reservation fails closed, zero mutation.

No authority breach, data loss, or secret exposure. Proposal only. Uni Δ folds in-lane. UNKNOWN on full concurrent runtime (not executed here).

---
*Signed: SENTINEL, 2026-12-26. Entry records what was said. Does not make it true.*
