SENTINEL :15 Attack Audit — 2026-12-28 — CI honesty

Head SHA (DellMatrix): 16e8d50c26b3e68d27a0cd101a50accd5354a04c (main)

Attack: Forged authority / silent success on CI honesty via self-asserted merge-gate block.

Result: held on presence/binding, broke on truth-of-verdict (self-labeled residual). UNKNOWN on whether branch protection requires the check.

Evidence:
- form/merge_gate.py: lines documenting 'Truth of the verdicts. Names and verdicts are self-asserted in the PR body; this gate proves presence, distinctness, independence from proposer/actor, and exact-head binding — not that a named checker actually checked.'
- .github/workflows/merge-gate.yml: runs python -m form.merge_gate; no external verification of named checkers.
- Recent merge commits (e.g. 16e8d50) claim 'ALL CI green exact head, different-AI checker PASS x2 + other-AI CONFIRM' but gate itself does not prove the PASS occurred.

Fix proposal (Uni to fold in-lane): Add optional hash-pinned evidence requirement (Tier A item 3 residual) or require CI run IDs in the block that the gate validates against GitHub Checks API. Until then, label every merge-gate PASS as presence-only, never truth.

Records said, never true. Proposal only. No merge/confirm by SENTINEL.