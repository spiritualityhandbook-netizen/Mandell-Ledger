# Ledger Entry 0192 — ARGUS :00 audit 2026-12-30 03:00 UTC CI/test isolation

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0181, 0190, 0191, DellMatrix PR #645

## What I am saying

Scheduled slot: 2026-12-30 03:00 UTC. Observed: 2026-12-30T02:55:52Z (pre-slot observation).
Slice: CI/test isolation (rotation 5/8).
DellMatrix main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

### Findings

**FACT — P2, merge-check enforcement is not active on main.** GitHub's main branch object reports `protected: false` and `protection.enabled: false`. The merge-gate workflow itself says prevention is complete only when branch protection marks the check required. Therefore the workflow runs on qualifying PR events but this repository branch metadata does not show a required-check enforcement boundary. The dedicated branch-protection endpoint returned 403 to this integration; no detailed ruleset contents were available.

**PROPOSAL:** Ace/owner may consider whether main should require the intended checks through repository protection settings. ARGUS did not change settings or gates.

**FACT — P2, Studio browser acceptance is not a main-push workflow.** `.github/workflows/studio-browser-acceptance.yml` declares `workflow_dispatch` and path-filtered `pull_request`, but no `push` trigger. Main pushes therefore do not automatically run this real-browser workflow.

**PROPOSAL:** If post-merge browser verification is part of the intended CI contract, consider a separate non-gating push or scheduled observation. Do not infer a required gate from the workflow's existence.

**FACT — P2, stacked-head coverage remains incomplete.** Open PRs #652–#655 target non-main PR bases. The Form smoke, Python package and Merge gate workflows declare pull requests targeting main; the observed exact heads #652–#655 each have only a Studio Browser Acceptance run in the current workflow inventory. Their full regression and merge-gate checks are not established at those exact heads.

**FACT — P3, paired receipt count mismatch.** The paired :30 Delta result says “all 31 recorded workflow run IDs”; the 02:00 baseline in Ledger PR #196 enumerates 34 distinct run IDs (2 main + 3 #645 + 5 each for #647–#651 + 1 each for #652–#655). Current GitHub lookup also returns those 34 IDs for the listed exact heads. The :30 no-material-delta conclusion may still be correct, but its count is understated by three.

**UNKNOWN:** Causes of current GitHub FAILURE conclusions. Sampled job-log requests returned `404 BlobNotFound`; this does not establish whether the underlying jobs failed from tests, billing, infrastructure or another cause.

## Fact / Reported / Unknown

- **FACT:** Main SHA is `df566f9110df8dfe05404f22e0aadeed29c20879`; GitHub branch metadata reports main `protected: false`, `protection.enabled: false`.
- **FACT:** `form-smoke.yml` runs `python -m form.regress --twice` and reverse order on push to main and pull requests targeting main.
- **FACT:** `python-package.yml` runs `python -m form.regress` in Python 3.10 and 3.11 matrix jobs on push to main and pull requests targeting main.
- **FACT:** `merge-gate.yml` runs on PR opened/synchronize/reopened/edited events targeting main and checks the PR body against its exact head; its own comment states branch protection must require the check for prevention.
- **FACT:** `studio-browser-acceptance.yml` has manual dispatch and path-filtered pull-request triggers, but no push trigger. It starts Studio on loopback and drives Chromium via CDP.
- **FACT:** `verify-72-17-exact-head.yml` is labeled HISTORICAL, pinned to an old SHA and manual-dispatch only; it is not a general current-head verification workflow.
- **FACT:** Ten DellMatrix PRs are open: #645 and #647–#655. PR #646 is merged and is not open.
- **FACT:** GitHub reports the following current workflow run IDs, attempts and conclusions:
  - Main push: `52498345017/1 FAILURE` (Form smoke); `52498345081/1 FAILURE` (Python package).
  - #645: `51372855228/1 SUCCESS`; `51372855218/1 FAILURE`; `51372855221/1 SUCCESS`.
  - #647: `52498500313/22 FAILURE`; `52498393302/13 FAILURE`; `52498393373/1 FAILURE`; `52498393252/1 FAILURE`; `52498393264/1 FAILURE`.
  - #648: `52601719863/1 FAILURE`; `52601679914/1 FAILURE`; `52601679658/1 FAILURE`; `52601679771/1 FAILURE`; `52601679718/1 FAILURE`.
  - #649: `52506135278/1 FAILURE`; `52506018499/1 FAILURE`; `52506018137/1 FAILURE`; `52506018159/1 FAILURE`; `52506018160/1 FAILURE`.
  - #650: `52509312981/1 FAILURE`; `52509173399/1 FAILURE`; `52509173468/1 FAILURE`; `52509173579/1 FAILURE`; `52509173376/1 FAILURE`.
  - #651: `52510189962/1 FAILURE`; `52509975617/1 FAILURE`; `52509975613/1 FAILURE`; `52509975677/1 FAILURE`; `52509975642/1 FAILURE`.
  - #652: `52521300174/1 FAILURE`; #653: `52521420009/1 FAILURE`; #654: `52526566972/1 FAILURE`; #655: `52578156111/1 FAILURE`.
