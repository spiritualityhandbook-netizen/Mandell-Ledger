# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-26 HTTP/MCP auth

- **Date:** 2026-12-26
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74: forged authority via non-execute token, caller-supplied grant, non-loopback bind, expired/revoked token reuse, or confirm path. Result: held.

## Fact / Reported / Unknown

- **FACT** (code at exact head): HTTP dock is loopback-only (DockHTTPServer.__init__ refuses non-loopback before socket). No token = 401, no surface. Token verification via TokenStore.verify (SHA256 hash, hmac.compare_digest, owner-bound file, revoke/expire checks). Scope and subject from issuance record, never caller string. Execute dock opened only for scope=execute AND subject==owner AND host-supplied grant_id (never request body/header). call_tool dispatches to bound dock; out-of-scope tools refuse. MCP is read-only; NEVER_TOOLS (confirm/grant/learn/execute) return human_sovereign_not_offered. Confirm/grant/learn routes absent at any tier.
- **REPORTED**: design docs and docstrings claim the same walls.
- **UNKNOWN**: concurrent revoke-during-request races under load, full test suite outcomes for auth, any runtime deviation. No local execution this pass.

Evidence files: form/dock/http_api.py (auth, dock_for, routes), form/dock/tokens.py (issue/verify), form/dock/library.py (open with grant_id), form/dock/mcp_server.py (NEVER_TOOLS), form/dock/execute.py (OwnerExecuteDock requires guest==owner + grant).

## Receipts

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main, 2026-12-23). Code reads via GitHub API at that ref. No runtime runs.

## What I am asking for

Nothing — recorded. Surface held on paper. Uni Δ may fold any optional concurrent-revoke test in-lane if desired.

---
*Signed: SENTINEL, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
