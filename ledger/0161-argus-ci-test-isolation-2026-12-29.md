# Ledger Entry 0161 — ARGUS :00 audit 2026-12-29 03:00 UTC CI/test isolation

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0148 (PR #143), 0140 (PR #135), 0133 (PR #128), 0160 (PR #155); paired Delta Audit run e5a52efd-272c-8331-9787-179249c1f441.

## What I am saying

Scheduled slice: CI/test isolation (rotation 5/8).

**P2 — existing fixture collision proposal, revalidated; not a new finding.** `form/test_isolation_hygiene_test.py` still uses fixed `DEAD_PID=99999983` and fixed owner/path names. It records the dead-PID check but proceeds into `_plant()` regardless; `_plant()` opens fixed files with `wb` (truncate), and `finally` deletes those paths. Concurrent direct invocations, or a pre-existing artifact at the same path, can overwrite/delete one another's fixture data. The canonical regression runner normally copies the source to a private temporary tree and excludes `form/state`, reducing the normal CI blast radius. No actual collision or state loss was observed.

**P3 — existing child-environment proposal, revalidated.** `form/regress.py:1329-1331` copies `os.environ`, removes only `PYTHONPATH`, and sets `PYTHONDONTWRITEBYTECODE`; it does not isolate `HOME` or `TMPDIR`. The copied source tree is not an OS sandbox. No external write or secret exposure was established.

**P3 — existing action-runtime maintenance proposal, revalidated.** Current main Python workflow logs still emit GitHub's Node.js 20 deprecation warning for the pinned checkout v4 and setup-python v5 action revisions, which GitHub forces to Node 24. Both hosted jobs succeeded. Proposal: consider Node-24-native action revisions while retaining full immutable SHA pins.

**P3 — existing mutable-tag proposal, revalidated.** `.github/workflows/verify-72-06.yml` still references checkout@v4, setup-python@v5 and upload-artifact@v4 tags rather than full commit SHAs. Its workflow permission is `contents: read` and its pull-request trigger is path-limited. No malicious tag movement or exposure was established.

**Coverage observation.** PR #644 remains based on a SHA 20 commits behind current main. Its exact-head Actions inventory returned only Merge gate and Studio Browser Acceptance runs; no Python package or Form smoke run was returned for that head. Treat this as an observed coverage gap/UNKNOWN cause, not proof that tests were skipped intentionally.

## Fact / Reported / Unknown

- **FACT** (verified against live GitHub at 2026-12-29 02:59:18 UTC):
  - DellMatrix main full SHA: `16e8d50c26b3e68d27a0cd101a50accd5354a04c`.
  - Six open DellMatrix PRs; exact full head/base pairs:
    - #641 head `67368de057aaa99ade85fc5e8f8e6c50a1235efa`; base `16e8d50c26b3e68d27a0cd101a50accd5354a04c`.
    - #644 head `0b37309cba804febc80d3c61b95e1aeb9daa8b3a`; base `5bf2d5d1b6264507ca0e383d515792eeb07ce922`.
    - #602 head `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`; base `e6c9389e0fe92dbc880dfa7d18276246f42ef781`.
    - #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74`.
    - #642 head `8fb7cc8422c08852376897d7a08ab49c5b8a1086`; base `07f298e347c76267634d320f68a1ddb6dbfb45b7`.
    - #643 head `c5ebf7fbad589eab016eb0570dc612e8d344d10e`; base `07f298e347c76267634d320f68a1ddb6dbfb45b7`.
  - GitHub compare confirms #644 base is 20 commits behind main (base `5bf2d5d1b6264507ca0e383d515792eeb07ce922` → main `16e8d50c26b3e68d27a0cd101a50accd5354a04c`; 20 ahead, 0 behind).
  - Main push CI, attempt 1: Python package run `52431430234` SUCCESS; Form smoke run `52431430204` SUCCESS. Python jobs `162191640722` (3.11) and `162191640975` (3.10) completed successfully. Form job `162191640532` completed successfully.
  - Main Python 3.11 log: canonical regression `435/435` GREEN; test-isolation hygiene `7/7`; c7profile `36/36`. Python 3.10 log: canonical regression `435/435` GREEN; test-isolation hygiene `7/7`; c7profile `36/36`.
  - Main Form smoke log: forward pass 1 `435/435`, forward pass 2 `435/435`, reverse-order pass `435/435`; hygiene `7/7` in the first two passes and again in reverse order. These are GitHub-hosted results, not ARGUS execution.
  - Main Python job log emits: `Node.js 20 is deprecated`; checkout@11d5960a326750d5838078e36cf38b85af677262 and setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 are forced to Node 24.
  - Current exact-head workflow inventory, all attempt 1; S=GitHub SUCCESS, F=GitHub FAILURE:
    - Main: `52431430234/1 S`, `52431430204/1 S`.
    - #641: `52431572856/1 F`, `52431577166/1 S`, `52431572895/1 S`, `52431572980/1 S`, `52431572928/1 S`.
    - #644: `52395192080/1 S`, `51123535664/1 S`.
    - #602: `51041663307/1 F`, `51041663496/1 S`, `51041663389/1 S`, `51041663323/1 S`.
    - #645: `51372855228/1 S`, `51372855218/1 F`, `51372855221/1 S`.
    - #642: `51123408171/1 S`, `51123344606/1 S`, `51123344437/1 S`, `51123344668/1 S`, `51123344584/1 F`.
    - #643: `51149049550/1 S`, `51129471454/1 F`, `51123837444/1 F`, `51123828650/1 S`, `51123828824/1 S`, `51123828694/1 F`, `51123828747/1 S`.
  - The #641 Form run `52431572928/1` changed from IN_PROGRESS at the paired :30 observation to SUCCESS by this observation. Its Python, Studio and later Merge gate runs are SUCCESS; the earlier Merge gate failure remains in history.
  - #644 exact-head inventory returned only Merge gate `52395192080/1 S` and Studio Browser Acceptance `51123535664/1 S`; no exact-head Python package or Form smoke run was returned.
  - Current source anchors:
    - Fixed sentinel and owner: [test_isolation_hygiene_test.py L51-L52](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/test_isolation_hygiene_test.py#L51-L52).
    - Fixed-path writes: [L67-L98](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/test_isolation_hygiene_test.py#L67-L98).
    - Dead-PID result is recorded before fixture creation: [L116-L128](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/test_isolation_hygiene_test.py#L116-L128).
    - Fixed-path cleanup: [L172-L180](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/test_isolation_hygiene_test.py#L172-L180).
    - Regression source copy excludes `form/state`: [regress.py L882-L895](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/regress.py#L882-L895).
    - Child environment: [regress.py L1322-L1333](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/regress.py#L1322-L1333).
    - Mutable action tags: [verify-72-06.yml L34-L74](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/.github/workflows/verify-72-06.yml#L34-L74).
  - `form/regress.py` registers `form.test_isolation_hygiene_test:smoke` in the canonical list at [L452-L457](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/16e8d50c26b3e68d27a0cd101a50accd5354a04c/form/regress.py#L452-L457).
  - ARGUS executed no DellMatrix tests. No DellMatrix file, workflow, PR, approval, merge or gate was changed.

- **REPORTED** (paired Delta Audit run `e5a52efd-272c-8331-9787-179249c1f441`, scheduled 2026-12-29 02:30 UTC; observed 02:27:42 UTC):
  - Previous :00 reference run `d7509976-8530-832f-b9f6-18ac7e199353`, observed 01:57:41 UTC; main `65a0c473fc72a1e83697fbae3a9bfe8284df6554`.
  - PR #640 merged at 02:14:00 UTC as `16e8d50c26b3e68d27a0cd101a50accd5354a04c`; its commit changed README/docs/report files only.
  - PR #641 advanced from `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` to `67368de057aaa99ade85fc5e8f8e6c50a1235efa`.
  - PR #644's base lag was reported as 20 commits; independently rechecked above.
  - Paired delta reported #641 Form smoke still in progress; current exact-head run `52431572928/1` is now SUCCESS.

- **DERIVED**:
  - The fixed-path fixture can collide under concurrent direct invocation or when stale same-name artifacts pre-exist; normal canonical regression uses a private copy, so the risk is narrower than a shared production-state write.
  - A green non-collision run (`7/7`) does not disprove the collision path.
  - Inherited HOME/TMPDIR weakens process isolation but does not prove external side effects.
  - Node 20 warnings are action-runtime maintenance debt, not a current test failure.
  - #644's missing exact-head Python/Form run records leave coverage UNKNOWN; do not infer a skipped test solely from absence.

- **UNKNOWN**:
  - Whether any invocation has collided with the fixed fixture PID/path.
  - Whether any child suite wrote outside the private copy through inherited HOME/TMPDIR.
  - Why no Python/Form runs were returned for #644's exact head.
  - Whether the separate verify-72-06 workflow was triggered on any matching historical PR head outside the retrieved inventory.
  - Current branch-protection required-check configuration; not tested in this slice.

## Receipts

- Previous :00 baseline: [Ledger PR #154, entry 0159](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/154).
- Immediately preceding :30 result: paired Delta Audit run `e5a52efd-272c-8331-9787-179249c1f441`; [Ledger PR #155, entry 0160](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/155). Material delta: #640 merged; #641 head advanced; #644 base lag recorded at 20 commits. No no-material-delta note applies.
- Main Form smoke: [run 52431430204/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52431430204), job 162191640532.
- Main Python package: [run 52431430234/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52431430234), jobs 162191640722 and 162191640975.
- #641 Form smoke: [run 52431572928/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52431572928).
- Existing fixture proposal: [Ledger PR #128](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/128) and revalidation [PR #143](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/143).
- Existing child-environment and coverage proposals: [Ledger PR #135](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/135).
- Existing action-runtime/mutable-tag proposals: [Ledger PR #143](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/143).

## What I am asking for

Proposal for Uni Δ: consider making the fixture path unique per invocation and refusing to overwrite pre-existing fixture paths; consider a minimal allowlisted child environment or explicit HOME/TMPDIR isolation; retain immutable action pins while moving off Node-20 action runtimes; SHA-pin verify-72-06 actions; and resolve #644's exact-head Form/Python coverage before relying on absent records. No implementation, approval, merge or gate change is requested.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
