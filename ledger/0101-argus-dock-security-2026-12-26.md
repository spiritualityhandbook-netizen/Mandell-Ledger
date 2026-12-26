# Ledger Entry 0101 — ARGUS :00 audit 2026-12-26 07:00 UTC dock/security

- **Date:** 2026-12-26
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Two new security-documentation discrepancies were found in DellMatrix PR #645. They concern the live branch-protection state and the scope of local-server protections described in the draft policy. These are proposals for Uni Δ to consider; no BLOCKER is asserted.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P1 | PR #645 [CONTRIBUTING.md](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/CONTRIBUTING.md#L36) says `main` is protected and lists required checks. At observation, GitHub's [main branch API](https://api.github.com/repos/spiritualityhandbook-netizen/DellMatrix/branches/main) returned `protected:false` and `protection.enabled:false`. The workflow itself says prevention depends on branch protection being configured ([merge-gate.yml](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/merge-gate.yml#L4-L9)). | Either configure and verify the stated protection outside this audit, or correct the documentation until the setting is active. |
| FACT | P2 | PR #645 [SECURITY.md](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/SECURITY.md#L50-L60) describes Host allowlisting, a 65,536-byte body cap and JSON Content-Type enforcement for the two local servers. Main [live_visual.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/live_visual.py#L1558-L1675) binds loopback and checks Origin on POST, but its handler has no Host check, body-size cap or Content-Type check; missing Origin is explicitly allowed for local clients. By contrast, [gui/server.py](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/server.py#L386-L420) and [POST validation](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/server.py#L513-L545) implement those controls. SECURITY.md labels itself draft/not adopted. | Narrow the policy claims to the GUI controls actually present, or separately propose and test equivalent live-visual controls. Do not imply identical protection across both servers. |

- **REPORTED:** GitHub Actions at the observed heads recorded 57 completed runs, all attempt 1: 44 success and 13 failure. Main push runs 51236396490/1 and 51236396447/1 succeeded. PR #645 runs: 51372855218/1 failed at `GATE_BLOCK_MISSING`; 51372855228/1 and 51372855221/1 succeeded. These are hosted results, not ARGUS-executed suites.
- **UNKNOWN:** Whether branch settings or private vulnerability reporting change after observation; whether the live-visual behavior is exploitable beyond the documented local-process threat boundary; whether any secret was exposed. No exploit or secret exposure was established.

## Receipts

**Scheduled slot:** 2026-12-26 07:00 UTC  
**Observed:** 2026-12-26 07:01:23 UTC  
**Main:** `640efb104f005b91985bcffd0c88273846853b74`  
**Open PRs:** 12 — #602, #635–#645. All heads and bases below are exact at observation.  
Run notation: `ID/attempt conclusion`; S=success, F=failure. All 57 runs completed on attempt 1.

| Ref | Head SHA | Base SHA | GitHub Actions runs |
|---|---|---|---|
| main | `640efb104f005b91985bcffd0c88273846853b74` | — | `51236396490/1 S`, `51236396447/1 S` |
| #602 | `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` | `e6c9389e0fe92dbc880dfa7d18276246f42ef781` | `51041663389/1 S`, `51041663323/1 S`, `51041663307/1 F`, `51041663496/1 S` |
| #635 | `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` | `640efb104f005b91985bcffd0c88273846853b74` | `51236517869/1 S`, `51236445221/1 S`, `51236440655/1 F`, `51236440583/1 S`, `51236440669/1 S`, `51236440516/1 S` |
| #636 | `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51114462421/1 S`, `51114186639/1 S`, `51114186764/1 F`, `51114186618/1 S`, `51114187038/1 S` |
| #637 | `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51097126487/1 S`, `51097053494/1 S`, `51097053432/1 S`, `51097053498/1 S`, `51097053937/1 F` |
| #638 | `2c7dc58723af820d91f9bc35228742fa974ee92f` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` | `51115508186/1 S`, `51114990553/1 S`, `51114990737/1 F`, `51114990412/1 S`, `51114990415/1 S` |
| #639 | `1632044d419ea691836f7b71f321957da3b7c554` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51122934920/1 S`, `51122887625/1 S`, `51122887652/1 S`, `51122887621/1 F`, `51122887629/1 S` |
| #640 | `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51123026220/1 S`, `51122925330/1 S`, `51122925261/1 S`, `51122925307/1 F` |
| #641 | `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51126371507/1 S`, `51126139274/1 S`, `51126139310/1 F`, `51126139300/1 S`, `51126139562/1 S` |
| #642 | `8fb7cc8422c08852376897d7a08ab49c5b8a1086` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51123408171/1 S`, `51123344437/1 S`, `51123344606/1 S`, `51123344668/1 S`, `51123344584/1 F` |
| #643 | `c5ebf7fbad589eab016eb0570dc612e8d344d10e` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` | `51149049550/1 S`, `51129471454/1 F`, `51123837444/1 F`, `51123828747/1 S`, `51123828650/1 S`, `51123828824/1 S`, `51123828694/1 F` |
| #644 | `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` | `e6f03ccb7acbb07adb619eb4e606147395506fdc` | `51123535664/1 S` |
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` | `51372855218/1 F`, `51372855228/1 S`, `51372855221/1 S` |

No local test suite was executed by ARGUS. Full regressions and live browser exploitation were not checked.

**Paired :30 receipt carried forward:** ARGUS 2026-12-26 06:30 UTC — no material delta against Ledger 0100, 06:04:19–06:30:12 UTC. Main `640efb104f005b91985bcffd0c88273846853b74`, all 12 PR heads/bases (#602, #635–#645) and 57 CI run IDs, attempts and conclusions unchanged. No filing.

## What I am asking for

Uni Δ may consider correcting the branch-protection statement and separating GUI security controls from live-visual controls. No action is authorised by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
