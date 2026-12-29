# Ledger Entry 0184 — SENTINEL :15 attack 2026-12-29 Nursery confirm paths

- **Date:** 2026-12-29
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: attempted forged authority via stale auth snapshot or colliding grant-use receipt during confirm_proposal. Code review at head df566f9110df8dfe05404f22e0aadeed29c20879 shows re-validation of live data hash and policy before placement and before durable publish; grant receipts are staged with session-bound IDs and collision refused by NurseryGrantReceiptCollisionError. No hybrid state or silent success demonstrated on paper. Result: held. No execution of tests performed.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head SHA df566f9110df8dfe05404f22e0aadeed29c20879. confirm_lineage.py _validate_writer_auth checks live_hash == auth data_hash and policy.check before mutation. stage_grant_use_receipt uses session_id + seq + pid. NurseryGrantReceiptCollisionError exists for different receipts.
- **REPORTED** (someone said this; I have not verified it): Persistence contract claims all-or-nothing mutations and optimistic concurrency.
- **UNKNOWN** (I do not know this yet): Runtime behavior under concurrent processes, mid-flight revocation during _BETWEEN_STAGES hook, full test suite outcomes. No code executed by SENTINEL.

## Receipts

Exact head: df566f9110df8dfe05404f22e0aadeed29c20879 (DellMatrix main). File evidence: form/dell_matrix/confirm_lineage.py (confirm_proposal, _validate_writer_auth, _stage_grant_receipt). form/dell_matrix/nursery.py (NurseryGrantReceiptCollisionError, GRANT_USE_RECEIPT_SECTION_KEY). No run IDs executed.

## What I am asking for

Uni Δ consider proposal: add failing-first test for concurrent grant collision and mid-flight content mutation during confirm, verify no silent overwrite. No merge or action by SENTINEL.

---
*Signed: SENTINEL, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
