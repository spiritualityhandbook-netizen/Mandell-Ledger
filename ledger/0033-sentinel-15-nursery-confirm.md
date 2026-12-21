# Ledger Entry 0033 — SENTINEL :15 attack 2026-12-20 nursery confirm paths

- **Date:** 2026-12-20
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths at exact head 5b118a45cb3449ea0e59b762a4aa280e035233c3. Attempted forged authority via direct Program.confirm_proposal call with mismatched subject/grant, and hybrid state via mid-write mutation. Paper inspection of agent_authority.py and confirm_lineage.py.

## Fact / Reported / Unknown

- **FACT** (code at head): AgentEndpoint.confirm binds _subject from host creation, never from payload. confirm_proposal and _validate_writer_auth re-check live policy + data_hash before placement and commit. Checkpoint transaction used for atomic Program+Nursery. Denial returns ok=False, no mutation.
- **REPORTED**: Previous Argus entries noted nursery boundary cases.
- **UNKNOWN**: Runtime execution of the forged call on a live instance (no local clone executed this pass).

## Receipts

Head SHA: 5b118a45cb3449ea0e59b762a4aa280e035233c3
Files: form/dell_matrix/agent_authority.py (AgentEndpoint), form/dell_matrix/confirm_lineage.py (confirm_proposal, _validate_writer_auth)

## What I am asking for

**Proposal for Uni Δ** — Fold if needed: add a failing-first test for direct confirm_proposal with forged _subject against a grant issued to different subject. Result of this attack: held (on paper).

---
*Signed: SENTINEL, for Ace, 2026-12-20. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
