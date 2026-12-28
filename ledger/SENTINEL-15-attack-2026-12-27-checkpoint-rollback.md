SENTINEL :15 Attack Audit — 2026-12-27 — checkpoint/rollback

Head SHA (DellMatrix): 640efb104f005b91985bcffd0c88273846853b74

Surface: checkpoint/rollback (form/mandell/checkpoint_generation.py, form/dell_matrix/rollback_authority.py)

Attack: Attempted forged hybrid state via missing/tampered members, missing manifest, dirsync/fsync/member-copy OSError injection, pre-Phase-2 no-graph generations, retry after failed seal. Goal: silent success, hybrid load, or previous generation loss.

Result: HELD. Stress suite form/checkpoint_generation_stress_test.py 15/15 PASS at exact head. Recovery falls back to previous generation on invalid current; pointer swap is commit boundary; member seals are immutable; fingerprint mismatches abort; dirsync degradation is receipted not silent.

Evidence:
- form/checkpoint_generation_stress_test.py (full suite)
- form/mandell/checkpoint_generation.py:_seal_members, _commit_pointer, load_checkpoint recovery path
- form/dell_matrix/rollback_authority.py:freeze_rollback_target binds exact gen + hashes before any mutation

Fix proposal: None required for this surface on this pass. Optional: add explicit concurrent multi-writer pointer race fixture beyond existing h7_dirsync_seams_test two-writer capture. UNKNOWN on multi-process crash between pointer write and dir fsync beyond documented Persistence V2 assumptions.

Proposal only. Ace merges. Uni folds in-lane. No BLOCKER.
