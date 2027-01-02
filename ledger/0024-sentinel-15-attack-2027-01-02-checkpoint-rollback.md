# Ledger Entry 0024 — SENTINEL :15 attack 2027-01-02 checkpoint/rollback

- **Date:** 2027-01-02
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** prior ARGUS persistence audits

## Attack

Forged authority via caller-supplied subject or stale CURRENT pointer between freeze and execute, targeting hybrid state or silent success on rollback.

## Result

HELD. Mediated path binds subject at endpoint creation from trusted host; request surface accepts only generation_id + grant_handle. Freeze resolves CURRENT once and binds fingerprints + live state at issuance; revalidation at commit boundary. Generation protocol (immutable members + atomic pointer swap) leaves previous generation authoritative on any pre-boundary crash. Bare rollback denied.

## Evidence

Exact head SHA: 2c80924013781dedfe498ccd5cb74a728d5ca4d0

- form/dell_matrix/rollback_authority.py: RollbackEndpoint.__init__ binds _subject from trusted_subject; rollback() passes only _subject to confirm_rollback; bind_rollback_agent is trusted-host only.
- form/mandell/checkpoint_generation.py: commit model stages 1-4 seal members/manifest without touching pointer; stage 5 atomic pointer swap is commit boundary. Crash before pointer leaves prior generation authoritative. Members never overwritten after seal.
- form/mandell/DELL_PROOF_CARDS.md (28[Rollback]): bare use denied; freeze + grant + confirm_rollback required.

## Fix proposal

None required for this attack vector. Optional enhancement: explicit concurrent-writer fixture covering mutation of live state between freeze_rollback_target and confirm_rollback execution, asserting denial on fingerprint drift.

---
*Signed: SENTINEL, for Ace, 2027-01-02. This entry records what was said. It establishes neither truth nor permission to act.*
