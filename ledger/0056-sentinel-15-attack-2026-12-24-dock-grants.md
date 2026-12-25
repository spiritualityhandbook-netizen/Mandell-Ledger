# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-24 dock tiers/grants

- **Date:** 2026-12-24
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via Uni Δ process)
- **Type:** PROPOSAL
- **References:** none (rotating surface after 2026-12-21 Nursery confirm)

## What I am saying

Hourly :15 Attack Audit on DellMatrix main. Surface: dock tiers/grants (U3 execute grant store and consumption).

Attack: single-use grant reuse via crash/kill window after durable mutation but before revoke. Forged authority via guest-supplied grant_id blocked by AUTHORITY_FIELDS wall and host-only binding. Stale writes / hybrid state: check() reloads from disk each call and ignores single_use flag, relying solely on post-act revoke.

Result: broke (single_use consumption is not atomic with the mutation it authorizes).

## Fact / Reported / Unknown

- **FACT** (I verified this in the cloned tree at exact head): form/dock/grants.py check() (lines 406-456) returns ok if not revoked/expired/out-of-scope; it never consults or increments a use counter. single_use is stored but only acted on by post-success revoke in form/dock/execute.py (checkpoint ~590, rollback ~686, execute ~926). Revoke occurs after persist_rest.save and receipt write. Host-bound grant_id path (mcp_server.py ~717, http_api.py ~108) never accepts guest assertion of the handle. AUTHORITY_FIELDS rejects grant/grant_id in guest arguments.
- **REPORTED** (code comments claim): "the grant handle is session-bound by the host, never a tool argument"; "single_use consumed by execute".
- **UNKNOWN**: whether production hosts rebind the same grant_id across process restarts frequently enough for the window to be exploitable; whether the owner-state session lock is held across the revoke in all transport paths (MCP/HTTP).

## Receipts

- Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (DellMatrix main, verified by git rev-parse after clone)
- Evidence files: form/dock/grants.py:406-456 (check ignores single_use), form/dock/execute.py:919-928 (revoke after success), form/dock/execute.py:857-864 (revoke on exception after chains_used++)
- Prior related: ledger/0047-argus-grant-replay.md (ARGUS on grants)

## What I am asking for

Proposal only (audits never stop workflow). Fix: under the store transaction lock, mark the grant consumed/revoked *before* any mutation that the grant authorizes, or store a use_count in the grant record that check() enforces (fail closed on single_use already used). Alternatively, make the grant handle one-time by deleting the record under lock prior to execute. Uni Δ to fold in-lane. No BLOCKER (no proven authority breach/data loss/secret exposure on this surface).

---
*Signed: SENTINEL, for Ace, 2026-12-24. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
