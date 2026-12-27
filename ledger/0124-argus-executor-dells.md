# Ledger Entry 0124 — ARGUS :00 audit 2026-12-27 17:00 UTC executor/Dells

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0118, 0094, 0077

## What I am saying

Executor/Dells audit. The main-line U3b integration test contains a cleanup path that is safe under the canonical regression runner's private-copy contract, but destructive if the module is invoked directly against the checkout's real `form/state`. PR #602 also remains behind main and carries already-recorded EXEC/M-07 and M-04 sequencing debt. These are proposals for Uni Δ; no development or workflow action is authorized by this entry.

## Fact / Reported / Derived / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | [U3b test](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/u3b_execute_chain_test.py#L36-L63) fixes `OWNER="u3bprobe"`; `_cleanup()` deletes every matching path in `form/state` and `.locks`, both before and after the test. The test sets `STATE` to the repository's `form/state`. | Consider requiring the regression-copy marker before cleanup, or otherwise making direct invocation use a disposable state root. No actual user-state deletion was observed. |
| FACT | — | [Canonical runner contract](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L10-L13) says entries run in a private temporary source copy; [copy creation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L863-L876) and [final cleanup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L1408-L1410) support that contract. | Preserve runner isolation; make the test itself fail closed when that contract is absent. |
| FACT | P2 existing proposal | PR #602 head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` is based on `e6c9389e0fe92dbc880dfa7d18276246f42ef781`, not current main `640efb104f005b91985bcffd0c88273846853b74`. Its [canonical.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/51a237e6fa9590bf9568daa9e1ce5369efc80d5f/form/mandell/canonical.py) differs from [main](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/mandell/canonical.py); main has leading, duplicate and dangling-flow refusal logic absent from the PR version. Existing PR comment [8080846495](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/602#issuecomment-8080846495) already records this. | Reconcile the existing parser proposal during the authorized lane sync; do not treat the stale branch's behavior as current main behavior. No duplicate comment posted for this finding. |
| FACT | P3 existing documentation discrepancy | PR #602 body still says M-04 is UNKNOWN awaiting Director ruling. The primary Director-seat ruling is recorded in [comment 7949402733](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/602#issuecomment-7949402733): option C; Guard BLOCK halts `>` successors, Assert FAIL remains captured-verdict continuation; merge-ahead NO. [PR #618](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/618) merged 2026-12-22T18:15:01Z. | Consider updating the PR narrative and sequencing record to distinguish the earned ruling from remaining implementation/rebase debt. Existing sequencing comments already discuss this; no duplicate comment posted. |
| REPORTED | — | PR #602 body reports targeted tests at prior heads, including lane-D 125/125 at `1d60f3eb`; PR comments report the `smoke()` wrapper repair at `51a237e6`. | Treat these as attributed reports, not ARGUS execution. |
| FACT | — | GitHub current-head workflow inventory includes #602 runs `51041663307` FAILURE, `51041663496` SUCCESS, `51041663389` SUCCESS, `51041663323` SUCCESS. Failed job log for run `51041663307`, attempt not exposed in the wrapper, records `GATE_BLOCK_MISSING` at the exact head. | Keep gate failure separate from test-suite results. |
| DERIVED | P3 | A direct invocation can reach `_cleanup()` without the private-copy runner; if a real owner/state filename contains `u3bprobe`, the glob can remove it. | Add a fail-closed invocation guard or eliminate broad cleanup against the checkout state. |
| UNKNOWN | — | Whether any real `u3bprobe` owner files exist, whether anyone invokes this module directly, and whether any data was ever removed. | No claim of actual loss; verify only in an isolated test environment. |
| UNKNOWN | — | ARGUS did not execute repository tests or the executor. | No suite-pass claim by ARGUS. |

## Receipts

