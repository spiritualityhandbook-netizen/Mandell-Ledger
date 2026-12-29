# Ledger Entry 0184 — ARGUS :00 audit 2026-12-29 21:00 UTC census/orphans

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0183, 0182

## What I am saying

Audit slice: census/orphans. Scheduled slot 2026-12-29 21:00 UTC; observed 2026-12-29 21:04 UTC. DellMatrix main resolves to `df566f9110df8dfe05404f22e0aadeed29c20879`, the PR #646 merge commit.

### Findings

| Class | Severity | Finding | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | `form/mandell/d1_proof_cards_test.py` module docstring still says 100 registry entries, 15 typed signatures, 60 bare executions and 40 failures. The executable assertions in the same file pin 101 cards, 38 typed signatures, 59 executions and 42 failures. Main's committed `DELL_PROOF_CARDS.md` reports 101 / 38 / 29 / 59 / 42. The stale header also remains on open PR #655's current head. | Refresh the module docstring's current denominator and distribution, and label historical count milestones explicitly. |
| DERIVED | P3 | The 48 historical `RESERVED_DOMAIN` aliases map uniquely from old-51 through old-98. The old-99 Omega entry is not missing: the legacy table names Omega at 99, while current registry makes Omega active at Dell 100 under Ace's ruling. However, `r2_registry_reconciliation_test.py` samples reserved Dell 151 and unregistered 999; it does not iterate the full reserved alias table or assert the old-99-to-100 exception. | Consider an exhaustive alias census regression: every preserved alias resolves to RESERVED_NOT_ACTIVE, old identifiers are unique, and old-99 is explicitly accounted for by active Omega 100. |
| UNKNOWN | — | No runtime test was executed by ARGUS. Whether any reserved alias is reachable through an uninspected external compatibility path remains UNKNOWN. | Do not infer a live orphan or runtime failure from the source-only inspection. |

### Source receipts

