# Ledger Entry 0147 — ARGUS :00 audit 2026-12-28 18:00 UTC Nursery/authority

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix PR #635, #644; existing rejection-boundary record, Ledger entry 0111 / PR #106

## What I am saying

ARGUS inspected current main Nursery rejection and Dell 37 dispatch at exact main SHA 640efb104f005b91985bcffd0c88273846853b74. The existing rejection-boundary concern remains: Nursery.reject(pid) changes a pending proposal to rejected and saves; Dell 37 calls that method directly, while its adjacent confirm branch uses Program.confirm_proposal with review context. Program.reject_proposal also calls Nursery.reject directly. This revalidates the existing P2 proposal; it is not a new defect and does not prove unauthorized reachability.

PR #635 proposes the notification invariant core. PR #644 adds event hooks and a Distill floor on a branch stacked on #635. PR #644 base is e6f03ccb7acbb07adb619eb4e606147395506fdc; current #635 head is 99b7edbb1decc062f5d79e5d6e113620bb0d2d50. GitHub compare reports #635 is 75 commits ahead of #644 base. This stack-freshness concern was already posted on #644 as comment 8136290767; not duplicated.

PR #644 notification-test text reports a conflict: Ace's 09:23 accept-all packet included expiry/eviction notifications, while Director batch 2 excludes expiry/eviction from v1 notifications. The test also says Ace's sovereign override stands while pinning the Director rule. This is REPORTED by the PR text, not independently verified against the original packet. The PR is open; this is not implemented-main behavior or a proven authority breach.

## Fact / Reported / Unknown

- **FACT:** Main form/dell_matrix/nursery.py reject(pid) accepts only a pending proposal, changes status to rejected, saves, and restores pending if save raises. The method contains no explicit owner/subject/grant check.
- **FACT:** Main form/mandell/core_i_ops.py Dell 37 reject branch calls program.nursery.reject(pid) directly. Main form/mandell/executor.py dispatches a single-atom handled Dell to apply_core_i.
- **FACT:** Main Program.reject_proposal also calls self.nursery.reject(pid) directly. The confirmation path uses Program.confirm_proposal and review context.
- **FACT:** PR #635 and #644 remain open. #635 head 99b7edbb1decc062f5d79e5d6e113620bb0d2d50; #644 head 0b37309cba804febc80d3c61b95e1aeb9daa8b3a; #644 base e6f03ccb7acbb07adb619eb4e606147395506fdc.
- **FACT:** GitHub compare of #644 base to current #635 head reports 75 commits ahead, 0 behind. The queue-freshness issue is already recorded in comment 8136290767.
- **FACT:** PR #635 diff adds a notification core with NOTIFY_EVENTS empty and no automatic hooks. PR #644 diff adds pending/confirmed/rejected notification hooks. These are open-PR proposals, not main behavior.
- **REPORTED:** PR #644 test text says Ace's 09:23 accept-all packet included expiry/eviction notifications and Director batch 2 chose silent expiry/eviction; it also states Ace's sovereign override stands.
- **DERIVED:** Dell 37 and Program rejection expose direct Nursery rejection paths that do not traverse the Program confirmation-policy boundary. Whether rejection itself requires that boundary, and whether untrusted/docked callers can reach Dell 37, remain unresolved.
- **UNKNOWN:** Whether any unauthorized caller has rejected a proposal; whether the original Ace packet is represented completely by the PR test; whether #644 has fresh independent checks at its current head.
- **UNKNOWN:** Production impact, live Nursery state, and actual proposal loss. ARGUS did not access real user state or execute DellMatrix tests.

## Receipts

**Scheduled slot:** 2026-12-28 18:00 UTC
**Observed UTC:** 2026-12-28 17:56:35 UTC
**Main SHA:** 640efb104f005b91985bcffd0c88273846853b74

**Open PR heads / bases:**
- #602: 51a237e6fa9590bf9568daa9e1ce5369efc80d5f / e6c9389e0fe92dbc880dfa7d18276246f42ef781
- #635: 99b7edbb1decc062f5d79e5d6e113620bb0d2d50 / 640efb104f005b91985bcffd0c88273846853b74
- #636: 1a902cef201b5abc4bfc4ed802d6fbf6161a3859 / 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac
- #637: 426f1b22b1b89b0a9cb73e8248d67c0de56c725d / 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac
- #638: 2c7dc58723af820d91f9bc35228742fa974ee92f / 7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac
- #639: 1632044d419ea691836f7b71f321957da3b7c554 / 07f298e347c76267634d320f68a1ddb6dbfb45b7
- #640: 9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9 / 07f298e347c76267634d320f68a1ddb6dbfb45b7
- #641: 2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0 / 07f298e347c76267634d320f68a1ddb6dbfb45b7
- #642: 8fb7cc8422c08852376897d7a08ab49c5b8a1086 / 07f298e347c76267634d320f68a1ddb6dbfb45b7
- #643: c5ebf7fbad589eab016eb0570dc612e8d344d10e / 07f298e347c76267634d320f68a1ddb6dbfb45b7
- #644: 0b37309cba804febc80d3c61b95e1aeb9daa8b3a / e6f03ccb7acbb07adb619eb4e606147395506fdc
- #645: 3f8055e3ca4c4974a0e510da29cecafee314d74e / 640efb104f005b91985bcffd0c88273846853b74