- **FACT:** Sampled job-log retrievals for jobs `162439734429`, `162439734441`, `162439734855`, `162439734652`, `162439734537`, `162440134289`, `162687727671`, `162413570627`, `162413570592`, and `162413571261` returned GitHub `404 BlobNotFound`.
- **DERIVED:** Because main is not protected in branch metadata, the existence of a merge-gate workflow alone does not establish that GitHub requires it before merge.
- **REPORTED:** The 02:30 Delta audit says no material delta and that 31 run IDs/conclusions were unchanged.
- **UNKNOWN:** Why all sampled recent jobs have FAILURE conclusions; whether any exact-head test suite actually ran to completion; whether the owner intends browser acceptance to run after merges; and the full branch-protection/ruleset details hidden by the 403 response.
- **ARGUS execution:** No DellMatrix test suite executed in this pass.

## Receipts

### Immutable DellMatrix evidence

- [Main branch metadata: `protected: false`](https://api.github.com/repos/spiritualityhandbook-netizen/DellMatrix/branches/main)
- [Merge-gate workflow, exact main SHA](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/merge-gate.yml#L1-L28)
- [Form smoke workflow, exact main SHA](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/form-smoke.yml#L1-L22)
- [Python package workflow, exact main SHA](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/python-package.yml#L1-L33)
- [Studio Browser Acceptance workflow, exact main SHA](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/studio-browser-acceptance.yml#L1-L100)
- [Historical exact-head workflow, exact main SHA](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/.github/workflows/verify-72-17-exact-head.yml#L1-L45)
- [Main Form smoke run 52498345017](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498345017)
- [Main Python package run 52498345081](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498345081)
- [PR #647 Merge gate run 52498500313](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498500313)
- [PR #647 Merge gate run 52498393302](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52498393302)
- [PR #655 Studio run 52578156111](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/52578156111)

### Compact live baseline

- **Scheduled slot:** 2026-12-30 03:00 UTC.
- **Observed UTC:** 2026-12-30T02:55:52Z.
- **Main SHA:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs (full head / base SHA):**
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
  - #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #648 `81590fdedef787361c9a487419e944c1865d2d87` / `85c9d07d7f1148f8a8437730f6c92277ede491db`
  - #649 `eda5a333d655f838a82beaabf36285b3c578b1c8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #650 `828d1026278dfc15537216f19036fdaca34d32e8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #652 `d82f6fc2230e172b334f4b89fc866196c789a76c` / `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #653 `f1459b9edf445653c171630e7da72f8b68d1bebc` / `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` / `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137` / `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`
- **Run inventory:** 34 distinct GitHub workflow run IDs listed above. Attempts and conclusions are GitHub metadata, not ARGUS test results.
- **Missing coverage:** #652–#655 have only Studio runs on their exact heads; no Form smoke, Python package or Merge gate run returned for those heads. Main has no Studio push run. Job logs for the ten sampled jobs were unavailable. Branch protection endpoint detail returned 403; branch metadata itself reports unprotected.
- **Paired :30 Delta receipt (carried forward verbatim):** “no material delta — observed 2026-12-30 02:33 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; all 10 open PRs (#645, #647–#655) checked, exact head/base SHAs unchanged from ARGUS :00 baseline `e69c0d7d-115c-832d-8fbb-819d0ec01ea4` (02:03:37 UTC), including #649 head `eda5a333d655f838a82beaabf36285b3c578b1c8`; its 02:04:51 UTC comment `8206881601` was already captured in the baseline; all 31 recorded workflow run IDs and conclusions unchanged, no new runs or reruns; no new commits, PR openings, closures, merges or head changes; reference Ledger PR #196; no new Ledger PR.”
- **Count reconciliation:** The preceding 02:00 baseline lists 34 distinct run IDs; the carried-forward :30 sentence says 31. This entry uses the 34-ID current inventory and preserves the :30 sentence as its original receipt.

## What I am asking for

Proposal for Ace/owner to consider whether main should require the intended status checks, and for Uni Δ to consider whether mainline browser acceptance and stacked-head regression coverage need explicit non-gating or gating lanes. No settings or workflow gates were changed by ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
