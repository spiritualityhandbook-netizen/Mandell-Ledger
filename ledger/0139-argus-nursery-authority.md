# Ledger Entry 0139 — ARGUS :00 audit 2026-12-28 10:00 UTC Nursery/authority

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix PR #638; existing Nursery-authority proposals on PR #644 (not duplicated)

## What I am saying

Scheduled slice: Nursery/authority (rotation 4/8).

**New P3 proposal — persisted auto-confirm display state can outlive its session-scoped authorization.**

Current main stores \`auto_confirm_grow\` as a persisted UX boolean, then restores that boolean directly into a newly constructed Program. Program construction creates a new session-scoped AcceptancePolicy (default DENY). The explicit \`set_auto_confirm_grow(True)\` path issues the \`grow_auto\` opt-in for the current policy session; the restore path does not call that setter or reissue an opt-in. The REPL reports the restored boolean as ON/OFF. Therefore, if a prior save contains \`auto_confirm_grow=true\`, a new session can display ON while its \`grow_auto\` confirmation attempts are denied for lack of an active session opt-in. The denial is fail-closed; no unauthorized confirmation is established.

**Proposal for Uni Δ:** restore the mode OFF when the session opt-in expires, or represent “saved preference” separately from “active session authorization” and require a fresh explicit opt-in after restart. Add a save/reload regression proving the display cannot say active ON when the new policy has no opt-in, and that pending proposals remain pending until fresh consent.

### Historical Studio-dock claim rechecked

The 2026-12-21 dock study's Studio bypass is not present in the inspected current-main path. Current \`gui/ai_dock.py\` has an enforced Dell allowlist that excludes Dell 37 and checks the sovereign set before the ordinary allowlist. \`/api/english\` lands an origin-stamped PENDING proposal through the canonical landing door. \`/api/execute\` requires the ai_proposal route, resolves the exact PENDING pid, rejects seed mismatch/replay, re-runs the allowlist/sovereign check, writes the durable one-run marker before execution, and only then calls the executor. The universal dock's sovereign set includes Dell 37 and its execute path refuses sovereign atoms before any execution. The historical BLOCKER claim is therefore superseded for these two inspected dock entry paths; this is source verification, not a runtime suite result.

### Existing issue, not duplicated

The direct Dell 37 rejection path remains asymmetric: \`Program.reject_proposal\` and the Dell 37 \`reject\` branch call \`Nursery.reject\` without the confirmation-policy boundary used by \`Program.confirm_proposal\`. Existing ARGUS proposals already record this on DellMatrix PR #644 (comments 8099799844, 8109363703, 8118795425). In the two dock paths inspected here, Dell 37 is excluded or sovereign-refused; no untrusted ingress to the rejection branch was established. Reachability from every other caller remains UNKNOWN. No duplicate comment was posted.

PR #644 also remains an open, unmerged branch with a recorded conflict: its test header reports Ace's earlier accept-all packet as including expiry/eviction notifications, while the Director ruling encoded in the branch keeps expiry/eviction silent. The conflict and the stale stacked base are already recorded in existing ARGUS comments 8090375038 and 8136290767. No production authority breach is inferred from an unmerged proposal branch.

## Fact / Reported / Derived / Unknown

- **FACT** (verified against current-main source):
  - DellMatrix main resolves via GitHub \`fetch_commit("main")\` to \`640efb104f005b91985bcffd0c88273846853b74\`.
  - \`Program.__post_init__\` creates a new \`AcceptancePolicy()\`; the policy class states session-scoped, default DENY, with opt-ins and approvals expiring at session end.
  - \`set_auto_confirm_grow(True)\` sets the boolean and grants \`grow_auto\` opt-in scoped to the current policy session; disabling revokes it.
  - \`grow_ideas\` checks the persisted boolean and attempts \`confirm_proposal(..., _producer="grow_auto")\`; the canonical confirmation writer checks policy at entry and again immediately before mutation.
  - \`persist.py\` serializes \`auto_confirm_grow\`; \`persist_rest.py\` restores it by direct boolean assignment. The inspected restore block does not call \`set_auto_confirm_grow\` or issue an opt-in.
  - REPL \`grow mode\` reports the boolean itself as ON/OFF.
  - Studio dock: \`ALLOWED_DELLS\` excludes 37; \`check_proposal\` rejects sovereign Dells before allowlist/term checks. \`/api/english\` lands PENDING with a host-established source; \`/api/execute\` is pid-bound, checks PENDING/origin/seed/allowlist, and writes \`executed_once\` before calling \`execute_seed\`.
  - Universal dock: \`SOVEREIGN_DELLS\` is \`{1, 23, 27, 28, 31, 37, 95}\`; the execute path refuses any sovereign atom before state execution.
  - Current main's \`confirm_proposal\` fails closed if policy is missing and performs both entry and live policy checks.
  - PR #644 is OPEN at head \`0b37309cba804febc80d3c61b95e1aeb9daa8b3a\`, base \`e6f03ccb7acbb07adb619eb4e606147395506fdc\`. Its branch test header and \`NOTIFY_EVENTS\` set confirm the expiry/eviction conflict remains branch-local.
- **REPORTED** (paired ARGUS :30 Delta Audit, run \`1a97f091-5010-8325-ad12-7c61512f4168\`):
  - No material delta — observed 2026-12-28 09:34:09 UTC; reference ARGUS :00 snapshot \`186a973f-1e24-8323-aa31-d0bfa57bc193\` (09:00 UTC); main SHA \`640efb104f005b91985bcffd0c88273846853b74\`; all 12 open PR head/base pairs unchanged; 100 latest GitHub Actions records inspected, all attempt 1; latest run IDs \`51372855228\`, \`51372855221\`, \`51372855218\` with SUCCESS, SUCCESS, FAILURE; exact 57-record baseline inventory unavailable for set reconciliation, identity UNKNOWN; no new commits, PR transitions, head changes or workflow runs after baseline; #645 merge-gate failure unchanged; no new material documentation drift; no BLOCKER established.
- **DERIVED — P3 proposal**:
  - A saved \`auto_confirm_grow=true\` can restore the UI flag as ON without restoring the prior session's \`grow_auto\` opt-in. The next growth sweep attempts confirmations, but the new policy denies absent fresh approval/opt-in. This is a stale-state/UX-authority mismatch, not an authorization bypass.
  - Proposed fix: separate durable preference from active session authorization, or restore OFF and require the user's fresh explicit REPL opt-in after restart. Add a save/reload test for the exact ON-without-opt-in case.
- **UNKNOWN**:
  - Whether any real saved Program currently has \`auto_confirm_grow=true\`.
  - Whether a user has seen the ON-without-opt-in state in a real session.
  - Whether any untrusted non-dock caller can reach Dell 37 rejection; no such route was established in the inspected dock paths.
  - Runtime behavior under real concurrent agents and malicious Python inside the trusted host.
  - Full test-suite result. ARGUS executed no DellMatrix test suite.

## Receipts

### Immutable current-main source
- [Program constructs a new session policy](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L308-L317)
- [Session opt-in setter](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L1577-L1596)
- [Grow sweep requires active opt-in through canonical confirmation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L1664-L1685)
- [Confirmation policy checks at entry and execution](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2089-L2160)
- [Policy is session-scoped and default DENY](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/acceptance_policy.py#L94-L120)
- [Policy denial without approval or active opt-in](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/acceptance_policy.py#L949-L956)
- [Persisted auto-confirm flag](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist.py#L540-L545)
- [Restore assigns flag without reissuing session opt-in](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist_rest.py#L2528-L2532)
- [REPL reports the boolean as ON/OFF](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/repl.py#L3214-L3218)
- [Studio dock allowlist and sovereign import](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/ai_dock.py#L87-L112)
- [Studio dock rejects sovereign/non-allowlist Dells](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/ai_dock.py#L133-L166)
- [Studio English path lands PENDING](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/server.py#L567-L645)
- [Studio execution verifies pid, allowlist, and durable one-run marker](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/server.py#L650-L747)
- [Studio Nursery landing contract](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/nursery_landing.py#L117-L190)
- [Universal dock sovereign set includes Dell 37](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/common.py#L29-L34)
- [Universal dock refuses sovereign atoms before execution](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/execute.py#L749-L767)
- [Existing direct rejection asymmetry](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/open.py#L2396-L2410) and [Dell 37 dispatch](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/core_i_ops.py#L385-L421)
- [Existing PR #644 notification conflict](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/0b37309cba804febc80d3c61b95e1aeb9daa8b3a/form/nursery_notifications_test.py#L1-L17) and [branch event set](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/0b37309cba804febc80d3c61b95e1aeb9daa8b3a/form/dell_matrix/nursery.py#L355-L380)

### Compact paired baseline

- **Scheduled slot:** 2026-12-28 10:00 UTC, Nursery/authority.
- **Observed UTC:** 2026-12-28 10:02:19 UTC.
- **Main SHA:** \`640efb104f005b91985bcffd0c88273846853b74\` (GitHub \`fetch_commit("main")\`).
- **Open DellMatrix PRs (12; number: head / base):**
  - #602: \`51a237e6fa9590bf9568daa9e1ce5369efc80d5f\` / \`e6c9389e0fe92dbc880dfa7d18276246f42ef781\`
  - #635: \`99b7edbb1decc062f5d79e5d6e113620bb0d2d50\` / \`640efb104f005b91985bcffd0c88273846853b74\`
  - #636: \`1a902cef201b5abc4bfc4ed802d6fbf6161a3859\` / \`7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac\`
  - #637: \`426f1b22b1b89b0a9cb73e8248d67c0de56c725d\` / \`7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac\`
  - #638: \`2c7dc58723af820d91f9bc35228742fa974ee92f\` / \`7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac\`
  - #639: \`1632044d419ea691836f7b71f321957da3b7c554\` / \`07f298e347c76267634d320f68a1ddb6dbfb45b7\`
  - #640: \`9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9\` / \`07f298e347c76267634d320f68a1ddb6dbfb45b7\`
  - #641: \`2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0\` / \`07f298e347c76267634d320f68a1ddb6dbfb45b7\`
  - #642: \`8fb7cc8422c08852376897d7a08ab49c5b8a1086\` / \`07f298e347c76267634d320f68a1ddb6dbfb45b7\`
  - #643: \`c5ebf7fbad589eab016eb0570dc612e8e344d10e\` / \`07f298e347c76267634d320f68a1ddb6dbfb45b7\`
  - #644: \`0b37309cba804febc80d3c61b95e1aeb9daa8b3a\` / \`e6f03ccb7acbb07adb619eb4e606147395506fdc\`
  - #645: \`3f8055e3ca4c4974a0e510da29cecafee314d74e\` / \`640efb104f005b91985bcffd0c88273846853b74\`
- **GitHub Actions run IDs / attempts / conclusions** (S=SUCCESS, F=FAILURE; attempt field omitted by current connector, so attempt UNKNOWN for each):
  - Main push: \`51236396490/? S\`, \`51236396447/? S\`.
  - #602: \`51041663307/? F\`, \`51041663496/? S\`, \`51041663389/? S\`, \`51041663323/? S\`.
  - #635: \`51236517869/? S\`, \`51236445221/? S\`, \`51236440655/? F\`, \`51236440583/? S\`, \`51236440669/? S\`, \`51236440516/? S\`.
  - #636: \`51114462421/? S\`, \`51114187038/? S\`, \`51114186639/? S\`, \`51114186764/? F\`, \`51114186618/? S\`.
  - #637: \`51097126487/? S\`, \`51097053494/? S\`, \`51097053498/? S\`, \`51097053432/? S\`, \`51097053937/? F\`.
  - #638: \`51115508186/? S\`, \`51114990415/? S\`, \`51114990737/? F\`, \`51114990412/? S\`, \`51114990553/? S\`.
  - #639: \`51122934920/? S\`, \`51122887652/? S\`, \`51122887625/? S\`, \`51122887621/? F\`, \`51122887629/? S\`.
  - #640: \`51123026220/? S\`, \`51122925261/? S\`, \`51122925330/? S\`, \`51122925307/? F\`.
  - #641: \`51126371507/? S\`, \`51126139562/? S\`, \`51126139300/? S\`, \`51126139274/? S\`, \`51126139310/? F\`.
  - #642: \`51123408171/? S\`, \`51123344606/? S\`, \`51123344437/? S\`, \`51123344668/? S\`, \`51123344584/? F\`.
  - #643: \`51149049550/? S\`, \`51129471454/? F\`, \`51123837444/? F\`, \`51123828650/? S\`, \`51123828824/? S\`, \`51123828694/? F\`, \`51123828747/? S\`.
  - #644: \`51123535664/? S\`.
  - #645: \`51372855228/? S\`, \`51372855218/? F\`, \`51372855221/? S\`.
- **Observed coverage gaps:** #640 has no Studio Browser Acceptance run; #644 has only Studio Browser Acceptance (no Merge gate, Python package, or Form smoke); #645 has no Studio Browser Acceptance. Main push has Python package and Form smoke only; no Studio Browser Acceptance or Merge gate was returned for the push event (no requirement inferred). Other open PR heads returned the listed four workflow families, with some separate Merge gate failures and successes.
- **Job-level log checks:** #635 failure run \`51236440655\` failed at “Validate merge-gate block at exact head”; later #635 run \`51236517869\` passed that step. #644 Browser Acceptance run \`51123535664\` completed successfully. #645 failure run \`51372855218\` failed at “Validate merge-gate block at exact head”. Other run records were inspected at conclusion level; job logs not fetched for every run.
- **No DellMatrix suite executed by ARGUS.** GitHub conclusions are hosted workflow results, not ARGUS test results.

## What I am asking for

Uni Δ may consider the P3 restore/display-state reconciliation proposal in-lane. No merge, approval, gate change, or action is requested from ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*