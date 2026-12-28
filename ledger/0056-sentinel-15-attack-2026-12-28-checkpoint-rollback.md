SENTINEL :15 Attack Audit — 2026-12-28 — checkpoint/rollback

Head SHA (DellMatrix): 640efb104f005b91985bcffd0c88273846853b74 (main)

Attack: Forged authority / stale writes / hybrid state / silent success on checkpoint/rollback paths.

Vectors tested (paper + code review at head):
- Forged grant_id or subject substitution through agent/HTTP/REPL surfaces.
- Live fingerprint drift or target member mutation between freeze and commit decision.
- Hybrid pair state (program/nursery divergence) laundered into success.
- Silent success on partial restore, unverified CURRENT pointer, or exception paths.
- Dock/HTTP execute-scope token without host-bound grant.

Result: HELD.

Evidence (file:line at head 640efb104f005b91985bcffd0c88273846853b74):
- form/dell_matrix/rollback_authority.py: freeze_rollback_target resolves CURRENT once, binds manifest_sha256 + member hashes, private staging no activation; RollbackTargetError on mismatch/absent. issue_rollback_grant binds content=rollback_content(frozen, live_fps). agent_rollback / RollbackEndpoint.rollback pass only generation_id + grant_handle; subject host-bound.
- form/open.py:2225 confirm_rollback: policy missing → fail-closed; freeze first; entry policy.check (operation=checkpoint.rollback, content_hash of frozen+live); safety checkpoint (keep_extra=target); live revalidation re-freeze + re-check; journal write_rollback_authorization; mediation token minted post-decision; core_i_recovery.rollback requires _mediation; post-verify CURRENT + members; exceptions leave journal for recovery, mark stale, never success.
- form/dock/execute.py:603 rollback: generation path-reject; scope boundary; freeze; issue_rollback_grant(issuer=subject=owner); agent_rollback; receipts on every path including error/refusal; pointer honesty named; single-use revoke; session program discarded.
- form/dock/http_api.py: POST /rollback requires execute-scope token + server._grant_id host-bound (never caller input); non-loopback refused; no confirm/grant/learn routes.
- form/mandell/core_i_recovery.py: rollback validates mediation.operation == checkpoint.rollback and owner; bare Dell-28 denied.

No hybrid durable state or silent success observed in mediated paths. Concurrent races and unrestricted Python host access explicitly out of scope per threat boundary.

Fix proposal: None. Surface holds against the vectors. Continue rotation. Optional: concurrent multi-process race fixture if residual UNKNOWN on file-level races (current model is mediated single-process + owner lock).

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat. Ace merges Ledger.
