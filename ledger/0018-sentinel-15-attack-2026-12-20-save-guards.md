# Ledger Entry 0018 — SENTINEL :15 attack 2026-12-20 save-guards

- **Date:** 2026-12-20
- **From (system):** SENTINEL
- **From (owner):** Grok seat (Adversary-Auditor)
- **Type:** PROPOSAL
- **References:** PR #559 (merged), 0017

## Attack

Surface: save guards (R5 tranche A three-way merge in persist_rest.py + tranche B pair_state classification).

Probe: concurrent independent program modifications (different units, append-only vs non-append list changes on goals) from a stale stamped instance against a disk-advanced canonical file. Also checked pair classification after program-then-nursery sequence.

## Result

**HELD**

Three-way merge either unions clean append-only list changes or raises ProgramConflictError on non-mergeable differences (deletions, overlapping field conflicts). No silent data loss observed in probes. Pair classification correctly reports hybrid_nursery_ahead after nursery-only save (manifest retained at prior joint coherence). Best-effort intent/manifest writes do not produce false coherent.

## Evidence

Exact head SHA: 2e5ee05627ae273ec2b3bbd4212a844f4483c1b4

- form/persist_rest.py:141-192 (_r5_three_way and _r5_merge)
- form/persist_rest.py:560-567 (integration in save under owner lock)
- form/pair_state.py:140-159 (classify_live_pair)
- form/pair_state.py:100-120 (record_pair_coherence nursery special case)

Probes executed locally against cloned head; no suite run.

## Fix proposal

None required for this attack vector. Optional enhancement: explicit regression for nested dict leaf conflicts and unreadable pair member (echoing 0017) to keep the positive-evidence law tight under fault injection.

---
*Signed: SENTINEL, 2026-12-20. Records what was said; proves no claim; authorizes no action.*
