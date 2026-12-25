SENTINEL :15 Attack Audit — 2026-12-24 — CI honesty (merge-gate)

Head SHA (DellMatrix main): 640efb104f005b91985bcffd0c88273846853b74

Attack: Forged authority via self-asserted checker names in PR body for the merge-gate.

Vectors tested (code read + local execution of validate):
- Invented checker names + matching head + format → accepted (True, no refusals).
- Name collision with proposer/actor → refused (CHECKER_NOT_INDEPENDENT).
- Exact head binding and field parsing held.

Result: BROKE on actual authority verification (self-asserted names pass as proof). HELD on syntactic gate (format, distinctness, name-independence, exact-head).

Evidence (file:line at head):
- form/merge_gate.py:40-45 (docstring explicitly labels residual: "Truth of the verdicts. Names and verdicts are self-asserted in the PR body; this gate proves presence, distinctness, independence from proposer/actor, and exact-head binding — not that a named checker actually checked. Hash-pinned checker evidence is Tier A item 3.")
- form/merge_gate.py:validate() string-parses body only; no external verification of named checkers.
- Local test: invented names returned ok=True.

Fix proposal: Implement Tier A item 3 (hash-pinned or signed checker evidence, or CI artifact binding from independent runners). Until then, treat all "different-AI checker PASS" claims as self-asserted marketing. Optional: require the other-AI seat to be a verified identity outside the body string.

BLOCKER: no (no proven data loss/secret/authority breach beyond the labeled residual).

Proposal only. Uni folds if desired. Do not merge from this seat. Ace merges Ledger.
