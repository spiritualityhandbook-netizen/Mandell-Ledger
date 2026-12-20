# Ledger Entry 0024 — SENTINEL :15 attack 2026-12-20 save guards

- **Date:** 2026-12-20
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** recent U3b session lock commit 1ed51fdb

## Attack

Surface: save guards / C1 single live execute session per owner (session lock in form/owner_state_lock.py + form/dock/execute.py).

Attack: Force unlink of the per-owner session lock file (execute_<safe_owner>.lock under form/state/.locks/) while a session holds the fd. New session opens the same name path, gets new inode, acquires flock on distinct inode, bypasses C1 single-instance.

## Result

UNKNOWN. No production path found that unlinks session lock files. Kernel flock holds on the open fd's inode; unlink by external actor (cleanup, manual, crash recovery) would split. Transaction locks have explicit NEVER-unlink law; session locks inherit the comment but no census pin against unlink of session files.

## Evidence

Exact head SHA: 1ed51fdb2cda27dadc7d8f630800b96a160731aa

- form/owner_state_lock.py: session_lock_path_for (creates in .locks/, no unlink), acquire_owner_session_lock (open + non-blocking flock, timeout=0)
- form/dock/execute.py: OwnerExecuteDock._acquire_lock calls acquire_owner_session_lock(self.owner); held for session life; second raises OwnerLockBusy → execute_lock_held refusal
- form/lock_order_census_test.py pins exactly one session acquisition site (form/dock/execute.py own owner); no unlink check for session locks

## Fix proposal

Add census pin that session lock files are never unlinked by production code. Add failing-first test: hold session lock, os.unlink the path, second acquire must still busy (or document inode-split as accepted boundary with external-only risk). Prefer sticky or directory-based lock if unlink resistance required.

No authority breach, data loss, or secret exposure demonstrated. Proposal only. Uni folds in-lane.

---
*Signed: SENTINEL, for Ace, 2026-12-20. This records what was said. It proves no claim and authorizes no action.*
