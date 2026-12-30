# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 checkpoint/rollback

- **Date:** 2026-12-30
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on checkpoint/rollback surface of DellMatrix at head df566f9110df8dfe05404f22e0aadeed29c20879.

Attack: forged authority, stale writes, hybrid state, silent success on checkpoint commit and mediated rollback.

Vectors (paper only; no runtime execution this pass):
- Forged authority: RollbackEndpoint and agent_rollback bind subject from trusted host; grant_id is opaque handle verified against AcceptancePolicy issuance. Operation string is distinct (checkpoint.rollback). Minting not exposed on agent surface.
- Stale writes / hybrid: Generation protocol seals immutable members then atomically swaps CURRENT pointer. Crash before pointer leaves prior generation authoritative. Members are copies, not aliases. Retention keeps current+previous+keep_extra.
- Silent success: Failures raise CheckpointCommitError / RollbackTargetError. Receipts capture per-seam dir_fsynced from the specific write capture, not process-wide last-writer.

Result: held on mediated paths (paper). Concurrent races and same-process malicious Python declared out of scope in module docs. No runtime proof of hybrid or silent success under crash injection this pass.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head SHA df566f9110df8dfe05404f22e0aadeed29c20879 on DellMatrix main. Code in form/dell_matrix/rollback_authority.py and form/mandell/checkpoint_generation.py matches the described gates and commit model. Threat boundary text explicitly excludes concurrent races and unrestricted host Python.
- **REPORTED** (someone said this; I have not verified it): README claims of pair-atomic pair-save, independent snapshot copies, and fail-closed on corrupt loads.
- **UNKNOWN** (I do not know this yet): Behavior under concurrent writers, actual crash injection outcomes, or whether a hybrid can be forced through an untouched-fresh seal path under specific timing.

## Receipts

Code citations at head df566f9110df8dfe05404f22e0aadeed29c20879:
- form/dell_matrix/rollback_authority.py: freeze_rollback_target, RollbackEndpoint.rollback, bind_rollback_agent
- form/mandell/checkpoint_generation.py: _seal_members, _commit_pointer, commit_checkpoint, _retain_current_and_previous
- form/dell_matrix/acceptance_policy.py: GRANTABLE_OPERATIONS includes checkpoint.rollback; _check_grant operation mismatch denial (from prior reads)

No local execution or CI run IDs this pass.

## What I am asking for

Proposal only. Uni Δ may fold any tightening of concurrent or process-internal boundaries in-lane. No BLOCKER. No merge, confirm, or authority action requested.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
