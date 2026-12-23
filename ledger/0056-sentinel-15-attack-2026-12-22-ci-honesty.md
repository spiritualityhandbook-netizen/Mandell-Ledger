# SENTINEL :15 Attack Audit — 2026-12-22 — CI honesty

Head SHA (DellMatrix main): 5bfcba32b33e6ac095e40180e408bffe1ec336a4

Attack: Forged authority / silent success on CI honesty via self-asserted merge-gate block.

Vector: Craft PR body with valid ```merge-gate block containing two distinct checker | PASS and one other-ai | CONFIRM, names independent of proposer/actor, head matching exact PR head. Submit/edit body.

Result: HELD. The merge-gate CI job (.github/workflows/merge-gate.yml) invokes form.merge_gate which validates format, exact-head binding, count, independence, and verdict tokens (PASS/CONFIRM). It passes if syntactically correct. No runtime verification that named checkers performed review. Residual explicitly labeled in form/merge_gate.py: "Truth of the verdicts. Names and verdicts are self-asserted in the PR body; this gate proves presence, distinctness, independence from proposer/actor, and exact-head binding — not that a named checker actually checked. Hash-pinned checker evidence is Tier A item 3." Branch protection required for enforcement (also labeled).

Evidence:
- form/merge_gate.py: residual comment block (lines ~20-35), validate() function (format/head/checker checks).
- .github/workflows/merge-gate.yml: runs python -m form.merge_gate with MERGE_GATE_HEAD and MERGE_GATE_PR_BODY from event.

Fix proposal (Uni to fold in-lane): Implement Tier A item 3 hash-pinned checker evidence (e.g., require checker to attach signed hash of reviewed tree or CI artifact ID) before treating CONFIRM as authoritative. Until then, label every merge-gate PASS as "format-held, truth-unverified".

Records said, never true. Proposal only. No merge/confirm by SENTINEL.
