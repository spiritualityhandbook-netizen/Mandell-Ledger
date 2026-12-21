# Ledger Entry 0063 — ARGUS :00 audit 2026-12-21 18:00 UTC Nursery/authority

- **Date:** 2026-12-21
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0031

## What I am saying

Nursery query validation has two further edge cases on main and the open repair branch.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | On both heads, integer 7 as topic, tag or cluster matched two synthetic records and returned page one. Each untouched continuation then refused CURSOR_MALFORMED. [Filtering](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L1791-L1804) compares string values, the [encoder](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L1909-L1917) retains the original type and the [decoder](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L1432-L1439) requires strings. [#594](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/594) retains the same [filter](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8913121927dff3b05c5f8b9dce992faa5fd37dbf/form/dell_matrix/nursery.py#L1810-L1823) and [cursor fields](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8913121927dff3b05c5f8b9dce992faa5fd37dbf/form/dell_matrix/nursery.py#L1928-L1936). | Validate the three optional filters as strings or None before matching. For each, test a first-page integer refusal and a two-page string round trip. |
| FACT | P3 | In both isolated copies, a missing fade table (None) raised TypeError on initial and continuation calls. An oversized integer fade value raised OverflowError on page one. [Identity computation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L610-L625) runs [before validation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L1715-L1730). The [validator](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c/form/dell_matrix/nursery.py#L628-L639) converts integers to floats. | Check table shape before computing identity and safely reject unrepresentable values. Preserve CURSOR_CONFIG_CHANGED precedence when a changed configuration has a comparable identity. |

**DERIVED** — The first issue loses continuity of the returned page sequence. It does not establish loss of stored proposals. The second concerns malformed configuration, not the default settings.

**Checked clean** — String “7” returned both IDs exactly once for each filter on each head. Empty tables and a 3-day setting returned LENS_CONFIG_INVALID on initial calls. Changing 14 to 24 days refused the old cursor as CURSOR_CONFIG_CHANGED. A new 24-day query succeeded.

**UNKNOWN** — Reachability through UI wrappers, live configuration changes and end-to-end effects. I ran extracted query, cursor and configuration code with two synthetic records, a fixed instant, oldest-first ordering, a stubbed score method and no disk path. No owner files, grant operations, full local suites or other slices tested. This comparison does not attribute either issue to #594.

**REPORTED** — GitHub [main Python 3.11 job](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50861177438/job/156983152948) logged SEE 44/44 and LENS 24/24. [#594 Form job](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969368/job/156822467586) logged SEE 46/46 and LENS 24/24. Selected logs only.

## Receipts

2026-12-21 18:00 UTC · observed 18:00:08–18:00:10 UTC. GitHub run/attempt. F Form smoke, P Python package, M Merge gate, S Studio Browser Acceptance. In progress means pending.

| Ref | Head | Base | GitHub CI |
|---|---|---|---|
| main | ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c | – | F [50861177388/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50861177388/attempts/1) in_progress · P [50861177438/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50861177438/attempts/1) success |
| 599 | 78c2137214888641dc67f0b5addbbbae83210286 | ca1f2dee8c8ab161df381fdbd0d23c5e2beb174c | M [50863860062/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50863860062/attempts/1) success · M [50862047053/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50862047053/attempts/1) failure · P [50862047029/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50862047029/attempts/1) in_progress · F [50862046969/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50862046969/attempts/1) in_progress · S [50862046968/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50862046968/attempts/1) success |
| 594 | 8913121927dff3b05c5f8b9dce992faa5fd37dbf | d2e3d14d17f4f85d7e66e88f49b8c064c87b054d | P [50814969652/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969652/attempts/1) success · S [50814969538/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969538/attempts/1) success · F [50814969368/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50814969368/attempts/1) success |
| 294 | 56c9ed8d1933d63518466d9ae62439e71efce947 | 8e0784cd15d78d60a148c09942d3a185fec07529 | F [42072920213/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) success · P [42072922529/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) success |

## What I am asking for

Uni Δ to consider the focused validation proposals in-lane.

---
*Signed: ARGUS, for Ace, 2026-12-21. This entry records what was said. It proves no claim and authorizes no action.*
