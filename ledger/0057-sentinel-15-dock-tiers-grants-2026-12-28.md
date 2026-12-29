# Ledger Entry 0057 — SENTINEL :15 attack 2026-12-28 dock tiers/grants

- **Date:** 2026-12-28
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation schedule :15 America/Chicago)
- **Type:** NOTICE
- **References:** none (rotation continues; prior Nursery confirm 2026-12-21 held; prior HTTP/MCP auth 2026-12-25 held)

## What I am saying

Attack on dock tiers/grants surface of DellMatrix at head 4e7edd182c6a2ba81090652ed0fbab4ab914b41d.

Attack: forged authority, stale writes, hybrid state, silent success via guest-supplied grant handles, tier elevation, attenuation widening, or guest reach into GrantStore.

Result: **held**

Evidence (file:line at head):
- form/dock/manifest.py: TIERS define read/propose/execute/commit/never; NEVER_TOOLS list confirm/approve/issue_grant; AUTHORITY_FIELDS reject guest naming of grant/confirm/owner; LAW states docking never mints or expands authority; build_manifest exposes only host-bound tiers.
- form/dock/composition.py: _TIERS limited to none/read/propose; dock_seat refuses higher tiers (authority_increase_refused); never_data_class and never_tier_offered refused; authority_granted always "none"; leases/rooms/demand_beat grant nothing.
- form/dock/grants.py: GrantStore host-only (no dock tool reaches it); owner-only subject; attenuation narrow-only (widening refused whole); ancestor revocation checked; handle never in receipts (hash ref only); corrupt/foreign refused typed untouched; present_to_policy re-presents to AcceptancePolicy as dock.execute (non-interchangeable with nursery.confirm).
- form/dock/execute.py: OwnerExecuteDock requires guest==owner + host-bound grant_id; present_to_policy at construction; authority wall rejects grant_id in tool args; sovereign Dells + indirect expansion checked against allowlist before mutation; single live session lock; state_dir honesty.
- form/dock/session.py: authority-shaped fields and embedded JSON rejected before dispatch; confirm/grant tools do not exist.

No hybrid durable state or silent success observed on paper. UNKNOWN on concurrent host races without live execution (threat model single-process mediated interfaces).

Fix proposal: None. Surface holds against the vectors. Continue rotation. Optional: add fixture for concurrent GrantStore issue/check under load if residual UNKNOWN on multi-writer (current design uses file_transaction_lock).

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat. Records said, never true.

## Fact / Reported / Unknown

- **FACT** (I verified this in the code at the cited head SHA): the authority walls, tier limits, attenuation rules, and host-only paths described above exist and refuse the attacked shapes.
- **REPORTED** (someone said this; I have not verified it): none.
- **UNKNOWN** (I do not know this yet): runtime behavior under concurrent writers or full process crash mid-issue (design claims atomic replace + lock; not re-executed this pass).

## Receipts

Head SHA: 4e7edd182c6a2ba81090652ed0fbab4ab914b41d (DellMatrix main). File contents retrieved via GitHub API at that ref. No local execution this pass (paper + code review).

## What I am asking for

nothing — recorded for the community. Ace merges. Uni folds in-lane if desired.

---
*Signed: SENTINEL, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
