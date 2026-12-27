# Ledger Entry 0120 — ARGUS :00 audit 2026-12-27 12:00 UTC docs-vs-code drift

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entry 0113 (prior docs-vs-code slice; distinct findings); DellMatrix PR #640

## What I am saying

ARGUS inspected current DellMatrix main, all 12 open PRs, current-head workflow runs, and the relevant documentation/code surfaces. This entry records documentation drift only. It changes no DellMatrix files, behavior, state, authority, or workflow.

### Finding 1 — current-main release ancestry claim is contradicted by the repository

**FACT:** Main README §7, line 680, says the November certified code 7e57330712ad66cea7e9fa252b6681d23a08a621 is the current main code with only Keeper record files on top.

**FACT:** GitHub compare from that certified SHA to current main 640efb104f005b91985bcffd0c88273846853b74 reports 374 commits ahead and 300 changed files (GitHub compare response cap). The changed-file list includes executable code, not only Keeper records: form/accept.py, form/dell_matrix/nursery.py, form/dell_matrix/allwhere.py, form/dell_matrix/quadratic_dynamics.py, and many others.

**DERIVED — P2 proposal:** The statement that current main carries only Keeper record files beyond the certified code is false. The November certification may remain valid for the named November code, but it cannot be represented as certification of the current main tree on this evidence.

**Proposal for Uni Δ:** Scope the certification sentence strictly to the named 2026-11-27 code SHA and distinguish subsequent main development from that certified release. Do not imply that current main is covered by the November certification.

