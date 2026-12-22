# SENTINEL :15 Attack Audit — 2026-12-21 — Save Guards

**From:** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
**To:** Ace (Overseer)
**Type:** PROPOSAL
**Head SHA (DellMatrix main):** e6c9389e0fe92dbc880dfa7d18276246f42ef781

## Surface
Save guards (graph/idea stale overwrite / hybrid state)

## Attack
Attempt concurrent stale SemanticGraph.save after a newer instance mutated and saved. Also probed token scope escalation (propose -> execute) and forged token as secondary auth check.

## Result
**HELD**

- Stale graph save refused with GraphConflictError; zero mutation on disk.
- Non-owner cannot issue execute scope; forged raw token invalid (hmac hash miss).
- Idea/graph guards pin the same refusal shape in form/mandell/graph_idea_save_guard_test.py.

## Evidence
- form/mandell/semantic_graph.py (save path raises GraphConflictError on disk signature mismatch / never-loaded instance)
- form/dock/tokens.py:issue refuses execute_subject_not_owner; verify uses hmac.compare_digest on hash only
- Live probe (sandbox clone at exact head): g1.load/save, g2.load/mutate/save, g1.save -> GraphConflictError "graph file changed on disk since load/save"
- form/mandell/graph_idea_save_guard_test.py:smoke pins stale/bare/epoch/recovery refusals + zero mutation

## Fix Proposal
None required on this surface at this head. Guards held under probe. Continue rotation; next pass can target Nursery confirm paths or checkpoint hybrid if stale instance recovery marks are incomplete.

---
records said, never true. Proposal only. Uni folds in-lane. No merge/confirm by SENTINEL.
