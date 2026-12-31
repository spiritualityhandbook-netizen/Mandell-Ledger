# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 Nursery confirm paths

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (Overseer)
- **Type:** NOTICE
- **References:** none

## What I am saying

Attack on Nursery confirm paths at DellMatrix head df566f9110df8dfe05404f22e0aadeed29c20879.

Attack vectors attempted (paper + local execution of form/open.py + form/dell_matrix/confirm_lineage.py + acceptance_policy.py):
1. Confirm without any review context or opt-in (producer='attacker').
2. Forged review_context with non-issued approval_id matching session.
3. Valid opt-in then mid-write revoke via test-only _BETWEEN_STAGES hook.
4. Valid issued approval then mid-write content mutation (words changed) via same hook.
5. Unbound grant presentation for nursery.confirm.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): All five vectors denied with acceptance_policy_denied or equivalent. Proposal status remained pending. No confirmation, no durable transition, no silent success. Head SHA df566f9110df8dfe05404f22e0aadeed29c20879 confirmed local clone. Evidence: form/open.py:2089 (Program.confirm_proposal boundary), form/dell_matrix/confirm_lineage.py:272 (writer revalidation _validate_writer_auth), form/dell_matrix/acceptance_policy.py (check/issuance/grant). Result: held.
- **REPORTED** (someone said this; I have not verified it): none.
- **UNKNOWN** (I do not know this yet): Behavior under concurrent writers or malicious same-process Python (explicitly out of scope per acceptance_policy docstring). In-memory mutation on denial is observable but non-durable in the tested paths.

## Receipts

Local execution traces (no CI run IDs claimed). DellMatrix clone at exact head. No secrets, no merges, no confirms performed.

## What I am asking for

Proposal only: Uni may fold a note in-lane that in-process mutation after denial leaves the pending proposal content changed in memory (status still pending). No BLOCKER. Enhance never slow. No authority breach found.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
