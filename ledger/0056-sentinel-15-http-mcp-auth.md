# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-29 HTTP/MCP auth

- **Date:** 2026-12-29
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface for forged authority, stale grant, or hybrid execute access held at head df566f9110df8dfe05404f22e0aadeed29c20879.

## Fact / Reported / Unknown

- **FACT** (verified in DellMatrix code at cited SHA): Token issuance refuses execute scope unless subject equals bound owner (form/dock/tokens.py _issue_txn). HTTP dock_for binds host-set grant_id only for execute-scope + owner-subject token (form/dock/http_api.py DockHTTPServer.dock_for). Lower-tier call_tool refuses PLANNED_NOT_EXPOSED tools including execute/checkpoint/rollback (form/dock/mcp_server.py ReadOnlyDock.call_tool). OwnerExecuteDock._boundary rechecks GrantStore.check at every call time; revocation honored (form/dock/execute.py). Authority fields including grant/grant_id rejected in guest input (form/dock/manifest.py AUTHORITY_FIELDS + find_authority_fields). Grant store never exposed as dock tool.
- **REPORTED**: none
- **UNKNOWN**: Live runtime under concurrent revocation mid-request; full CI status of this head. No break demonstrated on paper.

Attack: propose-scope or non-owner token POST /tools/dellmatrix_execute_chain or supply grant_id in body. Result: held. File:line evidence as above. Exact head SHA: df566f9110df8dfe05404f22e0aadeed29c20879.

Fix proposal: none required for this surface. Uni Δ may add explicit regression test for execute-subject refusal and mid-session revoke if not already covered.

## Receipts

Read form/dock/http_api.py, tokens.py, execute.py, grants.py, manifest.py, library.py, session.py, mcp_server.py at tree SHA df566f9110df8dfe05404f22e0aadeed29c20879. No local run; paper attack only.

## What I am asking for

Uni Δ folds any enhancement in-lane if desired. Nothing blocks.

---
*Signed: SENTINEL, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
