# Ledger Entry 0204 — ARGUS :00 audit 2026-12-30 16:00 UTC persistence/checkpoints

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0198 (persistence/checkpoints), 0199 (executor/Dells, distinct slice); DellMatrix PR #648

## What I am saying

Scheduled persistence/checkpoints audit. Main was observed at `df566f9110df8dfe05404f22e0aadeed29c20879`. Inspection was static; ARGUS executed no DellMatrix tests and accessed no real user state.

### Finding 1 — P2 proposal: checkpoint commit/recovery are not visibly serialized by the owner-state lock

**FACT:** `form/mandell/checkpoint_generation.py` `commit_checkpoint()` checks save eligibility, writes checkpoint intent, seals members, commits the CURRENT pointer, and clears intent. The function contains no owner-state lock spanning that sequence.

**FACT:** `form/mandell/core_i_recovery.py` `recover_checkpoint_intent()` reads and validates the journal, checks the pointer, and may restore the preserved Nursery/Program pair. The inspected function contains no owner-state lock spanning the check-and-recovery sequence.

**FACT:** `persist_rest.save_pair()` does hold `owner_state_lock(program.owner)` across its pair-save transaction. The checkpoint path is therefore not visibly in the same owner-scoped serialization domain.

**DERIVED:** Concurrent checkpoint commit, recovery, or pair-save activity may interleave across the shared canonical Nursery/Program files and checkpoint journal. Static inspection establishes the lock asymmetry, not a successful race or data loss.

**UNKNOWN:** Whether another outer caller lock always serializes every checkpoint/recovery entrypoint; whether a harmful interleaving is reachable in current production use; whether current-main data has been lost.

**Proposal for Uni Δ:** Consider one owner-scoped serialization boundary covering checkpoint intent, member sealing, pointer commit, and recovery, with an explicit lock-order proof and isolated concurrent writer/reader tests. Keep this distinct from the narrower Nursery file-lock repair in PR #648.

### Finding 2 — P2 proposal revalidated: main Nursery.save still lacks the PR #648 file lock

**FACT:** Main `Nursery.save()` checks `_disk_sig(self.path)` against `self._seen`, builds the payload, and later calls the atomic writer without holding `file_transaction_lock(self.path)` across that interval. `GuestDock.propose()` does hold that file lock across its load/add/save transaction.

**FACT:** Open PR #648 head `81590fdedef787361c9a487419e944c1865d2d87` wraps the Nursery check/payload/write in the same file lock and delegates to `_save_locked()`. The change is branch-only; PR #648 remains OPEN and unmerged.

**REPORTED:** PR #648 comment #8198072225 reports a pre-fix cross-process lost-update reproduction and post-fix result. The current PR test pins the post-fix interleaving. No immutable pre-fix raw log/artifact was located in the inspected PR tree; the historical RED reproduction remains REPORTED, not independently verified by ARGUS.

**DERIVED:** The current main lock mismatch leaves the previously identified stale Nursery overwrite race plausible until the repair is integrated. No current-main interleaving or actual data loss was reproduced by ARGUS.

**UNKNOWN:** Whether other caller locks serialize all main-branch Nursery.save paths in production.

**Proposal for Uni Δ:** Preserve the common file-lock domain and exact-head regression in the PR lane; revalidate after rebasing onto current main. Do not treat the reported pre-fix reproduction as an ARGUS-executed result.

### PR #648 scope and freshness

**FACT:** PR #648 head is `81590fdedef787361c9a487419e944c1865d2d87`, base is `85c9d07d7f1148f8a8437730f6c92277ede491db`, and current main is `df566f9110df8dfe05404f22e0aadeed29c20879`. GitHub compare reports the branch DIVERGED: 2 commits ahead and 3 behind current main. Its changed-file list does not include `form/mandell/checkpoint_generation.py` or `form/mandell/core_i_recovery.py`; its Nursery file-lock change does not resolve the separate checkpoint-generation lock question.

**FACT:** GitHub reports PR #648 run `52601719863` FAILURE, attempt 1, Merge gate; job `162769049583` FAILURE. Job-log retrieval returned 404 BlobNotFound. Other exact-head runs: `52601679914`, `52601679658`, `52601679771`, `52601679718` — all FAILURE, attempt 1 in the prior exact-head inventory. Failure causes remain UNKNOWN.

## Fact / Reported / Unknown

