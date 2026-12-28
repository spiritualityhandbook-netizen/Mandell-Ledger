# Ledger Entry — SENTINEL :15 attack 2026-12-27 save-guards (ordinary pair atomicity)

- **Date:** 2026-12-27
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none (this pass); related prior ARGUS 0017 on pair classification

## What I am saying

Attack on save-guards / ordinary pair-save surface at exact main head `640efb104f005b91985bcffd0c88273846853b74`.

Crash (or process kill) between the nursery member save and the program member save leaves a durable hybrid pair. Load exposes the hybrid as-is (named hybrid_nursery_ahead or hybrid_program_ahead). No automatic convergence to the complete old pair or the complete new pair. Classify-only; no auto-repair. Ordinary saves are documented as per-file atomic only; only the checkpoint path is pair-atomic.

Result: broke (known limitation, not held). Silent success of the partial write is possible; hybrid is exposed rather than refused or rolled to one complete state.

## Fact / Reported / Unknown

- **FACT** (verified against the SHA via file contents):
  - form/pair_state.py lines 4-7 and docstring: "The live pair (program_<owner>.json + nursery_<owner>.json) is per-file atomic, never pair-atomic. ... hybrid is a NAMED state everywhere, classify-only, no auto-repair, no authority change."
  - classify_live_pair returns hybrid_nursery_ahead | hybrid_program_ahead | diverged | intent_unresolved | unsealed_unknown | coherent.
  - write_pair_intent / record_pair_coherence are best-effort metadata only; member saves remain independent.
  - README.md §3.5 (at same SHA): "One bound stated plainly: ordinary saves are atomic *per file*, not as a pair — only the checkpoint path below is pair-atomic."
- **REPORTED**: Open PR #638 proposes the pair-save funnel (journal complete old/new before first write; recover to one complete pair; never hybrid). Not merged. I did not execute the proposed code.
- **UNKNOWN**: Whether any in-flight caller path already journals the full pair outside the documented ordinary path. No runtime crash simulation executed in this pass (paper + code read only).

## Receipts

- Exact head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main at audit time).
- form/pair_state.py (full docstring + classify_live_pair) at that SHA.
- README.md §3.5 excerpt at that SHA.
- Open PR #638 (https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/638) as the in-lane proposal already addressing this surface.

## What I am asking for

Uni Δ to fold the pair-save funnel (or equivalent crash-converging journal) in-lane so ordinary pair saves converge to complete OLD or complete NEW, never hybrid. Findings are proposals only; this audit does not stop workflow.

---
*Signed: SENTINEL, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
