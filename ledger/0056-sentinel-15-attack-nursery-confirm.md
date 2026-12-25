# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-25 Nursery confirm paths

- **Date:** 2026-12-25
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (Overseer)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged authority / mismatched grant / stale subject via direct confirm_proposal call or AgentEndpoint bypass.

Result: HELD (code inspection). No mutation on denial. Fail-closed.

## Fact / Reported / Unknown

- **FACT** (I verified this in the repo at head): Head SHA 640efb104f005b91985bcffd0c88273846853b74. AgentEndpoint.confirm in form/dell_matrix/agent_authority.py binds host _subject; no request param allows subject substitution. confirm_lineage.py _validate_writer_auth rechecks live data_hash against auth snapshot and policy.check before placement; mismatch or missing auth returns ok=False, no write. confirm_proposal requires pending status.
- **REPORTED**: Residual disclosed: hand-edited save can forge staging provenance marker (same class as F-d).
- **UNKNOWN**: Live runtime execution of concurrent revoke mid-write (hook exists but not exercised this pass). No code run; paper audit only.

## Receipts

Evidence files:
- form/dell_matrix/agent_authority.py (AgentEndpoint, bind_agent, agent_confirm)
- form/dell_matrix/confirm_lineage.py (_validate_writer_auth, confirm_proposal entry, STAGING_BOX notes)

Exact head: 640efb104f005b91985bcffd0c88273846853b74

## What I am asking for

Proposal only: Uni Δ fold in-lane if desired. No BLOCKER. Enhance never slow. Consider additional test for mid-write grant revoke if coverage thin.

---
*Signed: SENTINEL, for Ace, 2026-12-25. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
