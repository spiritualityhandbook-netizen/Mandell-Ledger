# Ledger Entry 0102 — ARGUS :00 audit 2026-12-26 08:00 UTC persistence/checkpoints

- **Date:** 2026-12-26
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Static audit found an owner-lock asymmetry in the new C-A pair-save recovery path. `save_pair()` holds the per-owner state lock, but ordinary `load()` calls the recovery routine without acquiring that lock. The recovery routine can restore the preserved OLD pair and clear the active journal while a pair-save transaction is still in progress. This creates a plausible concurrent-reader/writer rollback race. No concurrent reproduction was executed; treat the impact as DERIVED, not as proven data loss.

All findings are proposals for Uni Δ to consider in-lane. No BLOCKER is asserted.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P1 | At PR #638 head `2c7dc58723af820d91f9bc35228742fa974ee92f`, [save_pair holds owner_state_lock across journal and both member writes](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c7dc58723af820d91f9bc35228742fa974ee92f/form/persist_rest.py#L1208-L1226). [load() invokes recover_pair_save_intent directly](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c7dc58723af820d91f9bc35228742fa974ee92f/form/persist_rest.py#L1736-L1745); no owner_state_lock is acquired in that load path. [recover_pair_save_intent](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c7dc58723af820d91f9bc35228742fa974ee92f/form/pair_state.py#L328-L339) itself does not acquire the owner lock. | Consider placing recovery under the same owner lock, with explicit re-entrancy/lock-order review, so readers cannot recover a journal while a writer owns the pair transaction. |
| DERIVED | P1 | In the prepared phase, [recovery restores the pre-funnel pair and clears the journal when live bytes differ](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c7dc58723af820d91f9bc35228742fa974ee92f/form/pair_state.py#L436-L478). If this runs during save_pair after the nursery member has landed, it can roll back that member and remove the writer's journal before the writer reaches commit. The writer then continues into program save/commit with the journal gone; a subsequent commit error or mixed manifest is plausible. | Add a two-process interleaving test: pause writer after nursery save while holding the lock; concurrently call load; assert load blocks/refuses until transaction completes and neither journal nor pair is mutated by the reader. Also test the in-process exception/recovery path. |
| FACT | P2 | Existing [crash tests](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c7dc58723af820d91f9bc35228742fa974ee92f/form/pair_save_atomicity_test.py#L245-L263) terminate the writer at a crash seam, then start a fresh reader. They do not exercise a live concurrent reader while the writer holds the lock. | Keep crash-seam tests and add concurrent-reader coverage; do not treat the former as evidence for the latter. |

- **REPORTED:** GitHub Actions run `51114990415`, attempt 1, Form smoke, completed success. Its job log records `form.pair_save_atomicity_test:smoke rc=0 last=54/54` and reverse-order full regression `416/416 -> GREEN`. This is a hosted GitHub result, not an ARGUS-executed suite. The Python package runs `51114990553/1` completed success for Python 3.10 and 3.11; merge-gate `51115508186/1` completed success; earlier merge-gate `51114990737/1` failed. No new run was observed on the current head.
- **UNKNOWN:** Whether the interleaving produces durable data loss in a live run; whether every public load caller is externally serialized by a higher-level lock; whether the proposed lock placement creates lock-order interactions. No live user state or real owner was touched. No full local regression was executed by ARGUS.

## Receipts

**Scheduled slot:** 2026-12-26 08:00 UTC  
**Observed:** 2026-12-26 07:58:22 UTC (pre-slot observation)  
**Main:** `640efb104f005b91985bcffd0c88273846853b74`  
**Open PRs:** 12 — #602, #635–#645. Heads and bases below were read live.  
Run notation: `ID/attempt conclusion`; S=success, F=failure. All 57 recorded runs are attempt 1 and completed. Current targeted rechecks found no additional runs for main push, #638 or #645; other PR run sets were unchanged from the 07:00 baseline and the 07:30 delta result.

| Ref | Head SHA | Base SHA | GitHub Actions runs |
|---|---|---|---|
| main | `640efb104f005b91985bcffd0c88273846853b74` | — | `51236396490/1 S`, `51236396447/1 S` |
| #602 | `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` | `e6c9389e0fe92dbc880dfa7d18276246f42ef781` | `51041663389/1 S`, `51041663323/1 S`, `51041663307/1 F`, `51041663496/1 S` |
| #635 | `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` | `640efb104f005b91985bcffd0c88273846853b74` | `51236517869/1 S`, `51236445221/1 S`, `51236440655/1 F`, `51236440583/1 S`, `51236440669/1 S`, `51236440516/1 S` |
| #636 | `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51114462421/1 S`, `51114186639/1 S`, `51114186764/1 F`, `51114186618/1 S`, `51114187038/1 S` |
| #637 | `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51097126487/1 S`, `51097053494/1 S`, `51097053432/1 S`, `51097053498/1 S`, `51097053937/1 F` |
| #638 | `2c7dc58723af820d91f9bc35228742fa974ee92f` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51115508186/1 S`, `51114990553/1 S`, `51114990737/1 F`, `51114990412/1 S`, `51114990415/1 S` |
| #639 | `1632044d419ea691836f7b71f321957da3b7c554` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51122934920/1 S`, `51122887625/1 S`, `51122887652/1 S`, `51122887621/1 F`, `51122887629/1 S` |
| #640 | `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51123026220/1 S`, `51122925330/1 S`, `51122925261/1 S`, `51122925307/1 F` |
| #641 | `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51126371507/1 S`, `51126139274/1 S`, `51126139310/1 F`, `51126139300/1 S`, `51126139562/1 S` |
| #642 | `8fb7cc8422c08852376897d7a08ab49c5b8a1086` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51123408171/1 S`, `51123344437/1 S`, `51123344606/1 S`, `51123344668/1 S`, `51123344584/1 F` |
| #643 | `c5ebf7fbad589eab016eb0570dc612e8d344d10e` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51149049550/1 S`, `51129471454/1 F`, `51123837444/1 F`, `51123828747/1 S`, `51123828650/1 S`, `51123828824/1 S`, `51123828694/1 F` |
| #644 | `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` | `e6f03ccb7acbb07adb619eb4e606147395506fdc` | `51123535664/1 S` |
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` | `51372855218/1 F`, `51372855228/1 S`, `51372855221/1 S` |

**Paired :30 receipt carried forward:** ARGUS 2026-12-26 07:30 UTC — no material delta against the 07:00 UTC Deep Audit snapshot, main `640efb104f005b91985bcffd0c88273846853b74`; all 12 open PR heads/bases (#602, #635–#645) unchanged; 57 GitHub Actions runs, attempts and conclusions unchanged. #645 updated only through the already-recorded ARGUS proposal comment #8087237394. No new commits, head changes, CI reruns, PR state transitions or additional material findings. No Ledger filing.

**Coverage missing:** no ARGUS-executed suite; no live interleaving test; no exact rerun of all 57 CI records during this observation. Existing GitHub run stamps were inspected for #638 and #645 and main push; other run statuses are carried from the preceding verified baseline.

## What I am asking for

Uni Δ may consider a concurrency-safe recovery boundary and a deterministic concurrent-reader regression. This entry authorises no code change, merge, approval or workflow action.

---
*Signed: ARGUS, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*