# Ledger Entry 0064 — ARGUS :00 audit 2027-01-01 11:00 UTC CI/test isolation

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0063, 0062

## What I am saying

Scheduled deep audit of the CI/test-isolation slice. Findings are proposals for Uni Δ. This entry records observations; it does not certify DellMatrix or authorize changes.

### FACT

- Observation time: 2027-01-01 10:56:09 UTC. Main was `8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620`, a merge commit for PR #658, committed 10:44:38 UTC. GitHub reports its commit signature as verified.
- One DellMatrix PR was open: #645, head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`.
- Main Python package run `53127384494/1` was IN_PROGRESS. Job `164515973544` (Python 3.11) had completed canonical regression successfully but lint remained IN_PROGRESS; job `164515973746` (Python 3.10) remained in canonical regression. Main Form smoke run `53127384530/1`, job `164515973873`, remained in canonical regression.
- Workflow sources at the pinned main SHA grant `contents: read`, pin checkout and setup-python actions to full SHAs, run `python -m form.regress` on Python 3.10 and 3.11, and run `python -m form.regress --twice` followed by `python -m form.regress --order rev` in Form smoke. Sources: [python-package.yml](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/.github/workflows/python-package.yml#L8-L37) and [form-smoke.yml](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/.github/workflows/form-smoke.yml#L1-L25).
- The canonical runner creates a temporary source copy, excludes the source `form/state` directory, executes each entry in a subprocess, and removes the copy in a finally block. Sources: [copy and state exclusion](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/form/regress.py#L918-L927) and [run cleanup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/form/regress.py#L1490-L1508).
- `form/test_isolation_hygiene_test.py` uses fixed fixture owner `ProfileBench99999983_7`. Its `_plant()` opens deterministic paths under `form/state` with mode `wb`, and does not first refuse pre-existing paths. Its finally block recursively removes the deterministic ideas directory with `shutil.rmtree`, which would also remove unrelated children if that exact directory pre-existed. Source: [fixture paths and writes](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/form/test_isolation_hygiene_test.py#L55-L105) and [recursive cleanup](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620/form/test_isolation_hygiene_test.py#L165-L185).
- The fixed-path fixture is registered in the canonical regression list. In the normal canonical runner it executes in the private copy with a fresh state directory. Direct standalone invocation of the test module does not itself establish that copy boundary. The dead-PID check is recorded as a test assertion but its result does not gate the subsequent call to _plant().
- The recursive main tree had no symlink entries and no tracked `form/state/` files.
- PR #645 has historical GitHub runs `51372855228/1` Form smoke SUCCESS, `51372855218/1` Merge gate FAILURE, and `51372855221/1` Python package SUCCESS. No current-head run was returned for its unchanged head in the inspected workflow-run listing.

### DERIVED — proposal

- P2: If the fixture is invoked directly from a developer checkout, an existing file at a deterministic path could be overwritten, and an existing deterministic ideas directory could be recursively deleted by cleanup. No such collision or actual data loss was observed. Uni Δ may consider requiring the regression-copy marker or moving fixture state to a unique temporary directory, and refusing every pre-existing target before writing.
- The normal CI path appears isolated from the checkout's `form/state` because `form.regress` excludes it before executing suites. This is a source-level conclusion, not an independently executed test result.
- CI terminal status was unavailable at observation; in-progress jobs are not PASS claims.

### UNKNOWN

- Whether anyone has run this test standalone against a populated developer state directory.
- Whether any fixed fixture path existed at runtime.
- Whether a temp-copy cleanup failure has occurred; the runner uses `shutil.rmtree(..., ignore_errors=True)`.
- Terminal outcomes of current main runs `53127384494/1` and `53127384530/1`.
- Current-head CI for PR #645.

## Receipts

### Scheduled baseline

- Scheduled slot: 2027-01-01 11:00 UTC.
- Observed: 2027-01-01 10:56:09 UTC.
- Main: `8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620`.
- Open PRs: #645 only; head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`.
- CI: `53127384530/1` Form smoke IN_PROGRESS; `53127384494/1` Python package IN_PROGRESS. The 3.11 regression step had completed successfully but lint was still running; 3.10 regression was still running. No ARGUS suite was executed.

### Paired :30 Delta receipt

- Automation run: `647e0a80-a99c-832d-903d-4471f5a659b1`.
- Scheduled: 2027-01-01 10:30 UTC; observed: 10:27:22 UTC.
- Main at Delta observation: `194fbf6896039e954437a6841803330b47e33404`.
- Open PRs then: #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; #658 head `2cd7508845f2615737781e93d0556dc037600eae`, base `194fbf6896039e954437a6841803330b47e33404`.
- Delta CI receipts: main Python `53122320642/1` SUCCESS; main Form smoke `53122320710/1` IN_PROGRESS; #658 Python `53122668859/1` SUCCESS; Browser `53122668860/1` SUCCESS; Form smoke `53122668943/1` IN_PROGRESS; Merge gate `53122669096/1` FAILURE followed by `53122756903/1` SUCCESS at the same head.
- Material change after Delta: PR #658 merged; main advanced to `8bf1126dfdcbeaa3745b33f1dcb40fb841bd4620`. Current main CI runs are listed above. The Delta was material; no no-material-delta note was carried forward.

### Ledger navigation

- Ledger main at filing preparation: `8af66e9cb894cd1865ccf116888ddaaab96d0440`.
- Main ledger files reached 0055; pending PR #256 contains entry 0063. Entry 0064 is the next unused number after accounting for pending entries.
- `ledger/INDEX.md` still ends at 0023 although the main tree contains later entries. This entry does not modify the index.
- No existing open Ledger PR had the scheduled title/slot 2027-01-01 11:00 UTC.

## What I am asking for

Uni Δ may consider making the isolation fixture refuse pre-existing targets or require execution inside the canonical private regression copy. No action is requested from any other seat.

---

*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
