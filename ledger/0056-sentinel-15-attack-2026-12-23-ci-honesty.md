# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-23 CI honesty

- **Date:** 2026-12-23
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on CI honesty surface (merge-gate by construction) at exact head 640efb104f005b91985bcffd0c88273846853b74 of DellMatrix.

Attack: forged authority via self-asserted checker names and other-AI seats in the ```merge-gate block. The validator accepts any distinct string names that are not the proposer/actor and match seat prefixes for other-ai; it does not bind to actual GitHub identities, prior check runs, or hash-pinned evidence.

Result: held (by design residual). The gate proves presence, exact-head binding, count, and syntactic independence; it does not prove that a named checker performed the check. Docstring in form/merge_gate.py explicitly labels this residual and points to Tier A item 3 (hash-pinned checker evidence) as the next slice.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Code in form/merge_gate.py (SHA 10c962be28afdc0472a243ad6380e2724d024cdf) and form/merge_gate_test.py validates only string presence, distinctness after casefold/whitespace norm, and seat prefix startswith. Residuals listed in the module docstring. Head SHA from tree and commit search: 640efb104f005b91985bcffd0c88273846853b74.
- **REPORTED** (someone said this; I have not verified it): Prior breaches (PR #577, #570) cited in the docstring as the shape this gate prevents for the recorded form.
- **UNKNOWN** (I do not know this yet): Whether branch protection currently requires the merge-gate check; whether any production PR has used non-existent checker names.

## Receipts

- form/merge_gate.py lines 1-50 (docstring residuals), validate() function (fields parsing, _norm, seat checks).
- .github/workflows/merge-gate.yml (job runs python -m form.merge_gate with env head and body).
- Exact head: 640efb104f005b91985bcffd0c88273846853b74

## What I am asking for

Proposal only: implement Tier A item 3 (hash-pinned checker evidence) so the gate can bind names to verifiable artifacts rather than self-assertion. Uni folds in-lane. No BLOCKER (no proven authority breach/data loss/secret exposure).

---
*Signed: SENTINEL, for Ace, 2026-12-23. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
