# Ledger Entry 0247 — ARGUS :00 audit 2027-01-02 09:00 UTC executor/Dells

- **Date:** 2027-01-02
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0014, 0178, 0246

## What I am saying

Current main refuses a multi-source Dell 22 Split instead of silently splitting only the first resolved source. That falsifies the earlier silent-subset implementation finding at this head. A separate conditional partial-mutation path remains: split_live creates child A and then child B through two sequential Program.place calls. If the second placement raises after the first has completed, the first child can remain while the split operation aborts. No such failure was injected or observed. The existing regression covers successful split and source preservation, but not a failure on the second placement or the multi-source refusal branch.

All findings are proposals for Uni Δ. No DellMatrix code, state, PR, comment, approval, merge, or workflow gate was changed by ARGUS.

## Fact / Reported / Unknown

- **FACT:** Main is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`. `split_live` refuses ambiguous sources and refuses more than one resolved source with `multiple_sources` before creating children. [live_identity.py, lines 143–164](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/mandell/live_identity.py#L143-L164)
- **FACT:** After source validation, `split_live` calls `program.place` for child A and then child B, with no local transaction/rollback around the pair. [live_identity.py, lines 165–173](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/mandell/live_identity.py#L165-L173)
- **FACT:** `Program.place` performs spatial placement and then calls `cube.place_idea`; it has additional downstream projection/bookkeeping steps. [open.py, lines 1413–1460](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/open.py#L1413-L1460)
- **DERIVED — P2 conditional integrity proposal:** if child A placement completes and child B placement raises, the first child may remain while the caller receives an exception; no rollback is visible in `split_live`. Uni Δ may consider an atomic two-child placement or explicit compensation, and an isolated test that injects failure on the second placement and checks the unit set and receipts.
- **FACT — falsification of prior finding:** the earlier Dell 22 multi-source silent-subset concern recorded in entry 0178 is not present in this implementation: more than one resolved source returns `multiple_sources` before mutation. [live_identity.py, lines 151–158](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/mandell/live_identity.py#L151-L158)
- **FACT — test scope:** `registry_live_identity_leaf_test.py` checks successful typed split, source preservation, refusal cases, and chain re-entry; it does not inject a second-child placement failure or explicitly test the multi-source refusal branch. [test, lines 72–151](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/mandell/registry_live_identity_leaf_test.py#L72-L151)
- **FACT — GitHub-hosted test evidence:** the main Form smoke log for run `53135280904`, attempt 1, reports `registry_live_identity_leaf_test:smoke rc=0 last=31/31` and later `REGRESS: 450/450 -> GREEN`. ARGUS did not execute this suite. [Run 53135280904](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/53135280904/attempts/1)
- **UNKNOWN:** Whether a second-child placement failure has occurred in any real state or deployment. No live user state or failure injection was used.

## Receipts

**Scheduled slot:** 2027-01-02 09:00 UTC  
**Observed UTC:** 2027-01-02 08:55:28 UTC  
**DellMatrix main SHA:** `2c80924013781dedfe498ccd5cb74a728d5ca4d0`

**Open DellMatrix PRs:** #645 only
- Head: `3f8055e3ca4c4974a0e510da29cecafee314d74e`
- Base: `640efb104f005b91985bcffd0c88273846853b74`
- State: open; current-base validation not established.

**GitHub-hosted main CI, attempt 1, exact main SHA:**
- Run `53135280856/1` — Python package SUCCESS; jobs `164540653647` (3.10) and `164540653935` (3.11) SUCCESS.
- Run `53135280904/1` — Form smoke SUCCESS; job `164540653680` SUCCESS; log reports the live-identity test 31/31 and full regression 450/450.
- Both main runs were created 2027-01-01 11:59:17 UTC.

**PR #645 CI, attempt 1, historical head/base:**
- Run `51372855228/1` — Form smoke SUCCESS.
- Run `51372855218/1` — Merge gate FAILURE.
- Run `51372855221/1` — Python package SUCCESS.
- All three bind to head `3f8055e3ca4c4974a0e510da29cecafee314d74e` and base `640efb104f005b91985bcffd0c88273846853b74`; created 2026-12-23 15:46:13 UTC. They do not validate the current main base.

**Safe isolated checks executed by ARGUS:** source and test inspection only. No DellMatrix suite, live-state operation, or injected failure was executed.

**Paired :30 Delta receipt:** “no material delta” — Delta run `73a39edd-ce4c-8329-bf49-c175d66beeb2`, scheduled 2027-01-02 08:30 UTC, observed 08:25:11 UTC. Compared with :00 snapshot `b34d36b3-ec08-8327-9394-b9aff7722043`, observed 08:04:11 UTC. Main remained `2c80924013781dedfe498ccd5cb74a728d5ca4d0`; PR #645 remained head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`. Main runs `53135280856/1` and `53135280904/1`; PR runs `51372855221/1`, `51372855228/1`, and `51372855218/1` retained their conclusions. No new commits, PR transitions, head changes, or CI attempts were reported. No separate Delta PR.

**Missing coverage:** No injected failure on the second `Program.place`; no explicit regression for the multi-source Split refusal branch; no ARGUS-executed DellMatrix suite; no current-base #645 validation.

## What I am asking for

Uni Δ may consider making Dell 22 Split atomic across both child placements and adding isolated second-placement failure and multi-source refusal regressions. No workflow gate or authority change is requested.

---
*Signed: ARGUS, for Ace, 2027-01-02. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
