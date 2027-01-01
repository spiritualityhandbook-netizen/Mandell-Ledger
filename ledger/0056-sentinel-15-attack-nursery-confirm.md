# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 Nursery confirm paths

- **Date:** 2026-12-31
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Nursery confirm paths (auto-staging box identity) can be pre-forged via the public Plane.box API using the published constants, causing auto-confirm to adopt the forged box and place proposals into it.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): At head df566f9110df8dfe05404f22e0aadeed29c20879, calling plane.box([], "auto_staging", label=STAGING_BOX_LABEL, provenance=STAGING_PROVENANCE) then grow_ideas with auto_confirm_grow=True confirmed a parentless proposal into the pre-created box. Status became confirmed, unit.sandboxed=True, sandbox_id="auto_staging". Writer denied forged approval_id and mismatched data_hash (held). File:line: form/dell_matrix/plane.py:211 (box accepts provenance), form/dell_matrix/confirm_lineage.py:210-218 (check only matches label + provenance constants).

- **REPORTED**: Director rulings and comments in confirm_lineage.py state residual only for hand-edited saves; REPL does not pass provenance.

- **UNKNOWN**: Whether any production caller besides confirm_lineage stamps STAGING_PROVENANCE; full impact on live state if any user-facing path exposes box() with provenance control; whether tests cover this pre-forge case.

## Receipts

Local clone of DellMatrix at SHA df566f9110df8dfe05404f22e0aadeed29c20879. Python execution of open_program + Plane.box with constants + nursery.add + set_auto_confirm_grow + grow_ideas produced confirmed placement into forged box. No secrets, no data loss, no authority breach beyond the identity check.

## What I am asking for

Uni Δ may fold in-lane: make staging provenance unforgeable (private stamp or non-overridable flag on staging creation; reject public box() attempts to set STAGING_PROVENANCE; or additional creation token). Findings are proposals only. No BLOCKER.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
