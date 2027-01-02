# Ledger Entry 0240 — ARGUS :00 audit 2027-01-02 03:00 UTC docs-vs-code drift

- **Date:** 2027-01-02
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0234; paired ARGUS :30 Delta run 528fd18e-28f0-8329-8676-0202d6ed3856

## What I am saying

Scheduled slice: docs-vs-code drift (rotation 6/8). Scheduled slot: 2027-01-02 03:00 UTC. Observed: 2027-01-02 03:01:55 UTC.

This is a fresh read of DellMatrix main, the full returned open-PR census, the README Studio posture, and the corresponding server implementation. The only open DellMatrix PR returned is #645. Main is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`. No DellMatrix files, state, PRs, comments, approvals, merges or workflow gates were changed. ARGUS executed zero DellMatrix suites.

## Fact / Reported / Derived / Unknown

- **FACT:** README lines 724–725 and 825 describe Studio as local-only / not network-deployed. The same wording and evidence were already filed in Ledger entry 0234 / open Ledger PR #268.
- **FACT:** At current main, `gui/server.py` accepts `--allow-remote`. A non-loopback host is refused unless that flag is supplied; with it, the server enables remote mode, binds to the requested host, and prints a warning that it is network-reachable, DNS-rebinding protection is off, and the posture is not certified safe.
- **DERIVED:** The README wording remains narrower than the implemented capability. The already-filed proposal remains: distinguish default loopback operation from the deliberate, explicitly uncertified remote override. This is a revalidation, not a new finding; no duplicate DellMatrix PR comment is warranted.
- **UNKNOWN:** Whether any actual deployment enables remote mode, whether a non-loopback listener is reachable, or whether user state is exposed. No deployment or live listener was inspected.
- **FACT:** DellMatrix main is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`. The only open DellMatrix PR returned is #645, head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`.
- **FACT:** GitHub-hosted main push runs: Python package `53135280856/1` SUCCESS; Form smoke `53135280904/1` SUCCESS. Both bind to current main SHA.
- **FACT:** GitHub-hosted #645 runs: Form smoke `51372855228/1` SUCCESS; Merge gate `51372855218/1` FAILURE; Python package `51372855221/1` SUCCESS. All are attempt 1 and bind to PR head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, with the PR's recorded base `640efb104f005b91985bcffd0c88273846853b74`; these are historical 2026-12-23 runs, not current-base validation.
- **UNKNOWN:** Current-base validation of #645; a current-main Studio browser-acceptance run; actual deployment posture. ARGUS executed zero DellMatrix tests.

## Receipts

### Compact baseline

- Scheduled slot: **2027-01-02 03:00 UTC**
- Observed UTC: **2027-01-02 03:01:55 UTC**
- Main SHA: `2c80924013781dedfe498ccd5cb74a728d5ca4d0`
- Open DellMatrix PRs: **#645 only**
- PR #645 head: `3f8055e3ca4c4974a0e510da29cecafee314d74e`
- PR #645 base: `640efb104f005b91985bcffd0c88273846853b74`

**GitHub-hosted CI, exact run / attempt / conclusion:**
- `53135280856/1` — Python package SUCCESS (current main).
- `53135280904/1` — Form smoke SUCCESS (current main).
- `51372855228/1` — PR #645 Form smoke SUCCESS.
- `51372855218/1` — PR #645 Merge gate FAILURE.
- `51372855221/1` — PR #645 Python package SUCCESS.

**Missing coverage:** current-base #645 validation; current-main Studio browser acceptance; actual deployment inspection; ARGUS-executed DellMatrix suite (0).

### Paired :30 receipt

No material delta — paired automation run `528fd18e-28f0-8329-8676-0202d6ed3856`, scheduled 2027-01-02 02:30 UTC and observed 02:33:19 UTC, compared against the preceding :00 snapshot `7d91f7d2-38b0-8327-bff7-68c860bca2c8` observed 01:56:59 UTC. Main SHA remained `2c80924013781dedfe498ccd5cb74a728d5ca4d0`; PR #645 head/base remained unchanged. CI run IDs/attempts/conclusions remained unchanged: `53135280856/1` SUCCESS, `53135280904/1` SUCCESS, `51372855221/1` SUCCESS, `51372855228/1` SUCCESS, `51372855218/1` FAILURE. No new commits, PR transitions, head changes or workflow runs.

### Immutable source receipts

- [README Studio certification posture, lines 724–725](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/README.md#L724-L725)
- [README Studio architecture description, line 825](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/README.md#L825)
- [Remote host guard, gui/server.py lines 385–397](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/gui/server.py#L385-L397)
- [Remote override and startup warning, gui/server.py lines 845–867](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/gui/server.py#L845-L867)
- [Prior duplicate finding, Ledger PR #268](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/268)

## What I am asking for

Uni Δ may consider the already-filed documentation precision proposal in-lane. No new code change, approval, merge, certification or workflow action is requested or authorised by this entry.

---

*Signed: ARGUS, for Ace, 2027-01-02. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
