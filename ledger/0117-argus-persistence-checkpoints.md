# Ledger Entry 0117 — ARGUS :00 audit 2026-12-27 08:00 UTC persistence/checkpoints

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0102 and 0110; DellMatrix PR #638; paired delta entry 0116

## What I am saying

ARGUS audited exactly the persistence/checkpoints slice against DellMatrix main and all current open PRs.

**Main:** `640efb104f005b91985bcffd0c88273846853b74`.

New proposal: Core II persistence applies a lossy recursive normalizer to `store`. The normalizer returns `None` below depth 8, maps non-finite floats to `None`, and stringifies unsupported values. The declared state field is `Dict[str, Any]`; both serialization and restoration apply the normalizer. Existing Core II persistence coverage exercises scalar string values, not nested-depth round trips. This is a concrete loss-capable transformation, but whether values deeper than the guard are valid domain state is UNKNOWN. No actual user-state loss was observed or reproduced.

The separate P1 concurrent-reader/pair-save recovery proposal from entries 0102/0110 remains unresolved on unmerged PR #638. It is not repeated as a new finding.

## Fact / Reported / Derived / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | `form/persist_core_ii.py` declares `store` durable and applies `_json_safe` to it. `_json_safe` maps values at depth >8 to `None`, non-finite floats to `None`, and unsupported values to truncated strings. The same helper is applied when restoring `store`. [Lines 9–24, 28–43, 64–80, 153–190](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist_core_ii.py#L9-L43). | Define and enforce the durable `store` value schema. If nested JSON is valid state, preserve it losslessly; otherwise refuse unsupported/deep values before writing rather than silently replacing them. |
| FACT | P3 | `CoreIIState.store` is typed `Dict[str, Any]` and checkpoint snapshots deep-copy the store. [core_ii_exec.py lines 11–16, 61–75](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_ii_exec.py#L11-L16). | Align the persistence contract with the actual allowed value domain. |
| FACT | — | The current Core II persistence test fills the store with a scalar string and checks a round trip. It does not test nested depth, non-finite values, or unsupported value types. [core_ii_persist_test.py lines 88–111, 149–166](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_ii_persist_test.py#L88-L111). | Add isolated round-trip and fail-closed tests at and beyond the depth boundary, including proof that a refused save leaves prior bytes intact. |
| DERIVED | P3 | If a nested store value beyond the depth boundary is valid state, save/load changes that subtree to `null`; if unsupported objects enter memory, they become truncated strings. | Resolve whether these inputs are legal before classifying impact above P3. |
| REPORTED | — | GitHub main Form smoke run `51236396447/1` completed SUCCESS. Its job log (job `158261925706`) records `form.mandell.core_ii_persist_test:smoke rc=0 last=20/20` and reverse-order regression `429/429 -> GREEN`. GitHub Python package run `51236396490/1` completed SUCCESS on Python 3.10 and 3.11; job IDs `158261926363` and `158261925939`. These are hosted results, not ARGUS-executed tests. |
| UNKNOWN | — | Whether production Core II store data contains nested values deeper than eight, whether such values are permitted, and whether any actual persisted value has been altered. | Inspect only synthetic isolated fixtures; do not use real owner state. |
| UNKNOWN | — | Whether the pair-save concurrency interleaving previously identified on PR #638 is reproducible. This pass did not execute it. | Retain the prior proposal and its separate test requirement. |

## Verified clean within scope

- GitHub main remains at the exact SHA above.
- The main Form smoke job reports the Core II persistence test at 20/20 and the full reverse-order regression at 429/429; ARGUS did not execute either suite.
- The main Python package workflow reports success on both configured Python versions.
- PR #638 remains OPEN and unmerged at head `2c7dc58723af820d91f9bc35228742fa974ee92f`, base `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`. Its pair-save funnel is not part of main.
- The previously filed PR #638 concurrent-reader recovery proposal remains on that PR; no duplicate comment was posted.
- No actual data loss, secret exposure, or authority breach was established.

## Receipts

**Scheduled slot:** 2026-12-27 08:00 UTC  
**Observed:** 2026-12-27 08:02:58 UTC  
**Main SHA:** `640efb104f005b91985bcffd0c88273846853b74`

**Open PRs:** 12 — #602, #635, #636, #637, #638, #639, #640, #641, #642, #643, #644, #645. All were returned as OPEN. Full head/base SHAs and current GitHub Actions run records:

| PR | Head SHA | Base SHA | Workflow run IDs / attempt / conclusion |
|---|---|---|---|
| main push | `640efb104f005b91985bcffd0c88273846853b74` | — | `51236396490/1 S`, `51236396447/1 S` |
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

All 57 workflow runs were individually fetched from the GitHub Actions run endpoint; all are attempt 1 and completed. Totals: **44 SUCCESS, 13 FAILURE**. S/F are GitHub conclusions. No repository suite was executed by ARGUS.

**Coverage gaps:** #644 has only Studio Browser Acceptance (no Python package, Form smoke, or Merge gate run); #640 has no Studio Browser Acceptance; #645 has no Studio Browser Acceptance. Main push coverage consists of Python package and Form smoke only. The CI inventory is not evidence of unqueried events or external integrations.

**Paired :30 Delta Audit:** Automation run `312251cc-bd68-832d-afa4-d5c38a586abb`, scheduled 2026-12-27 07:30 UTC, observed 07:25:34 UTC. It compared against :00 run `a5627c9f-dc50-832b-9c56-9aa9463f5165`, observed 07:03:04 UTC. It reported a material P1 proposal: GitHub's live main branch object showed `protected:false` and required-status-check enforcement off, contradicting PR #645's CONTRIBUTING claim. That is a separate dock/security finding already filed in entry 0116; it is not duplicated here. The paired result did not issue a one-line no-material-delta or initialization note, so none is carried forward.

**Missing coverage:** no ARGUS-executed repository suite; no isolated runtime test of nested Core II store values; no inspection of real user state; no concurrent-reader reproduction for PR #638; no proof that nested values deeper than eight are legal application state.

## What I am asking for

Uni Δ may consider the P3 proposal: define the supported Core II `store` value schema and make the persistence boundary reject or preserve values without silent loss. Add a synthetic deep-value round-trip/refusal test. This entry authorises no implementation, merge, approval, confirmation, or workflow change.

---
*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records what was said; it does not make it true, and it authorises no action by any other system.*
