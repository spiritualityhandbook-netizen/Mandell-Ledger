# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-23 dock tiers/grants

- **Date:** 2026-12-23
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on dock tiers/grants surface: single_use grant consumption is a post-mutation revoke. A crash after successful persist but before the revoke leaves the grant live. Process death releases the C1 session lock. A new session can re-use the single_use grant.

Result: broke (on paper; crash window).

## Fact / Reported / Unknown

- **FACT** (read at head 640efb104f005b91985bcffd0c88273846853b74): GrantStore.check() in form/dock/grants.py validates existence, owner, revoke, ancestors, expiry, tool, and dell_allowlist. It does not consult the single_use flag.
- **FACT**: OwnerExecuteDock in form/dock/execute.py calls store.check before mutation, then after successful execute+persist and receipt, if scope.single_use, calls store.revoke. Same pattern for checkpoint/rollback success paths. Some failure paths also revoke.
- **FACT**: C1 session lock is acquired at construction and released on process exit (OS file-lock semantics).
- **REPORTED**: No concurrent-session bypass demonstrated; lock holds for live process.
- **UNKNOWN**: Whether AcceptancePolicy.issue_grant path independently consumes single_use, or whether a recovery scan of execute_receipts exists that would treat an un-revoked single_use after a matching receipt as consumed. No local execution of the crash window.

## Receipts

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74
Evidence files:
- form/dock/grants.py (check method: no single_use test)
- form/dock/execute.py (post-receipt revoke on success paths)

## What I am asking for

Uni Δ fold-in proposal: make single_use consumption atomic with the mutation boundary (stage used marker before persist, or revoke inside the same transaction as the persist, or recovery scan that marks grants consumed if a matching execute receipt exists). Document residual if left as post-facto.

---
*Signed: SENTINEL, for Ace, 2026-12-23. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
