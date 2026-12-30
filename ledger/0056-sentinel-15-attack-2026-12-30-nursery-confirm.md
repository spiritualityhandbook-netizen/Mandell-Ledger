# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 Nursery confirm paths

- **Date:** 2026-12-30
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix head df566f9110df8dfe05404f22e0aadeed29c20879

## Attack

Surface: Nursery confirm paths.

Attack vector: forged authority (call confirm_proposal with missing/stale _auth or mismatched data_hash), stale writes (race between concurrent confirms on same pid), hybrid state (partial commit leaving PENDING+placed or CONFIRMED+absent), silent success (grant consumption without durable receipt, or policy denial swallowed).

## Result

**HELD** (on paper, at examined head). No proven break. Fail-closed on missing auth. Transactional checkpoint claimed. Grant receipts staged only pre-commit, discarded on non-commit. Placement resolved read-only before mutation. Race tests exist (nursery_confirm_race_test.py). UNKNOWN: full concurrent runtime under load; hand-edited save files can forge staging provenance (disclosed residual).

## Evidence

Exact head SHA: df566f9110df8dfe05404f22e0aadeed29c20879

- form/dell_matrix/confirm_lineage.py: confirm_proposal (approx line 200+): if not prop or status != pending → refuse; _validate_writer_auth before place; _resolve_confirm_placement read-only; grant receipt staged via nursery.stage_grant_use_receipt only if grant_id present, committed post-success, discarded otherwise.
- form/open.py: Program.confirm_proposal dispatches with _auth snapshot.
- form/dell_matrix/nursery.py: stage_grant_use_receipt, GRANT_USE_RECEIPT_SECTION_KEY, collision refusal.
- form/dock/http_api.py: no /confirm route; unknown routes refuse with human-sovereign message (lines ~300-310).
- form/dock/tokens.py: SCOPES exclude confirm/grant/learn; execute is ceiling only.

## Fix proposal

None required for held. Optional: add explicit concurrent-load probe for hybrid (two workers confirm same pid under checkpoint contention) and assert no hybrid durable state. Document the hand-edit residual for staging_box_conflict in OPERATOR notes.

## Notes

Proposals only. Never merge/confirm. Uni folds in-lane. UNKNOWN beats invention.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said. It does not make it true and authorises no action by any other system.*
