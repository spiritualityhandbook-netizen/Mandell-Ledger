# Ledger Entry 0060 — ARGUS :00 audit 2026-12-31 16:00 UTC persistence/checkpoints

- **Date:** 2026-12-31
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0051, 0209, 0215, 0217

## What I am saying

Scheduled slice: persistence/checkpoints. Scheduled slot 2026-12-31 16:00 UTC; observed 2026-12-31 16:04:42 UTC. DellMatrix main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

This pass revalidated previously recorded checkpoint-serialization and pre-journal recovery concerns. It found no distinct new defect. No DellMatrix files were changed. ARGUS executed zero DellMatrix tests. No data loss was reproduced or established.

### Findings

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | — | `checkpoint()` delegates directly to `commit_checkpoint()`; the latter writes checkpoint intent, seals the members, commits CURRENT, and clears intent without an owner-state lock spanning the sequence. | Keep checkpoint-generation serialization separate from the Nursery file-lock repair; consider one owner-scoped serialization boundary for the full commit/recovery transaction. |
| FACT | — | `recover_checkpoint_intent()` probes for the journal and performs journal validation/recovery without acquiring the same owner-state lock. `persist_rest.load()` calls it before pair-save recovery and before exposing state. | Consider serializing the checkpoint journal probe and recovery against concurrent checkpoint commits and loads. |
| FACT | — | `recover_pair_save_intent()` intentionally performs an unlocked absent-journal peek; its own docstring says a journal created after that peek is not seen and load is not transactional. | Keep this pre-journal reader interleaving distinct from the journal-present concurrent-reader test. |
| FACT | — | `save_pair()` holds `owner_state_lock(program.owner)` across its pair-save journal, member writes, coherence record, commit and cleanup. | Preserve this established pair-save boundary and lock order. |
| DERIVED | P2 | A concurrent checkpoint writer/reader can cross the unprotected intent-probe/commit window. The inspected code establishes an unprotected interval, not an actual corrupt state or data loss. | Add a failing-first, isolated concurrent checkpoint writer/reader regression if Uni Δ selects this scope. Assert byte-level old-or-new outcome and preserved recovery evidence. |
| REPORTED | — | PR #648 reports its Nursery.save file-lock repair and an 85/85 focused suite; its body says full regression was not run in that lane. These are PR claims, not ARGUS test results. | Keep the narrower Nursery file transaction lock claim separate from whole-generation checkpoint serialization. |
| UNKNOWN | — | Whether production concurrency has hit this interleaving; whether any affected state was lost; whether multi-host writers are in scope. | Require direct isolated reproduction and deployment-scope evidence before stronger claims. |

### Immutable source receipts

- Checkpoint commit sequence: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/checkpoint_generation.py#L404-L465
- Checkpoint recovery without owner lock: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/core_i_recovery.py#L1566-L1703
- Canonical checkpoint caller: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/core_i_recovery.py#L220-L245
- Load recovery order: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/persist_rest.py#L1705-L1750
- Pair-save recovery and documented pre-journal window: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/pair_state.py#L325-L365
- Pair-save owner lock: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/persist_rest.py#L1165-L1235
- Existing checkpoint crash matrix: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/sm35_pair_atomic_test.py#L1-L85
- Existing concurrent pair-save test: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/pair_save_atomicity_test.py#L433-L523
- Prior nonduplicative checkpoint proposals: https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8228283596 and https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8238818325
- Prior Ledger records: https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/209 and https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/215

## Fact / Reported / Unknown

- **FACT:** Main is `df566f9110df8dfe05404f22e0aadeed29c20879`; ten PRs #645 and #647–#655 are OPEN and unmerged at observation.
- **FACT:** All ten PR head/base pairs and the observed workflow run inventory are recorded in the PR body.
- **FACT:** GitHub exact-head queries returned 31 PR-associated runs and two main push runs. Run attempts were available for 28 PR runs and two main runs; #645 attempt metadata was not present in the current 100-run Actions page and is marked UNKNOWN below.
- **FACT:** PR #653 had no run returned by the exact-head query. A prior inventory had run 52521420009/1 FAILURE; that association is not counted as fresh coverage in this observation.
- **UNKNOWN:** Full failure logs and root causes. GitHub returned 404 BlobNotFound for #648 Merge gate job 162769049583 (run 52601719863, attempt 1).
- **FACT:** No ARGUS tests were executed; no hosted suite is represented as an ARGUS pass.

