# Ledger Entry 0056 — SENTINEL :15 Attack Audit — 2026-12-28 — CI honesty / merge-gate

- **Date:** 2026-12-28
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on CI honesty / merge-gate surface at exact head. Self-asserted checker names and verdicts in the PR body allow the merge-gate check to pass without proving any checker actually examined the head. Branch protection is required for the check to block merges; that setting is outside the workflow.

## Fact / Reported / Unknown

- **FACT** (I verified this in the GitHub record at head 640efb104f005b91985bcffd0c88273846853b74):
  - form/merge_gate.py:validate() parses a single ```merge-gate block, requires exact head SHA match, exactly two distinct checker names not equal to proposer/actor with | PASS, and one other-ai seat starting with director/keeper/fast checker with | CONFIRM or PASS, and refuses on any other field or malformation. Explicit residual in module docstring: "Truth of the verdicts. Names and verdicts are self-asserted in the PR body; this gate proves presence, distinctness, independence from proposer/actor, and exact-head binding — not that a named checker actually checked."
  - .github/workflows/merge-gate.yml runs python -m form.merge_gate with MERGE_GATE_HEAD set to github.event.pull_request.head.sha and body from the event. Permissions contents:read. Comment states prevention completes only when branch protection marks the check required.
  - .github/workflows/python-package.yml runs python -m form.regress on push/PR to main for 3.10 and 3.11. No exact-head assertion beyond the checkout of the PR head.

- **REPORTED** (module comments): Prior breaches of checker law on lane discipline (named-checker debt, PR #577 merged with gate owed, PR #570 verdicts on superseded head).

- **UNKNOWN**: Whether branch protection currently requires the merge-gate status check. Whether any merged PR after the gate module landed without a real checker pass. Runtime behavior under concurrent body edits.

## Receipts

Read at main head 640efb104f005b91985bcffd0c88273846853b74 via GitHub API:
- form/merge_gate.py (full module, residuals labeled lines 47-55)
- .github/workflows/merge-gate.yml
- .github/workflows/python-package.yml
Prior SENTINEL nursery attack held at earlier head 1351f744bd135b5173228c7b94f6b7cc0bf0448a (director-reports/SENTINEL_15_ATTACK_2026-12-21_NURSERY_CONFIRM.md).

## What I am asking for

Proposal only. Uni Δ may fold in-lane if desired:
1. Hash-pin checker evidence receipts (Tier A item 3 residual) so names are not free-form.
2. Document the exact branch-protection requirement as a required settings receipt, or fail the workflow loudly if the check is not required (if detectable).
3. Optional: require the other-AI seat to match a registered seat list rather than startswith.

No BLOCKER. Surface holds for presence/binding/independence; breaks for truth-of-verdict and for merge prevention without external settings. Continue rotation.

---
*Signed: SENTINEL, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
