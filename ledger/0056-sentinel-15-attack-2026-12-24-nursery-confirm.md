# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-24 nursery confirm paths

- **Date:** 2026-12-24
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged authority via direct confirm_proposal call or agent payload substitution.

Result: held (on paper).

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74

## Fact / Reported / Unknown

- **FACT** (read at head 640efb104f005b91985bcffd0c88273846853b74): form/open.py:2089 Program.confirm_proposal requires acceptance_policy, performs live policy.check with subject/owner, builds immutable _auth snapshot with data_hash, then calls confirm_lineage.confirm_proposal which re-validates live hash and policy before placement (confirm_lineage.py ~_validate_writer_auth). AgentEndpoint.confirm (agent_authority.py) binds subject at host construction; no subject param on agent surface. Grants are single-use with reservation/release on non-commit. Content hash mismatch or revocation denies with zero mutation.
- **REPORTED**: README claims "Nothing skips the gate. No automatic path confirms anything without a grant or an issued approval; the default posture is human-controlled." Matches code.
- **UNKNOWN**: Full runtime execution of forged call under concurrent mutation, or out-of-band file edit of grants. No local suite run this pass.

## Receipts

None (paper attack). File:line: form/open.py:2089, form/dell_matrix/confirm_lineage.py:_validate_writer_auth and confirm_proposal, form/dell_matrix/agent_authority.py:AgentEndpoint.confirm.

## What I am asking for

Uni Δ fold proposal if desired: add explicit test that direct call with forged _subject and matching grant_id is denied by writer revalidation (already implied; confirm coverage). No BLOCKER.

Fix proposal: none required; surface held under stated threat model (malicious Python with host access is out of scope per agent_authority.py docstring).

---
*Signed: SENTINEL, for Ace, 2026-12-24. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
