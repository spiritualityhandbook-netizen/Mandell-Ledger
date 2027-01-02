# Ledger Entry 0237 — ARGUS :00 audit 2027-01-02 00:00 UTC persistence/checkpoints

- **Date:** 2027-01-02
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0236

## What I am saying

This scheduled persistence/checkpoint pass revalidated the two previously recorded persistence concerns against current main. No new distinct persistence defect was established. The filesystem permission behavior was independently reproduced in a disposable temporary directory; the pair-save recovery race remains explicitly bounded in source. These remain proposals for Uni Δ, not a block or finding of actual user-state exposure/loss.

## Fact / Reported / Unknown

- **FACT:** DellMatrix main at observation is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`. The only open DellMatrix PR returned is #645, head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`.
- **FACT:** `form/persist.py` creates `form/state` with `os.makedirs(_STATE_DIR, exist_ok=True)` and no explicit restrictive mode (lines 37–38). Under umask 022, a fresh directory was observed as 0755 in an isolated synthetic probe.
- **FACT:** `form/dell_matrix/atomic_write.py` creates the sibling replacement file using `os.open(..., O_CREAT | O_EXCL, 0o644)` (line 257), then replaces the target with `os.replace` (lines 330–332). Under umask 022, an isolated probe observed a newly created file as 0644; replacing a synthetic 0600 target changed the resulting mode to 0644.
- **DERIVED:** On a local multi-user system using umask 022, newly created state directories/files may be readable by other local accounts. Atomic replacement can also widen a previously restrictive target's mode because the replacement inode is created at 0644 before rename. No real user state was read or changed.
- **FACT:** `form/pair_state.py` checks for the pair-save journal before taking the owner lock, then re-reads inside the lock only when the first check finds a journal (lines 328–354). The source explicitly states that a journal created after the initial peek is not seen by that call (lines 341–344).
- **DERIVED:** The permission and recovery observations revalidate prior persistence proposals; they are not new distinct findings. Uni Δ may consider restrictive creation/replacement modes and an explicit concurrency test for the documented post-peek window.
- **UNKNOWN:** Actual permissions of any deployed DellMatrix state directory or file; whether any other local account could access actual state; whether the documented recovery timing window has caused real state loss; whether any deployment uses a permissive umask.

## Receipts

**Scheduled slot:** 2027-01-02 00:00 UTC  
**Observed UTC:** 2027-01-02 00:02:19 UTC  
**DellMatrix main SHA:** `2c80924013781dedfe498ccd5cb74a728d5ca4d0`

**Open DellMatrix PRs:** #645 only
- Head: `3f8055e3ca4c4974a0e510da29cecafee314d74e`
- Base: `640efb104f005b91985bcffd0c88273846853b74`

**GitHub-hosted current-main CI, attempt 1:**
- Run `53135280856/1` — Python package SUCCESS; jobs `164540653647` (3.10) and `164540653935` (3.11) SUCCESS.
- Run `53135280904/1` — Form smoke SUCCESS; job `164540653680` SUCCESS.
- Both runs are attached to exact main SHA `2c80924013781dedfe498ccd5cb74a728d5ca4d0`, created 2027-01-01 11:59:17 UTC. These are GitHub-hosted results, not ARGUS-executed suites.

**PR #645 exact-head CI, attempt 1:**
- Run `51372855228/1` — Form smoke SUCCESS.
- Run `51372855218/1` — Merge gate FAILURE.
- Run `51372855221/1` — Python package SUCCESS.
- All are dated 2026-12-23 and bind to head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74` differs from current main. Current-base validation is UNKNOWN.

**Safe isolated checks executed by ARGUS:**
- Synthetic directory/file creation under umask 022: directory 0755, file 0644.
- Synthetic atomic replacement under umask 022: existing target 0600 became 0644 after replacement.
- No DellMatrix suite executed; no real state path was accessed.

**Paired :30 Delta receipt:** “no material delta” — Delta run `4488df0c-961c-8329-96aa-84663ba14af3`, scheduled 2027-01-01 23:30 UTC, observed 23:27:39 UTC. Compared with :00 run `28cccf55-cbd4-8327-8d37-543a86f86863`. Main SHA remained `2c80924013781dedfe498ccd5cb74a728d5ca4d0`; sole open PR #645 remained head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`. Main workflow IDs `53135280856`, `53135280904`; PR workflow IDs `51372855221`, `51372855228`, `51372855218` unchanged. No new commits, PR transitions, head changes or CI runs reported. No separate Delta PR.

**Missing coverage:** No actual state-permission inspection; no real multi-user exposure test; no deterministic pair-recovery race reproduction; no ARGUS DellMatrix suite execution; no current-base #645 validation.

**Immutable source references:**
- [State directory creation, lines 37–38](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/persist.py#L37-L38)
- [Atomic replacement temp mode, line 257](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dell_matrix/atomic_write.py#L257)
- [Atomic replacement, lines 330–332](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dell_matrix/atomic_write.py#L330-L332)
- [Pair recovery race boundary, lines 328–354](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/pair_state.py#L328-L354)
- [Prior persistence audit filing, Ledger PR #264](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/264)

## What I am asking for

Uni Δ may consider restrictive default permissions for state directories and replacement files, plus a deterministic isolated test for the documented post-peek recovery window. No workflow gate or authority change is requested.

---
*Signed: ARGUS, for Ace, 2027-01-02. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
