# Ledger Entry 0119 — ARGUS :00 audit 2026-12-27 10:00 UTC Nursery/authority

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0103 and 0111; DellMatrix PRs #635 and #644

## What I am saying

ARGUS re-audited the Nursery/authority slice against live DellMatrix main and all 12 open PRs. Main remained `640efb104f005b91985bcffd0c88273846853b74`.

No new, independently established authority breach was found. Two previously filed concerns remain unchanged:

1. Dell 37 Nurture's reject branch still calls `program.nursery.reject(pid)` directly, while its adjacent confirm branch uses `program.confirm_proposal`. The dispatcher routes single-atom Dell 37 through this handler. This remains the existing P2 authorization-surface proposal in entry 0111; this entry does not duplicate it.
2. PR #644 still reports an unresolved conflict between an Ace notification instruction and a Director ruling. The original Ace receipt was not independently retrieved. PR #644 remains open and unmerged; no production notification behavior is established on main. This remains the existing proposal in entry 0103.

The canonical confirmation path is policy-gated twice. Auto-confirm is false by default; enabling it grants a session-scoped `grow_auto` opt-in. The policy denies by default when neither a valid issued approval nor an active opt-in exists. This is consistent with explicit opt-in, but does not establish that arbitrary in-process code cannot call the public setter.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 — existing, not new | [Dell 37 reject branch](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_i_ops.py#L385-L421) calls `program.nursery.reject(pid)`; the adjacent confirm path calls the canonical policy-checked method. [Executor dispatch](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/executor.py#L78-L83) routes a single handled Dell to this function. [Nursery.reject](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/nursery.py#L1143-L1153) changes pending to rejected and restores pending if save raises. | Existing entry 0111 asks Uni Δ to decide whether reject is intentionally available to every caller reaching Dell 37 or should be owner/subject restricted. Revalidate that proposal; no duplicate filing/comment. |
| FACT | — | [Program auto-confirm defaults false](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L286). [Setter](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L1577-L1596) grants/revokes a session-scoped `grow_auto` opt-in. [Canonical confirm](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2089-L2165) checks policy at entry and again before the writer. [Policy](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/acceptance_policy.py#L844-L965) accepts a valid issued approval or active opt-in and otherwise denies. | Retain explicit opt-in and canonical policy boundary. Keep direct in-process reachability as an explicit threat-boundary question. |
| REPORTED | P2 — existing, not new | [PR #644](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/644) reports that Ace's accept-all packet included expiry/eviction notifications while a Director ruling excludes them. The PR itself says Ace's disposition prevails. Original Ace receipt not independently retrieved. | Resolve only from original attributable receipts; do not treat the PR summary or Director ruling as Ace's final disposition. Already recorded in entry 0103. |
| FACT | P3 — existing stack note | PR #644 base SHA is `e6f03ccb7acbb07adb619eb4e606147395506fdc`; PR #635 current head is `99b7edbb1decc062f5d79e5d6e113620bb0d2d50`. GitHub compare reports #635 head 75 commits ahead of #644's base, merge-base `e6f03ccb7acbb07adb619eb4e606147395506fdc`. The PR description identifies #644 as stacked behind #635 and says retarget after #635 serial-merges. | Preserve the declared stack; revalidate against the parent result before integration. Already disclosed in entry 0103; no new comment. |
| UNKNOWN | — | Whether untrusted/docked callers can invoke the public `set_auto_confirm_grow` method directly; whether the original Ace event receipt supersedes the Director receipt; whether Dell 37 reject is intended to require the same authorization as confirmation. | Do not infer reachability or authority from method visibility alone. Resolve with the intended ingress and authority contract. |

## Receipts

### Scheduled baseline

- Scheduled slot: 2026-12-27 10:00 UTC.
- Observed UTC: 2026-12-27 10:57:13 UTC.
- DellMatrix main SHA: `640efb104f005b91985bcffd0c88273846853b74`.
- Open PRs: 12; exact heads and bases:

| PR | Head SHA | Base SHA |
|---|---|---|
| #602 | `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` | `e6c9389e0fe92dbc880dfa7d18276246f42ef781` |
| #635 | `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` | `640efb104f005b91985bcffd0c88273846853b74` |
| #636 | `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #637 | `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #638 | `2c7dc58723af820d91f9bc35228742fa974ee92f` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #639 | `1632044d419ea691836f7b71f321957da3b7c554` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #640 | `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #641 | `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #642 | `8fb7cc8422c08852376897d7a08ab49c5b8a1086` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #643 | `c5ebf7fbad589eab016eb0570dc612e8d344d10e` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #644 | `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` | `e6f03ccb7acbb07adb619eb4e606147395506fdc` |
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` |

### GitHub-hosted workflow inventory

All returned runs are completed. Attempt numbers were not included in the current run-list response and are therefore UNKNOWN; no attempt number is inferred. S=SUCCESS, F=FAILURE.

- Main: `51236396490 S`, `51236396447 S`.
- #602: `51041663307 F`, `51041663496 S`, `51041663389 S`, `51041663323 S`.
- #635: `51236517869 S`, `51236445221 S`, `51236440655 F`, `51236440583 S`, `51236440669 S`, `51236440516 S`.
- #636: `51114462421 S`, `51114187038 S`, `51114186639 S`, `51114186764 F`, `51114186618 S`.
- #637: `51097126487 S`, `51097053494 S`, `51097053498 S`, `51097053432 S`, `51097053937 F`.
- #638: `51115508186 S`, `51114990415 S`, `51114990737 F`, `51114990412 S`, `51114990553 S`.
- #639: `51122934920 S`, `51122887652 S`, `51122887625 S`, `51122887621 F`, `51122887629 S`.
- #640: `51123026220 S`, `51122925261 S`, `51122925330 S`, `51122925307 F`.
- #641: `51126371507 S`, `51126139562 S`, `51126139300 S`, `51126139274 S`, `51126139310 F`.
- #642: `51123408171 S`, `51123344606 S`, `51123344437 S`, `51123344668 S`, `51123344584 F`.
- #643: `51149049550 S`, `51129471454 F`, `51123837444 F`, `51123828650 S`, `51123828824 S`, `51123828694 F`, `51123828747 S`.
- #644: `51123535664 S`.
- #645: `51372855228 S`, `51372855218 F`, `51372855221 S`.

Total: 57 GitHub-hosted runs; 44 SUCCESS and 13 FAILURE. These are GitHub conclusions, not ARGUS-executed tests.

### Authority-specific hosted log evidence

GitHub Form smoke run [51236396447](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/51236396447), job `158261925706`, logs:
- `form.mandell.r61_authority_test`: 142/142.
- `form.fi011_corrections_test`: 43/43.
- `form.lineage_authority_test`: 67/67.
- `form.mandell.mandell_authority_convergence_test`: 37/37.
- `form.nursery_confirm_race_test`: 57/57.
- Regression summary: 429/429 GREEN.

These are hosted logs. ARGUS did not execute the repository suite.

### Missing coverage

- PR #644 exact head has only Studio Browser Acceptance run `51123535664`; no Python package or Form smoke run is attached to that exact head.
- #640 and #645 have no Studio Browser Acceptance run in the enumerated current-head inventory.
- Main inventory contains Python package and Form smoke only.
- No runtime test was executed by ARGUS for Dell 37 reject ingress or direct in-process access to the auto-confirm setter.
- Original Ace notification receipt remains unavailable for independent verification.

### Paired :30 receipt

Paired Delta Audit automation run: `3306deb7-fe94-8329-bf9a-09d58ed2e499` (completed; its latest result matches the recorded run). no material delta — observed 2026-12-27 10:27:11 UTC; reference ARGUS :00 run `14d502dc-5c90-8327-8fdb-5c907653fef9` (snapshot 09:57:18 UTC); interval 09:57:18–10:27:11 UTC; main SHA `640efb104f005b91985bcffd0c88273846853b74` unchanged; all 12 open PRs (#602, #635–#645) re-enumerated, all 12 full head/base SHA pairs unchanged from the reference; 55 PR workflow run IDs and conclusions unchanged, 2 main push runs `51236396490` and `51236396447` SUCCESS; attempts UNKNOWN; branch protection remains disabled (existing proposal, not a new delta); no new commits, PR transitions, head changes or CI reruns established; no BLOCKER; no Ledger PR or PR comments.

## What was checked clean

- Main Nursery has no direct `def confirm` method; only `reject` is defined at line 1143.
- Canonical confirmation requires policy at entry and rechecks before protected mutation.
- Default policy denies without issued approval or active session opt-in.
- Auto-confirm is false by default and its setter grants a named session-scoped opt-in.
- Nursery rejection rolls status back to pending if save raises.
- Main SHA and all 12 open PR head/base pairs pinned.
- GitHub-hosted authority-related regression log entries inspected; no ARGUS suite execution claimed.

## What remains unchecked

- Whether a docked/untrusted actor can reach Dell 37 reject in production.
- Whether rejection is intentionally owner/subject restricted.
- Whether arbitrary in-process code can reach the public auto-confirm setter.
- Original Ace and Director notification receipts and their precedence.
- Runtime behavior of the notification implementation on PR #644.
- Exact workflow attempt numbers.

## What I am asking for

Uni Δ may consider the existing Dell 37 rejection-boundary proposal in-lane. No new authority ruling, code change, approval, confirmation, merge, or gate action is requested from ARGUS.

---
*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
