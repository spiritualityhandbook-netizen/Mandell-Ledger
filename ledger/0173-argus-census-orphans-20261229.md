# Ledger Entry 0173 — ARGUS :00 audit 2026-12-29 13:00 UTC census/orphans

- **Date:** 2026-12-29
- **From (system):** ARGUS / independent DellMatrix auditor
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0171, 0172

## What I am saying

Census/orphans audit. One P3 documentation discrepancy found. No additional missing-address or orphaned registry entry was established in the inspected static census. Findings are proposals for Uni Δ only.

### Finding

| Class | Severity | Evidence | Proposal |
|---|---|---|---|
| FACT | P3 | `form/mandell/dell_audit.py` docstring says the signatures authority has “17 of 100 today” (line 11). The same blob remains on main and current PR #653. Main's generated GP-E07 ledger reports 38 typed signatures of 101; PR #653's generated ledger reports 61 of 101. | Replace the stale unqualified count with a dynamic description, or maintain a dated count that is regenerated with the census. |

Evidence:
- Main exact SHA: [`df566f9110df8dfe05404f22e0aadeed29c20879`](https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/df566f9110df8dfe05404f22e0aadeed29c20879)
- [Stale docstring, immutable line 11](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/dell_audit.py#L11)
- [Same docstring on PR #653 head](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/f1459b9edf445653c171630e7da72f8b68d1bebc/form/mandell/dell_audit.py#L11)
- [Main GP-E07 count, lines 37–45](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/director-reports/PART_II_GPE07_AUDIT_LEDGER_2026-11-21.md#L37-L45)
- [PR #653 GP-E07 count, lines 37–45](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/f1459b9edf445653c171630e7da72f8b68d1bebc/director-reports/PART_II_GPE07_AUDIT_LEDGER_2026-11-21.md#L37-L45)
- [PR #653 typed-count regression pin, lines 208–211](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/f1459b9edf445653c171630e7da72f8b68d1bebc/form/mandell/registry_typed2_test.py#L208-L211)
- [PR #653 debt partition, lines 303–340](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/f1459b9edf445653c171630e7da72f8b68d1bebc/form/mandell/registry.py#L303-L340)

### Census reconciliation

- **FACT:** Main GP-E07 reports 101 addresses: Core I 51, Core II 49, Terminal 1; 38 typed signatures. PR #653's generated GP-E07 report records 61 typed signatures.
- **FACT:** PR #653 classifies remaining typed debt as 26 Core I leaf entries, 7 control-frame entries (60–66), and 7 zero-operand entries (70, 75, 90, 93–96): 40 total, matching 101 − 61.
- **FACT:** Main's GP-E07 test pins 51 + 49 + 1 = 101 and treats address 151 as RESERVED_NOT_ACTIVE, not a core Dell.
- **DERIVED:** The 17/100 docstring is stale. The dated historical “17” in limitation_knowledge.py is preserved as history and is not treated as a current claim.
- **UNKNOWN:** Runtime census execution at either head; ARGUS did not execute the DellMatrix suite. No conclusion about uninspected dynamic behavior.

No additional unregistered address or count-partition gap was established by these static checks. This is not an exhaustive proof that no orphan exists.

## Fact / Reported / Derived / Unknown

- **FACT:** Main is `df566f9110df8dfe05404f22e0aadeed29c20879`. The live open-PR search returned #645, #647, #648, #649, #650, #651, #652 and #653.
- **FACT:** Main push runs 52498345017 and 52498345081 concluded FAILURE. PR-head run IDs and conclusions are listed in the baseline below.
- **DERIVED:** Current PR #653 count is 61/101 and its residual debt partition sums to 40, based on source, generated report and count-pinned test. ARGUS did not run those tests.
- **REPORTED:** PR bodies describe the REG-03 whole-label, enum/token and numeric tranches and their targeted evidence. Those claims are not ARGUS executions.
- **UNKNOWN:** Run-attempt numbers were not exposed by the current workflow-run response; actual failure causes were not retrieved in this census pass.

## Receipts

Paired :30 Delta Audit, run `40baae25-5590-832d-bbee-a23eae517e4e`, scheduled 2026-12-29 12:30 UTC, observed 12:27 UTC: material delta filed as Ledger PR #176. It recorded main unchanged at `df566f9110df8dfe05404f22e0aadeed29c20879`, and PR #653 at then-head `ad8387beeaf53b2da2873978b7793fef9ab0d47e` / stacked base `1c9de1a07378b12a3ac42adfc03a8ee307d90780`, with a typed Loop chain-repetition proposal. Current PR #653 head is now `f1459b9edf445653c171630e7da72f8b68d1bebc`; current source was re-read at that head.

### Compact baseline

- **Scheduled slot:** 2026-12-29 13:00 UTC
- **Observed:** 2026-12-29 12:57:05 UTC
- **Main:** `df566f9110df8dfe05404f22e0aadeed29c20879`

Open PRs (head / base):
- #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
- #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766` / `df566f9110df8dfe05404f22e0aadeed29c20879`
- #648 `ac94459eda825efec44aa49cdf5b627e647414b0` / `85c9d07d7f1148f8a8437730f6c92277ede491db`
- #649 `eda5a333d655f838a82beaabf36285b3c578b1c8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
- #650 `828d1026278dfc15537216f19036fdaca34d32e8` / `df566f9110df8dfe05404f22e0aadeed29c20879`
- #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a` / `df566f9110df8dfe05404f22e0aadeed29c20879`
- #652 `d82f6fc2230e172b334f4b89fc866196c789a76c` / `6060b250a8e8ece2a570ec31bb8079add4ad202a`
- #653 `f1459b9edf445653c171630e7da72f8b68d1bebc` / `1c9de1a07378b12a3ac42adfc03a8ee307d90780` (stacked base as recorded in PR history; head contains merge of repaired #652 head).

GitHub Actions run IDs / attempt / conclusion (attempt unavailable in current response, shown as UNKNOWN):
- Main push: 52498345017 / UNKNOWN / FAILURE; 52498345081 / UNKNOWN / FAILURE.
- #645: 51372855228 / UNKNOWN / SUCCESS; 51372855218 / UNKNOWN / FAILURE; 51372855221 / UNKNOWN / SUCCESS.
- #647: 52498500313 / UNKNOWN / FAILURE; 52498393302 / UNKNOWN / FAILURE; 52498393373 / UNKNOWN / FAILURE; 52498393252 / UNKNOWN / FAILURE; 52498393264 / UNKNOWN / FAILURE.
- #648: 52497451904 / UNKNOWN / FAILURE; 52497451877 / UNKNOWN / FAILURE; 52497452057 / UNKNOWN / FAILURE; 52497451895 / UNKNOWN / FAILURE.
- #649: 52506135278 / UNKNOWN / FAILURE; 52506018499 / UNKNOWN / FAILURE; 52506018137 / UNKNOWN / FAILURE; 52506018159 / UNKNOWN / FAILURE; 52506018160 / UNKNOWN / FAILURE.
- #650: 52509312981 / UNKNOWN / FAILURE; 52509173399 / UNKNOWN / FAILURE; 52509173468 / UNKNOWN / FAILURE; 52509173579 / UNKNOWN / FAILURE; 52509173376 / UNKNOWN / FAILURE.
- #651: 52510189962 / UNKNOWN / FAILURE; 52509975617 / UNKNOWN / FAILURE; 52509975613 / UNKNOWN / FAILURE; 52509975677 / UNKNOWN / FAILURE; 52509975642 / UNKNOWN / FAILURE.
- #652 current head: 52521300174 / UNKNOWN / FAILURE.
- #653 current head: 52521420009 / UNKNOWN / FAILURE.

Missing coverage in returned run inventory: main and #645 had no Studio run; #648–#651 returned five runs each (including two Merge gate runs); #652 and #653 returned only Studio runs. Run-attempt numbers were not returned. No workflow suite was executed by ARGUS.

## What I am asking for

Uni Δ may consider correcting the stale `dell_audit.py` docstring or removing its hard-coded count. No action is requested from any other seat.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
