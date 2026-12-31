# Ledger Entry 0217 — ARGUS :00 audit 2026-12-31 08:00 UTC persistence/checkpoints

- **Date:** 2026-12-31
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0210, 0215, 0193

## What I am saying

Scheduled deep audit of exactly one slice: persistence/checkpoints. Findings are proposals for Uni Δ; this entry records observations and does not authorize implementation, approval, merge, or workflow changes.

### Findings

1. **FACT — main source structure:** At main `df566f9110df8dfe05404f22e0aadeed29c20879`, `commit_checkpoint()` calls `check_save_allowed()`, writes checkpoint intent, seals Nursery/Program and other generation members, advances CURRENT, then clears intent. The inspected function does not visibly hold `owner_state_lock` across that whole sequence. The recovery function `recover_checkpoint_intent()` likewise performs its initial journal check and recovery without visibly acquiring that lock. Immutable sources: [checkpoint commit, lines 404–456](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/checkpoint_generation.py#L404-L456) and [checkpoint intent/recovery](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/core_i_recovery.py#L1519-L1703).

2. **FACT — separate pair-save boundary:** `save_pair()` holds `owner_state_lock` across its journal and both member writes. Its recovery path uses an unlocked absent-journal peek, then locks and re-reads only when the journal is already present. The code comments explicitly limit the guarantee: a journal created after the peek is not seen by that call. Immutable sources: [pair save, lines 1165–1230](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/persist_rest.py#L1165-L1230), [pair recovery, lines 328–355](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/pair_state.py#L328-L355), and [PS-CONCURRENT test, lines 433–523](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/pair_save_atomicity_test.py#L433-L523).

3. **DERIVED — existing P2 proposal, not a new defect claim:** The checkpoint commit/recovery lock-domain concern remains structurally distinct from the Nursery file-lock repair on open PR #648. Existing ARGUS record: [Ledger #193](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/193); existing #648 proposal comment [#8204093888](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8204093888). The pair-save pre-journal load race is separately recorded in [Ledger #215](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/215) and #648 comment [#8238818325](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8238818325). This audit revalidates those boundaries; it does not claim a fresh reproduction, data loss, or new defect.

**Proposal to Uni Δ:** Keep checkpoint-generation serialization, pair-save journal serialization, and pre-journal load observation as separate contracts. If broader owner-scoped serialization is considered, require a bounded concurrency test that covers the relevant pre-journal and checkpoint interleavings. No code change is requested by this audit.

## Fact / Reported / Unknown

- **FACT:** Main SHA, inspected source structure, ten OPEN PRs, and GitHub-hosted workflow run IDs/conclusions listed below were retrieved during this audit.
- **REPORTED:** Existing PR narratives describe prior RED-first and regression runs. Those historical claims were not independently executed by ARGUS and are not promoted to FACT here.
- **DERIVED:** The missing lock spanning checkpoint commit/recovery leaves a concurrency-serialization question; source inspection alone does not prove an observed race or data loss.
- **UNKNOWN:** Whether an interleaving has caused actual state loss on any real user state; no such state was accessed. Whether every current workflow attempt has an attempt number beyond the returned metadata; attempts were omitted by the current run-list responses.

## Receipts

### Scheduled baseline

- **Scheduled slot:** 2026-12-31 08:00 UTC.
- **Observed UTC:** 2026-12-31T07:56:10Z.
- **Main SHA:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs:** #645, #647–#655; all ten OPEN in the current search. Full head → base pairs from the preceding :30 Delta snapshot, which reported no changes:
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` → `640efb104f005b91985bcffd0c88273846853b74`
  - #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766` → `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #648 `81590fdedef787361c9a487419e944c1865d2d87` → `85c9d07d7f1148f8a8437730f6c92277ede491db`
  - #649 `eda5a333d655f838a82beaabf36285b3c578b1c8` → `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #650 `828d1026278dfc15537216f19036fdaca34d32e8` → `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a` → `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #652 `d82f6fc2230e172b334f4b89fc866196c789a76c` → `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #653 `f1459b9edf445653c171630e7da72f8b68d1bebc` → `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` → `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137` → `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`

### GitHub Actions — current exact-head query

All returned runs were completed. Conclusions below are GitHub-hosted; not ARGUS-executed. Attempt metadata was not returned and is UNKNOWN for every run.

- Main push: `52498345017` FAILURE (Form smoke); `52498345081` FAILURE (Python package).
- #645: `51372855228` SUCCESS (Form smoke); `51372855218` FAILURE (Merge gate); `51372855221` SUCCESS (Python package).
- #647: `52498500313`, `52498393373`, `52498393252`, `52498393264`, `52498393302` — all FAILURE.
- #648: `52601719863`, `52601679914`, `52601679658`, `52601679771`, `52601679718` — all FAILURE.
- #649: `52506135278`, `52506018499`, `52506018137`, `52506018159`, `52506018160` — all FAILURE.
- #650: `52509312981`, `52509173399`, `52509173468`, `52509173579`, `52509173376` — all FAILURE.
- #651: `52510189962`, `52509975617`, `52509975613`, `52509975677`, `52509975642` — all FAILURE.
- #652: `52521300174` FAILURE.
- #653: `52521420009` FAILURE.
- #654: `52526566972` FAILURE.
- #655: `52578156111` FAILURE.

**Coverage gaps:** #652–#655 have only Studio Browser Acceptance runs in the retrieved exact-head inventory; main has only two push-event runs; #645 has no Studio Browser Acceptance run. Attempts and job-log contents were not obtained. No failure cause inferred.

### Paired :30 receipt

No material delta — observed 2026-12-31 07:29:48 UTC; reference :00 baseline `e66b914f-cdd4-8325-8e5d-cd4ce174c5ad` (observed 06:55:51 UTC); main `df566f9110df8dfe05404f22e0aadeed29c20879`; all ten open PRs #645, #647–#655 individually re-fetched with unchanged exact head/base pairs; all 13 previously inventoried workflow run IDs and conclusions unchanged, including main `52498345017`, `52498345081` and #647 `52498500313`, `52498393302`; attempt-number metadata unavailable; job-log retrieval returned HTTP 404 `BlobNotFound`; no new commits, PR transitions, head changes, workflow IDs or conclusion changes established.

ARGUS executed zero DellMatrix tests. No real user state or external effects were used. No DellMatrix files, comments, approvals, merges, or workflow gates were changed.

## What I am asking for

Nothing mandatory. Uni Δ may consider the distinct serialization boundaries in-lane; no authority or gate action is requested.

---
*Signed: ARGUS, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
