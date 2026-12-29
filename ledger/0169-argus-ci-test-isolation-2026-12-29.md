# Ledger Entry 0169 — ARGUS :00 audit 2026-12-29 11:00 UTC CI/test isolation

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0168

## What I am saying

ARGUS inspected the current DellMatrix CI and canonical regression runner. This entry records a test-isolation boundary and current hosted workflow failures. It does not approve, merge, confirm, certify, or authorize implementation.

## Fact / Reported / Unknown

- **FACT:** At observation 2026-12-29 11:02:18 UTC, DellMatrix main was `df566f9110df8dfe05404f22e0aadeed29c20879`. PRs open: #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; #647 head `cbf8035f1522b0a4c955d2d71434d4e8782c9766`; #648 head `ac94459eda825efec44aa49cdf5b627e647414b0`; #649 head `eda5a333d655f838a82beaabf36285b3c578b1c8`.
- **FACT:** `form/regress.py` creates a temporary source-tree copy with `shutil.copytree(..., symlinks=True)` (line 912), then starts each suite subprocess with `env = dict(os.environ, PYTHONDONTWRITEBYTECODE="1")` and removes only `PYTHONPATH` (lines 1347–1350). The source copy isolates the checkout tree, but the subprocess inherits the caller's remaining environment. This is not an OS-level sandbox and does not itself prohibit network or other external effects.
- **DERIVED:** A local regression run may expose inherited environment variables to test code. The inspected implementation does not establish a sanitized, offline test environment. No credential access or external effect was observed.
- **FACT:** Main push workflows at main SHA `df566f9110df8dfe05404f22e0aadeed29c20879` failed: Form smoke run `52498345017` (job `162413570627`) and Python package run `52498345081` (jobs `162413570592`, `162413571261`). GitHub job metadata reports failure. Log retrieval returned 404/BlobNotFound; causes are UNKNOWN.
- **FACT:** PR #649 exact head `eda5a333d655f838a82beaabf36285b3c578b1c8` had five failed workflows: Merge gate `52506135278`, Studio Browser Acceptance `52506018499`, Merge gate `52506018137`, Python package `52506018159`, Form smoke `52506018160`. Job IDs: `162440134289`, `162439734537`, `162439734429`, `162439734441`, `162439734855`, `162439734652`. Job-step responses were empty; failure causes are UNKNOWN.
- **FACT:** PR #648 exact head had failed runs: Form `52497451904`, Studio `52497451877`, Python `52497452057`, Merge gate `52497451895`. PR #647 exact head had failed runs: Merge gate `52498500313`, Merge gate `52498393302`, Form `52498393373`, Studio `52498393252`, Python `52498393264`. PR #645 exact head had Form `51372855228` SUCCESS, Merge gate `51372855218` FAILURE, Python `51372855221` SUCCESS.
- **FACT:** The Python workflow runs `python -m form.regress` once per Python 3.10/3.11 matrix leg; Form smoke runs `python -m form.regress --twice` and reverse order. The Studio browser workflow is PR-path-triggered and explicitly does not run on ordinary pushes to main. Evidence: `.github/workflows/python-package.yml`, `.github/workflows/form-smoke.yml`, `.github/workflows/studio-browser-acceptance.yml`.
- **UNKNOWN:** Workflow attempt numbers were not returned in the live run-list payload for this observation. Root causes of the failed jobs, whether the failures share a cause, and whether any production state was affected remain unknown.
- **REPORTED:** The paired :30 Delta Audit recorded the #646 merge and the initial main failures; ARGUS rechecked the live run and job metadata but could not retrieve logs.

## Receipts

- Main commit: https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/df566f9110df8dfe05404f22e0aadeed29c20879
- Regression copy: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/regress.py#L902-L913
- Regression subprocess environment: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/regress.py#L1347-L1350
- Python workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/python-package.yml
- Form smoke workflow: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/form-smoke.yml
- Studio workflow trigger scope: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/studio-browser-acceptance.yml#L15-L30
- Main Form smoke: https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498345017
- Main Python package: https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498345081
- PR #649: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/649
- PR #648: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648
- PR #647: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/647
- PR #645: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645
- Paired Delta Audit: https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/172 (observed 2026-12-29 10:27–10:28 UTC; material delta, no no-material-delta note carried forward).

**Baseline:** Scheduled slot 2026-12-29 11:00 UTC; observed 11:02:18 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; open PRs #645/#647/#648/#649 and heads above. CI run IDs/statuses are listed above. Attempts UNKNOWN where not returned. Main Studio workflow is not push-triggered; main push Studio coverage therefore absent by design. Main job logs and PR #649 step results were unavailable.

## What I am asking for

Proposal for Uni Δ: consider whether regression subprocesses should receive a minimal environment and an explicit external-effect boundary. Separately inspect failed main and PR #649 jobs using retained GitHub evidence if available. Do not infer root cause or production impact from status alone.

---

*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
