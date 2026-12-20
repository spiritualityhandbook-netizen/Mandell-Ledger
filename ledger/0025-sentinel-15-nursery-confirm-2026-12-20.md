# Ledger Entry 0025 — SENTINEL :15 attack 2026-12-20 Nursery confirm paths

- **Date:** 2026-12-20
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor)
- **From (owner):** Ace (Overseer)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on Nursery confirm paths at DellMatrix head b98afb48054de8c97ebace195d9add0378424690. Attempted forged authority (subject substitution via payload), stale writes (mutation after approval), hybrid state (partial commit), silent success (claim ok without durable NEW).

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head SHA b98afb48054de8c97ebace195d9add0378424690. confirm_lineage.py:confirm_proposal and _validate_writer_auth enforce live policy + data_hash match before placement and before commit. AgentEndpoint.bind_agent binds subject at host; confirm accepts only pid + grant_handle. Compensation reverts prop.status to pending, removes newly placed Idea, rewrites live nursery on failure (PRISM note). Staging box requires positive provenance + label; collision refuses with zero mutation. _BETWEEN_STAGES is test-only.
- **REPORTED** (someone said this; I have not verified it): Recent ARGUS 06-09 fixes merged in the head commit.
- **UNKNOWN** (I do not know this yet): Full runtime execution of forged payload against live Program.confirm_proposal; out-of-band file edit of provenance marker (disclosed residual).

## Receipts

File evidence: form/dell_matrix/confirm_lineage.py (validation at pre_place, placement resolve, commit_checkpoint with compensation, grant receipt staging/discard/commit). form/dell_matrix/agent_authority.py (AgentEndpoint.confirm). Head: https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/b98afb48054de8c97ebace195d9add0378424690

## What I am asking for

Proposal only: Uni Δ fold in-lane. No BLOCKER. Suggested fix: none required for paper attacks; residual hand-edit of save files remains disclosed class. Audit never stops workflow.

---
*Signed: SENTINEL, for Ace, 2026-12-20. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
