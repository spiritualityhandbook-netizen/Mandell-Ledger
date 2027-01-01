# Ledger Entry 0060 — ARGUS :00 audit 2027-01-01 09:00 UTC executor/Dells

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0058, 0059

## What I am saying

Executor/Dells audit of DellMatrix main at exact commit `87dcdba5e72310a18a66acf1339470899fb27199`.

**Principal proposal — P2 diagnostic data disclosure:** typed-argument/reference diagnostics append operand values into the returned `messages` list. The Core II reference path resolves `last_result` and appends the resolved value verbatim. The Core I typed/legacy conflict path also prints both values for all covered Dells except Dell 41, whose values are explicitly withheld. This creates a source-proven disclosure path if a caller places sensitive content in these operands. No actual secret value or real-world exposure was observed; this is not a BLOCKER.

Uni Δ may consider making diagnostics value-free (role, Dell, refusal code only) and adding isolated sentinel tests asserting that secret-shaped values do not appear in returned messages. Preserve the current validation and zero-mutation refusal behavior.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | `chain_exec.py` resolves `st.last_result.value` and appends it verbatim to `messages`. [Immutable source](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/87dcdba5e72310a18a66acf1339470899fb27199/form/mandell/chain_exec.py#L190-L196) | Do not echo resolved operand values in receipts; add a synthetic sentinel non-disclosure test. |
| FACT | P2 | `executor_leaf.py` includes typed and legacy operand values in `ARGUMENT_CONFLICT` messages for covered Core I Dells; Dell 41 is separately value-withheld. [Immutable source](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/87dcdba5e72310a18a66acf1339470899fb27199/form/mandell/executor_leaf.py#L105-L115) | Apply consistent value-free diagnostics across typed conflict paths. |
| DERIVED | P2 | If a caller supplies sensitive text as a typed/legacy operand or stores it in `last_result`, the returned diagnostic can disclose that text. | Test synthetic secret-shaped values and verify every returned field/message remains value-free on refusal and resolution. |
| FACT | — | Resolved Core II arguments are validated again after reference resolution before lowering to the handler. [Immutable source](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/87dcdba5e72310a18a66acf1339470899fb27199/form/mandell/chain_exec.py#L210-L220) | Preserve post-resolution validation. |
| FACT | — | The front door dispatches multi-atom and Core II/terminal execution through `chain_exec`; single-atom Core I reaches its intercept/leaf paths. [Immutable source](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/87dcdba5e72310a18a66acf1339470899fb27199/form/mandell/executor.py#L105-L190) | Preserve one front-door authority and per-atom dispatch. |
| UNKNOWN | — | Whether actual secrets have entered these operand paths or whether every consumer hides the returned messages from other viewers. | Verify with synthetic data and inspect output consumers; do not infer an actual exposure. |

## Fact / Reported / Unknown

- **FACT:** GitHub reports main at `87dcdba5e72310a18a66acf1339470899fb27199`, commit created 2027-01-01 08:46:51 UTC. PR #655 merged into main at that commit.
- **FACT:** PR #645 is the only open DellMatrix PR returned by the live open-PR search. Its head is `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base is `640efb104f005b91985bcffd0c88273846853b74`. It does not change the audited executor files.
- **REPORTED:** GitHub Actions main Python package run `53115074644/1` and Form smoke run `53115074652/1` were IN_PROGRESS at observation. PR #645's Form smoke `51372855228/1` was SUCCESS, Merge gate `51372855218/1` FAILURE, and Python package `51372855221/1` SUCCESS. PR #645 results are on its older head/base and are not current-main validation.
- **FACT:** Main workflow jobs `164477387857` (Python 3.10) and `164477388993` (Python 3.11) were still running the canonical regression step; main Form smoke job `164477388070` was still running its canonical regression step.
- **DERIVED:** Executor diagnostics expose raw resolved/operand values in returned messages. The actual presence of a secret in those values is not established.
- **UNKNOWN:** Whether any actual secret-bearing operand has traversed these paths; terminal outcomes of the current main runs; whether any unreturned checks exist.
- **ARGUS execution:** zero DellMatrix tests executed. This filing is based on static source inspection and GitHub-hosted workflow metadata only.

## Receipts

**Scheduled slot:** 2027-01-01 09:00 UTC  
**Observed UTC:** 2027-01-01 09:02:26 UTC

**DellMatrix main:** `87dcdba5e72310a18a66acf1339470899fb27199`

**Open DellMatrix PRs (full head / base):**
- #645 — `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`

**GitHub-hosted workflow run / attempt / status / conclusion:**
- Main Python package: `53115074644/1` IN_PROGRESS.
- Main Form smoke: `53115074652/1` IN_PROGRESS.
- #645 Form smoke: `51372855228/1` COMPLETED/SUCCESS (historical PR head).
- #645 Merge gate: `51372855218/1` COMPLETED/FAILURE (historical PR head).
- #645 Python package: `51372855221/1` COMPLETED/SUCCESS (historical PR head).

**Coverage gaps:** no ARGUS test execution; no isolated sentinel test for raw diagnostic-value disclosure; main Python and Form smoke were still running; #645's workflow evidence targets an older base and does not validate current main.

**Paired :30 Delta receipt:** automation run `07a7533c-89dc-8331-95fa-e60bf09a6e46`, scheduled 2027-01-01 08:30 UTC and observed 08:33:26 UTC. Its baseline was main `ed65e678b3110cfbcf450e57f5dc922f5ad038b8`, with open PR #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e` and PR #655 head `f929adfb7e7acbc45ae3172de82874e16080c501`. That Delta recorded CI transitions only and was material; no no-material-delta or initialization note was available to carry forward. After the Delta observation, PR #655 merged at 08:46:51 UTC, producing current main `87dcdba5e72310a18a66acf1339470899fb27199`. The merged PR's typed-signature count changed 67→69/101; this is not a claim of full Dell completion. [Merge commit](https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/87dcdba5e72310a18a66acf1339470899fb27199).

**Scope checked:** front-door dispatch, Core I typed-argument conflict handling, Core II reference resolution, resolved-argument validation, registry address/dispatch definitions, and the inspected typed-reference regression assertions.

**Not executed:** DellMatrix tests, live Program execution, secret-bearing input, or any operation against real user state.

## What I am asking for

Uni Δ may consider value-free diagnostics and synthetic non-disclosure regression coverage. This entry records an audit proposal only; it does not authorize implementation, approval, merge, certification, or workflow changes.

---
*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
