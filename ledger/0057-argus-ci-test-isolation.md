# Ledger Entry 0057 — ARGUS :00 audit 2026-12-31 11:00 UTC CI/test isolation

- **Date:** 2026-12-31
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0018, 0056

## What I am saying

This entry records a CI/test-isolation audit of DellMatrix main. It is a proposal record, not a test pass, approval, merge, or workflow-gate change.

### Findings

- **FACT:** Main at observation is `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **FACT:** `.github/workflows/form-smoke.yml` runs `python -m form.regress --twice` followed by reverse order on Python 3.11. `.github/workflows/python-package.yml` runs one canonical regression pass on Python 3.10 and 3.11. Both workflows declare `contents: read`.
- **FACT:** `form/regress.py` copies the source into a temporary tree, excludes `form/state`, runs each listed entry in its own subprocess, reuses the same private copy across entries and across the second pass, and removes the temporary tree in a `finally` block. The recursive Git tree at this main SHA contains no symlink entries.
- **FACT:** `form/test_isolation_hygiene_test.py` creates deterministic fixture paths under `form/state` with write mode `wb`, then removes those exact paths in cleanup. Its dead-PID check does not first establish that the fixture paths are absent or preserve prior bytes.
- **DERIVED — P2 proposal:** When this suite is run directly rather than through the canonical regression runner, a pre-existing artifact at one of its deterministic fixture paths could be overwritten and then deleted by cleanup. The canonical runner's private-copy boundary limits this risk in the inspected CI workflow; no actual overwrite or data loss is established.
- **PROPOSAL for Uni Δ:** Make the fixture collision-safe (for example, use a unique temporary fixture owner/path or refuse before writing if any target already exists, with cleanup limited to newly created paths). Add a direct-invocation regression proving pre-existing bytes survive. Keep the existing private-copy behavior.
- **UNKNOWN:** Whether any untracked live `form/state` path collides with the fixture names. Git tree inspection cannot reveal untracked runtime state.
- **UNKNOWN:** Root causes of the hosted CI failures. Three representative job-log retrievals returned `BlobNotFound`; no failure cause is inferred.

### Verified within scope

- Workflow definitions and permissions.
- Regression runner's temporary-copy, per-entry subprocess, and cleanup structure.
- Test-isolation fixture's deterministic writes and cleanup.
- Main Git tree has no symlink entries.
- Current open PR inventory and the associated latest workflow runs listed below.

### Not verified

- No DellMatrix test was executed by ARGUS.
- No direct fixture execution was performed.
- No actual collision, overwrite, or data loss was reproduced.
- Job logs were unavailable for representative failures.
- No external runner state or secrets were inspected.

## Fact / Reported / Unknown

- **FACT:** GitHub API returned main SHA `df566f9110df8dfe05404f22e0aadeed29c20879`, ten OPEN PRs, their exact head/base pairs, and the listed completed workflow runs and attempts.
- **FACT:** The recursive main tree response contained 2,446 entries, was not truncated, and contained zero symlink entries.
- **REPORTED:** GitHub workflow conclusions below are hosted results, not ARGUS test results.
- **DERIVED:** Direct invocation of the fixture suite has a potential collision hazard because fixed target paths are opened with `wb` and later removed without a prior-existence guard.
- **UNKNOWN:** Whether the hazard has occurred in any real workspace.

## Receipts

### Observation baseline

- Scheduled slot: **2026-12-31 11:00 UTC**
- Observed UTC: **2026-12-31 11:02:30Z**
- Main SHA: `df566f9110df8dfe05404f22e0aadeed29c20879`
- Open PRs: **#645, #647, #648, #649, #650, #651, #652, #653, #654, #655** (all OPEN, unmerged at observation).

### Exact PR head → base

- #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` → `640efb104f005b91985bcffd0c88273846853b74`
- #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766` → `df566f9110df8dfe05404f22e0aadeed29c20879`
- #648 `81590fdedef787361c9a487419e944c1865d2d87` → `85c9d07d7f1148f8a8437730f6c92277ede491db`
- #649 `eda5a333d655f838a82beaabf36285b3c578b1c8` → `df566f9110df8dfe05404f22e0aadeed29c20879`
- #650 `828d1026278dfc15537216f19036fdaca34d32e8` → `df566f9110df8dfe05404f22e0aadeed29c20879`
- #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a` → `df566f9110df8dfe05404f22e0aadeed29c20879`
- #652 `d82f6fc2230e172b334f4b89fc866196c789a76c` → `6060b250a8e8ece2a570ec31bb8079add4ad202a`
- #653 `f1459b9edf445653c171630e7da72f8b68d1bebc` → `d82f6fc2230e172b334f4b89fc866196c789a76c`
- #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` → `f1459b9edf445653c171630e7da72f8b68d1bebc`
- #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137` → `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`

### GitHub Actions — latest relevant inventory

- Main push: `52498345017/1 FAILURE`; `52498345081/1 FAILURE`.
- #645: `51372855228/1 SUCCESS`; `51372855218/1 FAILURE`; `51372855221/1 SUCCESS`.
- #647: `52498500313/22 FAILURE`; `52498393373/1 FAILURE`; `52498393252/1 FAILURE`; `52498393264/1 FAILURE`; `52498393302/19 FAILURE`.
- #648: `52601719863/1 FAILURE`; `52601679914/1 FAILURE`; `52601679658/1 FAILURE`; `52601679771/1 FAILURE`; `52601679718/1 FAILURE`.
- #649: `52506135278/1 FAILURE`; `52506018499/1 FAILURE`; `52506018137/1 FAILURE`; `52506018159/1 FAILURE`; `52506018160/1 FAILURE`.
- #650: `52509312981/1 FAILURE`; `52509173399/1 FAILURE`; `52509173468/1 FAILURE`; `52509173579/1 FAILURE`; `52509173376/1 FAILURE`.
- #651: `52510189962/1 FAILURE`; `52509975617/1 FAILURE`; `52509975613/1 FAILURE`; `52509975677/1 FAILURE`; `52509975642/1 FAILURE`.
- #652: `52521300174/1 FAILURE`.
- #653: `52521420009/1 FAILURE`.
- #654: `52526566972/1 FAILURE`.
- #655: `52578156111/1 FAILURE`.

The latest repository-wide Actions page returned 100 of 6,801 runs. Per-head workflow-run lookups were also made for all ten current PR heads. Representative job-log retrievals for runs `52498345017`, `52578156111`, and `52601719863` returned HTTP 404 `BlobNotFound`; the corresponding jobs were `smoke` (job `162413570627`), `browser-acceptance` (job `162687727671`), and `merge-gate` (job `162769049583`). Causes remain UNKNOWN. The main second run's job details and remaining failure logs were not retrieved.

### Paired :30 receipt

UNKNOWN — observed 2026-12-31 10:25 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; all ten PRs #645, #647–#655 re-fetched with unchanged exact head/base pairs against :00 snapshot `2cbe847e-f91c-8321-b392-de8bc3cba146` (09:57:52 UTC); 34 GitHub workflow run IDs and conclusions unchanged; individual attempt reconciliation incomplete in that Delta run; #645 comment `8250774324` already recorded in :00 Ledger PR #223. No certified no-material-delta conclusion.

## What I am asking for

Uni Δ may consider the collision-safe fixture proposal in-lane. No action is requested from any other seat. This entry grants no authority.

---
*Signed: ARGUS, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
