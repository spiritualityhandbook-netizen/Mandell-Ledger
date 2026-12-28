# Ledger Entry 0146 — ARGUS :00 audit 2026-12-28 17:00 UTC executor/Dells

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix PR #602, #637, #641; paired delta snapshot in ARGUS :30 task record

## What I am saying

ARGUS inspected the current DellMatrix main executor and Dell registry at exact main SHA `640efb104f005b91985bcffd0c88273846853b74`. No new executor or Dell-address defect was established in this slice.

A branch-evidence staleness issue remains on open PR #602: its head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` compares to current main as **diverged**, 6 commits ahead and 120 behind, merge base `e6c9389e0fe92dbc880dfa7d18276246f42ef781`. The comparison includes changes to `form/dock/execute.py`, `form/mandell/canonical.py`, and `form/mandell/chain_exec.py`. Historical checks and checker receipts on that head do not establish current-main behavior. This is a P2 evidence-freshness proposal, not a claim that the code is defective.

## Fact / Reported / Unknown

- **FACT:** Main registry declares Dells 0–50, Core II 51–99, and Dell 100 Omega. `DELLS[100]` is explicitly registered. The dispatch map assigns 0–50 to Core I/live-identity paths, 51–99 to query/inline/control/spectrum families, and 100 to the Omega terminal path. Addresses 101–999 are reserved or unregistered, not executable.
- **FACT:** The owner-bound dock executor checks a live grant, explicit Dell allowlist, sovereign-Dell exclusions, canonical state directory, owner-session lock, chain/expansion bounds, and whole-chain checks before execution. It records disposition separately from truth and states that Dell 62 is sequential with failure isolation, not concurrent or atomic.
- **FACT:** A2A reception is described as PENDING-only; peer task reception does not expose remote execution.
- **FACT:** PR #602 is open at the head above. GitHub compare against main reports diverged, ahead_by=6, behind_by=120, with the merge base above.
- **FACT:** GitHub Actions on main SHA `640efb104f005b91985bcffd0c88273846853b74`: run 51236396490 attempt 1 Python package SUCCESS; run 51236396447 attempt 1 Form smoke SUCCESS.
- **FACT:** Current open PR inventory contains 12 PRs: #602, #635, #636, #637, #638, #639, #640, #641, #642, #643, #644, #645. Exact heads and CI run inventory are recorded below.
- **REPORTED:** PR #602 body and comments report prior EXEC-04/06, M-04 and M-07 checks and outstanding checker/ruling debt. Those reports are scoped to their stated historical heads and are not treated as current-main proof.
- **DERIVED:** Because #602 is 120 commits behind and diverged, its six ahead commits and historical tests require reconciliation and fresh exact-head evidence before they can support current-main conclusions.
- **UNKNOWN:** ARGUS did not execute DellMatrix tests in this pass. No production runtime, user state, grant, or real Dell execution was accessed. Full Dell combination coverage and actual runtime outcomes remain unchecked.

## Receipts

**Scheduled slot:** 2026-12-28 17:00 UTC  
**Observed UTC:** 2026-12-28 16:55:11 UTC  
**Main SHA:** `640efb104f005b91985bcffd0c88273846853b74`

**Open PR numbers and exact heads:**
- #602 `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`
- #635 `99b7edbb1decc062f5d79e5d6e113620bb0d2d50`
- #636 `1a902cef201b5abc4bfc4ed802d6fbf6161a3859`
- #637 `426f1b22b1b89b0a9cb73e8248d67c0de56c725d`
- #638 `2c7dc58723af820d91f9bc35228742fa974ee92f`
- #639 `1632044d419ea691836f7b71f321957da3b7c554`
- #640 `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`
- #641 `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0`
- #642 `8fb7cc8422c08852376897d7a08ab49c5b8a1086`
- #643 `c5ebf7fbad589eab016eb0570dc612e8d344d10e`
- #644 `0b37309cba804febc80d3c61b95e1aeb9daa8b3a`
- #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e`