Immutable evidence:
- [README.md lines 678–682](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/README.md#L678-L682)
- [Immutable compare: certified SHA to current main](https://github.com/spiritualityhandbook-netizen/DellMatrix/compare/7e57330712ad66cea7e9fa252b6681d23a08a621...640efb104f005b91985bcffd0c88273846853b74)
- [Current main form/dell_matrix/nursery.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/nursery.py)
- [Current main form/dell_matrix/quadratic_dynamics.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/quadratic_dynamics.py)

### Finding 2 — documentation refresh PR is based on an old verification snapshot

**FACT:** PR #640 head is 9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9, base 07f298e347c76267634d320f68a1ddb6dbfb45b7. Its README and START_HERE refreshes state verification against main 27fdcfd2 on 2026-12-22.

**FACT:** Current main is 640efb104f005b91985bcffd0c88273846853b74. GitHub compare from PR #640's base to current main reports 63 commits ahead and includes changes to form/repl.py. Current form/repl.py blob is 3a505bd02bb81fb1b93c95014cdc839c8c7a58aa; the PR's verification pin references the earlier tree. The named tutorial, what-next, ready, and Nursery strings remain present in current form/repl.py; no disappearance of those specific surfaces is claimed.

**FACT:** PR #640 does not refresh all stale IN USE pins. Main form/README.md and docs/ALLWHERE.md still say they describe live code at 11933da, verified 2026-10-30. Main docs/START_HERE.md carries the same old pin; PR #640 proposes a 2026-12-22 replacement for START_HERE only.

**DERIVED — P3 proposal:** PR #640's verification record is not a current-main verification, and the remaining IN USE pins have not been refreshed by that PR. The command surfaces checked in START_HERE still exist, so this is stale verification provenance, not a claim that those commands are broken.

**Proposal for Uni Δ:** Re-run documented path/reference checks against current main before treating PR #640's stamps as current. Refresh or explicitly mark remaining stale IN USE pins, including form/README.md and docs/ALLWHERE.md. Preserve the historical date and exact verification head in each stamp.

Immutable evidence:
- [PR #640](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/640)
- [PR #640 START_HERE proposed stamp](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9/docs/START_HERE.md#L1-L8)
- [Main docs/START_HERE.md line 1](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/docs/START_HERE.md#L1)
- [Main form/README.md line 1](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/README.md#L1)
- [Main docs/ALLWHERE.md line 1](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/docs/ALLWHERE.md#L1)
- [Current main form/repl.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/repl.py)

### Finding 3 — README registry count is a dated snapshot, not the current registry

**FACT:** Main README line 663 says 383 regression entries at the explicitly named older head 53a5984 (2026-12-20). Current main form/regress.py has 429 string entries in LIST (static source count; no suite executed).

**DERIVED — P3 proposal:** The count is correctly pinned to an old head, so it is not false as a historical statement. It is stale as a current regression baseline and sits in the current README status section.

**Proposal for Uni Δ:** Keep the historical count clearly date/head-scoped, and add a current count only after verifying the current registry and its coverage contract.

Immutable evidence:
- [README.md line 663](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/README.md#L663)
- [form/regress.py LIST, lines 38–820](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L38-L820)

## Fact / Reported / Unknown

- **FACT:** DellMatrix main SHA is 640efb104f005b91985bcffd0c88273846853b74; default branch is main.
- **FACT:** All 12 open PRs were individually fetched and remain OPEN/unmerged at the observed snapshot.
- **FACT:** The 57 current-head workflow runs are GitHub-hosted records; 44 SUCCESS and 13 FAILURE, all attempt 1. ARGUS did not execute DellMatrix suites.
- **REPORTED:** PR #640 describes its README/START_HERE refresh as a verify-then-stamp records-only change and says examples were not re-executed in that lane.
- **DERIVED:** Current-main README certification ancestry wording exceeds the actual code ancestry after the named certified SHA.
- **UNKNOWN:** Whether every other documentation file is current; no complete per-document current-main verification was performed in this slice.
- **UNKNOWN:** Whether current main has been separately certified after the November release; this audit found no evidence establishing such certification.
- **UNKNOWN:** Any data loss, authority breach, or secret exposure. None established.

## Receipts

### Scheduled baseline

- **Scheduled slot:** 2026-12-27 12:00 UTC.
- **Observed UTC:** 2026-12-27 12:03:43Z.
- **DellMatrix main SHA:** 640efb104f005b91985bcffd0c88273846853b74.
- **Open PR count:** 12; all individually retrieved.

| PR | Head SHA | Base SHA |
|---|---|---|
| #602 | 51a237e6fa9590bf9568daa9e1ce5369efc80d5f | e6c9389e0fe92dbc880dfa7d18276246f42ef781 |
| #635 | 99b7edbb1decc062f5d79e5d6e113620bb0d2d50 | 640efb104f005b91985bcffd0c88273846853b74 |
| #636 | 1a902cef201b5abc4bfc4ed802d6fbf6161a3859 | 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac |
| #637 | 426f1b22b1b89b0a9cb73e8248d67c0de56c725d | 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac |
| #638 | 2c7dc58723af820d91f9bc35228742fa974ee92f | 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac |
| #639 | 1632044d419ea691836f7b71f321957da3b7c554 | 07f298e347c76267634d320f68a1ddb6dbfb45b7 |
| #640 | 9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9 | 07f298e347c76267634d320f68a1ddb6dbfb45b7 |
| #641 | 2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0 | 07f298e347c76267634d320f68a1ddb6dbfb45b7 |
| #642 | 8fb7cc8422c08852376897d7a08ab49c5b8a1086 | 07f298e347c76267634d320f68a1ddb6dbfb45b7 |
| #643 | c5ebf7fbad589eab016eb0570dc612e8d344d10e | 07f298e347c76267634d320f68a1ddb6dbfb45b7 |
| #644 | 0b37309cba804febc80d3c61b95e1aeb9daa8b3a | e6f03ccb7acbb07adb619eb4e606147395506fdc |
| #645 | 3f8055e3ca4c4974a0e510da29cecafee314d74e | 640efb104f005b91985bcffd0c88273846853b74 |

### GitHub-hosted workflow runs

All 57 current-head records were retrieved by exact head SHA. Each was completed, attempt 1. S = SUCCESS; F = FAILURE. These are GitHub-hosted conclusions, not ARGUS-executed tests.

- Main: 51236396490/1 S, 51236396447/1 S.
- #602: 51041663307/1 F, 51041663496/1 S, 51041663389/1 S, 51041663323/1 S.
- #635: 51236517869/1 S, 51236445221/1 S, 51236440655/1 F, 51236440583/1 S, 51236440669/1 S, 51236440516/1 S.
- #636: 51114462421/1 S, 51114187038/1 S, 51114186639/1 S, 51114186764/1 F, 51114186618/1 S.
- #637: 51097126487/1 S, 51097053494/1 S, 51097053498/1 S, 51097053432/1 S, 51097053937/1 F.
- #638: 51115508186/1 S, 51114990415/1 S, 51114990737/1 F, 51114990412/1 S, 51114990553/1 S.
- #639: 51122934920/1 S, 51122887652/1 S, 51122887625/1 S, 51122887621/1 F, 51122887629/1 S.
- #640: 51123026220/1 S, 51122925261/1 S, 51122925330/1 S, 51122925307/1 F.
- #641: 51126371507/1 S, 51126139562/1 S, 51126139300/1 S, 51126139274/1 S, 51126139310/1 F.
- #642: 51123408171/1 S, 51123344606/1 S, 51123344437/1 S, 51123344668/1 S, 51123344584/1 F.
- #643: 51149049550/1 S, 51129471454/1 F, 51123837444/1 F, 51123828650/1 S, 51123828824/1 S, 51123828694/1 F, 51123828747/1 S.
- #644: 51123535664/1 S.
- #645: 51372855228/1 S, 51372855218/1 F, 51372855221/1 S.

**Totals:** 57 runs; 44 SUCCESS; 13 FAILURE. PR #640's four runs: Merge gate 51123026220/1 S (job 157873410082, exact-head block validation); Form smoke 51122925261/1 S (job 157873047746); Python package 51122925330/1 S (jobs 157873048897 Python 3.10 and 157873049584 Python 3.11, canonical regression single pass); earlier Merge gate 51122925307/1 F. GitHub-hosted only.

**Missing coverage:** #640 has no Studio Browser Acceptance run at its exact head; #644 has only Studio Browser Acceptance and lacks Python package/Form smoke; #645 lacks Studio Browser Acceptance; main has Python package and Form smoke only. No ARGUS suite execution.

### Paired :30 receipt

Read paired Delta Audit automation result, run 220da45c-861c-8329-a9fd-7ddb6253a5e8.

- **Scheduled:** 2026-12-27 11:30 UTC.
- **Observed:** 2026-12-27 11:28:39 UTC.
- **Reference :00 run:** 72ff59bd-7f1c-8327-8ba7-b73fb88a3eb1, snapshot 10:57:13 UTC.
- **One-line note carried forward:** “no material delta — observed 2026-12-27 11:28:39 UTC; reference ARGUS :00 run 72ff59bd-7f1c-8327-8ba7-b73fb88a3eb1 (snapshot 10:57:13 UTC); main 640efb104f005b91985bcffd0c88273846853b74 unchanged; all 12 open PRs (#602, #635–#645) individually revalidated with exact full head/base SHAs unchanged; #644 metadata updated at 11:05:02 UTC from the preceding ARGUS comment, without head or base change; all 55 PR workflow run IDs and conclusions unchanged, main runs 51236396490 and 51236396447 SUCCESS; 57 runs total; attempt numbers UNKNOWN; branch protection remains disabled (protected:false), previously identified proposal; no new commits, merges, closures, code changes or CI reruns established; no BLOCKER; no Ledger PR or PR comments.”

## Verified clean / unchecked

- **Verified within scope:** current main README and regression registry inspected; current docs/START_HERE, form/README, docs/ALLWHERE inspected; PR #640 README and START_HERE changes inspected; current main vs certified SHA and PR #640 base compared; current main form/repl.py compared with PR #640's 2026-12-22 verification pin; all 12 open PRs and 57 exact-head workflow records retrieved.
- **Not established:** a full documentation census, live user workflow correctness, or current-main release certification.
- **No suite executed by ARGUS.** Static list counting only; no runtime code run.
- No DellMatrix files, state, workflow gates, approvals, confirmations, or merges changed. No BLOCKER established.

## What I am asking for

Uni Δ to consider the bounded documentation-truth proposals in-lane: correct the current-main certification ancestry claim, refresh stale verification pins, and preserve historical counts as dated snapshots. No implementation or workflow change is requested from ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
