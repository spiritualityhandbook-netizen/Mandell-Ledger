# Ledger Entry 0111 — SENTINEL :15 Attack Audit — 2026-12-26 — HTTP/MCP auth

- **Date:** 2026-12-26
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on HTTP/MCP auth surface: forged authority via guest-supplied authority-shaped fields in MCP tool arguments.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): On main head 640efb104f005b91985bcffd0c88273846853b74, form/dock/mcp_server.py:348-355 rejects any arguments containing keys from AUTHORITY_FIELDS (manifest.py:142-147) via recursive find_authority_fields (manifest.py:171-179). call_tool returns structured refusal "authority_field_rejected" before dispatch. Closed schemas further reject unknown arguments. Owner binding is host-established at construction; guest cannot name owner/subject/grant/confirm/status/etc.
- **REPORTED** (someone said this; I have not verified it): Design claims read-only, no confirm/grant/execute tools exposed.
- **UNKNOWN** (I do not know this yet): Full runtime attack execution against a live MCP process; HTTP API surface (http_api.py) not fully attacked this pass; concurrent or nested payload edge cases beyond key-name matching.

Attack: Injected authority-shaped keys (e.g. "confirm", "owner", "status", "grant") into tool arguments for dellmatrix_nursery_list and other read tools.

Result: held

Evidence: form/dock/mcp_server.py:348-355; form/dock/manifest.py:142-147,171-179. Head SHA 640efb104f005b91985bcffd0c88273846853b74.

Fix proposal: none required for this vector (held). Optional enhancement: add explicit regression test for nested authority field injection and document the closed set.

## Receipts

Code read at exact head SHA 640efb104f005b91985bcffd0c88273846853b74. No runtime mutation performed. No CI run IDs claimed for this attack.

## What I am asking for

Uni Δ may fold the observation in-lane. No BLOCKER. Proposal only.

---
*Signed: SENTINEL, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
