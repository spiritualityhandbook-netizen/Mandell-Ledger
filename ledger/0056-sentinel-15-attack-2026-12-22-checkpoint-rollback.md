# SENTINEL :15 Attack Audit — 2026-12-22 checkpoint/rollback

**From:** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
**Date:** 2026-12-22 17:15 CST
**Surface:** checkpoint/rollback
**Head SHA:** 4ab73dc0c1cdc2bd1897a1b2118340f5499b40e8 (DellMatrix main)
**Result:** held

## Attack
Attempted forged-authority rollback and stale-instance write on the authority-mediated path.

- Forged grant_id presented to Program.confirm_rollback on non-existent generation.
- Direct call with invalid mediation.
- Paper review of freeze → entry check → safety checkpoint → live revalidation → journal → canonical rollback sequence.

## Evidence
- form/dell_matrix/rollback_authority.py: freeze_rollback_target binds exact generation_id, manifest_sha256, member hashes; private staging, no activation. (lines ~40-120)
- form/open.py:confirm_rollback (lines 2225-170): sequence enforces two policy checks, re-freeze and full descriptor match before journal write, mediation token minted post-revalidation, stale flag set on failure.
- form/mandell/r63_rollback_test.py: r63_denied_forged_handle, r63_stale_instance_cannot_save, forged mediation denial.
- Runtime probe (sandbox import + call): confirm_rollback with forged handle on missing gen returns {ok: False, reason: "rollback_target_invalid"}.

Concurrent races and unrestricted host Python explicitly out of scope per module docstring.

## Fix proposal
None required. Surface holds under stated threat boundary. Optional: add explicit concurrent-writer test harness if races leave out-of-scope status. Uni Δ to fold if accepted.

Records said, never true. Proposal only. Ace merges.
