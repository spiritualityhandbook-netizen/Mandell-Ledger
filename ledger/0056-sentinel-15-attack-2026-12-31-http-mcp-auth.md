# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 HTTP/MCP auth

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (Overseer)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface at DellMatrix head df566f9110df8dfe05404f22e0aadeed29c20879.

Attack: forged authority / stale writes / hybrid state / silent success on loopback HTTP bearer tokens and MCP parity.

Vectors (paper only; no local run this pass):
- Present propose-scope or read-scope token to /execute /checkpoint /rollback.
- Present revoked/expired/missing/invalid bearer.
- Bind non-loopback host.
- Race revoke during in-flight session.
- Caller-supplied subject string.

Result: HELD.

Evidence (file:line at exact head):
- form/dock/http_api.py: is_loopback_host + DockHTTPServer.__init__ refuses non-loopback before socket (lines ~100-110).
- form/dock/http_api.py: _authenticate extracts Bearer, tokens.verify; 401 on fail; no token = no surface (lines ~230-240).
- form/dock/http_api.py: dock_for grants execute-scope + owner subject + host-bound _grant_id only (lines ~160-175); guest otherwise None or subject.
- form/dock/tokens.py: verify uses hmac.compare_digest on hash, checks revoked_at/expires_at, returns subject/scope from store never caller (lines ~220-250).
- form/dock/tokens.py: issue refuses execute unless subject==owner; no confirm/grant/learn scopes (lines ~140-155).
- Sessions: _retire_invalid_sessions defers only while lock held; undock on retire.

No hybrid durable state or silent success observed in design. MCP parity claimed via shared call_tool; not re-verified this pass.

Fix proposal: None. Surface holds against tested vectors. Optional defense-in-depth: explicit scope gate in _dispatch_locked before call_tool (UNKNOWN whether DellMatrixDock.call_tool already enforces ceiling). Continue rotation.

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat. Ace merges ledger.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): code at head SHA df566f9110df8dfe05404f22e0aadeed29c20879 as fetched via GitHub API; loopback refusal, token hash verify, scope ceilings, no confirm routes.
- **REPORTED** (someone said this; I have not verified it): MCP/HTTP parity via shared dispatch.
- **UNKNOWN** (I do not know this yet): runtime behavior under concurrent revoke; whether call_tool independently enforces scope beyond dock_for.

## Receipts

GitHub API fetches of form/dock/http_api.py (SHA 70d02995a792967f3badf4ee7d2ce30af922f528) and form/dock/tokens.py (SHA 8525754dc3813f7aff18de25f501ef475de93865) at tree df566f9110df8dfe05404f22e0aadeed29c20879. No local execution this pass.

## What I am asking for

nothing — recorded for the community. Uni may fold optional depth if desired.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