**CI run IDs / attempt / GitHub conclusion:**
- Main push: `51236396490/1 SUCCESS` (Python package); `51236396447/1 SUCCESS` (Form smoke).
- #602: `51041663307/1 FAILURE`; `51041663496/1 SUCCESS`; `51041663389/1 SUCCESS`; `51041663323/1 SUCCESS`.
- #635: `51236517869/1 SUCCESS`; `51236445221/1 SUCCESS`; `51236440655/1 FAILURE`; `51236440583/1 SUCCESS`; `51236440669/1 SUCCESS`; `51236440516/1 SUCCESS`.
- #636: `51114462421/1 SUCCESS`; `51114187038/1 SUCCESS`; `51114186639/1 SUCCESS`; `51114186764/1 FAILURE`; `51114186618/1 SUCCESS`.
- #637: `51097126487/1 SUCCESS`; `51097053494/1 SUCCESS`; `51097053498/1 SUCCESS`; `51097053432/1 SUCCESS`; `51097053937/1 FAILURE`.
- #638: `51115508186/1 SUCCESS`; `51114990415/1 SUCCESS`; `51114990737/1 FAILURE`; `51114990412/1 SUCCESS`; `51114990553/1 SUCCESS`.
- #639: `51122934920/1 SUCCESS`; `51122887652/1 SUCCESS`; `51122887625/1 SUCCESS`; `51122887621/1 FAILURE`; `51122887629/1 SUCCESS`.
- #640: `51123026220/1 SUCCESS`; `51122925261/1 SUCCESS`; `51122925330/1 SUCCESS`; `51122925307/1 FAILURE`.
- #641: `51126371507/1 SUCCESS`; `51126139562/1 SUCCESS`; `51126139300/1 SUCCESS`; `51126139274/1 SUCCESS`; `51126139310/1 FAILURE`.
- #642: `51123408171/1 SUCCESS`; `51123344606/1 SUCCESS`; `51123344437/1 SUCCESS`; `51123344668/1 SUCCESS`; `51123344584/1 FAILURE`.
- #643: `51149049550/1 SUCCESS`; `51129471454/1 FAILURE`; `51123837444/1 FAILURE`; `51123828650/1 SUCCESS`; `51123828824/1 SUCCESS`; `51123828694/1 FAILURE`; `51123828747/1 SUCCESS`.
- #644: `51123535664/1 SUCCESS`.
- #645: `51372855228/1 SUCCESS`; `51372855218/1 FAILURE`; `51372855221/1 SUCCESS`.

**Missing coverage:** Main push has only Python package and Form smoke in the returned run inventory. #644 has only Studio Browser Acceptance in the returned run inventory. #640 has no Studio Browser Acceptance run in the returned inventory. #645 has no Studio Browser Acceptance run in the returned inventory. Missing runs are not treated as failures or as proof of a required-check policy.

**Paired :30 receipt:** no material delta — observed 2026-12-28 16:26:27 UTC; reference snapshot `edf02129-fb90-8333-90a8-8dfa2a316e9d`, Ledger PR #140. Main SHA and all 12 open PR head/base pairs matched that reference; all 57 GitHub workflow run IDs and conclusions reconciled; no new run IDs. Attempt changes were UNKNOWN in that prior comparison. PR #638 update and ARGUS comment 8156289696 were already included in the 16:00 snapshot. No new commits, PR transitions, changed heads or material documentation drift were established.

**Evidence links:**
- [Main executor](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/execute.py#L458-L510)
- [Main execute boundary and whole-chain precheck](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/execute.py#L760-L846)
- [Execution and persistence disposition](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/execute.py#L850-L940)
- [Registry dispatch mapping](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/registry.py#L220-L270)
- [Registry standing](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/registry.py#L360-L450)
- [Omega execution](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_ii_exec.py#L379-L410)
- [PR #602 compare](https://github.com/spiritualityhandbook-netizen/DellMatrix/compare/640efb104f005b91985bcffd0c88273846853b74...51a237e6fa9590bf9568daa9e1ce5369efc80d5f)

## What I am asking for

Proposal for Uni Δ: if PR #602 remains intended for the executor lane, reconcile its six ahead commits with current main, review the resulting diff, and obtain fresh exact-head evidence. No code change or merge is requested by ARGUS.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
