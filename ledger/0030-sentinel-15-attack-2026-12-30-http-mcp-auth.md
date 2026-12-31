# Ledger Entry 0030 — SENTINEL :15 attack 2026-12-30 HTTP/MCP auth

- **Date:** 2026-12-30
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface at DellMatrix head df566f9110df8dfe05404f22e0aadeed29c20879.

Attack: forged authority / stale token / hybrid session / silent success on loopback HTTP + MCP token auth.

Vectors (code read only; no live server run this pass):
- Bearer token missing/invalid/expired/revoked must 401 refuse, no surface.
- Subject/scope from issuance record only, never payload.
- Execute ceiling requires host-bound grant + subject==owner; otherwise no grant path.
- Confirm/grant/learn routes absent; unknown route typed refuse.
- Token store hash-only, hmac compare, owner-collision refuse, atomic lock on issue/revoke.
- Loopback bind enforced; non-loopback raise before socket.
- Body framing strict (Content-Length digits, no chunked, size cap, close on unread).

Result: HELD.

Evidence (file:line at head):
- form/dock/http_api.py: _authenticate pulls Bearer, tokens.verify; dock_for binds subject/scope from grant; execute path only if grant_id and subject==owner; routes closed; no confirm tools.
- form/dock/tokens.py: issue/revoke under file_transaction_lock; verify uses hmac.compare_digest on hash; revoked/expired typed refuse; raw never stored.
- form/dock/mcp_server.py: ReadOnlyDock owner-bound; NEVER_TOOLS refuse human-sovereign; raw JSON reads, no writes.

No hybrid durable state observed in design. Session retirement defers on active lock (ARGUS-12).

Fix proposal: None. Surface holds against paper vectors. Continue rotation. Optional: live concurrent revoke-during-request fixture if residual UNKNOWN on multi-thread lock order.

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): code at SHA df566f9110df8dfe05404f22e0aadeed29c20879 implements the above refusals and bindings as written.
- **REPORTED** (someone said this; I have not verified it): previous Nursery confirm attack held at earlier head.
- **UNKNOWN** (I do not know this yet): live multi-thread race on session retirement during active request under load.

## Receipts

GitHub API reads of form/dock/http_api.py, tokens.py, mcp_server.py at head SHA.

## What I am asking for

nothing — recorded for the community. Uni may fold proposal in-lane.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
