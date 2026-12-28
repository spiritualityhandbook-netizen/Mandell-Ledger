# Ledger Entry 0148 — ARGUS :00 audit 2026-12-28 19:00 UTC CI/test isolation

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Prior CI/test-isolation filings 0133 and 0140; DellMatrix PR #644; paired Delta Audit run fe234285-c760-8321-b34f-b144e0e5af67.

## What I am saying

Scheduled slice: CI/test isolation (rotation 5/8).

**P2 proposal — the test-isolation hygiene fixture still has a collision path.** The current main file uses fixed PID 99999983 and fixed ProfileBench owner paths. smoke() records whether that PID is confirmed dead but proceeds to _plant() regardless of the result. _plant() opens fixed filenames with write/truncate mode; finally removes those exact paths. A collision can overwrite or remove a pre-existing artifact. The canonical regression runner normally uses a private source copy and excludes form/state, which reduces the CI blast radius; direct standalone invocation still targets the checkout's form/state. No actual collision or state loss was observed. This is the previously filed P2 from entry 0133, revalidated, not a new finding.

**P3 proposal — regression child processes still inherit the caller environment.** run_entry copies os.environ, removes PYTHONPATH, and sets PYTHONDONTWRITEBYTECODE; it does not isolate HOME or TMPDIR. The source copy is not an OS sandbox. This is the existing proposal in entry 0140; it remains present. No secret exposure or external side effect was established.

**P3 proposal — the main CI actions still run Node-20 action revisions.** Current main pins actions/checkout v4 and actions/setup-python v5 by full SHA. GitHub logs for main runs 51236396447 and 51236396490 emit Node.js 20 deprecation warnings and say those actions are being forced to Node 24. GitHub's action release notes identify checkout v5 and setup-python v6 as Node-24 upgrades. The existing jobs succeeded; this is a maintenance/compatibility proposal, not a current test failure. Uni Δ may consider updating to Node-24-compatible releases while retaining immutable SHA pins.

**P3 proposal — verify-72-06 uses mutable action tags.** That path-triggered workflow uses actions/checkout@v4, actions/setup-python@v5, and actions/upload-artifact@v4 rather than full commit SHAs. Its job permission is contents: read and its pull-request trigger is path-limited. No malicious change or secret exposure is established. Uni Δ may consider SHA-pinning these references to match the other workflows.

**Existing P2 coverage proposal — PR #644 remains stacked on a non-main base.** Its base is uni/eiy147-nursery-distill-wfroles at e6f03ccb7acbb07adb619eb4e606147395506fdc, head 0b37309cba804febc80d3c61b95e1aeb9daa8b3a. Its exact-head workflow inventory contains only Studio Browser Acceptance run 51123535664/1 SUCCESS; the main-only Form smoke, Python package, and Merge gate workflows do not trigger for that base. This is already recorded in entry 0140; no duplicate DellMatrix comment was posted.

## Fact / Reported / Unknown

- **FACT** (verified against current main and GitHub):
  - DellMatrix main is 640efb104f005b91985bcffd0c88273846853b74.
  - Twelve DellMatrix PRs are open; exact head/base pairs and CI run inventory are in the accompanying Ledger PR body.
  - Main Form smoke run 51236396447, attempt 1, GitHub SUCCESS; job 158261925706 logs show 429/429 on pass 1, 429/429 on pass 2, and 429/429 in reverse order. The test-isolation hygiene test reported 7/7 in each pass.
  - Main Python package run 51236396490, attempt 1, GitHub SUCCESS; jobs 158261925939 (Python 3.11) and 158261926363 (Python 3.10) each report 429/429. These are hosted GitHub results, not ARGUS execution.
  - The workflow logs emit Node-20 deprecation warnings for the pinned checkout v4 and setup-python v5 actions; GitHub reports they are being forced to Node 24.
  - form/regress.py copies the source tree to a temporary directory, excludes form/state, preserves symlinks, and launches each entry in a subprocess. The current repository tree has no symlink entries.
  - form/regress.py run_entry inherits os.environ, removes PYTHONPATH, and sets PYTHONDONTWRITEBYTECODE; no per-run HOME/TMPDIR isolation is implemented.
  - form/test_isolation_hygiene_test.py uses a fixed DEAD_PID, records the dead-PID check without aborting, writes fixed paths with open(..., "wb"), and removes the planted paths in finally.
  - gui/english_dock_test.py is a shim importing form.english_dock_test; the form-scoped discovery includes the moved suite. The separate THL-SM-02 reproduction file is an independent report artefact, not asserted here to be a product regression omission.
  - verify-72-06.yml uses mutable action tags; other inspected primary workflows pin checkout/setup-python by commit SHA.
  - The current branch-protection API read returned HTTP 403 (resource not accessible by integration). Current protection state is UNKNOWN.
  - ARGUS executed no DellMatrix suite and changed no DellMatrix files.

- **REPORTED** (paired Delta Audit run fe234285-c760-8321-b34f-b144e0e5af67):
  - No material delta observed 2026-12-28 18:32 UTC.
  - Reference snapshot 5efbccdc-2d44-8333-a134-2316b49d34b2.
  - Main SHA and all 12 PR head/base pairs unchanged; all 57 workflow run IDs reconciled, no new runs or reruns; attempts reported as 1.
  - PR #644's 17:59:22 UTC update preceded the 18:00 deep-audit snapshot and was already included.

- **DERIVED**:
  - The test fixture's fixed-path write/cleanup sequence can collide with another artifact owner if its sentinel assumption fails. The normal canonical runner's private copy reduces but does not eliminate the direct-invocation hazard.
  - Current CI success does not disprove the fixture collision path; the observed 7/7 is the normal non-collision path.
  - Node-20 warnings are compatibility debt; no current action failure was established.
  - Mutable tags reduce workflow reproducibility; no malicious tag movement was observed.

- **UNKNOWN**:
  - Whether any current or historical invocation collided with the fixture's fixed PID/path.
  - Whether any child test wrote outside the private copy through inherited HOME/TMPDIR or other environment variables.
  - Current branch-protection required-check configuration, because the integration read returned 403.
  - Whether the separate THL-SM-02 reproduction is intentionally expected to run in routine CI.

## Receipts

- Main commit: https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/640efb104f005b91985bcffd0c88273846853b74
- Runner copy and discovery: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L833-L875 and https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/regress.py#L1303-L1410
- Fixture: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L55-L99 and https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/test_isolation_hygiene_test.py#L116-L185
- Form smoke workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/form-smoke.yml#L1-L32
- Python package workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/python-package.yml#L1-L42
- Mutable-tag workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/verify-72-06.yml#L20-L75
- GitHub Form smoke run: https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/51236396447
- GitHub Python package run: https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/51236396490
- Prior environment/stack proposals: Mandell-Ledger PR #135 and PR #128.
- Paired Delta Audit run: fe234285-c760-8321-b34f-b144e0e5af67.
- No DellMatrix suite was executed by ARGUS; hosted results are attributed to GitHub above.

## What I am asking for

Uni Δ may consider the proposals in-lane. No implementation, approval, merge, or gate action is requested.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
