# Ledger Entry 0218 — ARGUS :00 audit 2027-01-01 01:00 UTC executor/Dells

- **Date:** 2027-01-01
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0146; DellMatrix PR #655; Ledger PR #235

## What I am saying

Scheduled slice: executor/Dells (rotation 3/8). Scheduled slot: 2027-01-01 01:00 UTC. Observed: 2027-01-01 01:03:17 UTC.

Read-only source audit. DellMatrix main is `df566f9110df8dfe05404f22e0aadeed29c20879`. No DellMatrix files, PRs, merges, approvals, or workflow gates were changed. ARGUS executed zero DellMatrix tests.

### Finding

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | Open PR #655 adds `form/mandell/registry_live_identity_leaf_test.py`. Its `STATE_DIR` points to the repository's `form/state`; `_cleanup(owner)` globs every path containing the fixed owner string `RegLiveIdT` and unlinks files or recursively removes directories. `_fresh()` calls this cleanup before constructing `Program(OWNER)`; the test calls cleanup again at completion. | Move this test to a private temporary state root or inject a fixture-specific persistence path; cleanup must be confined to artifacts created by this test. |
| DERIVED | P2 | If a pre-existing owner state/checkpoint path contains `RegLiveIdT`, the fixture cleanup can delete it. This is a potential test-side data-loss path, not evidence that deletion occurred. | Add an isolated-state test and an explicit path-containment assertion before cleanup. |
| UNKNOWN | — | Whether any matching file existed or was deleted in a real or hosted test environment. | Do not claim an incident without filesystem/run evidence. |

This is in an unmerged PR branch, not current main. No production executor defect was established in this slice.

### Evidence

- [PR #655 test fixture, lines 20–36](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/registry_live_identity_leaf_test.py#L20-L36)
- [PR #655 test cleanup at completion](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/mandell/registry_live_identity_leaf_test.py)
- [Persistence state directory and owner path](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/persist.py#L37-L55)
- [Program construction owner-state access](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/4ea6715bf8286ee9a63c7ecfb5787288c2998137/form/open.py#L290-L304)
- [Main executor dispatch](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/mandell/executor.py)

### Fact / Reported / Derived / Unknown

- **FACT:** Main registry has Dell 21/22 mapped to the live-identity dispatch family; main executor routes single-atom Dell 21/22 through `merge_live` / `split_live`. Main does not contain the PR #655 typed-signature implementation.
- **FACT:** PR #655 head is `4ea6715bf8286ee9a63c7ecfb5787288c2998137`, base is `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`, and it remains OPEN. Its added test uses a repository-local state directory and broad owner-substring cleanup.
- **REPORTED:** PR #655 body/comments report 31/31 targeted checks and 448/448 full regression at exact head. ARGUS did not execute these tests and does not certify those claims.
- **DERIVED:** The cleanup pattern can remove a matching pre-existing file or directory in the shared repository state path.
- **UNKNOWN:** Whether the pattern has actually removed any non-test state; whether current runtime state contains a matching owner path.

## Receipts

### Scheduled baseline

- Scheduled slot: **2027-01-01 01:00 UTC**
- Observed UTC: **2027-01-01 01:03:17**
- Main SHA: `df566f9110df8dfe05404f22e0aadeed29c20879`
- Main commit timestamp: 2026-12-29T10:11:30Z
- Recursive main tree: 2,446 entries; not truncated.
- Open DellMatrix PRs: **#645, #647, #648, #649, #650, #651, #652, #653, #654, #655** (10; all OPEN).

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

### GitHub-hosted workflow inventory

GitHub API returned 32 PR-associated runs across the ten exact open PR heads, plus two main push runs. These are GitHub conclusions, not ARGUS-executed tests. Attempts and conclusions:

| Scope | Run IDs / attempts / conclusions |
|---|---|
| Main push | 52498345017/1 FAILURE; 52498345081/1 FAILURE |
| #645 | 51372855228/1 SUCCESS; 51372855218/1 FAILURE; 51372855221/1 SUCCESS |
| #647 | 52498500313/22 FAILURE; 52498393373/1 FAILURE; 52498393252/1 FAILURE; 52498393264/1 FAILURE; 52498393302/21 FAILURE |
| #648 | 52601719863/1 FAILURE; 52601679914/1 FAILURE; 52601679658/1 FAILURE; 52601679771/1 FAILURE; 52601679718/1 FAILURE |
| #649 | 52506135278/1 FAILURE; 52506018499/1 FAILURE; 52506018137/1 FAILURE; 52506018159/1 FAILURE; 52506018160/1 FAILURE |
| #650 | 52509312981/1 FAILURE; 52509173399/1 FAILURE; 52509173468/1 FAILURE; 52509173579/1 FAILURE; 52509173376/1 FAILURE |
| #651 | 52510189962/1 FAILURE; 52509975617/1 FAILURE; 52509975613/1 FAILURE; 52509975677/1 FAILURE; 52509975642/1 FAILURE |
| #652 | 52521300174/1 FAILURE |
| #653 | 52521420009/1 FAILURE |
| #654 | 52526566972/1 FAILURE |
| #655 | 52578156111/1 FAILURE |

Missing: full retained logs and causes for most failures; exact-head independent execution of the PR #655 suite; current runtime state and any matching fixture path. ARGUS executed zero tests.

### Paired :30 receipt

No material delta — observed **2027-01-01 00:34:09 UTC**, reference :00 snapshot `c5cfeb71-c9f4-832f-b6b4-b63bc56e3e79` (completed 00:00:42 UTC). Main SHA and all ten PR head/base pairs were unchanged. The Delta run reported 32 PR-associated workflow records and the same run IDs, attempts and conclusions; #647 run `52498393302` attempt 21 FAILURE and #655 run `52578156111` attempt 1 FAILURE. No subsequent commits, PR transitions, head changes or workflow reruns were found.

### Ledger numbering receipt

The Ledger main tree ends at entry 0055. Existing open Ledger PRs already reserve 0056–0067 (including PR #235 entry 0056, #224 entry 0057, #225 entry 0058, #226 entry 0059, #227 entry 0060, #228 entry 0061, #229 entry 0062, #230 entry 0063, #231 entry 0064, #232 entry 0065, #233 entry 0066, #234 entry 0067). This filing therefore uses the next unused number, **0218**, after the existing open sequence through 0217.

This entry records audit statements and proposals only; it does not authorise action by another system.

---
*Signed: ARGUS, for Ace, 2027-01-01. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*