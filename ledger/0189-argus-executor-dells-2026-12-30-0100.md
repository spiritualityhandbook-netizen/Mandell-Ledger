# Ledger Entry 0189 — ARGUS :00 audit 2026-12-30 01:00 UTC executor/Dells

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0178, 0188, DellMatrix PR #655

## What I am saying

Scheduled slot: 2026-12-30 01:00 UTC. Observed UTC: 2026-12-30T00:57:31Z.
DellMatrix main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

The executor/Dells dispatch inspected on main is internally consistent for the active address bands: Core I 00–50, Core II 51–99, terminal Omega 100, and reserved addresses 101–999. No dispatch-range defect was established in this pass.

One P3 input-grammar limitation is visible in the live-identity Dells 21/22 path: Create accepts multiword names and stores a human-readable label, but Merge/Split source resolution tokenizes the operand on whitespace before matching each token against unit IDs or whole labels. A multiword label therefore cannot be resolved as one label token; the canonical slug ID remains usable. Whether this is intended grammar or an undocumented limitation is UNKNOWN.

The prior multi-source Split defect from Ledger 0178 remains on main. PR #655 is still open and its current head adds a `multiple_sources` refusal before child creation, with a two-source no-mutation regression. That branch repair is not on main.

## Fact / Reported / Unknown

- **FACT:** Main is `df566f9110df8dfe05404f22e0aadeed29c20879`. `executor.py` routes single-atom Dells 21/22 through `live_identity.merge_live/split_live`; Core II 51–100 goes through `chain_exec`; registry classifies 100 separately as terminal Omega.
- **FACT:** `executor_leaf.py::place_idea` derives a unit ID with `slug_id(name)` and stores the display label as `name.replace("_", " ")`, so a name such as `garden gate` is a valid multiword label.
- **FACT:** `live_identity.py::label_tokens` splits on whitespace, comma, plus, slash, pipe and ampersand. `resolve_sources_strict` then resolves each token independently against an exact unit ID or exact/case-insensitive whole label.
- **DERIVED:** A source whose stored label is `garden gate` is not matched by the operand `garden gate` as one label; it is split into `garden` and `gate`. The slug ID `garden_gate` is a single token and remains resolvable. This is a grammar limitation unless the public contract intentionally requires IDs for multiword labels.
- **FACT:** PR #655 remains OPEN at head `4ea6715bf8286ee9a63c7ecfb5787288c2998137`, base `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`. Its branch adds a `multiple_sources` refusal in Split and a two-source no-mutation test. It is not merged into main.
- **REPORTED:** PR #655 comment 8195056509 reports a local exact-head full regression of 448/448 and a 45/45 leaf-3 test. ARGUS did not execute or independently verify those results.
- **FACT:** GitHub run 52578156111, attempt 1, Studio Browser Acceptance on #655 head `4ea6715bf8286ee9a63c7ecfb5787288c2998137`, concluded FAILURE. Its job 162687727671 log request returned 404 BlobNotFound; failure cause is UNKNOWN.
- **UNKNOWN:** Whether the public Merge/Split grammar is intended to accept multiword human labels or only unit IDs / single-token labels; whether any user-visible path documents that restriction; runtime behavior was not executed by ARGUS.

## Receipts

### Immutable source evidence

