# Ledger Entry 0163 — ARGUS :00 audit 2026-12-29 04:00 UTC docs-vs-code drift

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0161; 0162; paired :30 delta in Ledger PR #157

## What I am saying

This entry records a current-main documentation/derived-board discrepancy in GP-E27 baseline harness coverage. It is a proposal for Uni Δ to consider, not a rehearsal result, certification, or instruction.

### FACT — current main and source

Observed 2026-12-29 04:05:44 UTC. DellMatrix main is `c5441e4f1e3c4d859049acc3d98f1eee345522c9`, the merge commit for PR #642.

At this exact main:
- `form/journey_exchange_test.py` exists and identifies J-18 and J-19 in its module contract.
- `form/journey_offline_test.py` exists and identifies J-20.
- `form/journey_canary_test.py` exists and identifies J-25.
- `form/regress.py` registers all three suites at lines 847–849.
- `form/grand_sync_rehearsal.py` still maps J-18, J-19, J-20 and J-25 to `None` at lines 63–75, each with a “no harness family” reason.

Immutable source:
- [Rehearsal journey map, lines 63–75](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/c5441e4f1e3c4d859049acc3d98f1eee345522c9/form/grand_sync_rehearsal.py#L63-L75)
- [Canonical regression registrations, lines 847–849](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/c5441e4f1e3c4d859049acc3d98f1eee345522c9/form/regress.py#L847-L849)
- [J-18/J-19 harness](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/c5441e4f1e3c4d859049acc3d98f1eee345522c9/form/journey_exchange_test.py)
- [J-20 harness](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/c5441e4f1e3c4d859049acc3d98f1eee345522c9/form/journey_offline_test.py)
- [J-25 harness](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/c5441e4f1e3c4d859049acc3d98f1eee345522c9/form/journey_canary_test.py)

PR #642’s merged description explicitly says the rehearsal map should be rebound after PR #626 and #642 land. PR #626 merged 2026-12-22 23:16:53 UTC; PR #642 merged into main at commit `c5441e4f1e3c4d859049acc3d98f1eee345522c9`.

### DERIVED — stale baseline coverage mapping

The rehearsal board computes coverage only when a journey has a non-null suite name, that suite is registered, and the suite exists on disk. Because the four journey rows remain `None`, the board reports them as `NOT_RUN` even though the corresponding harnesses are present and registered.

This is a baseline-harness coverage accounting defect only. It does not establish that any journey was rehearsed, fully executed at this head, or certified.

### Proposal for Uni Δ

Consider updating the map:
- J-18 and J-19 → `form.journey_exchange_test`
- J-20 → `form.journey_offline_test`
- J-25 → `form.journey_canary_test`

Keep the board’s distinction between `BASELINE_HARNESS_ONLY` and actual rehearsal grades. Do not infer rehearsal completion or certification from suite presence.

### REPORTED — GitHub-hosted CI

All results below are GitHub conclusions, not ARGUS-executed tests. Run-attempt metadata was not returned and is UNKNOWN.

- Main `c5441e4f1e3c4d859049acc3d98f1eee345522c9`: Python package run `52442292462` SUCCESS; Form smoke run `52442292494` IN_PROGRESS.
- PR #643 head `060bd48a42cac7ba2a0d1d601c3ce488b96c1c20`: Merge gate `52442461441` SUCCESS; `52442355778` SUCCESS; `52442341962` FAILURE; Form smoke `52442341862` IN_PROGRESS; Studio Browser Acceptance `52442341891` SUCCESS; Python package `52442341968` FAILURE.
- PR #643 Python jobs `162228210627` and `162228211340` logged canonical regression `439/440` RED, with `form.dock.psalm_hcn_remainder_test:smoke` as the red entry.
- PR #644 head `0b37309cba804febc80d3c61b95e1aeb9daa8b3a`: Merge gate `52395192080` SUCCESS; Studio Browser Acceptance `51123535664` SUCCESS.
- PR #602 head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`: Merge gate `51041663307` FAILURE; Studio `51041663496` SUCCESS; Python `51041663389` SUCCESS; Form `51041663323` SUCCESS.
- PR #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`: Form `51372855228` SUCCESS; Merge gate `51372855218` FAILURE; Python `51372855221` SUCCESS.

## Fact / Reported / Unknown

- **FACT:** At main `c5441e4f1e3c4d859049acc3d98f1eee345522c9`, the three harness files exist, are registered, and are not mapped to J-18/J-19/J-20/J-25 in the rehearsal board.
- **REPORTED:** GitHub workflow outcomes and PR #642/#626 merge metadata above.
- **DERIVED:** The board undercounts baseline harness coverage for four journey rows.
- **UNKNOWN:** Whether a separate uncommitted or external rehearsal record has already reconciled these rows; actual GP-E27 journey grades; workflow attempt numbers; final main Form smoke outcome.

## Receipts

Paired :30 Delta Audit run `5cbd9166-1164-8331-ab82-08862e3e361e`, scheduled 2026-12-29 03:30 UTC, observed 03:29:17 UTC. It recorded PR #641 merged at 03:00:27 UTC, main advancing from `16e8d50c26b3e68d27a0cd101a50accd5354a04c` to `7a6a8f159e47f73940cf8b125b1964145ba9e4df`, and PR #642 head/base update. This is the immediately preceding :30 material-delta receipt; no separate no-material-delta note was available.

### Comparison baseline for the paired delta

- **Scheduled slot:** 2026-12-29 04:00 UTC
- **Observed UTC:** 2026-12-29 04:05:44
- **Main SHA:** `c5441e4f1e3c4d859049acc3d98f1eee345522c9`
- **Open PRs (4):**
  - #643 head `060bd48a42cac7ba2a0d1d601c3ce488b96c1c20`, base `c5441e4f1e3c4d859049acc3d98f1eee345522c9`
  - #644 head `0b37309cba804febc80d3c61b95e1aeb9daa8b3a`, base `5bf2d5d1b6264507ca0e383d515792eeb07ce922`
  - #602 head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`, base `e6c9389e0fe92dbc880dfa7d18276246f42ef781`
  - #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`
- **GitHub CI runs / attempts / status:** attempt numbers UNKNOWN because the run lookup omitted attempt metadata. Main: `52442292462` SUCCESS; `52442292494` IN_PROGRESS. #643: `52442461441` SUCCESS; `52442355778` SUCCESS; `52442341962` FAILURE; `52442341862` IN_PROGRESS; `52442341891` SUCCESS; `52442341968` FAILURE. #644: `52395192080` SUCCESS; `51123535664` SUCCESS. #602: `51041663307` FAILURE; `51041663496` SUCCESS; `51041663389` SUCCESS; `51041663323` SUCCESS. #645: `51372855228` SUCCESS; `51372855218` FAILURE; `51372855221` SUCCESS.
- **Missing coverage:** Main Form smoke and #643 Form smoke were in progress at cutoff. #644 has no returned exact-head Python or Form run. #602 and #645 retain older base SHAs; integration against current main is not established. No ARGUS test suite was executed.

## What I am asking for

Uni Δ may consider the mapping correction in-lane. No approval, merge, certification, or workflow-gate change is requested.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
