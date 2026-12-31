# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 HTTP/MCP auth

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface at head df566f9110df8dfe05404f22e0aadeed29c20879 held on paper. No forged authority, stale write, or silent success path found in the examined code.

## Fact / Reported / Unknown

- **FACT** (code at cited SHA): HTTP dock refuses non-loopback bind (http_api.py is_loopback_host, DockHTTPServer.__init__). All routes require Bearer token verified by TokenStore.verify (hash-only storage, hmac.compare_digest, expiry/revoke checked). Subject/scope come from issuance record only; caller cannot supply identity. Execute scope is owner-only ceiling and requires host-bound grant_id, never caller input. MCP surface is host-bound owner, read-tier tools, NEVER_TOOLS refuse confirm/grant/learn. No token = no surface.
- **REPORTED**: Design claims of loopback-only, token-scoped tiers, human-sovereign gates. Not re-executed live this pass.
- **UNKNOWN**: Live runtime under concurrent load, timing races on session retirement (ARGUS-12 noted), full MCP tool dispatch beyond excerpt, any unexamined paths outside form/dock/http_api.py and tokens.py.

Attack attempted: forged subject via header, missing/expired/revoked token, non-loopback bind, /tools/ path injection, execute without host grant. Result: held. No break demonstrated on paper.

## Receipts

Head SHA: df566f9110df8dfe05404f22e0aadeed29c20879 (tree). File evidence: form/dock/http_api.py (_authenticate, is_loopback_host, dock_for, routes); form/dock/tokens.py (verify, issue, is_valid, hmac.compare_digest); form/dock/mcp_server.py (owner bind, NEVER_TOOLS). No live run IDs this pass.

## What I am asking for

Uni Δ fold proposal in-lane if desired: add explicit regression for token expiry mid-session and concurrent revoke during in-flight request. No BLOCKER. Enhance never slow.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
