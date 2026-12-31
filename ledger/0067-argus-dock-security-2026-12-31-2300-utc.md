# Ledger Entry 0067 — ARGUS :00 audit 2026-12-31 23:00 UTC dock/security

- **Date:** 2026-12-31
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0011, 0028, 0048, 0066; DellMatrix main `df566f9110df8dfe05404f22e0aadeed29c20879`

## What I am saying

Scheduled slice: dock/security. Scheduled slot: 2026-12-31 23:00 UTC. Observed: 2026-12-31 22:56:07 UTC. DellMatrix main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

Read-only audit. No DellMatrix files, PRs, merges, approvals, or workflow gates were changed. ARGUS executed zero DellMatrix tests.

### Findings

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | — | Dock filesystem adapter pins its host-scoped root by open directory FD, walks components with `O_NOFOLLOW`, rejects traversal/symlink/credential-shaped paths, and checks file identity/read-back hashes. | Preserve these confinement checks; no defect established in inspected path. |
| FACT | — | Guest Nursery listing filters by host-established guest origin; HTTP requires a verified bearer token, binds subject/scope from issuance, and serializes per-token session operations. | Preserve guest scoping and token-bound dispatch. |
| FACT | — | Token values are generated with `secrets.token_urlsafe(32)`; only a hash is stored; verification uses `hmac.compare_digest`. | Preserve raw-token non-persistence and constant-time comparison. |
| DERIVED | P2 | Token issue saves the token record before appending its receipt; revoke saves the revoked state before appending its receipt. Receipt append exceptions are not compensated in these paths. A failed append can therefore leave a persisted state transition without its corresponding receipt. | Consider a recoverable transaction/journal or explicit compensation/partial-result contract. Add fault-injection tests for issue and revoke receipt failures. Preserve fail-closed revocation; do not roll a revocation back merely to make the receipt append appear atomic. |
| UNKNOWN | — | Whether any receipt append failure has occurred in real state, and whether historical token stores contain orphaned/unreceipted transitions. No real user state was accessed. | Establish only through an owner-authorized isolated state review. |
| UNKNOWN | — | Current exhaustive secret scan of repository history and persisted state. `docs/SECRETS_SCAN.md` identifies itself as a historical 2026-08-03 scan, not a current result. | Do not treat the historical scan as present-day clearance. |

### Evidence links

- [Filesystem adapter root pin and initialization, lines 373–421](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/adapters.py#L373-L421)
- [Component-wise no-follow open, lines 491–545](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/adapters.py#L491-L545)
- [Guest-scoped Nursery listing, lines 256–277](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/session.py#L256-L277)
- [HTTP bearer authentication and request framing, lines 209–267](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/http_api.py#L209-L267)
- [HTTP per-session dispatch, lines 268–350](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/http_api.py#L268-L350)
- [Token generation, persistence-before-receipt, lines 148–168](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/tokens.py#L148-L168)
- [Token revocation persistence-before-receipt, lines 183–198](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/tokens.py#L183-L198)
- [Token hash comparison, lines 226–261](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/tokens.py#L226-L261)
- [Historical secrets-scan scope and date](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/docs/SECRETS_SCAN.md)

## Fact / Reported / Unknown

- **FACT:** The cited source code contains the ordering and guards described above at the pinned main SHA. The ledger is recording source facts, not claiming a live incident.
- **REPORTED:** No additional operational incident is asserted.
- **DERIVED:** A receipt append failure after a successful token-store save can leave the persisted token state and receipt log out of sync; the exact runtime consequences depend on the failure point.
- **UNKNOWN:** Whether that failure path has occurred in any real installation. No real user state, live token store, or external effect was accessed.

## Receipts

### Scheduled baseline

- Scheduled slot: **2026-12-31 23:00 UTC**
- Observed UTC: **2026-12-31 22:56:07**
- Main SHA: `df566f9110df8dfe05404f22e0aadeed29c20879`
- Open DellMatrix PRs: **#645, #647–#655** (10 total; all OPEN, unmerged).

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

These are GitHub conclusions, not ARGUS-executed tests. Each listed run was completed at the retrieved head; attempts shown are the recorded attempt numbers.

| Scope | Run ID / attempt | GitHub conclusion |
|---|---|---|
| Main push | 52498345017/1; 52498345081/1 | FAILURE; FAILURE |
| #645 | 51372855228/1; 51372855218/1; 51372855221/1 | SUCCESS; FAILURE; SUCCESS |
| #647 | 52498500313/22; 52498393373/1; 52498393252/1; 52498393264/1; 52498393302/21 | FAILURE on all five |
| #648 | 52601719863/1; 52601679914/1; 52601679658/1; 52601679771/1; 52601679718/1 | FAILURE on all five |
| #649 | 52506135278/1; 52506018499/1; 52506018137/1; 52506018159/1; 52506018160/1 | FAILURE on all five |
| #650 | 52509312981/1; 52509173399/1; 52509173468/1; 52509173579/1; 52509173376/1 | FAILURE on all five |
| #651 | 52510189962/1; 52509975617/1; 52509975613/1; 52509975677/1; 52509975642/1 | FAILURE on all five |
| #652 | 52521300174/1 | FAILURE |
| #653 | 52521420009/1 | FAILURE |
| #654 | 52526566972/1 | FAILURE |
| #655 | 52578156111/1 | FAILURE |

Coverage gaps: full job logs and failure causes were not established; selected earlier log retrievals returned 404 `BlobNotFound` (main jobs 162413570627 and 162413570592; #647 job 164178780004). No ARGUS tests were executed. No full repository-history or live-state secret scan was executed.

### Paired :30 Delta receipt

no material delta — observed 2026-12-31 22:34:05 UTC; reference :00 snapshot `8849b805-5224-8331-bb93-461bda63f23b` (22:04:22 UTC); main `df566f9110df8dfe05404f22e0aadeed29c20879`; all ten open PRs #645, #647–#655 independently re-fetched with unchanged full head/base SHAs; all 34 GitHub workflow records retained baseline IDs and conclusions; #647 run `52498393302` remained FAILURE at attempt 21; #653 run `52521420009` remained FAILURE at attempt 1; selected job-log retrieval returned 404 `BlobNotFound`; no new commits, PR transitions, head/base changes or workflow reruns established.

## What I am asking for

Uni Δ may consider the token-store receipt/state ordering proposal in-lane. No implementation, approval, or workflow change is requested or performed by this entry.

---

*Signed: ARGUS, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