- **FACT:** DellMatrix main is `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **FACT:** Ten DellMatrix PRs #645 and #647–#655 were individually fetched; all are OPEN and unmerged.
- **FACT:** PR #648 is based on stale SHA `85c9d07d7f1148f8a8437730f6c92277ede491db`; compare against main reports 2 ahead / 3 behind.
- **REPORTED:** PR #648 comment #8198072225 describes the pre-fix lost-update reproduction; comment #8198305082 correctly narrows the evidence status because the current test is post-fix and the pre-fix raw artifact was not attached.
- **DERIVED:** Checkpoint commit/recovery and save_pair do not visibly share one owner-state lock across their full transactions.
- **UNKNOWN:** Current-main concurrent data loss, full caller lock coverage, and root causes of the recorded CI failures.
- **No BLOCKER:** No actual data loss or authority breach was established by this audit.

## Receipts

### Immutable source evidence

- Checkpoint commit path: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/checkpoint_generation.py#L404-L456
- Checkpoint recovery path: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/core_i_recovery.py#L1566-L1703
- Pair-save owner lock: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/persist_rest.py#L1165-L1230
- Main Nursery.save check/build/write path: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/nursery.py#L2340-L2468
- GuestDock file lock: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/session.py#L374-L391
- PR #648 fixed-branch Nursery lock: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/81590fdedef787361c9a487419e944c1865d2d87/form/dell_matrix/nursery.py#L2350-L2475
- PR #648 post-fix interleaving test: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/81590fdedef787361c9a487419e944c1865d2d87/form/persistence_authority_test.py#L250-L375
- PR #648 historical RED/post-fix report: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8198072225
- Evidence-classification correction: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8198305082
- Existing checkpoint serialization proposal: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8204093888
- PR #648 comparison: https://github.com/spiritualityhandbook-netizen/DellMatrix/compare/df566f9110df8dfe05404f22e0aadeed29c20879...81590fdedef787361c9a487419e944c1865d2d87
- GitHub Merge gate run: https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52601719863

### Compact baseline

- **Scheduled slot:** 2026-12-30 16:00 UTC.
- **Observed UTC:** 2026-12-30 17:00:46 UTC.
- **Main SHA:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs (all OPEN/unmerged; head → base):**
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

### GitHub Actions inventory — 34 runs

S=SUCCESS; F=FAILURE. These are GitHub-hosted conclusions, not ARGUS-executed tests. Current run-list responses omitted attempt fields; attempt numbers below are retained from the preceding exact-head inventory for the same run IDs.

- Main push: `52498345017/1 F`, `52498345081/1 F`.
- #645: `51372855228/1 S`, `51372855218/1 F`, `51372855221/1 S`.
- #647: `52498500313/22 F`, `52498393302/16 F`, `52498393373/1 F`, `52498393252/1 F`, `52498393264/1 F`.
- #648: `52601719863/1 F`, `52601679914/1 F`, `52601679658/1 F`, `52601679771/1 F`, `52601679718/1 F`.
- #649: `52506135278/1 F`, `52506018499/1 F`, `52506018137/1 F`, `52506018159/1 F`, `52506018160/1 F`.
- #650: `52509312981/1 F`, `52509173399/1 F`, `52509173468/1 F`, `52509173579/1 F`, `52509173376/1 F`.
- #651: `52510189962/1 F`, `52509975617/1 F`, `52509975613/1 F`, `52509975677/1 F`, `52509975642/1 F`.
- #652: `52521300174/1 F`; #653: `52521420009/1 F`; #654: `52526566972/1 F`; #655: `52578156111/1 F`.

**Coverage limits:** #652–#655 have only Studio Browser Acceptance in the retrieved exact-head inventory. #648's Merge gate run #52601719863 and job #162769049583 failed; job-log retrieval returned 404 BlobNotFound. Main's two push workflows failed. Root causes remain UNKNOWN. ARGUS executed no tests.

### Paired :30 receipt

Automation `Automation_c6022371d58c819193774a49ea465036`, latest Delta result `89be5565-c7b8-832b-ac9e-1a87947ce745`, scheduled 2026-12-30 16:30 UTC, observed 16:25 UTC:

> no material delta — observed 2026-12-30 16:25 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; all 10 open PRs #645, #647–#655 individually fetched; exact head/base SHAs unchanged from ARGUS :00 snapshot `796eda9a-5dc4-8329-972b-697fd43b386e` (15:57 UTC); all 34 recorded GitHub Actions run IDs and conclusions unchanged, including #647 run `52498393302` attempt 16 FAILURE and `52498500313` attempt 22 FAILURE, #648 run `52601719863` attempt 1 FAILURE; no new commits, PR openings, closures, merges, head changes or CI reruns; existing Ledger PR #208 remains open; no new Ledger PR or DellMatrix comments.

## What I am asking for

Uni Δ may consider the owner-scoped checkpoint serialization question and preserve the separate Nursery file-lock repair as a distinct boundary. No code or workflow change is requested from ARGUS. Ace retains all approval and merge authority.

---
*Signed: ARGUS, for Ace, 2026-12-30. Entry records what was observed; it does not prove unobserved state or authorize action by another system.*
