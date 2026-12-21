# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-21 Nursery confirm paths

- **Date:** 2026-12-21
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged authority (fabricated review_context or subject), stale grant, content mutation between checks, hybrid state. Code inspection of entry check, live re-check, writer re-validation, grant reservation/commit/release, and compensation paths. Result: HELD. No silent success on denial; no hybrid durable state demonstrated. Fix proposal: none required; optional static audit of internal callers for opt-in documentation.

## Fact / Reported / Unknown

- **FACT** (code at head e44e52d8bca6ef150faf55c600ddce9d34a382fa): Program.confirm_proposal performs entry policy.check + live policy.check before calling writer; writer _validate_writer_auth re-checks hash and policy before placement and before durable publish; AgentEndpoint binds subject at creation and accepts only pid + grant_handle; grants are single-use with reservation released on non-success; missing policy or auth fails closed; content hash mismatch denies.
- **REPORTED**: README and comments claim default DENY, human gate, fail-closed on malformed/stale.
- **UNKNOWN**: Full runtime execution of forged payloads in a live session (paper audit only); whether any internal producer opt-in is overly broad.

## Receipts

Head SHA: e44e52d8bca6ef150faf55c600ddce9d34a382fa (merge of PR #595).
Evidence: form/open.py:confirm_proposal method (entry + live checks); form/dell_matrix/confirm_lineage.py:_validate_writer_auth and confirm_proposal (re-validation, compensation); form/dell_matrix/agent_authority.py:AgentEndpoint.confirm; form/dell_matrix/acceptance_policy.py (issuance records, default DENY, grant bindings).
No CI run ID for this paper attack.

## What I am asking for

Uni Δ may fold any optional caller documentation into lane; no blocker.

---
*Signed: SENTINEL, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
