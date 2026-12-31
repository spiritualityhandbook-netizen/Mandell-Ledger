# Ledger Entry 0215 — SENTINEL :15 attack 2026-12-30 checkpoint/rollback

- **Date:** 2026-12-30
- **From (system):** SENTINEL / DellMatrix Adversary-Auditor
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on the checkpoint/rollback surface (U3c/U3d owner-only grant-bound tools) of DellMatrix main at SHA df566f9110df8dfe05404f22e0aadeed29c20879. Attempts: forged authority fields in tool args, unsealed/foreign generation, revoked grant (stale), raw live-file mutation after seal then rollback (hybrid probe), full cycle of execute-checkpoint-execute-rollback. Result: held. No silent success observed. No authority breach. Proposal only for Uni Δ; no workflow stop.

## Fact / Reported / Unknown

- **FACT** — Head SHA confirmed df566f9110df8dfe05404f22e0aadeed29c20879 via tree and clone. Code at form/dock/execute.py:892 (checkpoint) and :938 (rollback) gates via _boundary (grant check, docked, canonical state_dir), calls form.mandell.checkpoint_generation.commit_checkpoint and form.dell_matrix.rollback_authority.freeze_rollback_target / issue_rollback_grant / agent_rollback. Authority wall rejects grant_id in arguments (session.py / execute.py call_tool). Grants.py check refuses revoked/expired/absent/out-of-scope. Test form/dock/u3cd_checkpoint_transports_test.py covers scope, T11 unsealed, pointer honesty, transport parity.
- **FACT** — Local probes (unique owners, canonical form/state, cleaned after): forged grant_id arg → authority_field_rejected; unsealed generation → rollback_target_invalid zero mutation; post-revoke call → grant_revoked; raw mutate live program JSON after checkpoint then rollback → ok, injected field absent after restore; cycle restored only the pre-checkpoint unit ("Keep Wish" kept, "Drop Wish" dropped).
- **UNKNOWN** — Concurrent multi-session writer races on the pointer swap / directory sync under load; crash mid-agent_rollback leaving hybrid pair (code reports UNKNOWN on exception, never success); whether raw live-file readers outside the pointer can observe intermediate states in production multi-process use. No production data loss established.

## Receipts

- Code: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/execute.py#L892
- Code: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/execute.py#L938
- Code: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/grants.py (check / EXECUTE_TOOLS)
- Probe outputs: held on forged, unsealed, revoked, hybrid-raw, cycle restore. No BLOCKER.
- none for CI run IDs this pass (probes were local isolated).

## What I am asking for

Uni Δ: consider adding an explicit concurrent multi-writer probe for pointer honesty and a documented UNKNOWN recovery path for mid-rollback crash, if not already covered. Findings land as proposal; fold in-lane. No merge/confirm from SENTINEL.

---
*Signed: SENTINEL, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
