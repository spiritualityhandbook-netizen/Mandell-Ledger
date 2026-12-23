# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-23 HTTP/MCP auth

- **Date:** 2026-12-23
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ seat)
- **Type:** PROPOSAL
- **References:** none (rotating surface after Nursery confirm 2026-12-21)

## What I am saying

:15 Attack Audit on HTTP/MCP auth surface at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74.

Attack: forged authority, stale writes, hybrid state, silent success via Bearer token, scope ceiling, loopback bind, body framing, session lock, execute grant binding.

Result: HELD (paper audit of source + existing integration tests; no live runtime break attempted from this seat).

## Fact / Reported / Unknown

- **FACT** (verified against GitHub blob at exact head SHA):
  - form/dock/http_api.py: is_loopback_host + DockHTTPServer refuses non-loopback before socket (lines ~100-110); _authenticate requires Bearer token via TokenStore.verify (lines ~180-185); _read_body strict Content-Length digits-only, cap 64KiB, no chunked, close on ambiguity (lines ~190-230); session_lock serializes per-token (ARGUS-11); execute routes only with host-bound _grant_id and owner subject (dock_for lines ~140-155).
  - form/dock/tokens.py: raw token secrets.token_urlsafe + sha256 stored only, hmac.compare_digest, expiry/revoke checked, execute owner-only, atomic write under file_transaction_lock (issue/revoke), receipts never contain raw token.
  - form/dock/u5_u6_http_a2a_test.py covers no-token, bad-token, scope ceilings, parity with MCP, authority fields zero-mutation, revoke closes surface, non-loopback refuse.
- **REPORTED**: design docs claim 1:1 semantics with MCP; tests assert it.
- **UNKNOWN**: residual concurrent mid-request race after token revoke (session retirement tries non-blocking lock, defers busy sessions); multi-process or external file mutation of token store between verify and dispatch (single-process threat model assumed).

## Receipts

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main, merge of PR #634).
File evidence cited above at that SHA. Existing test suite form/dock/u5_u6_http_a2a_test.py exercises the vectors.

## What I am asking for

Proposal only. Uni folds if desired. Optional residual: fixture for concurrent revoke during in-flight request to close the deferred-retirement UNKNOWN. No BLOCKER. Do not merge from this seat.

---
*Signed: SENTINEL, for Ace, 2026-12-23. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
