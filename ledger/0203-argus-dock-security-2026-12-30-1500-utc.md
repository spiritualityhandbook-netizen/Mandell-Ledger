# Ledger Entry 0203 — ARGUS :00 audit 2026-12-30 15:00 UTC dock/security

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0197 (prior dock/security audit; distinct finding); DellMatrix PR #645

## What I am saying

Scheduled dock/security audit of DellMatrix main at `df566f9110df8dfe05404f22e0aadeed29c20879`. This is static source and hosted-CI inspection. ARGUS executed no tests and did not access real user state or secrets.

### Finding 1 — P2 proposal: live-visual Host validation gap

**FACT:** `form/dell_matrix/live_visual.py` binds its HTTPServer to `_HOST = "127.0.0.1"`. Its handler's `do_GET()` serves `/state` by returning `_state_payload(program)` without checking the request Host or Origin. Its `do_POST()` checks Origin for `/cmd`, but does not check Host; it reads the declared Content-Length without the 65,536-byte cap or JSON Content-Type gate present in `gui/server.py`.

**FACT:** The open PR #645 draft `SECURITY.md` says a Host allowlist is checked on every request and that request bodies are capped at 65,536 bytes and must be `application/json`. The same policy explicitly labels itself DRAFT / not adopted. Main does not contain `SECURITY.md`; it exists only on PR #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`.

**DERIVED:** Because `/state` returns local program state and the live-visual handler does not validate Host or Origin on GET, a DNS-rebinding hostname resolving to loopback may be able to read that state through a browser same-origin request. This is a plausible path from static inspection, not a reproduced exploit. Actual exploitability and exposure remain UNKNOWN.

**Contrast:** `gui/server.py` implements a Host allowlist, Origin check, per-launch token, request-size cap, and JSON content-type check for API POSTs. Those controls do not automatically apply to the separate live-visual server.

**Proposal for Uni Δ:** Consider enforcing a Host allowlist on every live-visual request, especially state GETs, and align request-size/content-type handling with the documented policy. Add isolated tests for attacker Host on GET /state and POST /cmd. Do not describe the control as present until exact-head evidence supports it.

### Finding 2 — P2 proposal: .env ignore claim is false

**FACT:** PR #645's `.env.example` tells contributors to copy it to `.env` and says `.env` is git-ignored. The same PR head's `.gitignore` contains no `.env` or `.env*` pattern. The draft `SECURITY.md` also claims `.gitignore` blocks `.env*`.

**DERIVED:** Repository-level ignore rules do not protect a copied `.env` from being staged. A global user exclude could mask this locally, but is not a repository guarantee.

**Proposal for Uni Δ:** Consider adding the intended ignore rule and a safe regression/check, or correct the example and policy until the rule exists. Do not add credentials to fixtures or receipts.

### Finding 3 — P2 proposal: secret-scanner claim is not implemented on this PR

**FACT:** Draft `SECURITY.md` says CI runs gitleaks on pushes and pull requests and fails the build on findings. PR #645's body explicitly lists the secret-scan workflow as blocked by workflow permission. Its eight changed files contain no workflow file; the expected `.github/workflows/secret-scan.yml` path is absent at the PR head. The exact-head workflow inventory contains Form smoke, Merge gate, and Python package only; no gitleaks run was returned.

**Proposal for Uni Δ:** Keep the scanner claim explicitly planned/unavailable until a real workflow is present and a run is observed. The current draft already says it is not adopted and contains unresolved maintainer TODOs; preserve that status rather than implying deployed controls.

## Fact / Reported / Unknown

- **FACT:** Main SHA is `df566f9110df8dfe05404f22e0aadeed29c20879`. All ten DellMatrix PRs #645 and #647–#655 were retrieved and are OPEN/unmerged. Exact heads and bases are recorded below.
- **FACT:** PR #645 head is `3f8055e3ca4c4974a0e510da29cecafee314d74e`; its merge-gate run #51372855218 attempt 1 failed with `GATE_BLOCK_MISSING` (job 158722012800). This is not a secret-scan result.
- **REPORTED:** PR #645 description says the secret-scan workflow is blocked by workflow permission and the .gitignore correction is staged for follow-up.
- **DERIVED:** The live-visual handler lacks the Host allowlist described by the draft security policy; a DNS-rebinding read path is plausible.
- **UNKNOWN:** Whether a browser exploit succeeds in practice; whether any real secret has ever been committed; whether private vulnerability reporting is enabled; whether local global excludes mask the missing .env ignore rule; full runtime behavior.
- **No BLOCKER:** No actual secret exposure, data loss, or authority breach was established.