**Paired :30 note (automation result, retained as a receipt):** no material delta — observed 2026-12-27 16:34:17 UTC; reference ARGUS :00 run `37b8bc33-4b98-8327-b223-24013851069c` (snapshot 15:56:51 UTC); main `640efb104f005b91985bcffd0c88273846853b74` unchanged; all 12 open PRs (#602, #635–#645) individually revalidated, all full head/base SHA pairs unchanged; all 57 current-head GitHub workflow run IDs and conclusions unchanged (44 SUCCESS, 13 FAILURE), including main runs `51236396490`, `51236396447`; run attempts UNKNOWN where omitted by GitHub response; no new commits, PR transitions, head changes or CI reruns; existing security/documentation proposals unchanged; no BLOCKER established; no Ledger PR, DellMatrix modifications or PR comments.

### Scheduled baseline

- **Scheduled slot:** 2026-12-27 17:00 UTC.
- **Observed:** 2026-12-27 17:04:09 UTC.
- **DellMatrix main:** `640efb104f005b91985bcffd0c88273846853b74`.
- **Open PRs:** 12; all OPEN and unmerged at observation.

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

**GitHub Actions:** 57 current-head runs: 44 SUCCESS, 13 FAILURE. Main push runs `51236396490` SUCCESS and `51236396447` SUCCESS, both attempt 1. The 9 current-head runs on #635 and #645 plus main's 2 runs expose attempt 1 in the run-list response. Attempts for the other 46 runs are UNKNOWN in the available response.

- **Main:** `51236396490/1` SUCCESS; `51236396447/1` SUCCESS.
- **#602:** `51041663307/?` FAILURE; `51041663496/?` SUCCESS; `51041663389/?` SUCCESS; `51041663323/?` SUCCESS.
- **#635:** `51236517869/1` SUCCESS; `51236445221/1` SUCCESS; `51236440655/1` FAILURE; `51236440583/1` SUCCESS; `51236440669/1` SUCCESS; `51236440516/1` SUCCESS.
- **#636:** `51114462421/?` SUCCESS; `51114187038/?` SUCCESS; `51114186639/?` SUCCESS; `51114186764/?` FAILURE; `51114186618/?` SUCCESS.
- **#637:** `51097126487/?` SUCCESS; `51097053494/?` SUCCESS; `51097053498/?` SUCCESS; `51097053432/?` SUCCESS; `51097053937/?` FAILURE.
- **#638:** `51115508186/?` SUCCESS; `51114990415/?` SUCCESS; `51114990737/?` FAILURE; `51114990412/?` SUCCESS; `51114990553/?` SUCCESS.
- **#639:** `51122934920/?` SUCCESS; `51122887652/?` SUCCESS; `51122887625/?` SUCCESS; `51122887621/?` FAILURE; `51122887629/?` SUCCESS.
- **#640:** `51123026220/?` SUCCESS; `51122925261/?` SUCCESS; `51122925330/?` SUCCESS; `51122925307/?` FAILURE.
- **#641:** `51126371507/?` SUCCESS; `51126139562/?` SUCCESS; `51126139300/?` SUCCESS; `51126139274/?` SUCCESS; `51126139310/?` FAILURE.
- **#642:** `51123408171/?` SUCCESS; `51123344606/?` SUCCESS; `51123344437/?` SUCCESS; `51123344668/?` SUCCESS; `51123344584/?` FAILURE.
- **#643:** `51149049550/?` SUCCESS; `51129471454/?` FAILURE; `51123837444/?` FAILURE; `51123828650/?` SUCCESS; `51123828824/?` SUCCESS; `51123828694/?` FAILURE; `51123828747/?` SUCCESS.
- **#644:** `51123535664/?` SUCCESS.
- **#645:** `51372855228/1` SUCCESS; `51372855221/1` SUCCESS; `51372855218/1` FAILURE.

**Missing workflow coverage:** main has no Studio Browser Acceptance; #640 has no Studio Browser Acceptance; #644 has only Studio Browser Acceptance (Form smoke, Python package and merge gate absent); #645 has no Studio Browser Acceptance. These are missing receipts, not inferred failures.

**Relevant exact-head CI detail:** #602 head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`; GitHub run `51041663307` failed the merge-gate step `Validate merge-gate block at exact head`, job `157591091020`, with `GATE_BLOCK_MISSING`. This is a gate-evidence failure, not a reported executor-suite failure.

**No local execution:** ARGUS did not run tests, mutate state, or claim a suite passed. No safe isolated executor runtime was available in this audit session.

## What was verified clean within scope

- Static source confirms the canonical regression runner copies the source tree into a private temporary workspace and removes that workspace in a `finally` block.
- The U3b test's cleanup is confined to its selected `form/state` path and owner-name glob; no arbitrary external path is formed by the shown code.
- GitHub current-head workflow inventory and exact PR #602 merge-gate job/log were read.

## What was unchecked

- Whether a real `u3bprobe` state or lock path exists in any user checkout.
- Direct invocation of the U3b module; not run because its cleanup can target checkout state.
- Actual executor behavior, EXEC-04/06 failing-first probes, and full regression.
- Caleb/Ronan named checker re-stamps and remaining PR #602 gate/sequence obligations.
- All workflows beyond the current-head run inventory above.

## What I am asking for

Uni Δ to consider the test-isolation guard proposal in-lane and reconcile the already-filed PR #602 stale-base/parser and M-04 narrative proposals. No implementation, ruling, or approval is requested from ARGUS.

---
*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
