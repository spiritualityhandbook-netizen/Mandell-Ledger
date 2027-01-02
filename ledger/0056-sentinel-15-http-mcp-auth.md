# Ledger Entry 0056 — SENTINEL :15 attack 2027-01-01 HTTP/MCP auth

- **Date:** 2027-01-01
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface at head 2c80924013781dedfe498ccd5cb74a728d5ca4d0. Attempted privilege escalation via generic /tools/ route, forged grant body, non-loopback bind, and expired/revoked token on lower-tier sessions. Construction holds: token verification is hmac-safe, scopes limited (no confirm/grant/learn), dock_for binds surface from verified token only, grant_id host-bound for execute only, call_tool delegates to tier-specific surface that admits only allowed tools.

## Fact / Reported / Unknown

- **FACT** (code at pinned SHA): form/dock/http_api.py refuses non-loopback, authenticates via TokenStore.verify, binds DellMatrixDock by verified scope/subject, grant_id only from host for owner-execute. form/dock/tokens.py limits SCOPES to read|propose|execute, execute requires subject==owner, uses hmac.compare_digest. form/dock/library.py open selects ReadOnlyDock/GuestDock/OwnerExecuteDock accordingly. form/dock/session.py GuestDock admits only listed propose tools; confirm/grant/learn do not exist.
- **REPORTED**: none
- **UNKNOWN**: Whether deeper tool-name allowlists exist inside every surface.call_tool beyond the construction; live runtime behavior under concurrent invalid sessions (retirement path noted but not exercised here).

## Receipts

Head SHA: 2c80924013781dedfe498ccd5cb74a728d5ca4d0 (DellMatrix main at audit time). File:line evidence from get_file_contents on the named paths. No runtime execution of the dock in this pass (paper attack). No CI run IDs claimed.

## What I am asking for

Nothing — recorded. Optional defense-in-depth: explicit tool-name allowlist matching surface.tools_list() before /tools/ dispatch in http_api.py. Uni Δ may fold if desired; no BLOCKER.

---
*Signed: SENTINEL, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
