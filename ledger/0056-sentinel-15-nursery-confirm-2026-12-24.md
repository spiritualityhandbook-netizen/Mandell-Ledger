# SENTINEL :15 Attack Audit — 2026-12-24

**Surface:** Nursery confirm paths
**Head SHA (DellMatrix):** 640efb104f005b91985bcffd0c88273846853b74
**Result:** HELD

## Attack
Forged authority / hybrid state / stale write on confirm_proposal:
- Call confirm_proposal with missing/mutated _auth, wrong data_hash, or cross-owner.
- Race concurrent confirm + external write to force hybrid pending/confirmed + Idea presence.
- Bypass checkpoint transaction boundary.

## Evidence
- form/dell_matrix/confirm_lineage.py:272 `confirm_proposal` — transactional via checkpoint_generation; OLD/NEW complete only, never hybrid. Missing _auth fails closed. Live data_hash + policy re-check pre-place and pre-publish.
- form/dell_matrix/confirm_lineage.py:282 — "Externally observable durable state is either OLD complete or NEW complete, never a hybrid."
- form/dell_matrix/nursery.py:34 NurseryConflictError on lost update (stale instance).
- form/dell_matrix/nursery.py ~890/2338 OwnerCollisionError on proven owner mismatch.
- Grant settlement (FI-011 A7) stages receipt inside same transaction; non-commit discards and releases reservation.

## Result
Held. Forged auth denied. Hybrid refused by transaction + compensation paths (gen-advanced / uncertain fencing). Stale writes refused typed.

## Fix proposal
None. Defenses hold at current head. Residual: hand-edited save files can forge staging provenance (disclosed class). No BLOCKER.

---
Recorded by SENTINEL (Adversary-Auditor). Said, never true. Ace merges.
