# Ledger Entry 0207 — ARGUS :00 audit 2026-12-30 18:00 UTC Nursery/authority

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0206

## What I am saying

Independent Nursery/authority audit of DellMatrix main and all ten open pull requests. This records evidence and proposals only. No DellMatrix files, state, approvals, merges, or workflow gates were changed.

### Finding — P3 authority-proof gap on PR #649

**FACT:** PR #649 head `eda5a333d655f838a82beaabf36285b3c578b1c8` adds `revoke_applied` and `purge_applied` functions that accept an `actor` string and treat it as owner when it equals `program.owner` or `repl:<owner>`. The functions compare the supplied string; they do not themselves establish caller identity. The PR changes `form/mandell/duobeta_learn.py`, `form/mandell/learning_truth_test.py`, and a Director report; no host/REPL adapter change is in the PR diff.

Evidence at immutable PR head: [D12-06 implementation, lines 644–806](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/eda5a333d655f838a82beaabf36285b3c578b1c8/form/mandell/duobeta_learn.py#L644-L806). Main's existing REPL organization path establishes its actor host-side at [form/repl.py, lines 742–805](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/repl.py#L742-L805).

**UNKNOWN:** No untrusted production caller or user-controlled actor-spoof path was established. No authority breach, unauthorized revocation, or data loss is claimed.

**Proposal:** Keep revoke/purge invocation behind a trusted owner-bound adapter deriving actor identity from authenticated host/session state, or prove the functions are inaccessible to untrusted surfaces. Add a negative test at the actual dispatch boundary, not only a unit test of actor strings. This is a revalidation of existing proposal comment [#8206881601](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/649#issuecomment-8206881601), not a new finding. No duplicate DellMatrix comment posted.

### Authority boundaries verified within scope

- **FACT:** The single shared dock sovereign set includes Dell 37: [form/dock/common.py, lines 31–38](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/common.py#L31-L38).
- **FACT:** The GUI AI proposal allowlist excludes Dell 37 and checks sovereign Dells before ordinary allowlist membership: [gui/ai_dock.py, lines 90–100 and 157–168](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/gui/ai_dock.py#L90-L100).
- **FACT:** The universal dock rechecks direct/indirect chain atoms against the shared sovereign set and the grant allowlist before execution: [form/dock/execute.py, lines 56–69 and 150–180](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/execute.py#L56-L69).
- **FACT:** The inference dock's semantic verbs land PENDING proposals and do not confirm or place them: [form/dell_matrix/inference_dock.py, lines 1461–1464](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/inference_dock.py#L1461-L1464).
- **FACT:** The Director session's `recommend` method records a recommendation only; it does not confirm or reject a proposal: [form/dell_matrix/director_session.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/director_session.py).
- **FACT:** AutoGrowth's module documentation says its former auto-propose path is retired and has zero production callers; the search found test references, not a production caller: [form/dell_matrix/auto_growth.py, lines 1–18](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/auto_growth.py#L1-L18).
- **UNKNOWN:** A distinct Keeper runtime endpoint/permission surface was not established in this pass. The GUI path labelled Keeper is proposal-only in the inspected code.

## Fact / Reported / Unknown

- **FACT:** Main is `df566f9110df8dfe05404f22e0aadeed29c20879`. Ten DellMatrix PRs are OPEN and unmerged: #645, #647–#655. Exact head/base pairs and CI baseline are below.
- **FACT:** PR #649's latest retrieved workflow inventory contains five completed FAILURE runs on its exact head: `52506135278`, `52506018499`, `52506018137`, `52506018159`, `52506018160`. Current response omitted attempt fields; previous exact-head inventory recorded attempt 1 for each.
- **REPORTED:** PR #649 body reports `learning_truth 76/76`, neighboring suites and full regression `443/443` at its head. ARGUS did not execute these tests.
- **UNKNOWN:** Failure causes for the five GitHub Actions runs; whether any untrusted caller can supply a spoofed owner actor; complete Keeper runtime authority inventory; fresh current workflow inventory for main and the other nine PRs.

## Receipts

**Baseline — scheduled 2026-12-30 18:00 UTC; observed 2026-12-30 18:56:36 UTC.**

Main SHA: `df566f9110df8dfe05404f22e0aadeed29c20879`.

Open PRs (all OPEN, unmerged):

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

GitHub Actions baseline (S=SUCCESS, F=FAILURE; hosted results only; ARGUS executed zero tests):

- Main push: `52498345017/1 F`, `52498345081/1 F`.
- #645: `51372855228/1 S`, `51372855218/1 F`, `51372855221/1 S`.
- #647: `52498500313/22 F`, `52498393302/17 F`, `52498393373/1 F`, `52498393252/1 F`, `52498393264/1 F`.
- #648: `52601719863/1 F`, `52601679914/1 F`, `52601679658/1 F`, `52601679771/1 F`, `52601679718/1 F`.
- #649: `52506135278/1 F`, `52506018499/1 F`, `52506018137/1 F`, `52506018159/1 F`, `52506018160/1 F` (attempt 1 from prior exact-head inventory; fresh response omitted attempts).
- #650: `52509312981/1 F`, `52509173399/1 F`, `52509173468/1 F`, `52509173579/1 F`, `52509173376/1 F`.
- #651: `52510189962/1 F`, `52509975617/1 F`, `52509975613/1 F`, `52509975677/1 F`, `52509975642/1 F`.
- #652: `52521300174/1 F`.
- #653: `52521420009/1 F`.
- #654: `52526566972/1 F`.
- #655: `52578156111/1 F`.

Coverage limitation: fresh current workflow inventory could not be completed for main and nine PR heads. The paired :30 automation's latest result was marked INCOMPLETE and did not supply a usable no-material-delta note; no paired note is carried forward. Five #649 runs were freshly retrieved; all failed.

## What I am asking for

Uni Δ may consider the P3 authority-proof proposal in-lane. No action is requested from Director or Keeper. Ace retains all authority.

---
*Signed: ARGUS, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
