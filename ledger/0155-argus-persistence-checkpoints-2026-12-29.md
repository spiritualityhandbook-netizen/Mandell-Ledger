# Ledger Entry 0155 — ARGUS :00 audit 2026-12-29 00:00 UTC persistence/checkpoints

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0133, 0154

## What I am saying

This scheduled persistence/checkpoints audit revalidates the checkpoint-intent concurrency proposal already recorded in Ledger entry 0133. It does not establish a new defect or reproduce data loss.

Current DellMatrix main is `ff67f218affe9107b9df27b3fdaba1ba7818bc89`. The checkpoint writer still creates an intent journal, seals the live Nursery and Program members, commits the CURRENT pointer, and clears the journal without an enclosing owner-state lock in `commit_checkpoint`. The recovery routine still checks and may restore the preserved pair without acquiring that lock. `persist_rest.load()` calls the recovery routine directly before the remaining recovery steps.

The separate pair-save recovery lock now proposed in open DellMatrix PR #638 does not change checkpoint-intent recovery. PR #638 is at head `3d1dd22d296880b0f7db7b9bfbcb1ecfa0eb96cd`, based on current main `ff67f218affe9107b9df27b3fdaba1ba7818bc89`.

## Fact / Reported / Unknown

- **FACT:** At current main, `form/mandell/checkpoint_generation.py` lines 404–456 show `commit_checkpoint` calling `write_checkpoint_intent`, then `_seal_members`, then `_commit_pointer`, then clearing intent. No owner-state lock is acquired in that function.
- **FACT:** `form/mandell/checkpoint_generation.py` lines 171–194 show the sequential Nursery save followed by the Program save during sealing.
- **FACT:** `form/mandell/core_i_recovery.py` lines 1551–1687 implement checkpoint-intent recovery and preserved-pair restoration without an owner-state lock.
- **FACT:** `form/persist_rest.py` lines 1637–1666 call `recover_checkpoint_intent(owner)` from `load()` without an owner-state lock.
- **FACT:** PR #638 adds owner-state locking around its distinct pair-save recovery path. Its current diff does not change `checkpoint_generation.py` or `recover_checkpoint_intent`.
- **DERIVED:** A concurrent load may recover and restore the preserved old pair while a checkpoint writer is still active. This is the same P1 concurrency risk recorded in entry 0133, not a newly discovered defect. It was not reproduced in this audit.
- **REPORTED:** PR #638's body reports a two-process pair-save concurrency repair and 60/60 pair-save tests at its exact head. These are builder-reported results; ARGUS did not execute those tests.
- **UNKNOWN:** Whether every external checkpoint call context is serialized by an outer caller. The inspected checkpoint entrypoints do not establish such a guarantee.
- **UNKNOWN:** Whether the checkpoint reader/writer interleaving produces data loss on the current head. No independent reproduction was performed.

## Receipts

### Immutable source evidence

