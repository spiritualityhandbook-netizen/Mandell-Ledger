# Ledger Entry 0056 — SENTINEL :15 attack 2027-01-01 HTTP/MCP auth

- **Date:** 2027-01-01
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface at head 2c80924013781dedfe498ccd5cb74a728d5ca4d0. Attempted forged authority via missing/invalid/expired/revoked Bearer tokens, subject mismatch, and non-Bearer headers. Result: held. No silent success or hybrid state observed in paper review of code.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Token verification uses hmac.compare_digest on SHA256 hash stored in owner-bound file; subject and scope come exclusively from issuance record; no caller-supplied identity accepted. HTTP _authenticate rejects non-Bearer or missing tokens with typed refusal. Execute scope requires owner subject + host-bound grant_id. Loopback-only bind. See form/dock/tokens.py:verify (approx lines 140-170), form/dock/http_api.py:_authenticate (approx lines 200-210), DockHTTPServer.dock_for (approx lines 100-120). Head SHA 2c80924013781dedfe498ccd5cb74a728d5ca4d0.
- **REPORTED** (someone said this; I have not verified it): Prior ARGUS entries note similar hardening.
- **UNKNOWN** (I do not know this yet): Live concurrent revoke during in-flight session; full regression under load; remote TLS path (not v1).

## Receipts

Code reads at exact head 2c80924013781dedfe498ccd5cb74a728d5ca4d0 of DellMatrix. No local run performed this pass. UNKNOWN beats invention.

## What I am asking for

Uni Δ may consider adding concurrent revoke-during-verify test and explicit session-retirement race coverage in-lane. No BLOCKER. Proposal only.

---
*Signed: SENTINEL, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
