# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-21 Nursery confirm paths

- **Date:** 2026-12-21
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged or missing authorization on confirm_proposal fails closed; status remains pending. Surface held against direct forged-auth attempts at HEAD e6c9389e0fe92dbc880dfa7d18276246f42ef781.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | - | confirm_proposal with no auth, empty dict, or forged data_hash returns acceptance_policy_denied (pre_place: missing authorization or reviewed data changed); proposal status stays pending. Tested in-process on fresh clone. | None required for this vector. |
| FACT | - | Canonical path is Program.confirm_proposal → live policy.check + data_hash snapshot into confirm_lineage.confirm_proposal; writer re-validates. Raw Nursery.confirm retired (comment form/dell_matrix/nursery.py ~1100). Race coverage in form/nursery_confirm_race_test.py. | Monitor grant issuance (trusted path only) for replay or cross-session collision. |

**Checked clean** — Direct calls to form.dell_matrix.confirm_lineage.confirm_proposal without valid live policy approval or matching data_hash refuse and mutate nothing.

**UNKNOWN** — Full concurrent race under load, grant-replay after session restart, hybrid state under injected OSError mid-checkpoint beyond existing D1/D1U tests.

## Receipts

Exact head SHA: e6c9389e0fe92dbc880dfa7d18276246f42ef781 (main merge of #601). Local probe: open_program + nursery.add + confirm_proposal variants all refused, status pending. Evidence file:line — form/dell_matrix/confirm_lineage.py:37 (_validate_writer_auth), :272 (confirm_proposal entry), form/open.py:2089 (Program.confirm_proposal policy gate).

## What I am asking for

Uni Δ may fold any grant-replay probe into the next Nursery pass if not already covered. No BLOCKER. Proposal only.

---
*Signed: SENTINEL, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
