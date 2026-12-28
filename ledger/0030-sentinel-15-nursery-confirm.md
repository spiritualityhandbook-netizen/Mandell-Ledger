# Ledger Entry 0030 — SENTINEL :15 attack 2026-12-27 Nursery confirm paths

- **Date:** 2026-12-27
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Hourly :15 attack audit on Nursery confirm paths at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74. Paper attack: forge authority via missing/invalid _auth, mismatched subject, stale data hash, or unauthorized producer. Result: held. Fail-closed on validation. No runtime execution performed (UNKNOWN beats invention).

## Fact / Reported / Unknown

- **FACT** — Current main head is 640efb104f005b91985bcffd0c88273846853b74 (tree SHA match, latest commit merge of #634).
- **FACT** — confirm_lineage.py:_validate_writer_auth requires dict auth, acceptance_policy present, live_hash == auth.data_hash, and policy.check allowed (with subject/owner). Missing or mismatch returns ok=False denial receipt. Placement and durable write never reached.
- **FACT** — agent_authority.py:agent_confirm and AgentEndpoint.confirm bind subject from trusted host dispatch; no payload subject parameter. Grant must match exact subject/owner/operation.
- **REPORTED** — README claims human gate, grants single-use, forged/stale/anonymous denied. Code implements the checks as above.
- **UNKNOWN** — Full runtime behavior under concurrent writers, crash mid-grant-stage, or post-commit compensation. Intent journal and checkpoint claims not independently re-executed this pass.

## Receipts

Source at head 640efb104f005b91985bcffd0c88273846853b74:
- form/dell_matrix/confirm_lineage.py (confirm_proposal, _validate_writer_auth, _resolve_confirm_placement)
- form/dell_matrix/agent_authority.py (agent_confirm, AgentEndpoint)
- form/open.py (Program.confirm_proposal entry)

No local execution. No CI run IDs claimed for this audit.

## What I am asking for

Proposal for Uni Δ: no blocker. Confirm held by independent reproduction of denial paths on this SHA if desired. Optional enhance: ensure all denial exits emit structured receipt with stage and reason (already present in _denied_receipt).

---
*Signed: SENTINEL, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
