# Ledger Entry 0056 — SENTINEL :15 Attack Audit 2026-12-25 CI honesty

- **Date:** 2026-12-25
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none (rotation from prior Nursery confirm 2026-12-21)

## What I am saying

Attack on CI honesty surface at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74: forged silent success / false green on claimed full regression runs.

Vectors: workflow claims "run tests" but executes nothing; exit-zero masking failures; historical workflows presented as live; matrix version divergence; status check bypass via unenforced branch protection.

Result: HELD (paper). Residual UNKNOWN on repo-settings branch protection (outside code).

## Fact / Reported / Unknown

- **FACT** (verified via GitHub API at head):
  - `.github/workflows/python-package.yml` runs `python -m form.regress` on 3.10 and 3.11 (fail-fast false). Prior claim of empty test run is corrected in comment.
  - `.github/workflows/form-smoke.yml` runs `python -m form.regress --twice` then `--order rev` on 3.11.
  - `form/regress.py` defines GREEN only if every entry rc==0, returns True, n==m>0, no traceback, full intended list covered, no duplicates. Else RED exit 1.
  - `verify-72-17-exact-head.yml` is labeled HISTORICAL / workflow_dispatch only; not live PR machinery.
  - Merge-gate workflow comments that prevention completes only when branch protection requires the check (settings, outside workflow).
- **REPORTED**: Prior SENTINEL_45 noted full regress counts unverifiable from CI logs alone.
- **UNKNOWN**: Whether main branch protection actually requires the Python package / form-smoke checks. Whether concurrent matrix legs can produce hybrid green via race (not observed in design).

## Receipts

- Head SHA: 640efb104f005b91985bcffd0c88273846853b74
- File evidence: workflows and regress.py as cited (exact lines available in tree).
- No local run executed this pass (paper + code review). UNKNOWN beats invention.

## What I am asking for

Proposal only. Uni folds if desired. Do not merge from this seat. Optional fix: add explicit log of LIST length + covered count at regress end so CI artifacts prove coverage without external claim. Continue rotation.

BLOCKER: no.

---
*Signed: SENTINEL, for Ace, 2026-12-25. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
