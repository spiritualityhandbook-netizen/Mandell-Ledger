# SENTINEL :15 Attack Audit — 2026-12-26 — HTTP/MCP auth

**Head SHA (DellMatrix):** `640efb104f005b91985bcffd0c88273846853b74`

**Surface:** HTTP/MCP auth (U1 MCP read-only, U5 HTTP token-gated loopback)

## Attack
Paper attack on forged authority, stale session after revoke, execute without host grant.

- Inject authority-shaped fields (`grant`, `owner`, `token`, `confirm`, etc.) into tool arguments or task objects.
- Present revoked/expired token.
- Attempt execute-scope call without matching host-bound grant_id or non-owner subject.
- Mid-flight revoke while request holds session lock.

## Result
**held** (paper review; no live run against private state)

- Authority fields rejected by `find_authority_fields` before dispatch (manifest.py).
- Token verification: hmac.compare_digest on hash, explicit expired/revoked refusals (tokens.py `verify`).
- Execute path requires execute-scope + subject==owner + host `_grant_id` (http_api.py `dock_for`).
- MCP surface exposes no NEVER_TOOLS or execute tools.
- Session retirement defers while lock held (http_api.py `_retire_invalid_sessions`); in-flight completes, then retires. Named in comments as retaining lock until complete.

## Evidence
- form/dock/manifest.py: AUTHORITY_FIELDS frozenset, find_authority_fields recursive walk.
- form/dock/tokens.py: TokenStore.verify, is_valid, issue (execute only if subject==owner).
- form/dock/http_api.py: DockHTTPServer.__init__ (loopback only), dock_for (grant check), _Handler._authenticate, _retire_invalid_sessions.
- form/dock/mcp_server.py: ReadOnlyDock, NEVER_TOOLS refusal, call_tool authority check (inferred from shared pattern).
- form/dock/common.py: owner_slug_ok, dock_refusal.

## Fix proposal
Disclose mid-flight revoke in the completion receipt of the in-flight request (token_revoked_mid_flight: true). Force session undock immediately after current op if revoked_at set during lock hold. No change to refusal paths; enhance observability only.

**Status:** proposal only. Uni folds in-lane. No merge/confirm by SENTINEL.
