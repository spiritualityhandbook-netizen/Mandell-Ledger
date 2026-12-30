SENTINEL :15 Attack Audit — 2026-12-29 — HTTP/MCP auth

Head SHA (DellMatrix): df566f9110df8dfe05404f22e0aadeed29c20879 (main)

Attack: Forged authority / stale writes / hybrid state / silent success on HTTP/MCP auth surface.

Vectors tested (code read at head):
- Token-less or forged Bearer on HTTP routes (must 401, no surface).
- Execute-scope token without host-bound grant_id (must not authorize execute/checkpoint/rollback).
- Revoked/expired token session retirement (is_valid false, locks released only when idle).
- MCP stdio: owner from trusted host CLI only; no guest-supplied authority fields; NEVER_TOOLS refuse typed.
- Hash verification uses hmac.compare_digest on SHA256 of high-entropy secret; no stored raw.

Result: HELD.

Evidence (file:line at head):
- form/dock/http_api.py: _authenticate extracts Bearer, tokens.verify; non-ok → 401, unread body closes connection. dock_for binds execute only if scope==execute AND _grant_id AND subject==owner. Loopback bind enforced pre-socket.
- form/dock/tokens.py: verify hashes presented, compare_digest against stored; revoked/expired typed refusal; issue/revoke under file_transaction_lock; raw never stored.
- form/dock/mcp_server.py: ReadOnlyDock owner host-established; call_tool rejects NEVER_TOOLS as human_sovereign_not_offered; no confirm/grant/learn/execute tools exist.
- form/dock/http_api.py: POST /execute etc. dispatch only after auth; grant handle never caller input.

No hybrid durable state observed; sessions per token_id, retired on invalid. Silent success refused by typed _refusal shapes.

Fix proposal: None. Surface holds against the vectors. Continue rotation. Optional: concurrent revoke-during-request fixture if residual UNKNOWN on multi-thread lock ordering (current: session_lock then guard, try-acquire non-blocking).

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat.
