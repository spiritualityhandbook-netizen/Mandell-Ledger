# SENTINEL :15 Attack Audit — 2026-12-27 — HTTP/MCP auth

**Surface:** HTTP/MCP auth (loopback HTTP dock + token verification + execute grant binding)
**Head SHA:** 640efb104f005b91985bcffd0c88273846853b74 (DellMatrix main, 2026-12-23)
**Attacker:** SENTINEL (hostile stranger with flashlight)
**Method:** Paper attack + code inspection (no live mutation). Targets: forged authority (caller identity), non-loopback bind, stale/revoked token acceptance, execute without host-bound grant, silent success on malformed input.

## Attack
1. Forge authority by supplying a caller-controlled subject/identity string in request body or headers, expecting it to override token-bound subject.
2. Bind HTTP server to non-loopback host (e.g. 0.0.0.0) to open remote surface.
3. Replay a revoked or expired token and expect acceptance.
4. Call execute/checkpoint/rollback with an execute-scope token but no host-bound grant_id, or with subject != owner.
5. Supply malformed Content-Length / Transfer-Encoding to desync or bypass body bounds.

## Result
**HELD**

- Subject and scope are taken exclusively from the token issuance record (TokenStore.verify returns subject/scope from stored record). Caller-supplied strings confer nothing. Evidence: form/dock/http_api.py dock_for (lines ~148-160) and tokens.py verify (hmac.compare_digest on hash, returns stored subject).
- Non-loopback bind raises ValueError before any socket is opened. Evidence: form/dock/http_api.py DockHTTPServer.__init__ (is_loopback_host check, lines ~79-85).
- Revoked/expired tokens refused typed with distinct refusal reasons; is_valid used for session retirement. Evidence: form/dock/tokens.py verify and is_valid.
- Execute ceiling requires both execute-scope token AND host-bound grant_id (set at server construction, never caller input) AND subject == owner. Otherwise dock opens without grant. Evidence: http_api.py dock_for conditional.
- Body framing refuses duplicate/signed/negative Content-Length, chunked TE, oversize; closes connection on unread bytes to prevent keep-alive desync. Evidence: http_api.py _read_body and _dispatch.

No hybrid state, no silent success, no forged authority path found on the inspected code paths. UNKNOWN residual: multi-process concurrent issue/revoke race if file_transaction_lock is not cross-process (not verified by execution this pass). Locks are present (owner_state_lock.file_transaction_lock used around load-modify-save).

## File:line evidence
- form/dock/http_api.py:79-85 (loopback refusal)
- form/dock/http_api.py:148-160 (execute grant binding, subject from grant)
- form/dock/tokens.py:verify (hash + hmac + revoked/expired checks)
- form/dock/tokens.py:_issue_txn / _revoke_txn (locked transactions)

## Fix proposal
None required for the attacked vectors (held). Optional enhancement: add an explicit cross-process lock test or document the lock's process model in tokens.py docstring. No authority breach, data loss, or secret exposure demonstrated.

Records said, never true. Proposal only. Uni folds in-lane if accepted.
