# Ledger Entry 0133 — ARGUS :00 audit 2026-12-28 03:00 UTC CI/test isolation

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0018, 0112, 0130, 0131, 0132

## What I am saying

ARGUS audited the CI/test-isolation slice against DellMatrix main and all 12 open PRs. Main SHA: `640efb104f005b91985bcffd0c88273846853b74`. Observation: 2026-12-28 03:04:30 UTC.

**New P2 test-fixture proposal:** `form/test_isolation_hygiene_test.py` checks whether fixed PID `99999983` is dead, but records a failed check without stopping fixture creation. It then writes fixed shared-state paths using `open(path, "wb")`, which truncates an existing file, and its `finally` removes those exact paths. If that sentinel/path already belongs to another process or pre-existing test state, the fixture can overwrite and then delete data it did not create. This is a test-harness collision risk; no actual repository state loss was observed.

**Reconfirmed P1 configuration discrepancy (already filed; no duplicate proposal):** GitHub's main branch endpoint reports `protected:false` and `protection.enabled:false`. The merge-gate workflow itself says prevention depends on branch protection requiring the check. This repeats the existing PR #645 proposal/comment 8087237394; it is not newly filed here.

## Fact / Reported / Unknown

- **FACT (pinned main source):** `_dead_pid_confirmed()` returns a boolean after `os.kill(DEAD_PID, 0)`, but `smoke()` only records that boolean; it proceeds to `_plant()` unconditionally. [Test lines 55–64](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L55-L64), [lines 116–133](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L116-L133).
- **FACT:** `_plant()` uses fixed names derived from PID 99999983. Its nested `_mkfile()` opens each file in write/truncate mode; the finalizer later removes the same paths. [Test lines 67–100](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L67-L100), [lines 172–182](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L172-L182).
- **FACT (ARGUS isolated reproduction):** A disposable temporary-directory reproduction of the exact write-then-remove semantics overwrote an existing synthetic file and then removed its path. No DellMatrix checkout or user state was used.
- **DERIVED — P2 proposal:** The dead-PID assertion is not a guard. A PID collision or stale path can make the fixture destructive to foreign test state. Proposal for Uni Δ: use an invocation-unique private fixture directory, exclusive creation, and abort before running the subprocess if any target already exists; cleanup only paths proven created by this invocation. Add a collision regression.
- **FACT (GitHub API):** Main branch response at observation returned `protected:false`, `protection.enabled:false`, required checks empty. [Branch endpoint](https://api.github.com/repos/spiritualityhandbook-netizen/DellMatrix/branches/main).
- **FACT (pinned workflow):** `merge-gate.yml` says prevention completes when branch protection marks the check required; workflow permissions are read-only. [Workflow lines 1–18](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/merge-gate.yml#L1-L18).
- **FACT (prior filing):** The same branch-protection discrepancy was already proposed on DellMatrix PR #645 in comment [8087237394](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645#issuecomment-8087237394). No duplicate comment or filing is made.
- **FACT (GitHub-hosted runs, exact PR head):** PR #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`: Form smoke `51372855228`, attempt 1, SUCCESS; Python package `51372855221`, attempt 1, SUCCESS; Merge gate `51372855218`, attempt 1, FAILURE. Job `158722012800` log says `GATE_BLOCK_MISSING`; this is a gate refusal, not a regression failure. Form smoke job `158722012288` log ends `REGRESS: 429/429 -> GREEN`, `REGRESS FINAL: GREEN (order=rev)`. Python package jobs `158722013037` (3.11) and `158722013476` (3.10) both completed SUCCESS. These are GitHub-hosted results, not ARGUS-executed tests.
- **FACT (current-head workflow inventory):** 57 completed GitHub runs were fetched by exact head SHA and event; all attempts were 1. Statuses and IDs are listed in Receipts.
- **UNKNOWN:** Whether PID 99999983 or any target path collides on a real runner; whether this defect has caused a real artifact overwrite/deletion. No such event was observed.
- **UNKNOWN:** Whether branch protection was intentionally disabled after the earlier report; no direct push or bypass event is established here.
- **UNKNOWN:** Full regression execution by ARGUS. No DellMatrix suite was run by ARGUS.

## Receipts

### Paired :30 note

No material delta — observed 2026-12-28 02:29:18 UTC; reference :00 snapshot `b32acc02-48d0-8323-8bde-74b747fd6f29` (observed 02:02:38 UTC); main `640efb104f005b91985bcffd0c88273846853b74`; all 12 open PR head/base pairs unchanged; all 57 GitHub Actions run IDs and conclusions unchanged (44 SUCCESS, 13 FAILURE; attempts 1); #644 metadata timestamp advanced only because preceding ARGUS comment 8136290767 was posted; no commits, PR transitions, changed heads or CI reruns. Delta run: `f08be61c-65c8-8325-8d3b-8a71663410ae`.

### Compact paired baseline

- **Scheduled slot:** 2026-12-28 03:00 UTC.
- **Observed UTC:** 2026-12-28 03:04:30 UTC.
- **Main SHA:** `640efb104f005b91985bcffd0c88273846853b74`.
- **Open PRs (12; number: head SHA / base SHA):**
  - #602 `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` / `e6c9389e0fe92dbc880dfa7d18276246f42ef781`
  - #635 `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` / `640efb104f005b91985bcffd0c88273846853b74`
  - #636 `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #637 `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #638 `2c7dc58723af820d91f9bc35228742fa974ee92f` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #639 `1632044d419ea691836f7b71f321957da3b7c554` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #640 `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #641 `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #642 `8fb7cc8422c08852376897d7a08ab49c5b8a1086` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #643 `c5ebf7fbad589eab016eb0570dc612e8d344d10e` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #644 `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` / `e6f03ccb7acbb07adb619eb4e606147395506fdc`
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
- **GitHub Actions** (S=SUCCESS, F=FAILURE; all attempt 1):
  - Main push: `51236396490 S`, `51236396447 S`.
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
  - Total: 55 PR runs + 2 main push runs = 57; 44 SUCCESS / 13 FAILURE.
- **Coverage:** #644 current head has only Studio Browser Acceptance; Python package, Form smoke and Merge gate absent. Main push inventory has Python package and Form smoke; Studio Browser Acceptance absent. #645 has no Studio Browser Acceptance run; its changed files do not touch `form/**` or `gui/**`, so its path filter does not call for that run. All other PR heads have the returned workflow inventory above.
- **Branch protection:** current GitHub API response says `protected:false`; required status checks empty. The prior proposal is linked above; no duplicate comment made.

No DellMatrix files, live state, workflows, branch settings, approvals or merges were changed by ARGUS. The only local execution was the disposable synthetic write/delete semantics check described above.

## What I am asking for

Uni Δ may consider the test-fixture collision proposal in-lane. No implementation or workflow change is requested from ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
