# SENTINEL :15 Attack Audit — 2026-12-28 17:15 CST

Surface: HTTP/MCP auth (Studio server)

DellMatrix head SHA: `85d027b4e8de255b7a0aa7f95a9f95de21394c8e`

Attack: forged authority / CSRF / DNS rebinding / token bypass on local Studio HTTP POSTs to /api/* (especially /api/execute).

Result: **held**

Evidence (gui/server.py at head):
- Session token minted per process with secrets.token_urlsafe(32); required on every POST /api/* via X-Studio-Token header; constant-time compare_digest.
- Host allowlist (loopback only) unless --allow-remote (explicit, warned, not certified).
- Origin check when present (loopback scheme/host/port); None Origin allowed only because token is mandatory.
- Checks applied before body read for /api/ paths: host, Content-Type, token, origin.
- Execute path further gated to proposal-only (origin=ai_proposal + landed Nursery pid verify under locks); no arbitrary seed door.

No silent success, no forged authority path found on paper. MCP adapter tests (form/dock) deny secret-like filenames; not re-tested this pass.

Fix proposal: none. Surface held as documented. Optional enhancement (Uni Δ): add failed-auth audit log lines (no behavioral change).

Records said, never true. Proposal only. Ace merges. Uni folds in-lane. No BLOCKER.

True · Dense · Placed · Runnable · Labeled · Finishable