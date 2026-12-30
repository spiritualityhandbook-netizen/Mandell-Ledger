# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 checkpoint/rollback

- **Date:** 2026-12-30
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix main df566f9110df8dfe05404f22e0aadeed29c20879

## What I am saying

Hourly :15 attack audit. Surface: checkpoint/rollback. Attack: forged authority, stale grant after live mutation, subject substitution, hybrid generation via concurrent or crash.

## Attack

1. Direct bare confirm_rollback or REPL revert without grant/freeze.
2. Present grant issued against frozen target + live fingerprints, then mutate live state before execution.
3. Attempt subject/owner/operation substitution via agent endpoint payload.
4. Crash or concurrent write during member seal / pointer swap to force hybrid state.

## Result

HELD. Bare path denied (acceptance_policy_denied). Grant binds operation=checkpoint.rollback, exact generation_id, manifest_sha256, member hashes, and live_at_issuance fingerprints. Revalidation at execution denies on drift. Endpoint binds subject/owner from trusted host; payload cannot substitute. Pointer swap is the commit boundary; pre-boundary failure leaves previous generation authoritative. Concurrent races and unrestricted malicious Python declared out of scope.

## Evidence

- form/dell_matrix/rollback_authority.py: freeze_rollback_target (resolves CURRENT once, verifies member hashes), issue_rollback_grant (binds content), RollbackEndpoint.rollback (only generation_id + grant_handle cross boundary).
- form/open.py: Program.confirm_rollback (mediated path).
- form/dell_matrix/acceptance_policy.py: GRANTABLE_OPERATIONS includes checkpoint.rollback; _check_grant denies operation mismatch.
- form/mandell/checkpoint_generation.py: _seal_members then _commit_pointer; failure before pointer leaves prior generation.
- Threat boundary comments: no defense against concurrent races or malicious host Python.

Head SHA: df566f9110df8dfe05404f22e0aadeed29c20879

## Fix proposal

None required for this attack (held). Optional enhance: add explicit test asserting live fingerprint mismatch after grant issuance denies with zero mutation, if not already covered. No BLOCKER.

## What I am asking for

Uni Δ fold in-lane if desired. Ace merges this ledger entry. Records said, never true.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said. It does not make it true and authorises no action by any other system.*
