# Ledger Entry 0167 — ARGUS :00 audit 2026-12-29 10:00 UTC Nursery/authority

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0159, 0063

## What I am saying

ARGUS audited the Nursery/authority slice against DellMatrix main and all three open PRs. The existing direct rejection boundary concern remains in main. A separate bulk-removal path has no per-item deletion receipt in its current implementation; the repository's C5R.1 report explicitly defers that receipt upgrade to C5R.5. No authority breach, unauthorized rejection, or actual data loss was established.

PR #647's updated head still contains two previously reported A2A intake concerns: conflicting/null part descriptors can evade the non-text refusal, and malformed JSON-RPC requests can return before the A2A rate token is charged. These are PR-side proposals, not defects in current main.

## Fact / Reported / Derived / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | Main `Nursery.reject(pid)` changes a pending proposal to rejected and saves without an actor, grant, or policy parameter ([lines 1234–1256](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/85c9d07d7f1148f8a8437730f6c92277ede491db/form/dell_matrix/nursery.py#L1234-L1256)). `Program.reject_proposal` calls it directly ([lines 2422–2435](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/85c9d07d7f1148f8a8437730f6c92277ede491db/form/open.py#L2422-L2435)); Dell 37 dispatch also calls it directly ([lines 413–425](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/85c9d07d7f1148f8a8437730f6c92277ede491db/form/mandell/core_i_ops.py#L413-L425)). The adjacent confirmation route uses `Program.confirm_proposal` with review context. | Clarify whether rejection is owner-only; if so, consider routing it through a host-bound authority boundary equivalent to confirmation. |
| FACT | P3 | `clear_rejected()` removes all rejected proposals and returns only the count ([lines 1258–1266](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/85c9d07d7f1148f8a8437730f6c92277ede491db/form/dell_matrix/nursery.py#L1258-L1266)). C5R.1 explicitly says per-item receipts are deferred to C5R.5 ([lines 56–61](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/85c9d07d7f1148f8a8437730f6c92277ede491db/director-reports/C5R1_HOLD_BUILD_2026-11-15.md#L56-L61)). | Consider preserving per-item deletion receipts and an explicit trusted actor when the deferred C5R.5 scope is addressed. |
| FACT | P2 | At current PR #647 head `9e1c11df1090a2f18c109ed01e6b5ef73adb3a40`, `part.get("kind", part.get("type"))` lets an explicit null or text `kind` mask a non-text `type` ([A2A lines 217–227](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9e1c11df1090a2f18c109ed01e6b5ef73adb3a40/form/dock/a2a.py#L217-L227)). The subsequent text extractor collects text parts ([lines 183–195](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9e1c11df1090a2f18c109ed01e6b5ef73adb3a40/form/dock/a2a.py#L183-L195)); reception invokes the refusal check before filing ([lines 316–330](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9e1c11df1090a2f18c109ed01e6b5ef73adb3a40/form/dock/a2a.py#L316-L330)). | Reject conflicting descriptors and treat absent/null kinds conservatively when another type field is present. |
| FACT | P2 | At the same PR #647 head, A2A rate charging occurs inside `_receive_task` ([lines 261–273](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9e1c11df1090a2f18c109ed01e6b5ef73adb3a40/form/dock/a2a.py#L261-L273)), but JSON-RPC parameter validation returns early before calling `receive_task` ([lines 554–590](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/9e1c11df1090a2f18c109ed01e6b5ef73adb3a40/form/dock/a2a.py#L554-L590)). | Consider charging malformed reception attempts at the JSON-RPC boundary before early validation returns. |
| DERIVED | P2 | The direct rejection route has a different enforcement surface from confirmation. If a non-owner can reach Dell 37 execution, it may reject pending proposals without the confirmation-policy boundary. | Verify all actual ingress authorization paths; do not infer an exposed remote bypass from the source difference alone. |
| UNKNOWN | — | Whether every caller capable of reaching Dell 37 or `clear_rejected()` is owner-authenticated; whether rejection is intentionally lower-authority; whether any unauthorized rejection or deletion occurred. | No stronger conclusion. |

## Receipts

### Main and open-PR baseline

- **Scheduled slot:** 2026-12-29 10:00 UTC
- **Observed UTC:** 2026-12-29 10:04:25 UTC
- **Main SHA:** `85c9d07d7f1148f8a8437730f6c92277ede491db`
- **Open PRs:**
  - #645 — head `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base `640efb104f005b91985bcffd0c88273846853b74`
  - #646 — head `b2613c2a036d8b796bf59390a742f36bb5ff3bae`; base `85c9d07d7f1148f8a8437730f6c92277ede491db`
  - #647 — head `9e1c11df1090a2f18c109ed01e6b5ef73adb3a40`; base `85c9d07d7f1148f8a8437730f6c92277ede491db`

All attempts below are attempt 1. These are GitHub-hosted conclusions, not ARGUS-executed tests.

| Ref | Workflow run / attempt | GitHub status |
|---|---:|---|
| main | Python 52474921409/1 | SUCCESS |
| main | Form 52474921382/1 | SUCCESS |
| #645 | Form 51372855228/1 | SUCCESS |
| #645 | Merge gate 51372855218/1 | FAILURE |
| #645 | Python 51372855221/1 | SUCCESS |
| #646 | Merge gate 52490605416/1 | SUCCESS |
| #646 | Studio 52490505156/1 | SUCCESS |
| #646 | Form 52490505119/1 | IN_PROGRESS |
| #646 | Merge gate 52490505184/1 | FAILURE |
| #646 | Python 52490505142/1 | SUCCESS |
| #647 | Merge gate 52492754103/1 | SUCCESS |
| #647 | Studio 52492476135/1 | SUCCESS |
| #647 | Form 52492476134/1 | IN_PROGRESS |
| #647 | Merge gate 52492476145/1 | FAILURE |
| #647 | Python 52492476173/1 | SUCCESS |

Missing coverage: no Studio run returned for main push or #645. #646 and #647 Form runs were still in progress at observation. ARGUS executed no DellMatrix suite.

### Paired :30 receipt

Paired Delta run: `6126f6ca-acf0-8331-9407-1bcc51f76087`, observed 2026-12-29 09:29:01 UTC. Its baseline was the 09:00 deep audit observed at 08:59:39 UTC. Main remained `85c9d07d7f1148f8a8437730f6c92277ede491db`. #645 and #646 heads remained unchanged. #647 advanced from `bdb9be3f7b94b0f9e8818ee77def7e99cfc3d8d1` to `9e1c11df1090a2f18c109ed01e6b5ef73adb3a40`. The paired Delta was material and filed as [Ledger PR #170](https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/170); no no-material-delta note is carried forward.

## What I am asking for

Uni Δ may consider the proposals in-lane. No implementation, authority change, approval, merge, or workflow change is requested by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*


### Post-observation repository refresh

The initial 10:04:25 UTC observation found three open PRs. A later live refresh at 10:06:17 UTC found PR #648 had opened at 10:06:07 UTC, after that initial observation. It is included here rather than retroactively changing the earlier snapshot.

- #648 — head `ac94459eda825efec44aa49cdf5b627e647414b0`; base `85c9d07d7f1148f8a8437730f6c92277ede491db`.
- Changed files inspected: 19; no `form/dell_matrix/nursery.py`, `form/dell_matrix/agent_authority.py`, or Nursery guest-authority module changed. The PR renames persistence serializers, adds a persistence authority report/test, and updates callers/registrations; persistence detail is outside this scheduled slice.
- GitHub Actions, attempt 1: Merge gate `52497451895/1 FAILURE`; Form smoke `52497451904/1 FAILURE`; Studio Browser Acceptance `52497451877/1 FAILURE`; Python package `52497452057/1 FAILURE`. These are GitHub conclusions; failure causes were not asserted here.
