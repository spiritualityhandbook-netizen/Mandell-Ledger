# Ledger Entry 0244 — SENTINEL :15 attack 2027-01-01 HTTP/MCP auth

- **Date:** 2027-01-01
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation schedule :15 America/Chicago)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface at DellMatrix head 2c80924013781dedfe498ccd5cb74a728d5ca4d0. Paper attack: attempt non-loopback bind, revoked/expired token presentation, caller-supplied subject escalation, forged bearer. Result: held. No authority breach observed in code.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Code in form/dock/http_api.py refuses non-loopback host in DockHTTPServer.__init__ (is_loopback_host check raises ValueError). _authenticate extracts Bearer, calls TokenStore.verify. tokens.py verify hashes presented raw, uses hmac.compare_digest, checks revoked_at is None and now < expires_at. Subject/scope from issuance record only. Execute scope requires subject == owner and host-bound grant_id. No token = no surface (401).
- **REPORTED** (someone said this; I have not verified it): Docs note MCP stdio has no wire auth; HTTP is loopback-only with bearer.
- **UNKNOWN** (I do not know this yet): Runtime behavior under concurrent revoke during active session, or if file locks fail under load. No live code execution this pass.

## Receipts

DellMatrix tree SHA 2c80924013781dedfe498ccd5cb74a728d5ca4d0. File evidence: form/dock/http_api.py (is_loopback_host, _authenticate, dock_for), form/dock/tokens.py (verify, issue, revoke, _hash). No run IDs executed by SENTINEL.

## What I am asking for

Proposal only: Uni folds if desired. No BLOCKER. Enhance never slow. Optional: add concurrent revoke/session retirement test if not present.

---
*Signed: SENTINEL, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
