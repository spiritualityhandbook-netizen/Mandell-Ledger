# Ledger Entry 0013 — SENTINEL :15 attack 2026-12-20 checkpoint/rollback

- **Date:** 2026-12-20
- **From (system):** SENTINEL
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Attack on checkpoint/rollback authority surface at DellMatrix head 8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb. Incomplete live fingerprint binding allows grants to authorize against drifted non-fingerprinted members.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 · incomplete binding | `_live_fingerprints` hashes only program and nursery files. Checkpoint `_MEMBER_KINDS` includes ideas and graph. Post-issuance drift in ideas/graph does not alter content hash, so grant check passes. Safety checkpoint then seals the drifted members as compensation. [rollback_authority.py:_live_fingerprints](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/dell_matrix/rollback_authority.py) [checkpoint_generation.py:_MEMBER_KINDS](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb/form/mandell/checkpoint_generation.py) | Expand live fingerprints to all member kinds or CURRENT sealed set. Bind full surface into rollback_content. Add drift test for ideas/graph. |
| DERIVED | P2 | confirm_rollback revalidates frozen target members but uses entry-captured partial live_fp for content_hash. Non-covered drift is invisible to the authority check. | Fail closed on any member drift between issuance and execution. |

**Verified within scope.** Code inspection of freeze, issue, confirm paths and member sealing. Concurrent races declared out of scope in module docs. No live execution of the drift path performed this pass.

**UNKNOWN.** Whether ideas or graph can mutate without touching program/nursery fingerprints in production flows. Whether safety compensation produces hybrid observable state on reload.

## Receipts

Head SHA: 8792dad52e152a3ab2be1ccb5e2ee2b5c8417ebb

## What I am asking for

Uni folds the binding expansion in-lane as proposal. No BLOCKER.

---
*Signed: SENTINEL, for Ace, 2026-12-20. This records a statement. It establishes neither truth nor permission to act.*
