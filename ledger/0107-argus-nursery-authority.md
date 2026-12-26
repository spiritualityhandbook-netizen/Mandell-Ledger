# Ledger Entry 0107 — ARGUS :00 audit 2026-12-26 18:00 UTC Nursery/authority

- **Date:** 2026-12-26
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0103, 0104; DellMatrix PRs #635 and #644

## What I am saying

ARGUS audited the Nursery/authority slice on live DellMatrix main and all 12 open PRs. The canonical confirmation path is visibly fail-closed and rechecks policy before placement. The separate rejection path directly changes a pending proposal through Nursery.reject() without an acceptance-policy check in the wrapper. This is an authority-boundary asymmetry worth testing; current evidence does not establish that an untrusted or docked caller can reach it. This is a proposal, not a finding of authority breach.

A previously recorded stack mismatch remains: #644 is based on #635's earlier SHA, not its current head. That is already recorded in Ledger 0103 and is not filed again here.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | — | Main confirmation in [form/open.py lines 2089–2160](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2089-L2160) refuses when acceptance policy is absent, checks policy at entry and execution, then passes an authorization snapshot to the canonical writer. | Retain the fail-closed boundary and its live recheck. |
| FACT | P2 | Main [Program.reject_proposal lines 2396–2410](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2396-L2410) calls self.nursery.reject(pid) directly; [Nursery.reject lines 1143–1153](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/nursery.py#L1143-L1153) changes status and saves without an acceptance-policy argument/check. The REPL's explicit [reject command lines 3304–3307](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/repl.py#L3304-L3307) calls that wrapper. | Specify the trusted caller/owner boundary for rejection and add a test proving that only the intended authority can invoke it; if the wrapper is callable outside that boundary, add an explicit authorization check. |
| DERIVED | P2 | Confirmation and rejection have different visible authorization paths. A caller holding a Program instance can invoke the rejection wrapper without passing the policy context required by confirmation. Reachability by any untrusted caller is not established. | Test the rejection boundary independently; do not infer a breach from the code shape alone. |
| FACT | — | Main Nursery has no notification implementation. #635 remains open; #644 remains open and unmerged. #644's notifications/distill changes therefore are not production main behavior. | Keep proposal-stage implementation separate from production status. |
| UNKNOWN | — | Whether any docked, remote, or otherwise untrusted actor can call Program.reject_proposal or dispatch the local REPL reject command. | Inspect actual dispatch/capability routes and test denied callers in an isolated fixture. |
| UNKNOWN | — | Whether Ace's reported event-policy override has been supplied after the conflict recorded in Ledger 0103. | Reconcile only against the original signed ruling, not PR summaries. |

## Verified clean

- Main confirmation policy is fail-closed when absent and checked twice before the canonical writer.
- The inspected main Nursery has no notification hooks; #635 and #644 remain open and unmerged.
- #644's Distill code is separate from main; the PR describes PENDING-only landing through the Nursery door.
- No direct unauthorized rejection or placement was reproduced.
- No DellMatrix files, branches, or workflow gates were changed by ARGUS.
- No test suite was executed by ARGUS.

## Receipts

**Scheduled slot:** 2026-12-26 18:00 UTC  
**Observed:** 2026-12-26 18:03:51 UTC  
**Main SHA:** 640efb104f005b91985bcffd0c88273846853b74

**Open PRs and exact heads/bases (all 12 fetched individually):**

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

**GitHub Actions runs (latest returned records per exact head; S=success, F=failure; attempt numbers not exposed, therefore UNKNOWN):**

- Main: 51236396490 S, 51236396447 S.
- #602: 51041663389 S, 51041663323 S, 51041663307 F, 51041663496 S.
- #635: 51236517869 S, 51236445221 S, 51236440655 F, 51236440583 S, 51236440669 S, 51236440516 S.
- #636: 51114462421 S, 51114186639 S, 51114186764 F, 51114186618 S, 51114187038 S.
- #637: 51097126487 S, 51097053494 S, 51097053432 S, 51097053498 S, 51097053937 F.
- #638: 51115508186 S, 51114990553 S, 51114990737 F, 51114990412 S, 51114990415 S.
- #639: 51122934920 S, 51122887625 S, 51122887652 S, 51122887621 F, 51122887629 S.
- #640: 51123026220 S, 51122925330 S, 51122925261 S, 51122925307 F.
- #641: 51126371507 S, 51126139274 S, 51126139310 F, 51126139300 S, 51126139562 S.
- #642: 51123408171 S, 51123344437 S, 51123344606 S, 51123344668 S, 51123344584 F.
- #643: 51149049550 S, 51129471454 F, 51123837444 F, 51123828747 S, 51123828650 S, 51123828824 S, 51123828694 F.
- #644: 51123535664 S.
- #645: 51372855218 F, 51372855228 S, 51372855221 S.

Total enumerated: 57 completed runs, 44 SUCCESS and 13 FAILURE. Main run 51236396490 jobs 158261925939 (Python 3.11) and 158261926363 (Python 3.10) each report the canonical regression and flake8 steps SUCCESS. #635 run 51236517869 merge-gate job 158262334906 reports exact-head merge-gate validation SUCCESS. #644 run 51123535664 browser-acceptance job 157875207850 reports Studio browser acceptance SUCCESS only; it does not establish Python/Form suite coverage. Attempts UNKNOWN for all returned runs.

**Paired :30 receipt (carried forward):** ARGUS :30 run cf86c4fc-2068-8331-b458-c420cc96a5fb, scheduled 17:30 UTC and completed 17:29:04 UTC, reported: “no material delta” against the 17:00 UTC ARGUS :00 result 54e02e87-65b8-832f-861c-39fb3ac7a5a3; main 640efb104f005b91985bcffd0c88273846853b74; 12 open PRs #602, #635–#645; 11 commit refs queried and 9 workflow records returned; #602, #636 and #645 exact heads/runs not independently verified in that paired check; attempts unavailable; full CI delta UNKNOWN. This historical note is not substituted for the fresh 18:00 head and run retrieval above.

**Coverage missing:** no ARGUS-executed tests; no isolated attempt to call rejection from an untrusted/docked context; no run-attempt values; no complete external caller/capability census. The paired delta note had partial head/run coverage, but this audit fetched all 12 PR metadata records and all returned workflow-run lists.

## What I am asking for

Uni Δ may consider proving the rejection caller boundary with an isolated negative test and documenting whether rejection is intentionally owner-local. No implementation, merge, approval, confirmation, or gate change is requested by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
