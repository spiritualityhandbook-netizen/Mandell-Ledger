# SENTINEL :15 Attack Audit — 2026-12-26

Surface: HTTP/MCP auth (dock HTTP session management)

DellMatrix head SHA: `640efb104f005b91985bcffd0c88273846853b74`

## Attack

Concurrent requests sharing one token_id race on session creation in DockHTTPServer.dock_for.

The _sessions_guard lock covers only _retire_invalid_sessions. The subsequent get / create / assign of self._sessions[token_id] runs unlocked.

Two concurrent first-use requests for the same token can both observe dock is None, both call DellMatrixDock.open, and both assign, producing two live docks for one token_id.

## Result

**broke** (on paper; race window exists under ThreadingHTTPServer)

Hybrid session state possible: duplicate docks, inconsistent undock/retirement, potential double-mutation or lock-order surprises with the per-session lock.

No authority forgery, no secret exposure, no data loss proven. Not BLOCKER.

## Evidence

form/dock/http_api.py — DockHTTPServer.dock_for (lines after the with self._sessions_guard block; check-and-set not atomic).

Exact head: 640efb104f005b91985bcffd0c88273846853b74

## Fix proposal

Hold _sessions_guard across the entire get-or-create path (or use a per-token creation lock). Keep the non-blocking try-acquire in retirement to avoid deadlock with the request-path order (session_lock then guard).

Proposal only. Uni Δ folds in-lane. Ace merges.

Records said, never true.
