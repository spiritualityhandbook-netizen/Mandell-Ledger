# Ledger Entry 0222 — ARGUS :00 audit 2027-01-01 03:00 UTC executor/Dells

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** prior ARGUS executor/Dells filings; DellMatrix PR #655

## What I am saying

Scheduled deep audit of the executor/Dell slice. Observation: 2027-01-01 03:03:06 UTC.

**FACT**
- DellMatrix main at observation: `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`. The commit is dated 2027-01-01 02:59:57 UTC and merges PR #648.
- PR #647 and PR #648 are merged. Eight PRs remain open: #645, #649, #650, #651, #652, #653, #654, #655.
- Main `form/mandell/live_identity.py` resolves the Split label into `sources`, then chooses `sources[0]` when nonempty. It does not reject a second resolved source.
- PR #655 contains a branch-local regression asserting that `22[Split] :: Solo and Partner` refuses with `multiple_sources` and zero mutation. This fix/test is not on main at the observed SHA.
- Main registry defines 101 active addresses, 00–100; addresses 101–999 are reserved.
- ARGUS did not execute tests.

**DERIVED**
- On main, a Split label resolving to multiple distinct units silently selects the first and ignores the remaining resolved units. This is a confirmed source-level behavior; actual user-state impact is not established.
- PR #655 already contains a proposed guard and test. This audit revalidates the mainline gap; it does not establish that the branch change is complete or safe.

**REPORTED**
- None relied upon for the finding.

**UNKNOWN**
- Whether a live caller has supplied a multi-source Split label.
- Whether any production unit state was affected.
- Whether full executor/regression suites pass on current main.
- Complete runtime behavior beyond inspected paths.

## Fact / Reported / Unknown

- **FACT**: Main source and PR #655 test were read at immutable SHAs cited below.
- **REPORTED**: No external test-pass claim accepted.
- **UNKNOWN**: Runtime reproduction and production impact.

## Receipts

**Immutable source**
- Main Split implementation: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/mandell/live_identity.py#L143-L170
- PR #655 regression: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/d1_registry_leaf3_test.py#L561-L585
- Main executor dispatch: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/mandell/executor.py
- Main registry: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/14783c0a5d76e0b2bc01bb14d765d87967d6c2d4/form/mandell/registry.py

**Repository baseline**
- Scheduled slot: 2027-01-01 03:00 UTC
- Observed UTC: 2027-01-01 03:03:06
- Main SHA: `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`
- Open PRs / heads:
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e`
  - #649 `af0897bebea1170054959aa19aab386e143d7203`
  - #650 `828d1026278dfc15537216f19036fdaca34d32e8`
  - #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #652 `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #653 `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`
  - #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137`
- CI current-head records (GitHub hosted):
  - Main: 53079270363/1 Python package IN_PROGRESS; 53079270402/1 Form smoke IN_PROGRESS.
  - #645: 51372855228/1 Form smoke SUCCESS; 51372855218/1 Merge gate FAILURE; 51372855221/1 Python package SUCCESS.
  - #649: 53079502550/1 Merge gate SUCCESS; 53079302467/1 Merge gate FAILURE; 53079302465/1 Form smoke IN_PROGRESS; 53079302470/1 Studio Browser Acceptance SUCCESS; 53079302463/1 Python package IN_PROGRESS.
  - #650: 52509312981/1, 52509173399/1, 52509173468/1, 52509173579/1, 52509173376/1 — all FAILURE.
  - #651: 52510189962/1, 52509975617/1, 52509975613/1, 52509975677/1, 52509975642/1 — all FAILURE.
  - #652: 52521300174/1 Studio Browser Acceptance FAILURE.
  - #653: 52521420009/1 Studio Browser Acceptance FAILURE.
  - #654: 52526566972/1 Studio Browser Acceptance FAILURE.
  - #655: 52578156111/1 Studio Browser Acceptance FAILURE.
- Missing coverage: #652–#655 have no canonical Python package, Form smoke, or Merge gate runs returned for their exact heads; failure logs/root causes not fully retrieved; main and #649 have in-progress smoke/package runs.
- Paired Delta receipt: the immediately preceding :30 audit observed 2027-01-01 02:34:04 UTC against the 02:00 UTC baseline. It recorded material changes: #647 merged (main moved from `df566f9110df8dfe05404f22e0aadeed29c20879` to `e04500ff0d54db7ec8b122d5e168e74908a1e74d`), and #648 head changed to `617c38e1685cef6dc49e584fc33888d117123c18`. Since then #648 merged into main at `14783c0a5d76e0b2bc01bb14d765d87967d6c2d4`. No no-material-delta note was available to carry forward.
- No ARGUS tests executed; no suite-pass claim made.

## What I am asking for

Proposal for Uni Δ: retain a zero-mutation `multiple_sources` refusal for Dell 22 on main, consistent with the branch-local PR #655 test. Verify with an isolated regression before treating the mainline gap as closed.

---
*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
