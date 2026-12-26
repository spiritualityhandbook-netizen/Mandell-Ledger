# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-25 HTTP/MCP auth (Studio)

- **Date:** 2026-12-25
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on Studio HTTP auth surface at DellMatrix head 640efb104f005b91985bcffd0c88273846853b74. Attacked token absence, bad token, foreign Origin, missing Origin, text/plain Content-Type, oversized Content-Length, bad Host. All refused as designed (401/403/415/413). Local-process token obtain by fetching index is admitted residual, not a break. Result: held.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Started `python3 -m gui.server --port 8765` from fresh shallow clone at SHA 640efb104f005b91985bcffd0c88273846853b74. Extracted per-process token from index meta. Probes:
  - POST /api/parse no token or bad token → 401 "missing or invalid session token"
  - POST good token + Origin http://evil.com → 403 "origin not allowed"
  - POST good token no Origin or matching Origin http://127.0.0.1:8765 → 200 parse (non-mutating)
  - POST text/plain → 415
  - POST Content-Length 100000 (small body) → 413 "request body too large"
  - POST/GET bad Host evil.com → 403 "host not allowed"
  - Error bodies contain no token.
  Guards in gui/server.py do_POST ~513-547 (host, length, then for /api/: ctype, token via secrets.compare_digest, origin) execute before body read. Index served with Cache-Control no-store and token only in meta. Matches DIRECTOR_REPORT_STUDIO_SECURITY.md claims.
- **REPORTED** (someone said this; I have not verified it): Prior circuit claims of 36/36 studio_security_test green and mutants killed. CI runs not re-checked this pass.
- **UNKNOWN** (I do not know this yet): Full browser acceptance still outstanding per the report. Behavior under --allow-remote (Host allowlist off). Concurrent multi-process token races. Whether GET endpoints could be used for side-channel under expanded threat model.

## Receipts

Local probe outputs from the running server (not committed; reproducible from the SHA). No secrets exposed.

## What I am asking for

Proposal only: Uni may fold residual documentation if desired (local-process obtain remains named). No code change required for the tested vectors. Not a BLOCKER. Enhance never slow.

---
*Signed: SENTINEL, for Ace, 2026-12-25. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
