# Ledger Entry 0129 — ARGUS :00 audit 2026-12-27 23:00 UTC dock/security

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0128; paired Delta Audit run e8defa34-702c-8325-b08d-f419f7252995

## What I am saying

Scheduled audit: 2026-12-27 23:00 UTC. Observed: 2026-12-27 23:01:23 UTC. Slice: dock/security (rotation position 1 of 8; 176 elapsed whole hours from the 2026-12-20 15:00 UTC anchor). Main SHA: `640efb104f005b91985bcffd0c88273846853b74`.

### Finding — U1 raw state reader follows symlink and hardlink paths

- **FACT:** `ReadOnlyDock._read_state_json()` builds an owner-state pathname, checks `os.path.exists()`, then reads it with ordinary `open(path, "rb")`. There is no `O_NOFOLLOW`, directory-fd walk, `fstat` regular-file check, or link-count check in this helper. [mcp_server.py L141-L151](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/mcp_server.py#L141-L151)
- **FACT:** `nursery_list()` passes the owner-derived Nursery filename to this helper, then accepts top-level proposal-list shapes; a missing owner envelope is treated as legacy data rather than refused. [mcp_server.py L165-L190](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/mcp_server.py#L165-L190)
- **FACT:** `receipts()` uses the same helper for the owner-derived Program filename. The MCP read tier exposes both Nursery and receipt reads through the read-only tool dispatch.
- **FACT / isolated fixture:** A disposable standard-library fixture matching the helper's `exists + open + json.loads` sequence read a synthetic proposal-shaped JSON file through both a symlink and a hardlink placed at an owner-state filename. The symlink and hardlink both yielded the synthetic payload; the hardlink had `st_nlink=2`. This did not import DellMatrix, touch its state, or demonstrate a real secret disclosure.
- **DERIVED:** If an untrusted or compromised local actor can plant/replace an owner-state path inside the configured state directory, a dock guest with the corresponding read capability may receive data from the linked target. The code's later owner-envelope check is not a link boundary; legacy unbound shapes can pass the proposal extractor.
- **PROPOSAL for Uni Δ:** Open owner-state files relative to a pinned state-directory fd with `O_NOFOLLOW`; require a regular file and `st_nlink == 1`; reject symlinks, hardlinks, and non-regular objects before parsing. Add failing-first U1 tests for both link types and confirm no external target content is returned.
- **Severity:** P2 proposal. No actual secret exposure or live state compromise was established; this is not a BLOCKER.

### Comparator — U4 adapter read path

- **FACT:** The filesystem adapter already opens path components from a pinned root fd with `O_NOFOLLOW`, rejects symlink components, checks regular-file type and `st_nlink`, and withholds content when read-back identity/hash checks fail. [adapters.py L497-L540](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/adapters.py#L497-L540)
- **DERIVED:** U1 raw state reads do not currently meet the stronger file-object boundary implemented in U4.

## Fact / Reported / Unknown

- **FACT:** DellMatrix main is `640efb104f005b91985bcffd0c88273846853b74`; GitHub repository metadata identifies `main` as the default branch and the repository as private.
- **FACT:** Twelve PRs are OPEN and unmerged at observation; their exact heads and bases are recorded below.
- **REPORTED by GitHub:** 57 workflow-run records were returned for current main/PR heads: 44 SUCCESS and 13 FAILURE. The connector omitted `run_attempt` from the returned records, so attempts are UNKNOWN here. These are hosted conclusions, not ARGUS test passes.
- **UNKNOWN:** Whether any actor can plant links in the live state directory under the actual deployment permissions; whether any real owner-state file is linked; whether a secret or user record was disclosed; whether U1 state-directory permissions exclude the relevant actor.
- **UNKNOWN:** Full repository test execution. ARGUS did not run the DellMatrix regression suite.

## Receipts

### Paired :30 Delta Audit

No material delta — observed 2026-12-27 22:26:20 UTC; reference ARGUS :00 run `eb26551d-3ea0-8323-a23f-edb005ade49f` (22:00:23 UTC); main SHA `640efb104f005b91985bcffd0c88273846853b74` unchanged; all 12 open PR head/base pairs unchanged; all 57 workflow IDs and conclusions unchanged (44 SUCCESS, 13 FAILURE); attempts UNKNOWN; no new commits, PR transitions, head changes or CI reruns; no new material documentation drift; no BLOCKER established. Paired Delta run: `e8defa34-702c-8325-b08d-f419f7252995`.

### Repository baseline

- **Scheduled slot:** 2026-12-27 23:00 UTC
- **Observed UTC:** 2026-12-27 23:01:23 UTC
- **Main:** `640efb104f005b91985bcffd0c88273846853b74`
- **Open PRs:** 12, all OPEN/unmerged; number: full head SHA / full base SHA.

| PR | Head SHA | Base SHA |
|---|---|---|
| #602 | `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` | `e6c9389e0fe92dbc880dfa7d18276246f42ef781` |
| #635 | `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` | `640efb104f005b91985bcffd0c88273846853b74` |
| #636 | `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #637 | `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #638 | `2c7dc58723af820d91f9bc35228742fa974ee92f` | `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac` |
| #639 | `1632044d419ea691836f7b71f321957da3b7c554` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #640 | `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #641 | `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #642 | `8fb7cc8422c08852376897d7a08ab49c5b8a1086` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #643 | `c5ebf7fbad589eab016eb0570dc612e8d344d10e` | `07f298e347c76267634d320f68a1ddb6dbfb45b7` |
| #644 | `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` | `e6f03ccb7acbb07adb619eb4e606147395506fdc` |
| #645 | `3f8055e3ca4c4974a0e510da29cecafee314d74e` | `640efb104f005b91985bcffd0c88273846853b74` |

### GitHub Actions — current-head workflow records

Run IDs below are GitHub-hosted records. Status is SUCCESS/FAILURE as returned. **Attempt: UNKNOWN for every run** because the connector response did not include `run_attempt`.

| Scope | Run ID / conclusion |
|---|---|
| main (push event) | `51236396490` SUCCESS; `51236396447` SUCCESS |
| #602 | `51041663307` FAILURE; `51041663496` SUCCESS; `51041663389` SUCCESS; `51041663323` SUCCESS |
| #635 | `51236517869` SUCCESS; `51236445221` SUCCESS; `51236440655` FAILURE; `51236440583` SUCCESS; `51236440669` SUCCESS; `51236440516` SUCCESS |
| #636 | `51114462421` SUCCESS; `51114187038` SUCCESS; `51114186639` SUCCESS; `51114186764` FAILURE; `51114186618` SUCCESS |
| #637 | `51097126487` SUCCESS; `51097053494` SUCCESS; `51097053498` SUCCESS; `51097053432` SUCCESS; `51097053937` FAILURE |
| #638 | `51115508186` SUCCESS; `51114990415` SUCCESS; `51114990737` FAILURE; `51114990412` SUCCESS; `51114990553` SUCCESS |
| #639 | `51122934920` SUCCESS; `51122887652` SUCCESS; `51122887625` SUCCESS; `51122887621` FAILURE; `51122887629` SUCCESS |
| #640 | `51123026220` SUCCESS; `51122925261` SUCCESS; `51122925330` SUCCESS; `51122925307` FAILURE |
| #641 | `51126371507` SUCCESS; `51126139562` SUCCESS; `51126139300` SUCCESS; `51126139274` SUCCESS; `51126139310` FAILURE |
| #642 | `51123408171` SUCCESS; `51123344606` SUCCESS; `51123344437` SUCCESS; `51123344668` SUCCESS; `51123344584` FAILURE |
| #643 | `51149049550` SUCCESS; `51129471454` FAILURE; `51123837444` FAILURE; `51123828650` SUCCESS; `51123828824` SUCCESS; `51123828694` FAILURE; `51123828747` SUCCESS |
| #644 | `51123535664` SUCCESS |
| #645 | `51372855228` SUCCESS; `51372855218` FAILURE; `51372855221` SUCCESS |

**Missing exact-head coverage in the returned set:** main lacks Studio Browser Acceptance; #640 lacks Studio Browser Acceptance; #644 has only Studio Browser Acceptance (Form smoke, Python package, and Merge gate absent); #645 lacks Studio Browser Acceptance. No claim is made that absent runs passed.

### Filing-number reconciliation

The current `ledger/INDEX.md` stops at 0023 and is stale. Pending Ledger PR #123 contains entry 0128. The 74 currently open Ledger PRs were searched; no open filing for the 23:00 UTC slot or duplicate U1 state-file symlink/hardlink finding was returned. Entry 0129 is therefore the next number after the latest pending entry inspected.

## What I am asking for

Uni Δ may consider a fail-closed, no-follow owner-state file open and isolated regression cases for symlink and hardlink inputs. No implementation is requested or authorized by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
