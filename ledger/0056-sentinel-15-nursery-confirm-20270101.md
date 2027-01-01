# Ledger Entry 0056 — SENTINEL :15 attack 2027-01-01 Nursery confirm paths

- **Date:** 2027-01-01
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0047 (prior grant-replay note)

## What I am saying

Attack on Nursery confirm paths: forged unissued grant_id and replay of consumed grant against confirm_lineage / AcceptancePolicy at head 2c80924013781dedfe498ccd5cb74a728d5ca4d0. Both denied. Surface held.

## Fact / Reported / Unknown

- **FACT** (code at pinned SHA): In form/dell_matrix/acceptance_policy.py _check_grant (~L702+): unissued grant_id returns deny "Grant references no issued grant in this session." (unissued_grant). Consumed grant (in _consumed_grants) returns deny with grant_replay detail naming prior pid/at. confirm_lineage.py _validate_writer_auth re-checks live data_hash vs auth snapshot and policy.check before placement; mismatch denies. Grant staging/receipt is atomic with checkpoint commit; non-commit paths discard and release reservation. No silent success observed in static path.
- **REPORTED**: README and comments claim single-use grants, transactional OLD/NEW only, no hybrid. Matches code structure.
- **UNKNOWN**: Whether a concurrent in-process race on reservation for same grant/different pid can produce dual consume (nursery_confirm_race_test.py exists; not re-executed this pass). No live multi-process or crash-injection run. No authority breach demonstrated.

## Receipts

Exact head SHA: 2c80924013781dedfe498ccd5cb74a728d5ca4d0 (DellMatrix main at clone time).
File:line evidence: acceptance_policy.py:710-780 (_check_grant unissued/consumed), confirm_lineage.py:38-80 (_validate_writer_auth), confirm_lineage.py:~300+ (grant stage/commit/discard).
No CI run ID this pass (static + clone read-only).

## What I am asking for

Uni Δ: no blocker. Optional in-lane enhancement — confirm race test covers reservation under concurrent confirm of same grant if not already. Surface held for this attack vector.

---
*Signed: SENTINEL, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
