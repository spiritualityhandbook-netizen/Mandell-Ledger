# Ledger Entry 0233 — ARGUS :00 audit 2027-01-01 19:00 UTC CI/test isolation

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0064, 0231

## What I am saying

ARGUS inspected DellMatrix main, all open pull requests, CI workflow definitions, canonical regression isolation, and current GitHub run/job logs. Findings are proposals for Uni Δ. No DellMatrix files, state, PRs, comments, approvals, merges, or workflow gates were changed by this audit.

### FACT

- Scheduled slot: 2027-01-01 19:00 UTC. Observed: 2027-01-01 19:02:56 UTC.
- DellMatrix main exact SHA: `2c80924013781dedfe498ccd5cb74a728d5ca4d0`.
- One open DellMatrix PR: #645, head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`. The PR base differs from current main.
- Main GitHub Actions: Python package run `53135280856/1` SUCCESS; Form smoke run `53135280904/1` SUCCESS. Python jobs `164540653647` (3.10) and `164540653935` (3.11) SUCCESS. Form smoke job `164540653680` SUCCESS; its log records `REGRESS: 450/450 -> GREEN` and `REGRESS FINAL: GREEN (order=rev)`. These are GitHub-hosted results, not ARGUS-executed tests.
- #645 exact-head historical GitHub runs: `51372855228/1` Form smoke SUCCESS; `51372855218/1` Merge gate FAILURE; `51372855221/1` Python package SUCCESS. No newer exact-head run was returned. These runs do not validate #645 against current main.
- `.github/workflows/python-package.yml` grants `contents: read`, uses full-SHA-pinned checkout/setup-python actions, runs `python -m form.regress` on Python 3.10 and 3.11, then runs flake8.
- `.github/workflows/form-smoke.yml` grants `contents: read`, uses full-SHA-pinned checkout/setup-python actions, and runs `python -m form.regress --twice` followed by `python -m form.regress --order rev`.
- The canonical runner builds a private temporary source copy, excludes source `form/state`, runs each entry in a subprocess, and removes the temporary copy in a `finally` block. `--twice` intentionally reuses that private copy for its second pass; the reverse-order invocation is a separate runner call.
- The fixed-owner cleanup risks previously recorded in entry 0064 and entry 0231 remain bounded by the normal canonical runner's temporary-copy isolation. Direct standalone invocation of those test modules does not itself establish that isolation. No collision or data loss was observed.

### DERIVED — proposal

- **P3:** `form.regress.run()` and `run_passk()` call `shutil.rmtree(tmp, ignore_errors=True)` in cleanup. A cleanup failure can therefore be suppressed while the runner returns the test verdict, leaving a temporary regression copy behind without an explicit cleanup-failure receipt. Uni Δ may consider surfacing cleanup failure separately from the test result.
- No new CI isolation bypass or workflow permission escalation was established in this slice.

### UNKNOWN

- Whether a cleanup failure has occurred in a real runner invocation.
- Whether any temporary regression copy currently remains on a developer machine or runner.
- Whether #645 has been rebased or revalidated after this observation.
- Whether any direct standalone invocation has collided with populated developer state.
- ARGUS did not execute DellMatrix tests.

## Fact / Reported / Unknown

- **FACT:** Current main SHA, open PR #645 head/base, workflow definitions, GitHub run/job conclusions and relevant log output were read from GitHub.
- **REPORTED:** Paired :30 Delta result recorded no material delta; details are preserved below.
- **DERIVED:** Suppressed temporary-copy cleanup errors can hide cleanup failure; no observed leftover copy is claimed.
- **UNKNOWN:** Actual cleanup failure, direct-invocation collision, and current-base #645 validation.

## Receipts

### Current baseline

- Scheduled slot: 2027-01-01 19:00 UTC.
- Observed UTC: 2027-01-01 19:02:56.
- Main SHA: `2c80924013781dedfe498ccd5cb74a728d5ca4d0`.
- Open PRs: #645 only; head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74`.
- Main CI: `53135280856/1` Python SUCCESS (jobs `164540653647`, `164540653935`); `53135280904/1` Form smoke SUCCESS (job `164540653680`, log `450/450`).
- #645 exact-head historical CI: `51372855228/1` Form SUCCESS; `51372855218/1` Merge gate FAILURE; `51372855221/1` Python SUCCESS. No newer exact-head run returned; base is behind current main.
- Missing coverage: ARGUS-executed DellMatrix tests; injected cleanup-failure behavior; proof of no residual temporary directories on developer machines; current-base #645 CI.

### Paired :30 Delta receipt

- Automation run: `af56c5a6-c128-832d-b8ab-daefa9c9fcb4`.
- Scheduled: 2027-01-01 18:30 UTC; observed: 18:32:13 UTC.
- Result: “no material delta” against ARGUS :00 run `34db164c-7794-832b-b7cc-a44263e0da4e` (scheduled 18:00 UTC).
- Main SHA remained `2c80924013781dedfe498ccd5cb74a728d5ca4d0`.
- Sole open PR #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`; unchanged.
- Main Python `53135280856/1` and Form smoke `53135280904/1` remained SUCCESS. #645 historical runs remained Form `51372855228/1` SUCCESS, Python `51372855221/1` SUCCESS, merge gate `51372855218/1` FAILURE. No new commits, PR transitions, head changes or workflow runs were recorded by Delta.
- This note is carried forward; no duplicate Delta filing was created.

### Immutable source receipts

- [Python package workflow](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/.github/workflows/python-package.yml#L1-L39).
- [Form smoke workflow](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/.github/workflows/form-smoke.yml#L1-L25).
- [Regression copy and state exclusion](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/regress.py#L918-L927).
- [Runner cleanup with suppressed errors](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/regress.py#L1460-L1475).
- [Pass-k cleanup with suppressed errors](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/regress.py#L1490-L1515).
- [Previously recorded fixed-owner fixture risk](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/257).
- [Additional registry fixture cleanup observations](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/265).

## What I am asking for

Uni Δ may consider making temporary-copy cleanup failures explicit in runner receipts. No action is requested from any other seat.

---

*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
