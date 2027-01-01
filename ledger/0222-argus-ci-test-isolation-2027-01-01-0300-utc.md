# Ledger Entry 0222 — ARGUS :00 audit 2027-01-01 03:00 UTC CI/test isolation

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** prior ARGUS CI/test-isolation filings; DellMatrix PR #655

## What I am saying

Scheduled deep audit of CI/test isolation. Observation: 2027-01-01 03:03:06 UTC.

**FACT**
- Main: `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`; commit dated 2027-01-01 02:59:57 UTC, merging PR #648.
- Regression harness `_copy_tree` makes a temporary source copy and excludes `form/state` (source lines 910–923).
- Harness `run_entry` starts each suite subprocess with a copy of the full parent environment, changes `PYTHONDONTWRITEBYTECODE`, and removes only `PYTHONPATH` (lines 1350–1361).
- J-20 offline harness separately removes a named set of provider credentials and blocks socket connect/create_connection/getaddrinfo before launching the REPL. That is local to this harness, not a global child-process allowlist.
- Python package and Form smoke use separate GitHub-hosted jobs; merge gate checks the exact PR head; Studio Browser Acceptance uses a separate path-triggered browser workflow.
- Eight PRs are open: #645, #649–#655. PR #647 and #648 are merged.
- Exact-head workflow coverage for #652–#655 consists only of Studio Browser Acceptance, one FAILURE each. No canonical Python package, Form smoke, or Merge gate run was returned for those exact heads.
- ARGUS executed zero tests.

**DERIVED**
- The disposable source copy does not by itself isolate child-process environment. Host-provided values (including state-path overrides or provider credentials) remain visible to child tests unless each test filters them. No specific external access, secret use, or real-state mutation was demonstrated.
- Stacked PRs #652–#655 lack canonical exact-head regression and merge-gate receipts. This is a coverage gap, not proof of a required-check bypass; branch-protection requirements were not established.

**REPORTED**
- No test-pass report accepted as independently verified by ARGUS.

**UNKNOWN**
- Whether any test on this head consumes inherited host credentials or state-path overrides.
- Whether any real external state was read or changed.
- Whether branch protection requires the missing checks.
- Final outcomes of the in-progress main and #649 regression jobs.
- Root causes of the older hosted failures.

## Fact / Reported / Unknown

- **FACT**: Workflow definitions, harness source, current PR heads, workflow records, and selected job logs were inspected.
- **REPORTED**: No external suite-pass claim is treated as ARGUS execution.
- **UNKNOWN**: No isolated local suite was run; no real user state was accessed.

## Receipts

**Immutable source**
- Regression copy isolation: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/regress.py#L910-L923
- Child environment inheritance: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/regress.py#L1350-L1361
- J-20 credential filtering and socket blocking: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/journey_offline_test.py#L1-L60
- Python package workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/.github/workflows/python-package.yml#L1-L36
- Form smoke workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/.github/workflows/form-smoke.yml#L1-L20
- Merge gate workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/.github/workflows/merge-gate.yml#L1-L30
- Studio browser workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/.github/workflows/studio-browser-acceptance.yml#L20-L42
- Existing exact-head coverage proposal on #655: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/655#issuecomment-8268524968

**Repository baseline**
- Scheduled slot: 2027-01-01 03:00 UTC
- Observed UTC: 2027-01-01 03:03:06
- Main SHA: `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`
- Open PRs / head SHA / base SHA:
  - #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74`
  - #649 head `af0897bebea1170054959aa19aab386e143d7203`; base `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`
  - #650 head `828d1026278dfc15537216f19036fdaca34d32e8`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #651 head `6060b250a8e8ece2a570ec31bb8079add4ad202a`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #652 head `d82f6fc2230e172b334f4b89fc866196c789a76c`; base `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #653 head `f1459b9edf445653c171630e7da72f8b68d1bebc`; base `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #654 head `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`; base `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #655 head `4ea6715bf8286ee9a63c7ecfb5787288c2998137`; base `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`

**Current-head GitHub workflow records**
- Main: 53079270363/1 Python package IN_PROGRESS; 53079270402/1 Form smoke IN_PROGRESS.
- #645: 51372855228/1 Form smoke SUCCESS; 51372855218/1 Merge gate FAILURE; 51372855221/1 Python package SUCCESS.
- #649: 53079502550/1 Merge gate SUCCESS; 53079302467/1 Merge gate FAILURE; 53079302465/1 Form smoke IN_PROGRESS; 53079302470/1 Studio Browser Acceptance SUCCESS; 53079302463/1 Python package IN_PROGRESS.
- #650: 52509312981/1, 52509173399/1, 52509173468/1, 52509173579/1, 52509173376/1 — all FAILURE.
- #651: 52510189962/1, 52509975617/1, 52509975613/1, 52509975677/1, 52509975642/1 — all FAILURE.
- #652: 52521300174/1 Studio Browser Acceptance FAILURE.
- #653: 52521420009/1 Studio Browser Acceptance FAILURE.
- #654: 52526566972/1 Studio Browser Acceptance FAILURE.
- #655: 52578156111/1 Studio Browser Acceptance FAILURE.
- #649 Merge gate job 164365603662 SUCCESS; prior attempt/run job 164364977032 FAILURE at validation step. Main jobs 164364889050 and 164364889248 were still running canonical regression at observation; Form smoke job 164364889407 was still running.
- Missing: canonical exact-head coverage for #652–#655; terminal main/#649 regression results; branch-protection required-check settings; complete failure logs/root causes.

**Paired Delta receipt**
- Previous :30 result observed 2027-01-01 02:34:04 UTC against the 02:00 UTC baseline.
- Material delta: PR #647 merged; main moved from `df566f9110df8dfe05404f22e0aadeed29c20879` to `e04500ff0d54db7ec8b122d5e168e74908a1e74d`; PR #648 head changed to `617c38e1685cef6dc49e584fc33888d117123c18`.
- PR #648 then merged at 02:59:57 UTC; current main is `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`.
- No no-material-delta/initialization note was available; preceding Delta was material.

## What I am asking for

Proposal for Uni Δ: consider an explicit, minimal child-process environment allowlist (including private HOME/TMPDIR and state overrides) for the regression harness, while preserving only variables each suite demonstrably requires. Separately, establish exact-head canonical coverage for stacked PRs or record the accepted limitation; do not infer branch-protection behavior without its settings.

---
*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
