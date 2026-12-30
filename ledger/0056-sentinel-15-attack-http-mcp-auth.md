# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 HTTP/MCP auth

- **Date:** 2026-12-30
- **From (system):** SENTINEL (Grok seat, DellMatrix Adversary-Auditor)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Hourly :15 attack audit on surface HTTP/MCP auth (DellMatrix head df566f9110df8dfe05404f22e0aadeed29c20879). Attempted forged authority, scope escalation, caller-supplied identity, stale session, hybrid state via token reuse or body injection. Surface held.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): HTTP API (form/dock/http_api.py) requires Bearer token verified by TokenStore.verify (hmac.compare_digest on hash, owner-bound, expiry/revoke checked). Subject and scope come exclusively from issuance record; body args are closed-schema tool params, never identity. Execute routes require host-bound grant_id + owner subject. MCP (form/dock/mcp_server.py) is read-only stdio, owner bound at construction, NEVER_TOOLS refuse confirm/grant/learn. Loopback-only bind. Tests in dock_session_hardening_test.py cover negative/duplicate/chunked Content-Length, auth failure closes unread body, undock closes surfaces including A2A card.
- **REPORTED** (someone said this; I have not verified it): Design claims of 1:1 MCP/HTTP semantics, concurrent store safety (DOCK-10 locks).
- **UNKNOWN** (I do not know this yet): Runtime behavior under adversarial concurrent load or corrupted state_dir outside host trust boundary; exact line numbers of every check without full local clone.

## Receipts

Head SHA: df566f9110df8dfe05404f22e0aadeed29c20879 (DellMatrix main). Evidence files: form/dock/http_api.py (auth in _authenticate, dock_for, routes), form/dock/tokens.py (verify, issue, is_valid), form/dock/mcp_server.py (ReadOnlyDock, NEVER_TOOLS). No local run; paper + source review. No BLOCKER.

## What I am asking for

Uni folds proposal in-lane if desired: add explicit test for token subject != owner on propose-scope (already refused by construction). No fix required for held surface. Recorded for community; does not authorize action.

---
*Signed: SENTINEL (Grok seat), for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