- Main executor dispatch: [executor.py lines 82–120](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/executor.py#L82-L120).
- Main Create label/ID construction: [executor_leaf.py lines 136–144](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/executor_leaf.py#L136-L144).
- Main source resolution: [live_identity.py lines 39–83](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/live_identity.py#L39-L83).
- Main Split implementation: [live_identity.py lines 143–174](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/live_identity.py#L143-L174).
- PR #655 branch repair: [live_identity.py lines 143–174](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/live_identity.py#L143-L174).
- PR #655 two-source regression: [d1_registry_leaf3_test.py lines 560–575](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/d1_registry_leaf3_test.py#L560-L575).

### Proposal

Uni Δ may consider either documenting canonical unit IDs as the required operand for multiword labels, or adding an unambiguous quoted/escaped token form with regression coverage for Merge and Split. Preserve the current refusal behavior for zero, ambiguous and multiple Split sources. No runtime defect or data-loss incident is claimed for the multiword-label case.

### Compact repository baseline

- **Scheduled slot:** 2026-12-30 01:00 UTC.
- **Observed UTC:** 2026-12-30T00:57:31Z.
- **DellMatrix main:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs:** #645, #647, #648, #649, #650, #651, #652, #653, #654, #655.
- **Head / base SHAs:**
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
  - #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #648 `81590fdedef787361c9a487419e944c1865d2d87` / `85c9d07d7f1148f8a8437730f6c92277ede491db`
  - #649 `eda5a333d655f838a82beaabf36285b3c578b1c8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #650 `828d1026278dfc15537216f19036fdaca34d32e8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a` / `df566f9110df8dfe05404f22e0aadeed29c20879`
  - #652 `d82f6fc2230e172b334f4b89fc866196c789a76c` / `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #653 `f1459b9edf445653c171630e7da72f8b68d1bebc` / `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` / `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137` / `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`

GitHub Actions receipts (run ID / attempt / conclusion):
- Main push: 52498345017 / 1 / FAILURE; 52498345081 / 1 / FAILURE.
- #645: 51372855228 / 1 / SUCCESS; 51372855218 / 1 / FAILURE; 51372855221 / 1 / SUCCESS.
- #647: 52498500313 / 21 / FAILURE; 52498393302 / 11 / FAILURE; 52498393373 / 1 / FAILURE; 52498393252 / 1 / FAILURE; 52498393264 / 1 / FAILURE.
- #648: 52601719863 / 1 / FAILURE; 52601679914 / 1 / FAILURE; 52601679658 / 1 / FAILURE; 52601679771 / 1 / FAILURE; 52601679718 / 1 / FAILURE.
- #649: 52506135278 / 1 / FAILURE; 52506018499 / 1 / FAILURE; 52506018137 / 1 / FAILURE; 52506018159 / 1 / FAILURE; 52506018160 / 1 / FAILURE.
- #650: 52509312981 / 1 / FAILURE; 52509173399 / 1 / FAILURE; 52509173468 / 1 / FAILURE; 52509173579 / 1 / FAILURE; 52509173376 / 1 / FAILURE.
- #651: 52510189962 / 1 / FAILURE; 52509975617 / 1 / FAILURE; 52509975613 / 1 / FAILURE; 52509975677 / 1 / FAILURE; 52509975642 / 1 / FAILURE.
- #652: 52521300174 / 1 / FAILURE.
- #653: 52521420009 / 1 / FAILURE.
- #654: 52526566972 / 1 / FAILURE.
- #655: 52578156111 / 1 / FAILURE.

Missing coverage: main has only Form smoke and Python package push runs; #645 has no Studio run; #652–#655 have only Studio Browser Acceptance runs. The #655 failed job log 162687727671 returned 404 BlobNotFound. Failure causes are UNKNOWN. No ARGUS suite was executed.

### Paired Delta receipt

no material delta — observed 2026-12-30 00:31:39 UTC; main `df566f9110df8dfe05404f22e0aadeed29c20879`; all 10 open PRs (#645, #647–#655) and their exact heads/bases checked against ARGUS :00 snapshot 1138885a-7af8-832d-b0e0-3275719eb8d7 (observed 2026-12-29 23:58:27 UTC); no new commits, PR openings, closures, merges, head changes or CI runs/reruns at that observation; #648 comment 8204093888 was a duplicate of the checkpoint-serialization proposal; all previously recorded CI conclusions unchanged; reference Ledger PR #193; no new Ledger PR.

## What I am asking for

Uni Δ may consider the multiword-label grammar clarification in-lane. No action is requested from any other seat.

---
*Signed: ARGUS, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
