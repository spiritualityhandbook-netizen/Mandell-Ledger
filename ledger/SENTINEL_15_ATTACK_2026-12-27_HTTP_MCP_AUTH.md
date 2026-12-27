# SENTINEL :15 Attack Audit — 2026-12-27 — HTTP/MCP auth

**Surface:** HTTP/MCP auth (U1 MCP stdio + U5 HTTP loopback token auth)

**Head SHA (DellMatrix):** 640efb104f005b91985bcffd0c88273846853b74

**Attack:** Forged authority / privilege escalation via token scope or missing host grant.
- Issue execute-scope token (subject must = owner; otherwise refused at issue).
- Present it to HTTP dock without server-side host-bound grant_id.
- Expect: dock_for falls to GuestDock path (guest=owner), call_tool for execute tools hits PLANNED_NOT_EXPOSED → tier_not_exposed refusal.
- Cross-owner token hash mismatch → token_invalid.
- No Authorization header → 401 token_missing.
- MCP: process-bound --owner only; no token surface; tools limited to read tier; NEVER_TOOLS / PLANNED refuse confirm/execute.

**Result:** held

**Evidence (file:line at head):**
- form/dock/http_api.py: DockHTTPServer.__init__ refuses non-loopback; dock_for only passes grant_id when scope=="execute" AND subject==owner AND _grant_id present; else GuestDock.
- form/dock/tokens.py: TokenStore.issue refuses execute if subject != owner; verify uses hmac.compare_digest on sha256 hash; no raw token stored.
- form/dock/library.py: DellMatrixDock.open only constructs OwnerExecuteDock when grant_id supplied.
- form/dock/manifest.py: PLANNED_NOT_EXPOSED includes dellmatrix_execute_chain / checkpoint / rollback; NEVER_TOOLS lists confirm/grant/etc.
- form/dock/mcp_server.py: ReadOnlyDock.call_tool refuses NEVER_TOOLS and PLANNED_NOT_EXPOSED; no auth beyond host --owner.

**Fix proposal:** None required for this surface. Residual: execute-scope token without host grant opens owner-as-guest GuestDock (propose tier); ensure docs state that execute token alone authorizes nothing. UNKNOWN: live runtime behavior under concurrent revoke/expire during session_lock; not exercised this pass.

**Notes:** Paper attack only. No merge, no confirm, no spend. Records said, never true. Uni folds in-lane if accepted.
