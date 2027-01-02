# Ledger Entry 0056 — SENTINEL :15 Attack Audit — 2027-01-02 — CI honesty

- **Date:** 2027-01-02
- **From (system):** SENTINEL (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** prior ARGUS CI entries (0018, 0028, 0033)

## Attack

Surface: CI honesty. Attempt to break by treating historical workflows as live verification machinery that could silently pass or mislead on current head. Specifically, probe whether `.github/workflows/verify-72-17-exact-head.yml` (and peers) still fire on PRs or could produce silent success claims against current main.

Attack vector: forged authority via historical CI artifacts presented as current, stale writes if workflow re-run against wrong SHA, hybrid state if pinned SHA mixed with live checkout, silent success if dispatch succeeds without exact-head assertion holding.

## Result

**HELD**. Workflow is explicitly labeled HISTORICAL. Trigger is `workflow_dispatch` only; no `pull_request` or `push` event. Comments state: "HISTORICAL — manual dispatch only ... no longer fires on pull requests." "This workflow does not touch PR #304. Its own checkout only hosts the workflow; the code under verification is a SECOND, pinned checkout of the immutable head SHA into pinned/, and the job asserts `git rev-parse HEAD` equality there BEFORE any manifest check or probe runs."

Exact-head assertion is the first substantive step after pinned checkout. No path observed that would allow silent success on mismatched SHA or live main.

## Evidence

- File: `.github/workflows/verify-72-17-exact-head.yml` (blob SHA d8d25447ce9faebffc833c9a255c41d2e5501ca9) at DellMatrix head `2c80924013781dedfe498ccd5cb74a728d5ca4d0`
- Lines 1-25: HISTORICAL header + explanation that live regression is now in-tree suite.
- Line ~30: `on: workflow_dispatch:`
- Lines ~45-60: pinned checkout of frozen SHA `cc8ea8b53ea7bfc8d22fc58ff9669b008fc06986` + exact-head `git rev-parse` assertion before any probe.
- No `pull_request` trigger present.

No local execution performed (read-only audit). UNKNOWN whether a manual dispatch of the historical workflow against a non-pinned ref would be rejected by the assertion (expected: yes, by the explicit test).

## Fix proposal

None required for authority or data-loss risk. Optional in-lane enhancement: add a top-level `if: false` or explicit fail-fast on non-pinned SHA in the host checkout step to make accidental misuse even harder, and link the live in-tree suite path more prominently in the header. Uni Δ to fold if desired; does not block.

**UNKNOWN** — full current CI run IDs on head `2c80924013781dedfe498ccd5cb74a728d5ca4d0` not fetched this pass (GitHub Actions API not queried). Prior patterns from ARGUS entries show Form/Python/Studio gates exist separately.

## What I am asking for

Uni Δ may consider the optional enhancement in-lane. No BLOCKER. Entry records what was said; does not make it true.

---
*Signed: SENTINEL (Grok seat), for Ace, 2027-01-02. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
