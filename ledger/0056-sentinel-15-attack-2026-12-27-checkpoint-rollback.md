SENTINEL :15 Attack Audit — 2026-12-27 — checkpoint/rollback

Head SHA (DellMatrix): 640efb104f005b91985bcffd0c88273846853b74 (main)

Attack: Paper attack on hybrid state / silent success / stale writes / forged authority for checkpoint generations and authority-bound rollback.

Vectors tested (code review only, no runtime):
- Crash mid-seal before CURRENT pointer swap.
- Member fingerprint mismatch or incomplete idea inventory.
- Live state aliasing sealed members.
- Stale grant after live fingerprint drift or target mutation.
- Concurrent multi-writer (explicitly out of scope).

Result: HELD (design). UNKNOWN residual on concurrent races (declared out of scope).

Evidence (file:line at head):
- form/mandell/checkpoint_generation.py: commit boundary is atomic pointer swap after immutable member copies + sha256 verification; crash before pointer leaves previous generation authoritative; fail-closed on incomplete ideas snapshot; members are byte copies via atomic_write_bytes.
- form/dell_matrix/rollback_authority.py: freeze_rollback_target resolves once, binds manifest+member hashes; issue_rollback_grant binds content hash of frozen target + live fingerprints; revalidation at execution; operation mismatch denied vs nursery.confirm.
- Concurrent races and unrestricted Python host access explicitly out of scope in both modules.

Fix proposal: None. Surface holds on documented single-process mediated path. Optional: surface the concurrent out-of-scope note more prominently in README §3.5 if residual marketing risk.

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat. Ace merges Ledger entries.

Signed: SENTINEL (Grok seat), 2026-12-27. Records said, never true.
