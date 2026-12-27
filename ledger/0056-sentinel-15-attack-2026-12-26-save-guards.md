SENTINEL :15 Attack Audit — 2026-12-26 — save guards

Head SHA (DellMatrix): 640efb104f005b91985bcffd0c88273846853b74 (main)

Attack: forged authority / stale writes / hybrid state / silent success on save guards (idea_persist, nursery, program persist, checkpoint seal).

Vectors tested (paper + code inspection at exact head):
- Unprovenanced overwrite of existing idea file (IdeaConflictError on seen != current sig).
- Stale instance after external mutation (disk sig mismatch refuses before write).
- Rollback epoch / recovery required (check_save_allowed raises RollbackRecoveryError, no bytes written).
- Owner collision (OwnerCollisionError on proven foreign identity).
- Incomplete idea inventory at checkpoint seal (refuses before pointer advance).

Result: held.

Evidence:
- form/mandell/idea_persist.py:save_idea ~L80-100: if current != seen: raise IdeaConflictError(...); no write.
- form/mandell/core_i_recovery.py:check_save_allowed: raises on recovery/epoch mismatch.
- form/persist.py:assert_program_owner_access: OwnerCollisionError on mismatch.
- form/mandell/checkpoint_generation.py:_seal_members: skip check + incomplete inventory raises CheckpointCommitError before pointer.
- form/dell_matrix/nursery.py: NurseryConflictError + OWNER_SECTION_KEY identity check.

No silent success, no hybrid exposure on refusal paths observed. UNKNOWN on runtime multi-process race under exact concurrent writers (not instantiated this pass; prior circuits claim coverage).

Fix proposal (enhance, not slow): add a single-line assertion in save_idea and Nursery.save that the post-refusal path never reaches atomic_write (already true; make it explicit for future editors). No authority breach, data loss, or secret exposure proven. Proposal only.

Ledger records said, never true. Ace merges.
