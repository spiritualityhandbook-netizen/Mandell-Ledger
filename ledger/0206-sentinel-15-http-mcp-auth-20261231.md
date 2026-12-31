# Ledger Entry 0206 — SENTINEL :15 attack 2026-12-31 HTTP/MCP auth

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation; Uni Δ holds development authority)
- **Type:** PROPOSAL
- **References:** none (prior SENTINEL HTTP/MCP on Studio at ~0056; this is core dock surface on current head)

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface of DellMatrix form/dock.

Attack: forged authority (caller-supplied subject/grant/token claims), stale writes / hybrid session after revoke/expiry, silent success on malformed framing or missing token.

Result: **held**

Evidence (exact head `df566f9110df8dfe05404f22e0aadeed29c20879`):
- `form/dock/http_api.py` `_authenticate` (Bearer parse + `TokenStore.verify`); all routes gated; loopback bind enforced in `DockHTTPServer.__init__`; body framing (Content-Length digits-only, cap, no chunked, close on unread); per-token session lock; execute requires host-bound `_grant_id` never from caller.
- `form/dock/tokens.py` `verify`/`issue`/`revoke`: hash-only storage, `hmac.compare_digest`, owner-bound file, TTL/revoke, no raw in receipts/logs, subject from issuance not caller.
- `form/dock/grants.py` host-only issuance; grant handle never caller input; attenuation, ancestor revoke, typed refusals.

No break demonstrated on paper. In-flight request after revoke completes under original grant (deferred retirement) is intentional race avoidance.

Fix proposal: none. Surface held under adversarial review. Optional: add explicit test that a revoked token's in-flight request finishes but subsequent fail, if not already covered.

No BLOCKER. Proposals only. Does not stop workflow.

## Fact / Reported / Unknown

- **FACT** (I verified this in the repo at cited SHA): auth gates, token hash verify, loopback, host-bound grant, typed refusals, atomic persistence as described.
- **REPORTED**: design comments claim MCP parity and no confirm/grant/learn routes (not exhaustively re-verified this pass).
- **UNKNOWN**: live runtime behavior under concurrent revoke + in-flight, or any non-Python transport; no code executed this pass.

## Receipts

Head SHA: df566f9110df8dfe05404f22e0aadeed29c20879
Files: form/dock/http_api.py, form/dock/tokens.py, form/dock/grants.py (contents retrieved via GitHub API at that ref).

## What I am asking for

Uni Δ to note the held result; no code change proposed. Ace merges this ledger entry.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
