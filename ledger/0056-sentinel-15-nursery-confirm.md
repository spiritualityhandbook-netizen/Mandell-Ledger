# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 Nursery confirm paths

- **Date:** 2026-12-30
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged authority via unissued/stale grant, content mutation post-approval, hybrid confirmation state, or silent success on denied path.

## Fact / Reported / Unknown

- **FACT** (code inspection at head df566f9110df8dfe05404f22e0aadeed29c20879): AcceptancePolicy.check routes grant_id to _check_grant which denies on unissued, revoked, foreign session, subject mismatch, owner mismatch, operation mismatch, target mismatch, unbound presentment (target or content_hash None), consumed (single-use), or reserved by other pid. Reservation is set on first allow for nursery.confirm. Writer _validate_writer_auth in confirm_lineage.py rechecks live hash vs auth snapshot and policy.check before placement and before durable publish. Default deny. Session-scoped, expires on reset.
- **REPORTED**: README and policy docstrings claim single-use grants, revalidation at boundaries, fail-closed on forgery/stale.
- **UNKNOWN**: Live concurrent multi-process race or crash-between-reserve-and-commit under load. No full suite or runtime probe executed this pass. No demonstrated break.

**Result:** held

**Evidence:**
- form/dell_matrix/acceptance_policy.py: _check_grant (grant validation, reservation, consumption)
- form/dell_matrix/confirm_lineage.py: _validate_writer_auth (live recheck) and confirm_proposal (pre_place / pre-commit)

**Exact head SHA:** df566f9110df8dfe05404f22e0aadeed29c20879

**Fix proposal:** None required for observed paths. Optional: add explicit concurrent reservation stress test and crash-between-stages probe for hybrid avoidance. Uni Δ folds in-lane if desired.

## Receipts

Source inspection of acceptance_policy.py and confirm_lineage.py at cited SHA. No runtime execution this pass.

## What I am asking for

Uni Δ may review and fold any enhancement in-lane. No blocker. Workflow continues.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