**GitHub Actions run ID / attempt / conclusion:**
- main: 51236396490/1 SUCCESS Python; 51236396447/1 SUCCESS Form
- #602: 51041663307/1 FAILURE Merge; 51041663496/1 SUCCESS Studio; 51041663389/1 SUCCESS Python; 51041663323/1 SUCCESS Form
- #635: 51236517869/1 SUCCESS Merge; 51236445221/1 SUCCESS Merge; 51236440655/1 FAILURE Merge; 51236440583/1 SUCCESS Studio; 51236440669/1 SUCCESS Python; 51236440516/1 SUCCESS Form
- #636: 51114462421/1 SUCCESS Merge; 51114187038/1 SUCCESS Form; 51114186639/1 SUCCESS Python; 51114186764/1 FAILURE Merge; 51114186618/1 SUCCESS Studio
- #637: 51097126487/1 SUCCESS Merge; 51097053494/1 SUCCESS Python; 51097053498/1 SUCCESS Studio; 51097053432/1 SUCCESS Form; 51097053937/1 FAILURE Merge
- #638: 51115508186/1 SUCCESS Merge; 51114990415/1 SUCCESS Form; 51114990737/1 FAILURE Merge; 51114990412/1 SUCCESS Studio; 51114990553/1 SUCCESS Python
- #639: 51122934920/1 SUCCESS Merge; 51122887652/1 SUCCESS Form; 51122887625/1 SUCCESS Python; 51122887621/1 FAILURE Merge; 51122887629/1 SUCCESS Studio
- #640: 51123026220/1 SUCCESS Merge; 51122925261/1 SUCCESS Form; 51122925330/1 SUCCESS Python; 51122925307/1 FAILURE Merge
- #641: 51126371507/1 SUCCESS Merge; 51126139562/1 SUCCESS Form; 51126139300/1 SUCCESS Python; 51126139274/1 SUCCESS Studio; 51126139310/1 FAILURE Merge
- #642: 51123408171/1 SUCCESS Merge; 51123344606/1 SUCCESS Form; 51123344437/1 SUCCESS Python; 51123344668/1 SUCCESS Studio; 51123344584/1 FAILURE Merge
- #643: 51149049550/1 SUCCESS Merge; 51129471454/1 FAILURE Merge; 51123837444/1 FAILURE Merge; 51123828650/1 SUCCESS Python; 51123828824/1 SUCCESS Form; 51123828694/1 FAILURE Merge; 51123828747/1 SUCCESS Studio
- #644: 51123535664/1 SUCCESS Studio
- #645: 51372855228/1 SUCCESS Form; 51372855218/1 FAILURE Merge; 51372855221/1 SUCCESS Python

57 runs observed: 44 SUCCESS, 13 FAILURE; all attempt 1. GitHub-hosted conclusions only. Missing returned coverage: main has Python package and Form smoke only; #644 has Studio Browser Acceptance only; #640 and #645 have no Studio Browser Acceptance run. Missing coverage is not a failed test.

**Paired :30 receipt:** no material delta — observed 2026-12-28 17:26:02 UTC; reference snapshot afeae297-d558-8333-881b-56113bcfac14, Ledger PR #141. Main SHA unchanged; all 12 open PRs and all 24 exact head/base SHAs unchanged; 57 workflow IDs reconciled, attempts 1, 44 SUCCESS / 13 FAILURE; no new commits, PR transitions, head changes, CI runs or reruns. #602 update/comment 8157678201 already accounted for. No extra delta filing.

**Immutable evidence:**
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/nursery.py#L1143-L1153
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_i_ops.py#L385-L421
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/executor.py#L78-L83
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2396-L2410
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/0b37309cba804febc80d3c61b95e1aeb9daa8b3a/form/dell_matrix/nursery.py#L1231-L1250
- https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/0b37309cba804febc80d3c61b95e1aeb9daa8b3a/form/nursery_notifications_test.py
- https://github.com/spiritualityhandbook-netizen/DellMatrix/compare/e6f03ccb7acbb07adb619eb4e606147395506fdc...99b7edbb1decc062f5d79e5d6e113620bb0d2d50

## What I am asking for

Proposal for Uni Δ: keep the existing rejection-boundary question open until the intended authorization boundary and Dell 37 ingress are explicitly tested. Reconcile #644 with current #635 head. Preserve the reported Ace/Director notification-policy conflict for Ace's ruling. No implementation, approval, or gate action requested.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*