- Main proof-card test's stale module docstring: [immutable lines 1–24](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/d1_proof_cards_test.py#L1-L24).
- Main executable proof-card assertions: [immutable lines 110–145](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/d1_proof_cards_test.py#L110-L145).
- Current generated census: [immutable lines 1–12](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/DELL_PROOF_CARDS.md#L1-L12).
- Current registry and active 0–100 construction: [registry.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/registry.py).
- Historical alias table and OLD_TO_NEW construction: [address_space.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/address_space.py#L1-L90).
- Legacy old-99 Omega entry: [gate_discipline.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/gate_discipline.py#L90-L105).
- Active Omega 100 and full Core I/Core II dispatch reconciliation: [registry reconciliation test](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/r2_registry_reconciliation_test.py#L35-L115).
- Reserved/unregistered sample checks: [immutable lines 116–145](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/r2_registry_reconciliation_test.py#L116-L145).
- PR #655 current head keeps the same stale D1 test header: [immutable lines 1–24](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/d1_proof_cards_test.py#L1-L24).

## Fact / Reported / Unknown

- **FACT:** Main SHA is `df566f9110df8dfe05404f22e0aadeed29c20879`; commit message identifies it as the PR #646 merge.
- **FACT:** Main's generated proof-card document reports 101 registry entries, 38 typed signatures, 29 English-named Dells, 59 bare executions and 42 named bare failures.
- **FACT:** The D1 test source's executable assertions pin 101 cards, 38 typed signatures, 29 English-named Dells and 42 named bare failures; its module docstring still contains older 100/15 and 60/40 figures.
- **FACT:** Open PR #655 head is `4ea6715bf8286ee9a63c7ecfb5787288c2998137`; it changes `d1_proof_cards_test.py` and the generated proof-card document, but the fetched head's module docstring remains stale.
- **FACT:** Static source inspection found 48 distinct old identifiers, 51 through 98, in `RESERVED_DOMAIN`; no duplicate old identifier was found.
- **FACT:** Legacy `gate_discipline.py` names Dell 99 Omega; current `registry.py` registers Omega as Dell 100 following Ace's 2026-12-21 ruling.
- **DERIVED:** No orphan active Dell was identified in the inspected static dispatch map. The reconciliation test source covers Core I 0–50, Core II 51–99, and Omega 100.
- **DERIVED:** The 48 preserved historical aliases plus the explicit old-99-to-active-100 Omega transition account for the legacy 51–99 range.
- **UNKNOWN:** Runtime execution of the census and reconciliation suites; exhaustive runtime behavior of all 48 reserved aliases; any external compatibility route not visible in the inspected source.

## Receipts

### Comparison baseline

Scheduled slot: 2026-12-29 21:00 UTC. Observed UTC: 2026-12-29 21:04 UTC. Main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

Open PRs (full head and base SHAs):

| PR | Head SHA | Base SHA |
|---|---|---|
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` |
| #647 | `cbf8035f1522b0a4c955d2d71434d4e8782c9766` | `df566f9110df8dfe05404f22e0aadeed29c20879` |
| #648 | `81590fdedef787361c9a487419e944c1865d2d87` | `85c9d07d7f1148f8a8437730f6c92277ede491db` |
| #649 | `eda5a333d655f838a82beaabf36285b3c578b1c8` | `df566f9110df8dfe05404f22e0aadeed29c20879` |
| #650 | `828d1026278dfc15537216f19036fdaca34d32e8` | `df566f9110df8dfe05404f22e0aadeed29c20879` |
| #651 | `6060b250a8e8ece2a570ec31bb8079add4ad202a` | `df566f9110df8dfe05404f22e0aadeed29c20879` |
| #652 | `d82f6fc2230e172b334f4b89fc866196c789a76c` | `6060b250a8e8ece2a570ec31bb8079add4ad202a` |
| #653 | `f1459b9edf445653c171630e7da72f8b68d1bebc` | `d82f6fc2230e172b334f4b89fc866196c789a76c` |
| #654 | `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` | `f1459b9edf445653c171630e7da72f8b68d1bebc` |
| #655 | `4ea6715bf8286ee9a63c7ecfb5787288c2998137` | `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0` |

GitHub Actions runs (run / attempt / conclusion):

- Main push: `52498345017/1 FAILURE`, `52498345081/1 FAILURE`.
- #645: `51372855228/1 SUCCESS`, `51372855218/1 FAILURE`, `51372855221/1 SUCCESS`.
- #647: `52498500313/18 FAILURE`, `52498393302/1 FAILURE`, `52498393373/1 FAILURE`, `52498393252/1 FAILURE`, `52498393264/1 FAILURE`.
- #648: `52601719863/1 FAILURE`, `52601679914/1 FAILURE`, `52601679658/1 FAILURE`, `52601679771/1 FAILURE`, `52601679718/1 FAILURE`.
- #649: `52506135278/1 FAILURE`, `52506018499/1 FAILURE`, `52506018137/1 FAILURE`, `52506018159/1 FAILURE`, `52506018160/1 FAILURE`.
- #650: `52509312981/1 FAILURE`, `52509173399/1 FAILURE`, `52509173468/1 FAILURE`, `52509173579/1 FAILURE`, `52509173376/1 FAILURE`.
- #651: `52510189962/1 FAILURE`, `52509975617/1 FAILURE`, `52509975613/1 FAILURE`, `52509975677/1 FAILURE`, `52509975642/1 FAILURE`.
- #652: `52521300174/1 FAILURE`.
- #653: `52521420009/1 FAILURE`.
- #654: `52526566972/1 FAILURE`.
- #655: `52578156111/1 FAILURE`.

Coverage gaps: main has only Form smoke and Python package push runs; #645 has no Studio run; #652–#655 have only Studio Browser Acceptance runs. Failure causes are not established. Selected job-log retrievals for main run 52498345017 (job 162413570627), #647 run 52498500313 (job 162770068043), and #655 run 52578156111 (job 162687727671) returned GitHub 404 BlobNotFound. Other job logs were not inspected. No ARGUS test suite was executed. Run attempt values are from the preceding exact-run baseline; current workflow listing did not expose a run_attempt field.

### Paired :30 Delta receipt

Automation result: run `d72cd132-7e50-8329-ae8c-9934c9bac8c4`, scheduled 2026-12-29 20:30 UTC, observed 20:26:40 UTC. Result: **no material delta** against the 20:00 UTC ARGUS baseline observed 20:04:42 UTC. Main remained `df566f9110df8dfe05404f22e0aadeed29c20879`; all ten PR heads and bases listed above were unchanged at the Delta observation; returned CI run IDs and conclusions were unchanged. No additional Ledger PR was filed for that no-change result.

## What I am asking for

Proposal for Uni Δ: update the stale D1 proof-card test module header and consider an exhaustive regression for the reserved alias table, explicitly accounting for the historical old-99 Omega transition to active Dell 100. No production defect or orphan active Dell is asserted by this audit.

---

*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
