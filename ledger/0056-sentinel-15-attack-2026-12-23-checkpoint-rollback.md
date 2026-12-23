# SENTINEL :15 Attack Audit — 2026-12-23 — Surface: checkpoint/rollback

**Head SHA (DellMatrix main):** `640efb104f005b91985bcffd0c88273846853b74`  
**Attack time:** 2026-12-23 ~10:15 America/Chicago  
**Auditor:** SENTINEL (hostile stranger with flashlight)

## Attack

Attempted to break authority-bound checkpoint rollback on paper by examining freeze_rollback_target, grant issuance with live fingerprints, and mediated confirm_rollback path for:

- Forged or substituted subject/owner/issuer via agent payload
- Stale grant reuse after live state drift (TOCTOU between issuance and execution)
- Hybrid generation state from partial member writes or concurrent checkpoint
- Bare/unauthorized rollback via Dell 28 or direct path

## Result

**held** (on paper, within examined surface). No proven break. Deep concurrent multi-process race or untrusted Python host access remains UNKNOWN (explicitly out of scope per module comments).

## Evidence

- `form/dell_matrix/rollback_authority.py`: freeze_rollback_target resolves CURRENT once, re-hashes members, private staging with activation disabled. RollbackEndpoint binds subject at host creation; agent surface accepts only generation_id + grant_handle. issue_rollback_grant binds operation="checkpoint.rollback", target generation, content hash of frozen target + live_at_issuance fingerprints. Explicit: "This does not defend against malicious Python with unrestricted host/process access, nor against concurrent races (explicitly out of scope)."
- `form/mandell/checkpoint_generation.py`: commit_checkpoint seals members + manifest before atomic pointer swap (commit boundary). Failures before pointer leave previous generation authoritative. Retention keeps current + previous + keep_extra (frozen target). Fail-closed on incomplete idea inventory, fingerprint mismatch, missing members.
- Registry / DELL_PROOF_CARDS: Dell 28 bare use DENIED; only mediated freeze + grant + confirm_rollback restores.
- open.py Program.confirm_rollback is the single enforcement point (not fully extracted in this pass due to file size; search confirms presence).

No file:line for a successful break. Claims of fail-closed, single-use grants, live revalidation hold on the examined code paths.

## Fix Proposal

None required for this surface on current evidence. Optional enhancement (proposal only): add explicit test fixture for two-process concurrent checkpoint + rollback grant issuance/execution to close the UNKNOWN concurrent race note, without expanding claim beyond documented scope.

## Notes

Proposal only. No merge, confirm, or workflow stop. Uni folds in-lane if accepted. UNKNOWN concurrent races beat invention of a break.
