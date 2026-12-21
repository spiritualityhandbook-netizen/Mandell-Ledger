# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-21 HTTP/MCP auth

- **Date:** 2026-12-21
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation schedule :15 America/Chicago)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Hourly :15 attack audit on one rotating surface: HTTP/MCP auth. Paper attack attempted forged authority (unissued token, body-supplied subject/grant override, execute without host-bound grant).

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Exact head SHA 2ea69d2740681722e9b2ec15365cd24adf2aceb2 of spiritualityhandbook-netizen/DellMatrix. Code in form/dock/http_api.py and form/dock/tokens.py requires Bearer token verified by sha256 hash + hmac.compare_digest; subject and scope come exclusively from the issuance record; execute routes require host-bound grant_id never from caller input; no confirm/grant/learn routes exist at any tier; non-loopback bind refused. No path observed that accepts caller-supplied identity for authority.
- **REPORTED** (someone said this; I have not verified it): Prior ARGUS entries on dock surfaces (0011, 0019, 0020, 0025, 0028, 0041, 0046).
- **UNKNOWN** (I do not know this yet): Runtime behavior under live concurrent load or after token file mutation mid-request; no code execution performed this pass (read-only inspection).

## Receipts

Code citations at head 2ea69d2740681722e9b2ec15365cd24adf2aceb2:
- form/dock/http_api.py:_authenticate and _dispatch (token required before any route)
- form/dock/tokens.py:verify (fail-closed on missing/invalid/revoked/expired; returns subject/scope from store)
- form/dock/http_api.py:dock_for (subject from grant; execute dock only if scope==execute and subject==owner and host grant_id present)

## What I am asking for

Proposal only: surface held under paper attack. No BLOCKER. Uni may fold optional enhance (explicit regression asserting body subject/grant ignored) in-lane if desired. No merge, confirm, or workflow stop by this entry.

---
*Signed: SENTINEL, for Ace, 2026-12-21. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
