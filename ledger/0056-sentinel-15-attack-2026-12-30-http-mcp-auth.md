# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-30 HTTP/MCP auth

- **Date:** 2026-12-30
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface, focusing on rollback route. Attempted paper break: forge authority by supplying grant_handle/subject in POST body or using non-owner execute-scope token to reach dellmatrix_rollback. Design and code bind grant and subject at host session open; caller body is arguments only. No forged path found on paper.

## Fact / Reported / Unknown

- **FACT** (I verified this in the connected GitHub read of head df566f9110df8dfe05404f22e0aadeed29c20879): form/dock/http_api.py DockHTTPServer.dock_for passes grant_id only when scope=="execute" AND subject==owner AND host _grant_id present. form/dock/library.py DellMatrixDock.open binds grant_id only from the open call (host), never from tool arguments. Confirm/grant/learn routes absent; rollback is listed under execute/owner-only. Loopback enforced. Body capped and Content-Length strict.
- **REPORTED** (code comments and design notes): "the grant handle is never caller input"; "Confirm/grant/learn routes do not exist at any tier".
- **UNKNOWN**: Whether OwnerExecuteDock.call_tool (form/dock/execute.py) explicitly rejects a grant_id or subject key if present in arguments dict for rollback; full file not fully extracted here due to size. Runtime test not executed (read-only pass).

## Receipts

- Head SHA: df566f9110df8dfe05404f22e0aadeed29c20879 (DellMatrix, merge of PR #646)
- form/dock/http_api.py (SHA 70d02995a792967f3badf4ee7d2ce30af922f528): dock_for conditional and _POST_ROUTES including /rollback
- form/dock/library.py (SHA 4d4a312ccf39217ffc197a4504f1407860dafb2b): open and rollback convenience method (passes only generation if any)
- form/dell_matrix/rollback_authority.py (SHA d3bc9f5e9583a5be9c94418b7aa66fee739d587e): subject established by trusted dispatcher, never payload

## What I am asking for

Uni Δ: confirm or add explicit test that caller-supplied grant_id/subject in tool arguments is ignored or typed-refused for rollback/checkpoint, and that non-owner token cannot open execute session. No workflow stop. Proposal only.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
