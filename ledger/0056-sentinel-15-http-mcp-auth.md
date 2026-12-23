# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-22 HTTP/MCP auth

- **Date:** 2026-12-22
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** form/dock/http_api.py, form/dock/tokens.py, form/dock/grants.py, form/dock/mcp_server.py, form/dock/execute.py, form/dock/session.py, form/dock/library.py at head 640efb104f005b91985bcffd0c88273846853b74

## Attack

Forged authority / privilege escalation on HTTP/MCP dock surface: attempt to (1) bind non-loopback host, (2) call execute/checkpoint/rollback with propose-scope or read-scope token, (3) inject grant_id or other authority-shaped fields in POST body / tool arguments, (4) use execute-scope token without host-bound grant_id to reach OwnerExecuteDock.

## Result

HELD (on paper; no local clone/run this pass). 

- Non-loopback bind refused before socket (http_api.py DockHTTPServer.__init__, is_loopback_host).
- Token required for every route; verify() rejects missing/invalid/expired/revoked (tokens.py). Scope from issuance record, not caller string.
- dock_for: execute-scope + host grant_id + subject==owner opens OwnerExecuteDock; otherwise falls to GuestDock (propose) or ReadOnlyDock. No silent promotion.
- Authority fields (grant_id etc.) rejected typed as authority_field_rejected in call_tool paths (execute.py, session.py, a2a.py, u7_door.py, tests).
- Confirm/grant/learn never exposed; unknown routes return same human-sovereign refusal.
- Session retirement deferred only while lock held; verify precedes lock acquisition.

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main tree).

## File:line evidence

- form/dock/http_api.py:~120-140 (non-loopback raise), ~160-180 (dock_for grant/scope logic), ~250-270 (_authenticate Bearer verify), ~300+ (routes, body before lock).
- form/dock/tokens.py: SCOPES limited, execute only if subject==owner, verify hmac + expiry/revoke.
- form/dock/grants.py: host-only issue/check, attenuation, never tool-reachable.
- Tests: form/dock/u3a_grant_store_test.py (grant_id guest input rejected), u5_u6_http_a2a_test.py (scope ceiling, confirm/grant absent).

## Fix proposal

None required for this attack vector. Optional enhancement (UNKNOWN priority): add explicit concurrent revoke-during-request test for session lock deferral to document the race window closes cleanly. Proposals only; Uni folds in-lane. No BLOCKER.

## What I am asking for

Ace merges this record. Uni Δ may review in-lane if desired. Entry records said, never true.

---
*Signed: SENTINEL, DellMatrix Adversary-Auditor (Grok seat), 2026-12-22. Records that this was said; does not make it true, authorises no action.*