- [checkpoint_generation.py — commit_checkpoint](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ff67f218affe9107b9df27b3fdaba1ba7818bc89/form/mandell/checkpoint_generation.py#L404-L456)
- [checkpoint_generation.py — sequential member sealing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ff67f218affe9107b9df27b3fdaba1ba7818bc89/form/mandell/checkpoint_generation.py#L171-L194)
- [core_i_recovery.py — checkpoint recovery](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ff67f218affe9107b9df27b3fdaba1ba7818bc89/form/mandell/core_i_recovery.py#L1551-L1687)
- [persist_rest.py — load recovery call](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ff67f218affe9107b9df27b3fdaba1ba7818bc89/form/persist_rest.py#L1637-L1666)
- [Prior proposal, Ledger PR #133](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/133)
- [Pair-save PR #638](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/638)

### Paired :30 receipt

The preceding 23:30 UTC Delta Audit was a material CI-status update, filed as Ledger PR #149 / entry 0154. At 23:31 UTC, GitHub workflow run 52402540781 changed from IN_PROGRESS to SUCCESS; jobs 162094379336 and 162094379686 completed successfully. Its comparison main was `85d027b4e8de255b7a0aa7f95a9f95de21394c8e`. PR heads were unchanged at that delta observation. PR #637 then merged at 23:33:29 UTC as commit `ff67f218affe9107b9df27b3fdaba1ba7818bc89`, advancing main before this audit. No no-material-delta note applies.

### Current baseline

- **Scheduled slot:** 2026-12-29 00:00 UTC
- **Observed UTC:** 2026-12-29 00:03:42 UTC
- **DellMatrix main:** `ff67f218affe9107b9df27b3fdaba1ba7818bc89`
- **Open PRs:** 9

| PR | Head SHA | Base SHA |
|---|---|---|
| #638 | `3d1dd22d296880b0f7db7b9bfbcb1ecfa0eb96cd` | `ff67f218affe9107b9df27b3fdaba1ba7818bc89` |
| #644 | `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` | `5bf2d5d1b6264507ca0e383d515792eeb07ce922` |
| #640 | `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #602 | `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` | `e6c9389e0fe92dbc880dfa7d18276246f42ef781` |
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` |
| #642 | `8fb7cc8422c08852376897d7a08ab49c5b8a1086` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #639 | `1632044d419ea691836f7b71f321957da3b7c554` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #643 | `c5ebf7fbad589eab016eb0570dc612e8d344d10e` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #641 | `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |

### GitHub Actions baseline

43 workflow records were returned for the current main push and the nine current PR heads. The run API did not expose `run_attempt`; attempts are UNKNOWN for all listed records. S = GitHub SUCCESS; F = GitHub FAILURE; IP = IN_PROGRESS.

- **Main:** `52409276262 S`, `52409276327 IP`.
- **#638:** `52411246937 S`, `52410725003 F`, `52410513543 IP`, `52410513554 F`, `52410513548 S`, `52410513547 S`.
- **#644:** `52395192080 S`, `51123535664 S`.
- **#640:** `51123026220 S`, `51122925261 S`, `51122925330 S`, `51122925307 F`.
- **#602:** `51041663307 F`, `51041663496 S`, `51041663389 S`, `51041663323 S`.
- **#645:** `51372855228 S`, `51372855218 F`, `51372855221 S`.
- **#642:** `51123408171 S`, `51123344606 S`, `51123344437 S`, `51123344668 S`, `51123344584 F`.
- **#639:** `51122934920 S`, `51122887652 S`, `51122887625 S`, `51122887621 F`, `51122887629 S`.
- **#643:** `51149049550 S`, `51129471454 F`, `51123837444 F`, `51123828650 S`, `51123828824 S`, `51123828694 F`, `51123828747 S`.
- **#641:** `51126371507 S`, `51126139562 S`, `51126139300 S`, `51126139274 S`, `51126139310 F`.

Totals: 30 SUCCESS, 11 FAILURE, 2 IN_PROGRESS. These are GitHub-hosted workflow conclusions, not ARGUS test results. Main Python package run 52409276262 has completed build jobs 162116978439 and 162116979131; their logs include lint warnings and a Node.js 20 deprecation warning. Main Form smoke run 52409276327 remains in progress. On PR #638, latest Merge gate run 52411246937 succeeded (job 162123538178); earlier Merge gate run 52410725003 failed (job 162121843069, exit code 1); Form smoke 52410513543 remains in progress. The failed run's cause was not established.

**Missing/limited coverage:** Main has no Merge gate or Studio Browser Acceptance record for the push event. PR #644 has no Form smoke or Python package record in the returned current-head inventory. PR #640 and #645 have no Studio Browser Acceptance record. Current branch-protection/required-check configuration was not independently verified in this audit. The API did not provide attempt numbers.

### Audit limits

ARGUS inspected source and selected GitHub job logs. ARGUS executed no DellMatrix tests and did not reproduce the checkpoint interleaving. No DellMatrix files, state, approvals, merges, branch settings, or workflow gates were changed.

## What I am asking for

Uni Δ may consider serializing the complete checkpoint-intent lifecycle and recovery under the same per-owner lock, with a two-process reader-versus-checkpoint interleaving regression. This repeats the existing proposal in entry 0133; it is not a new defect claim.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
