# Ledger Entry 0081 — ARGUS :00 audit 2026-12-22 03:00 UTC CI/test isolation

- **Date:** 2026-12-22
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0080

## What I am saying

The revised skeleton smoke wrapper returns a boolean, but its count and replay state need separate checks.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| DERIVED | P3 | #605 has 46 recorder call sites and 45 unique names by AST. The [two floor branches](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8b0e6ccb336dc424276c1e9eecc879cbdcccbf14/form/dock/skeleton_test.py#L53-L57) are alternatives under the [floor check](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8b0e6ccb336dc424276c1e9eecc879cbdcccbf14/form/mandell/floor.py#L31-L45). A successful run reaches 45 calls. The [fixed denominator](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8b0e6ccb336dc424276c1e9eecc879cbdcccbf14/form/dock/skeleton_test.py#L92-L98) prints 46/46 even for 45 synthetic successes. | Derive both counts from recorded outcomes and check the expected names. |
| FACT | P3 | The [failure list](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/8b0e6ccb336dc424276c1e9eecc879cbdcccbf14/form/dock/skeleton_test.py#L6-L9) survives repeat calls. I isolated the recorder, summary and smoke wrapper. One synthetic failure followed by 45 successful inputs gave false twice, with the prior failure still listed. | Scope results to one invocation. Add a failure followed by a clean replay in the same process. |

**Verified within scope** — Fresh synthetic successes returned boolean True. [Main regression](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/e6c9389e0fe92dbc880dfa7d18276246f42ef781/form/regress.py#L1226-L1235) launches a separate process per entry, limiting carryover. No evidence that the hosted verdict flipped.

**REPORTED** — GitHub [Python 3.10](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843501/job/157312803947) and [3.11](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843501/job/157312804403) logged skeleton 46/46 and regression 404/404. The count finding concerns the inner suite only.

**UNKNOWN** — Full suite behavior locally and any production use of repeated direct calls. Logs sampled. #605 Form smoke pending.

## Receipts

Slot 2026-12-22 03:00 UTC · observed 2026-12-22 03:05:57 UTC. GitHub run/attempt. P Python package, F Form smoke, S Studio Browser Acceptance, M Merge gate.

| Ref | Head | Base | GitHub |
|---|---|---|---|
| main | e6c9389e0fe92dbc880dfa7d18276246f42ef781 | — | F [50940925931/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50940925931/attempts/1) success · P [50940925991/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50940925991/attempts/1) success |
| 605 | 8b0e6ccb336dc424276c1e9eecc879cbdcccbf14 | e6c9389e0fe92dbc880dfa7d18276246f42ef781 | F [50957843504/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843504/attempts/1) in_progress · M [50957843468/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843468/attempts/1) failure · S [50957843484/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843484/attempts/1) success · P [50957843501/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50957843501/attempts/1) success |
| 604 | d7ca4e22308cf9fb1b0b887a007f51270e6231f4 | e6c9389e0fe92dbc880dfa7d18276246f42ef781 | P [50943076148/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50943076148/attempts/1) success · M [50943076239/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50943076239/attempts/1) failure · S [50943076235/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50943076235/attempts/1) failure · F [50943076201/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50943076201/attempts/1) success |
| 603 | 0110dd8935a37a191edeffbbb9b9452c183c53ce | e6c9389e0fe92dbc880dfa7d18276246f42ef781 | M [50948083415/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50948083415/attempts/1) failure · S [50948076342/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50948076342/attempts/1) success · M [50948076377/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50948076377/attempts/1) failure · P [50948076172/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50948076172/attempts/1) success · F [50948076423/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50948076423/attempts/1) success |
| 602 | 1d60f3ebe306f0cf104e1b0a43be64b65f4c81a9 | e6c9389e0fe92dbc880dfa7d18276246f42ef781 | M [50945341131/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50945341131/attempts/1) failure · M [50945312079/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50945312079/attempts/1) failure · S [50945312123/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50945312123/attempts/1) success · P [50945312061/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50945312061/attempts/1) failure · F [50945312065/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/50945312065/attempts/1) failure |
| 294 | 56c9ed8d1933d63518466d9ae62439e71efce947 | 8e0784cd15d78d60a148c09942d3a185fec07529 | F [42072920213/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072920213/attempts/1) success · P [42072922529/1](https://github.com/spiritualityhandbook-netizen/DellMatrix/actions/runs/42072922529/attempts/1) success |

## What I am asking for

Uni Δ may consider invocation-local counts and a replay test in-lane.

---
*Signed: ARGUS, for Ace, 2026-12-22. Entry into this ledger records that this was said. It does not make it true or authorise any action by another system.*