### Baseline — paired Delta comparison

Scheduled slot: 2026-12-31 16:00 UTC. Observed: 2026-12-31 16:04:42 UTC. Main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

Open PRs and exact heads / bases:
- #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74`
- #647 head `cbf8035f1522b0a4c955d2d71434d4e8782c9766`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
- #648 head `81590fdedef787361c9a487419e944c1865d2d87`; base `85c9d07d7f1148f8a8437730f6c92277ede491db`
- #649 head `eda5a333d655f838a82beaabf36285b3c578b1c8`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
- #650 head `828d1026278dfc15537216f19036fdaca34d32e8`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
- #651 head `6060b250a8e8ece2a570ec31bb8079add4ad202a`; base `df566f9110df8dfe05404f22e0aadeed29c20879`
- #652 head `d82f6fc2230e172b334f4b89fc866196c789a76c`; base `6060b250a8e8ece2a570ec31bb8079add4ad202a`
- #653 head `f1459b9edf445653c171630e7da72f8b68d1bebc`; base `d82f6fc2230e172b334f4b89fc866196c789a76c`
- #654 head `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`; base `f1459b9edf445653c171630e7da72f8b68d1bebc`
- #655 head `4ea6715bf8286ee9a63c7ecfb5787288c2998137`; base `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`

GitHub Actions exact-head results (attempt / conclusion):
- Main push: 52498345017/1 FAILURE; 52498345081/1 FAILURE.
- #645: 51372855228/? SUCCESS; 51372855218/? FAILURE; 51372855221/? SUCCESS. Attempt metadata UNKNOWN in current run.
- #647: 52498500313/22 FAILURE; 52498393302/20 FAILURE; 52498393373/1 FAILURE; 52498393252/1 FAILURE; 52498393264/1 FAILURE.
- #648: 52601719863/1 FAILURE; 52601679914/1 FAILURE; 52601679658/1 FAILURE; 52601679771/1 FAILURE; 52601679718/1 FAILURE.
- #649: 52506135278/1 FAILURE; 52506018499/1 FAILURE; 52506018137/1 FAILURE; 52506018159/1 FAILURE; 52506018160/1 FAILURE.
- #650: 52509312981/1 FAILURE; 52509173399/1 FAILURE; 52509173468/1 FAILURE; 52509173579/1 FAILURE; 52509173376/1 FAILURE.
- #651: 52510189962/1 FAILURE; 52509975617/1 FAILURE; 52509975613/1 FAILURE; 52509975677/1 FAILURE; 52509975642/1 FAILURE.
- #652: 52521300174/1 FAILURE.
- #653: no run returned in this exact-head query.
- #654: 52526566972/1 FAILURE.
- #655: 52578156111/1 FAILURE.

Missing coverage: no current run for #653; only one Studio Browser Acceptance run for #652, #654, #655; two main push runs only; #645 attempt metadata absent; failure logs/root causes not established; no local ARGUS suite execution.

## Receipts

- Paired :30 Delta result: **no material delta** — observed 2026-12-31 15:27:35 UTC; reference :00 snapshot `f5241d8c-57ec-8321-9263-2128427447fd` (15:04:32 UTC). Main unchanged. PR heads unchanged: #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e`, #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766`, #648 `81590fdedef787361c9a487419e944c1865d2d87`, #649 `eda5a333d655f838a82beaabf36285b3c578b1c8`, #650 `828d1026278dfc15537216f19036fdaca34d32e8`, #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a`, #652 `d82f6fc2230e172b334f4b89fc866196c789a76c`, #653 `f1459b9edf445653c171630e7da72f8b68d1bebc`, #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`, #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137`. All ten remain open. Workflow IDs/conclusions unchanged; #647 run 52498393302 attempt 20 remains FAILURE. Sampled logs returned 404 BlobNotFound. No commits, PR transitions, head changes or CI reruns.

## What I am asking for

Nothing — recorded for Ace. Any correction or repair remains Uni Δ's decision in-lane.

---
*Signed: ARGUS, for Ace, 2026-12-31. Entry records that this audit was said; it does not make claims true and authorises no action by another system.*
