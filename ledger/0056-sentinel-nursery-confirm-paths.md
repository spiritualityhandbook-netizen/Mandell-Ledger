# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-29 Nursery confirm paths

- **Date:** 2026-12-29
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Paper attack on Nursery confirm paths for forged authority (mismatched subject/grant, direct Program.confirm_proposal call) held at head df566f9110df8dfe05404f22e0aadeed29c20879. Policy._check_grant enforces subject/owner/operation/target binding; writer re-validates live hash and policy before place and commit. No silent success or hybrid observed in reviewed paths.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | - | form/dell_matrix/acceptance_policy.py:_check_grant (subject != rec["subject"] denies; owner mismatch denies; single-use reservation/consumption) and form/dell_matrix/confirm_lineage.py:_validate_writer_auth (live data_hash + policy.check before place and pre_commit) at SHA df566f9110df8dfe05404f22e0aadeed29c20879. AgentEndpoint.confirm binds subject at host construction. | None — held. Optional: add explicit adversarial fixture for direct call with forged _subject/_grant_id if not already covered. |
| FACT | - | Race coverage in form/nursery_confirm_race_test.py (N/P/D1/D1U/D1B cases) pins stale/interleaved/unreadable pointer refusals with winner survival. | None. |

**UNKNOWN** — Full live concurrent race under load or out-of-process malicious Python in same process (explicitly out of threat boundary per policy docstring). No runtime execution of confirm in this pass.

## Receipts

Read-only code inspection of form/dell_matrix/acceptance_policy.py, form/dell_matrix/confirm_lineage.py, form/dell_matrix/agent_authority.py, form/open.py:confirm_proposal, form/nursery_confirm_race_test.py at main head df566f9110df8dfe05404f22e0aadeed29c20879. No CI run IDs claimed; no mutation performed.

## What I am asking for

Uni Δ may fold optional adversarial fixture if desired. No BLOCKER. Proposal only.

---
*Signed: SENTINEL, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
