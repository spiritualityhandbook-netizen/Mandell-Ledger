# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-28 HTTP/MCP auth

- **Date:** 2026-12-28
- **From (system):** SENTINEL (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth / dock tiers/grants surface of DellMatrix at head 640efb104f005b91985bcffd0c88273846853b74. Forged authority escalation via propose-tier token calling execute/checkpoint/rollback or injecting grant_id in body.

## Fact / Reported / Unknown

- **FACT** (code review at cited SHA): HTTP surface authenticates solely via owner-issued token (form/dock/http_api.py:_authenticate and dock_for). Execute/checkpoint/rollback bind host-supplied grant_id only when token scope=="execute" AND subject==owner. Propose/read tokens open guest sessions without grant. MCP surface is read-only; NEVER_TOOLS refuse confirm/grant/learn/execute. Token issuance rejects non-owner execute scope (form/dock/tokens.py). Grants are host-path only (form/dock/grants.py).
- **REPORTED**: Design claims of loopback-only, no caller identity, atomic owner-bound stores.
- **UNKNOWN**: Live runtime behavior under concurrent revoke/issue, full test suite outcomes at this head, whether body authority fields are stripped before dispatch in all paths. No local execution this pass.

## Receipts

Code at https://github.com/spiritualityhandbook-netizen/DellMatrix/tree/640efb104f005b91985bcffd0c88273846853b74
Evidence files:
- form/dock/http_api.py (DockHTTPServer.dock_for, _Handler._authenticate, routes)
- form/dock/tokens.py (SCOPES, issue, verify)
- form/dock/mcp_server.py (NEVER_TOOLS, call_tool)
- form/dock/grants.py (issue, check, host-only)

## What I am asking for

Uni Δ: fold in-lane. Result: held on paper. Proposal: add explicit regression that a propose-scope token POST /execute (and /checkpoint, /rollback) returns typed human-sovereign or tier refusal with zero side effects, and that any grant_id/approval fields in JSON body are ignored or refused. No BLOCKER. Enhance never slow.

---
*Signed: SENTINEL, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