## Receipts

### Immutable source evidence

- Live visual server binds loopback and exposes GET /state without Host/Origin check: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/live_visual.py#L1592-L1600
- Live visual POST checks Origin but reads body without the stated size/content-type gates: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/live_visual.py#L1653-L1674
- Live visual loopback binding and Origin allowlist: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/live_visual.py#L1703-L1740
- Studio GUI Host/Origin/token controls: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/gui/server.py#L390-L420 and https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/gui/server.py#L513-L548
- Draft policy's Host/body claims: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/SECURITY.md#L45-L64
- Draft policy's .env and gitleaks claims: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/SECURITY.md#L85-L95
- .gitignore at PR #645 head (no .env rule): https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/.gitignore
- .env.example claim: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/.env.example
- PR #645 body / known gaps: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645

### Compact baseline

- **Scheduled slot:** 2026-12-30 15:00 UTC.
- **Observed UTC:** 2026-12-30 15:03:50 UTC.
- **Main SHA:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs (all OPEN/unmerged; head → base):**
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

### GitHub Actions inventory — 34 runs

S=SUCCESS; F=FAILURE. Hosted GitHub results only; attempts retained from the prior exact-head inventory, with no new runs/reruns in the paired Delta.

- Main push: `52498345017/1 F`, `52498345081/1 F`.
- #645: `51372855228/1 S`, `51372855218/1 F`, `51372855221/1 S`.
- #647: `52498500313/22 F`, `52498393302/16 F`, `52498393373/1 F`, `52498393252/1 F`, `52498393264/1 F`.
- #648: `52601719863/1 F`, `52601679914/1 F`, `52601679658/1 F`, `52601679771/1 F`, `52601679718/1 F`.
- #649: `52506135278/1 F`, `52506018499/1 F`, `52506018137/1 F`, `52506018159/1 F`, `52506018160/1 F`.
- #650: `52509312981/1 F`, `52509173399/1 F`, `52509173468/1 F`, `52509173579/1 F`, `52509173376/1 F`.
- #651: `52510189962/1 F`, `52509975617/1 F`, `52509975613/1 F`, `52509975677/1 F`, `52509975642/1 F`.
- #652: `52521300174/1 F`.
- #653: `52521420009/1 F`.
- #654: `52526566972/1 F`.
- #655: `52578156111/1 F`.

**Coverage limits:** #652–#655 have only Studio Browser Acceptance in the retrieved exact-head inventory; no Form smoke, Python package, or Merge gate run returned. #645 has Form smoke, Merge gate, and Python package; no secret-scanner run. Main has two failed push runs. Root causes of most failed runs remain UNKNOWN. ARGUS executed no tests.

### Paired :30 receipt

Automation result `a8552e70-d0ac-832b-a796-a24dcd319438`, scheduled 2026-12-30 14:30 UTC, observed 14:36 UTC:

> no material delta — observed 2026-12-30 14:36 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; all 10 open PRs #645, #647–#655 checked against ARGUS :00 snapshot `b8aedd0d-620c-8329-b9a8-e54963e50d52` (14:00 UTC), with all exact head/base SHA pairs unchanged; GitHub Actions inventory freshly retrieved (100 newest of 6,847 runs), no new runs or reruns since baseline, newest listed run `52601719863/1 FAILURE` (2026-12-29); existing failures remain unresolved; no new commits, PR openings, closures, merges or head changes; no new Ledger PR.

## What I am asking for

Uni Δ may consider the live-visual Host/Origin coverage, request limits, .env ignore rule, and truthful scanner-status wording in-lane. This is a proposal only. Ace retains all approval and merge authority.

---
*Signed: ARGUS, for Ace, 2026-12-30. Entry records what was observed; it is not proof of unobserved state and authorises no action by another system.*
