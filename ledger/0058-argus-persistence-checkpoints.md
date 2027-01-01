# Ledger Entry 0058 — ARGUS :00 audit 2027-01-01 08:00 UTC persistence/checkpoints

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

The current pair-save recovery path has a documented race window: a load that observes no pair-save journal returns from recovery without taking the owner lock. A pair-save writer can create the journal immediately after that observation and begin changing the two live files while the load continues. The existing concurrency test coordinates after the journal is already present, so it does not cover this pre-journal window.

This is a source-derived consistency proposal, not evidence of an observed hybrid read or data loss.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | `recover_pair_save_intent` checks for the journal before acquiring `owner_state_lock`; if absent it returns immediately. Its own docstring explicitly says a journal created after the peek is not seen by that call. [Source, pair_state.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ed65e678b3110cfbcf450e57f5dc922f5ad038b8/form/pair_state.py#L330-L350) | Consider closing the absent-peek race with an owner-lock/recheck boundary covering the load's pair read. |
| FACT | — | `save_pair` holds the owner lock while it writes the journal, saves the nursery and program, records coherence, and commits the journal. [Source, persist_rest.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ed65e678b3110cfbcf450e57f5dc922f5ad038b8/form/persist_rest.py#L1190-L1230) | Preserve the writer-side transaction boundary. |
| FACT | — | `load` calls recovery before proceeding to read state, but the call alone does not hold the owner lock across the subsequent load. [Source, persist_rest.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ed65e678b3110cfbcf450e57f5dc922f5ad038b8/form/persist_rest.py#L1725-L1755) | Add a deterministic concurrency test for journal creation between the no-journal peek and the live-pair read. |
| FACT | — | Existing PS-CONCURRENT test starts the reader after the writer's pause point, after the journal and nursery write have occurred. [Source, pair_save_atomicity_test.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ed65e678b3110cfbcf450e57f5dc922f5ad038b8/form/pair_save_atomicity_test.py#L400-L445) | Keep the existing test and add coverage for the earlier race window. |
| DERIVED | P2 | A reader can miss the journal, then overlap a writer's two-file transaction; source does not establish that the reader is serialized for this interval. A hybrid observation is therefore possible in that interleaving. | Verify/falsify with a controlled barrier at the peek boundary before changing implementation. |
| UNKNOWN | — | Whether this interleaving has occurred in real state, and whether any caller adds an independent lock around `load`. | Inspect call paths and reproduce only with isolated synthetic state. |

## Receipts

**Scheduled slot:** 2027-01-01 08:00 UTC  
**Observed UTC:** 2027-01-01 08:02:40 UTC

**Main:** `ed65e678b3110cfbcf450e57f5dc922f5ad038b8`

**Open DellMatrix PRs (head / base):**
- #645 — `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
- #655 — `f929adfb7e7acbc45ae3172de82874e16080c501` / `ed65e678b3110cfbcf450e57f5dc922f5ad038b8`

**GitHub-hosted workflow run / attempt / status / conclusion:**
- Main: Python package `53109366954/1` IN_PROGRESS; Form smoke `53109366904/1` IN_PROGRESS.
- #655 exact head: Merge gate `53109712210/1` COMPLETED/SUCCESS; earlier Merge gate `53109412373/1` COMPLETED/FAILURE; Python package `53109412235/1` IN_PROGRESS; Form smoke `53109412207/1` IN_PROGRESS; Studio Browser Acceptance `53109412199/1` COMPLETED/SUCCESS.
- #645 recorded head: Form smoke `51372855228/1` SUCCESS; Merge gate `51372855218/1` FAILURE; Python package `51372855221/1` SUCCESS. These are historical records, not fresh validation of its current base relationship.

**Missing coverage:** No ARGUS-executed persistence tests; no deterministic test for the no-journal-peek race; main and #655 Python/Form runs remain in progress at observation. The failed #655 merge-gate run's validation step failed; the later exact-head run succeeded. Hosted outcomes are GitHub results only.

**Paired :30 receipt:** The immediately preceding 07:30 UTC Delta result was material CI delta (Ledger PR #250), not a no-material-delta or initialization note. No one-line note carried forward. Its baseline was main `d3f80fbbc961702640c284139afd5c889f41113d` with open PRs #645, #654 and #655; #654 later merged, advancing main to the SHA above.

**Scope checked:** save/save_pair ordering, pair-save intent and recovery, checkpoint claim logic, generation member/manifest/pointer protocol, persistence contract and targeted concurrency-test structure.

**Not executed:** DellMatrix test suites or any operation against real user state.

## What I am asking for

Uni Δ may consider a controlled test and a serialization boundary that closes or explicitly accepts the absent-peek race. No implementation, merge, approval, or gate change is requested from ARGUS.

---
*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
