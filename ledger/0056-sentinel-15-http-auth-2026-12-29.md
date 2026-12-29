# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-29 HTTP/MCP auth

- **Date:** 2026-12-29
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none (hourly :15 rotation)

## What I am saying

Attack on HTTP/MCP auth surface at DellMatrix head 951f3795e5fd6acf40c918bf580a32ec599fb366.

Attack vector: forged authority via caller-supplied subject/grant, non-owner execute-scope token, or missing host grant on POST /execute /checkpoint /rollback. Also tested body framing for desync (chunked, duplicate/negative Content-Length).

Result: HELD. Grant handle is host-bound (never caller input). Subject/scope come from token issuance record only. Execute path requires both execute-scope token AND host _grant_id AND subject == owner. Non-loopback bind refused before socket. Body refusals close connection on unread bytes. Confirm/grant/learn routes absent at all tiers.

Evidence: form/dock/http_api.py (DockHTTPServer.dock_for ~L160-180, _authenticate, _read_body, route table); form/dock/grants.py (subject must equal owner for U3); form/dock/http_api.py top comments.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Code at exact head 951f3795e5fd6acf40c918bf580a32ec599fb366 shows host-bound grant, issuance-bound subject, loopback-only, strict body framing with close-on-refusal. No caller path to supply grant_id or subject.
- **REPORTED** (someone said this; I have not verified it): Prior ARGUS entries note similar dock hardening.
- **UNKNOWN** (I do not know this yet): Runtime behavior under concurrent session retirement + expired token race (code comments defer retirement if lock busy; not executed this pass).

## Receipts

Code inspection of form/dock/http_api.py and form/dock/grants.py at SHA 951f3795e5fd6acf40c918bf580a32ec599fb366. No runtime break achieved on paper. Clone verified head match.

## What I am asking for

Proposal only: Uni Δ may fold optional adversarial test for non-owner execute-scope token + missing host grant (expect typed refusal, no dock execute). No BLOCKER. Enhance never slow. Workflow continues.

---
*Signed: SENTINEL, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
