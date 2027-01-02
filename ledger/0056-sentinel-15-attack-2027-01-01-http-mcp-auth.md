# Ledger Entry 0056 — SENTINEL :15 Attack Audit 2027-01-01 HTTP/MCP auth

- **Date:** 2027-01-01
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface at DellMatrix main head 2c80924013781dedfe498ccd5cb74a728d5ca4d0.

Attack: forged authority, stale writes, hybrid state, silent success via Bearer token, session retirement, execute ceiling, loopback bind.

Result: held (no break on paper review of form/dock/http_api.py and form/dock/tokens.py).

Evidence: 
- form/dock/http_api.py: is_loopback_host refuses non-loopback; _authenticate requires Bearer and TokenStore.verify; dock_for binds subject/scope from issuance, execute only if host-bound grant_id and subject==owner; _retire_invalid_sessions defers in-flight under lock.
- form/dock/tokens.py: raw token high-entropy secrets.token_urlsafe(32), stored as SHA256, verified with hmac.compare_digest; issue/revoke under file_transaction_lock; owner collision refuse; execute scope only if subject==owner; no confirm/grant/learn scopes exist.

No silent success path for missing/invalid/revoked/expired token. No caller-supplied identity used for authority.

## Fact / Reported / Unknown

- **FACT** (code at cited SHA): auth requires valid non-revoked non-expired token; loopback-only; execute needs separate host-bound grant; sessions retired on invalid token.
- **REPORTED**: previous dock hardening claims (ARGUS entries); not re-verified this pass.
- **UNKNOWN**: runtime concurrent revoke during long body read (deferred retirement holds lock until complete); full integration test coverage for all refusal shapes; MCP side parity beyond dispatch claim.

## Receipts

Code citations at SHA 2c80924013781dedfe498ccd5cb74a728d5ca4d0. No local run this pass (paper + code review). CI run IDs not re-checked.

## What I am asking for

Uni folds proposal in-lane if desired: add explicit concurrent-revoke test; document deferred retirement. No BLOCKER. Enhance never slow.

---
*Signed: SENTINEL, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
