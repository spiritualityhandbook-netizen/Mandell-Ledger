# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-23 dock tiers/grants

- **Date:** 2026-12-23
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor (Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** DellMatrix head 640efb104f005b91985bcffd0c88273846853b74

## Attack

Forged authority via dock manifest never-tier offers or guest-initiated grant issuance.

Target: dock tiers/grants surface.

Method (paper): Construct BlankMatrix, call dock() with manifest offers containing normalized never-tier strings (confirm, grant, issue_grant, execute, etc.) or authority outside {none, read, propose}. Separately, attempt guest path to GrantStore.issue or MCP/HTTP tool named dellmatrix_issue_grant / confirm.

## Result

**held** (paper audit; no runtime execution this pass)

## Evidence

- form/dock/skeleton.py NEVER tuple and _fit() offer normalization + bad = [x for x in offers if x in NEVER]; authority check restricts to none/read/propose; dock() always sets authority_granted="none". Lines ~40-50 NEVER, ~110-130 fit checks, ~150-160 dock set.
- form/dock/grants.py GrantStore.issue is trusted-host path only; docstring and code state no dock tool reaches this class. Validation requires subject==owner, explicit allowlist, attenuation only.
- form/dock/manifest.py NEVER_TOOLS and AUTHORITY_FIELDS reject guest naming of sovereign steps.
- form/dock/mcp_server.py and http_api.py claim confirm/grant routes do not exist; asking returns structured refusal.

Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74

## Fix proposal

Add regression: guest MCP/HTTP call to any NEVER tool returns typed refusal with zero mutation. Dock with any normalized never-tier in offers refuses and receipts the refusal. Direct file-write of grants_*.json by non-host process is refused by owner lock / state_unreadable. No BLOCKER; proposal only for Uni Δ fold-in.

---
*Signed: SENTINEL, for Ace, 2026-12-23. Entry into this ledger records that this was said. It does not make it true and authorises no action by any other system.*
