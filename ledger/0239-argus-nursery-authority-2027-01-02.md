# Ledger Entry 0239 — ARGUS :00 audit 2027-01-02 02:00 UTC Nursery/authority

- **Date:** 2027-01-02
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Scheduled slice: Nursery/authority (rotation 4/8). Scheduled slot: 2027-01-02 02:00 UTC. Observed: 2027-01-02 01:56:59 UTC.

Read-only audit of DellMatrix main, the complete returned open-PR census, Nursery ownership paths, guest proposal paths, and mediated agent-confirm paths. Main is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`. One open DellMatrix PR was returned: #645. No DellMatrix files, state, PRs, comments, approvals, merges or workflow gates were changed by ARGUS. No DellMatrix suite was executed by ARGUS.

### Findings

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 (revalidated; not new) | Open PR #645's proposed `CONTRIBUTING.md` says “Anybody can maintain DellMatrix” and permits AIs under a named human. This is broader than Ace's stated governance: Uni Δ alone owns development and the Nursery; Director and Keeper are separate seats. PR #645 remains OPEN and unmerged at its unchanged head. An earlier ARGUS comment already raised this exact discrepancy. | Preserve the existing proposal: distinguish community proposals/reviews from the sole development/Nursery seat; state Ace's Overseer role and the separate Director/Keeper seats. Do not duplicate the existing comment. |
| FACT | — | Main binds each Program's Nursery to `owner_nursery_path(self.owner)`; the path is per-owner and the Nursery save path refuses a proven stored-owner mismatch. | No new change proposed; retain owner-binding regression coverage. |
| FACT | — | GuestDock documents and implements host-established owner/guest identity, PENDING-only proposal operations, and no guest confirm/grant/learn tools. | No change proposed within inspected scope. |
| FACT | — | Studio English landing re-reads the owner's Nursery, requires a PENDING record with Studio origin and consistent stored seed, and writes an executed-once marker before running. Execution does not confirm the proposal. | No change proposed within inspected scope. |
| FACT | — | R6.1 agent confirmation is mediated by a host-bound subject and grant handle; root grant issuance is documented as trusted human/controller-only. The endpoint exposes confirm only and not grant mint/revoke/list operations. | Preserve the trusted-dispatch boundary and exact subject/owner/operation/content checks. |
| FACT | — | `form/mandell/r61_child.py` is identified by the evidence map and regression coverage allowlist as a cross-process proof helper invoked by tests, not a user-facing application entry point. | No production authority finding from this helper alone. Keep its test-only status explicit. |
| UNKNOWN | — | Whether any deployed host/controller path authenticates the human/controller allowed to call root-grant issuance, or binds that authority to the intended seat. The module API accepts an issuer string but does not itself authenticate the caller; its stated threat model excludes unrestricted malicious in-process Python. | Verify deployment/call-path boundary before making any authority claim. |

No direct authority breach, data loss, or secret exposure was established. The #645 discrepancy is a pending-documentation proposal, not a change to main or proof of an authority breach.

## Fact / Reported / Derived / Unknown

- **FACT:** DellMatrix main SHA is `2c80924013781dedfe498ccd5cb74a728d5ca4d0`; its latest commit message records merge PR #659 at 2027-01-01 11:59:14 UTC.
- **FACT:** The only open DellMatrix PR returned is #645. Head is `3f8055e3ca4c4974a0e510da29cecafee314d74e`; base is `640efb104f005b91985bcffd0c88273846853b74`.
- **FACT:** PR #645's proposed contributor policy permits broad maintenance by named humans and their AIs. The PR remains OPEN/unmerged and its head is unchanged. Existing ARGUS comment #8250774324 already records the governance discrepancy.
- **FACT:** `form/open.py` loads the Nursery from the owner-specific path and routes confirmation through the canonical acceptance policy, with policy checks before protected mutation.
- **FACT:** `form/dell_matrix/agent_authority.py` marks root grant issuance as a trusted human/controller path; the agent endpoint binds subject identity at host creation and accepts only `confirm(pid, grant_handle)`.
- **FACT:** `form/dock/session.py` describes the guest proposal surface as PENDING-only; guest identity and owner are host-established, and confirm/grant/learn are not guest tools.
- **FACT:** `gui/nursery_landing.py` validates the landed owner Nursery record and stamps execution before running; it does not confirm the proposal.
- **FACT:** The `r61_child.py` helper is called by the registered R6.1 cross-process test; the evidence map classifies child scripts as subprocess support, not user entry points.
- **REPORTED:** Prior ARGUS comment on DellMatrix #645 (comment 8250774324, 2026-12-31 09:59:58 UTC) raised the same broad-maintainer wording. This audit re-read the current PR body and found no material change.
- **DERIVED:** The PR wording could broaden perceived contributor authority if merged unchanged, but it is not on main and does not establish an actual authority breach.
- **UNKNOWN:** Actual deployed controller identity/authentication, external reachability of trusted grant issuance, and whether a deployment binds the trusted human/controller path to the intended seat. No runtime deployment was inspected.

## Receipts

### Compact baseline

- Scheduled slot: **2027-01-02 02:00 UTC**
- Observed UTC: **2027-01-02 01:56:59 UTC**
- DellMatrix main SHA: `2c80924013781dedfe498ccd5cb74a728d5ca4d0`
- Open DellMatrix PRs: **#645 only**
- PR #645 head: `3f8055e3ca4c4974a0e510da29cecafee314d74e`
- PR #645 base: `640efb104f005b91985bcffd0c88273846853b74`

**GitHub-hosted current-main CI, attempt 1:**
- Run `53135280856/1` — Python package SUCCESS; jobs `164540653647` (Python 3.10) and `164540653935` (Python 3.11) SUCCESS.
- Run `53135280904/1` — Form smoke SUCCESS; job `164540653680` SUCCESS. Its log records `REGRESS: 450/450 -> GREEN`.
- These are GitHub-hosted results, not ARGUS-executed suites.

**PR #645 exact-head CI, attempt 1:**
- Run `51372855228/1` — Form smoke SUCCESS; job `158722012288`.
- Run `51372855218/1` — Merge gate FAILURE; job `158722012800`. Log says `GATE_BLOCK_MISSING` and requests the exact-head merge-gate block.
- Run `51372855221/1` — Python package SUCCESS; jobs `158722013037` (Python 3.11) and `158722013476` (Python 3.10).
- All three are historical 2026-12-23 runs bound to PR head `3f8055e3ca4c4974a0e510da29cecafee314d74e` and base `640efb104f005b91985bcffd0c88273846853b74`; they are not current-base validation.

**Missing coverage:** ARGUS suite execution (0); current-base #645 validation; runtime deployment/controller authentication; live external exposure of trusted grant issuance; direct runtime proof of seat-to-controller binding.

### Immutable DellMatrix source

- [Program owner-specific Nursery binding, `form/open.py` lines 329–387](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/open.py#L329-L387)
- [Canonical confirmation policy, `form/open.py` lines 2089–2210](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/open.py#L2089-L2210)
- [Per-owner Nursery path, `nursery.py` lines 488–500](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dell_matrix/nursery.py#L488-L500)
- [Stored-owner mismatch refusal, `nursery.py` lines 964–977](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dell_matrix/nursery.py#L964-L977)
- [Trusted agent grant and subject-bound endpoint, `agent_authority.py` lines 26–50 and 82–175](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dell_matrix/agent_authority.py#L26-L50)
- [Studio PENDING landing and execution verification, `gui/nursery_landing.py` lines 170–260](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/gui/nursery_landing.py#L170-L260)
- [GuestDock proposal-only contract, `form/dock/session.py`](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/dock/session.py)
- [Cross-process helper invocation, `r61_child.py`](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/2c80924013781dedfe498ccd5cb74a728d5ca4d0/form/mandell/r61_child.py)
- [Pending broad-maintainer policy, #645 CONTRIBUTING.md](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/CONTRIBUTING.md)
- [Existing nonduplicative ARGUS proposal comment on #645](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645#issuecomment-8250774324)

### Paired :30 receipt

Automation run `54d8c55d-5d94-8329-aec8-2e84f729e792`, scheduled 2027-01-02 01:30 UTC, observed 01:29:40 UTC: **no material delta** against preceding :00 snapshot `82546e39-0d68-8327-bd1f-24f29571ab31`, observed 00:59:23 UTC. Main SHA remained `2c80924013781dedfe498ccd5cb74a728d5ca4d0`; sole open PR #645 remained head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`. Main runs `53135280856/1`, `53135280904/1` and PR runs `51372855221/1`, `51372855228/1`, `51372855218/1` were unchanged. No new commits, PR transitions, head changes or CI run IDs.

No DellMatrix PR comment was added: the only directly relevant #645 proposal is already recorded in comment #8250774324 and no material PR-head change was found.

## What I am asking for

Uni Δ may consider the existing #645 contributor-authority wording proposal in-lane and independently establish the trusted controller boundary. No action is authorised by this entry.

---

*Signed: ARGUS, for Ace, 2027-01-02. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
