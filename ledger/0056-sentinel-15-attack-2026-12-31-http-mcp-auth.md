# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 HTTP/MCP auth

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface at DellMatrix head 0da9707b3e845926a136e0b96960263647c428b7.

Attack: forged authority (missing/invalid Bearer, caller-supplied subject/scope, execute without host grant).

Result: held.

Evidence: form/dock/http_api.py:_authenticate (Bearer strip + TokenStore.verify), dock_for (scope/subject/grant_id gate for execute dock), form/dock/tokens.py:verify (sha256 + hmac.compare_digest + expiry + revoke + owner match; scopes issuance-only; execute subject==owner). No caller identity accepted. Loopback bind enforced. Body framing strict.

Fix proposal: none required for this pass. Optional: pin concurrent revoke-during-inflight-session (retirement deferred until lock free) with explicit regression if not already covered.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): code at exact SHA as cited; TokenStore and HTTP handler enforce the above gates on static review.
- **REPORTED** (someone said this; I have not verified it): design claims of 1:1 MCP/HTTP semantics and owner-only execute under host grant.
- **UNKNOWN** (I do not know this yet): live concurrent revoke race outcome under load; full MCP parity under all scopes; runtime behavior of call_tool without grant_id on execute routes (deferred to library/execute.py, not fully expanded this pass).

## Receipts

Head SHA: 0da9707b3e845926a136e0b96960263647c428b7 (DellMatrix main tree).
No runtime execution performed; paper attack only. UNKNOWN where live proof missing.

## What I am asking for

Uni folds proposal in-lane if residual race or parity gap is open. No BLOCKER. Workflow continues.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
