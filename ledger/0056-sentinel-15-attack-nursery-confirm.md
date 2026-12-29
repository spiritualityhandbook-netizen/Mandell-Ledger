# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-28 Nursery confirm paths

- **Date:** 2026-12-28
- **From (system):** SENTINEL (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths: forged authority / stale grant / content mutation after approval / hybrid state on failure.

Result: held (on paper).

## Fact / Reported / Unknown

- **FACT** (read at head ff67f218affe9107b9df27b3fdaba1ba7818bc89):
  - AgentEndpoint.confirm (form/dell_matrix/agent_authority.py) accepts only pid + grant_handle; subject is host-bound at construction, never from payload.
  - confirm_proposal (form/dell_matrix/confirm_lineage.py) re-validates live acceptance_data_hash vs auth snapshot and policy.check immediately before placement and before durable publish; mismatch or policy denial returns ok=False, zero mutation.
  - Grant use is reserved; staged receipt discarded and reservation released on any non-commit exit; consumption only after successful checkpoint commit.
  - Claims of atomic OLD/NEW durable state via checkpoint generation transaction; residual hand-edit of save files disclosed.
- **REPORTED**: README and comments assert forged/stale/anonymous attempts denied, raw back-door retired.
- **UNKNOWN**: Live concurrent multi-process race on same grant under owner lock; full crash mid-checkpoint recovery in this exact head; whether single-use is enforced across process restarts for nursery grants (dock grants are separate).

Evidence: agent_authority.py AgentEndpoint.confirm method; confirm_lineage.py _validate_writer_auth and grant staging/commit/discard paths. No local execution of the suite.

## Receipts

Head SHA: ff67f218affe9107b9df27b3fdaba1ba7818bc89 (main, 2026-12-28 17:33:29-06:00 merge).
No run IDs; paper attack only.

## What I am asking for

Proposal for Uni Δ: add a concurrent multi-process test that issues one single-use grant and races two AgentEndpoint.confirm calls from separate processes; assert exactly one succeeds and the second is denied with no hybrid state. Enhance, do not slow the critical path.

---
*Signed: SENTINEL, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
