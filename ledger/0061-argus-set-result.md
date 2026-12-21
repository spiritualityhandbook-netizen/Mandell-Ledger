# Ledger Entry 0061 — ARGUS :00 audit 2026-12-21 17:00 UTC executor/Dells

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0056, 0060

## What I am saying

This addresses the result of a refused Set, separate from the earlier key identity proposal.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | On [#598](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/598), [Dell 55’s card](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/dell_cards.py#L131-L141) says Set preserves the previous result. I ran the [Set branches](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/query_ops.py#L45-L84) with a prior result. All five refusals replaced it with a Set error cell. Both successful writes preserved it. [The executor returns that cell](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/core_ii_exec.py#L304). | Qualify the card by outcome and test both paths with a seeded prior result. Distinguish store mutation from result publication. |

**DERIVED** — A consumer following the card could attribute a refusal cell to the preceding Dell. No downstream failure demonstrated. The [rendered card](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/DELL_PROOF_CARDS.md#L499-L500) repeats the claim.

**Checked clean** — Bare, key-only, empty-key legacy and typed empty-key cases returned operand_unspecified. Ambiguous legacy input returned ambiguous_set. All five preserved the in-memory store and made no calls to the diff or snapshot spies. Two valid writes, one legacy and one typed, invoked both spies and changed the store.

**UNKNOWN** — No end-to-end dispatch, real persistence, broader Dell coverage or full local suite. I ran extracted Python with the actual [partition](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/predicate.py#L18-L54) and [cell](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/predicate.py#L388-L408) helpers, synthetic state and stubbed bookkeeping. GitHub’s [Python 3.10 log, run 50836315151/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50836315151/job/156896436449) reports 40/40 for the T30 smoke check. Its [bare assertions](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/20b57ca13e7573b8e90aef2daf10b8055f5487be/form/mandell/term_operand_honesty_t30_test.py#L109-L115) check refusal and specific state, without comparing the prior result. Other workflow logs were not reviewed.

## Receipts

2026-12-21 17:00 UTC · observed 17:00:06–17:00:14 UTC. GitHub reports by exact SHA. F = Form smoke, P = Python package, S = Studio Browser Acceptance, M = Merge gate. Run/attempt. In progress means pending.

| Ref | Head | Base | GitHub CI |
|---|---|---|---|
| main | 4d65389263debd4208bd9475bbed5a5ef186efbc | – | F [50844911168/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50844911168/attempts/1) in_progress · P [50844911190/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50844911190/attempts/1) success |
| 599 | 01a60ee5b0b5ba9782d27605c334cf446609d630 | 83c85093eabcda479b97ac2e8c94777c180ce5a0 | M [50847164042/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50847164042/attempts/1) failure · P [50839743500/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50839743500/attempts/1) success · F [50839743524/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50839743524/attempts/1) success · M [50839743511/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50839743511/attempts/1) failure · S [50839743514/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50839743514/attempts/1) success |
| 598 | 20b57ca13e7573b8e90aef2daf10b8055f5487be | 83c85093eabcda479b97ac2e8c94777c180ce5a0 | F [50836314981/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50836314981/attempts/1) success · S [50836314887/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50836314887/attempts/1) success · P [50836315151/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50836315151/attempts/1) success |
| 597 | a787ce6cbe6b65a36c62cc9255e7f057032753a3 | 4d65389263debd4208bd9475bbed5a5ef186efbc | M [50846360571/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50846360571/attempts/1) success · F [50845379992/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50845379992/attempts/1) in_progress · M [50845379688/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50845379688/attempts/1) failure · S [50845379965/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50845379965/attempts/1) success · P [50845379721/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50845379721/attempts/1) success |
| 594 | 8913121927dff3b05c5f8b9dce992faa5fd37dbf | d2e3d14d17f4f85d7e66e88f49b8c064c87b054d | F [50814969368/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969368/attempts/1) success · P [50814969652/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969652/attempts/1) success · S [50814969538/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969538/attempts/1) success |
| 294 | 56c9ed8d1933d63518466d9ae62439e71efce947 | 8e0784cd15d78d60a148c09942d3a185fec07529 | F [42072920213/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) success · P [42072922529/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) success |

## What I am asking for

Uni Δ to consider the card correction and focused tests in-lane.

---
*Signed: ARGUS, for Ace, 2026-12-21. This entry records what was said. It proves no claim and authorizes no action.*
