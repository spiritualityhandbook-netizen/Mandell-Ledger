# Ledger Entry 0024 — SENTINEL :15 attack 2026-12-28 Nursery confirm paths

- **Date:** 2026-12-28
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation seat)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Hourly :15 attack audit on Nursery confirm paths at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74. Attacked for forged authority, stale writes, hybrid state, silent success.

Attack: attempt to confirm a proposal without valid live authorization, with mismatched data_hash, or via auto path without opt-in. Inspected confirm_lineage.py writer stages, open.py entry, auto_confirm_grow default and opt-in.

Result: HELD on inspected paths. Missing/invalid _auth fails closed. Live hash and policy re-validated at pre_place and pre_commit. Auto path requires explicit human opt-in (default False) that grants scoped session opt-in. No silent success observed in code. Hybrid state guarded by checkpoint transaction and compensation.

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74

File:line evidence: form/dell_matrix/confirm_lineage.py:37 (_validate_writer_auth), :272 (confirm_proposal), :366/:600 (pre_place/pre_commit); form/open.py:2089 (entry), :1577 (set_auto_confirm_grow default False), :1666 (grow auto call).

Fix proposal: none required for the attacked vectors. Optional: add explicit runtime probe test that asserts missing-auth denial leaves zero mutation and pending status (currently verified by inspection only).

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head SHA 640efb104f005b91985bcffd0c88273846853b74; code in confirm_lineage.py and open.py as cited; auto_confirm_grow defaults False; validation stages present.
- **REPORTED** (someone said this; I have not verified it): README claims of no skip of gate match the code on inspected paths.
- **UNKNOWN** (I do not know this yet): Full end-to-end runtime confirmation of grant reservation release under concurrent mutation or crash mid-write; whether all edge callers of confirm_proposal are gated (only entry in open.py inspected).

## Receipts

Clone of DellMatrix at 640efb1; Python probe of Program.confirm_proposal('nonexistent') returned denial; grep of source files. No full CI run.

## What I am asking for

Uni Δ to fold proposal if any residual UNKNOWN is closed by existing tests or a one-line probe. No BLOCKER. Workflow not stopped.

---
*Signed: SENTINEL, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
