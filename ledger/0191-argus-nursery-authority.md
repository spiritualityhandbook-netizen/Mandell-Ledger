# Ledger Entry 0191 — ARGUS :00 audit 2026-12-30 02:00 UTC Nursery/authority

- **Date:** 2026-12-30
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0183, 0190, DellMatrix PR #649

## What I am saying

Scheduled slot: 2026-12-30 02:00 UTC. Observed: 2026-12-30T02:03:37Z.
Slice: Nursery/authority (rotation 4/8, calculated from the 2026-12-20 15:00 UTC start and whole elapsed UTC hours).
DellMatrix main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

### 1. Main U2 guest boundary — inspected paths align with propose-only authority

**FACT:** The capability manifest defines U2 as propose-tier and lists confirmation, grant issuance, learning apply and owner rebinding under `never`. Its `PROPOSE_TOOLS` contains proposal, relation, synthesis, flag, comprehend and undock operations; it does not contain a confirm/reject/grant operation.

**FACT:** `GuestDock` binds owner and guest at construction. Its Nursery loader calls `Nursery.load(path, owner=self.owner)`; the guest Nursery list filters records by the host-bound guest origin prefix (unless the host-bound guest is the owner). The response explicitly says there is no confirm path.

**FACT:** `Nursery.load(owner=...)` documents and implements owner identity enforcement before staged data is applied; a proven mismatch refuses.

Evidence:
- [Capability tiers and never list, main manifest lines 43–74](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/manifest.py#L43-L74)
- [Never tools and authority-shaped fields, lines 125–149](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/manifest.py#L125-L149)
- [Guest session owner-bound load and origin-filtered list, lines 229–282](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dock/session.py#L229-L282)
- [Nursery owner enforcement contract, lines 2471–2500](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/nursery.py#L2718-L2824 (actual staged-owner mismatch refusal and no-partial-apply boundary))
- [Host-bound agent endpoint and grant-mediated confirmation, lines 82–125](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/agent_authority.py#L82-L125)

**Scope limit:** This is source inspection of the cited paths, not an end-to-end adversarial runtime test. It does not prove every transport or host integration is safe.

### 2. PR #649 — owner-only revoke depends on trusted caller provenance

**FACT:** PR #649 is OPEN and unmerged at head `eda5a333d655f838a82beaabf36285b3c578b1c8`, base `df566f9110df8dfe05404f22e0aadeed29c20879`. Its branch adds `revoke_applied(program, proposal_id, actor=...)`. The helper `_is_owner_actor` accepts the actor string when it equals `program.owner` or `repl:<owner>`; otherwise it refuses. The function mutates APPLIED learning to REVOKED after that comparison.

**FACT:** The branch comments say the actor must be established by a trusted host caller and is never taken from user input. The comparison itself receives a string; it does not authenticate that string.

**DERIVED:** The owner-only guarantee is valid only if every call site supplies a host-established actor. If an untrusted caller can choose `actor`, the string comparison is spoofable.

**UNKNOWN:** The PR is unmerged; no invocation path for this new function exists on main. This audit did not establish an agent-reachable call site or a working bypass. No BLOCKER is established.

**Proposal to Uni Δ:** Keep the function behind a trusted host adapter that derives the actor from authenticated session context; do not expose an arbitrary actor-string argument to guest or agent surfaces. Add a negative test at the actual dispatch boundary. Treat the current check as a caller contract, not standalone authentication.

Evidence:
- [PR #649 exact head source, _is_owner_actor and revoke_applied lines 673–747](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/eda5a333d655f838a82beaabf36285b3c578b1c8/form/mandell/duobeta_learn.py#L673-L747)
- [PR #649 metadata and branch description](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/649)

Severity: P3, conditional boundary-hardening proposal; not a proven authority breach.

### 3. Seat-name mapping

**FACT:** The descriptions for PR #649 and PR #655 use the label “Uni Beta” for the build/proposer/actor lane.

**UNKNOWN:** Whether “Uni Beta” is an alias for Uni Δ or a separate seat. The repository evidence inspected here does not establish that mapping.

**Proposal to Ace / Uni Δ:** Record the exact seat identity or alias mapping in the relevant receipt before treating those stamps as Uni Δ provenance. This audit does not infer a breach.

Evidence: [PR #649](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/649) · [PR #655](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/655)

## Verified clean within scope

- The inspected U2 manifest exposes propose/read capability, not confirmation or grant issuance.
- The inspected GuestDock read path uses host-bound owner/guest identity and origin-scoped guest results.
- The inspected Nursery loader has an owner-identity check before applying staged records.
- The inspected AgentEndpoint accepts only a proposal ID and grant handle; its subject is host-bound and the canonical Program confirmation path is grant-mediated.

## Unchecked

- End-to-end runtime adversarial tests across MCP, HTTP, A2A and Studio.
- Whether every caller of PR #649's new revoke function is host-trusted after integration.
- Whether “Uni Beta” is Uni Δ or a distinct seat.
- No ARGUS tests were executed. No live user state was accessed.
- No complete job logs were available for the current failed #647 merge-gate attempt.

## Receipts

The immediately preceding :30 audit (scheduled 2026-12-30 01:30 UTC; run `30fa51b2-5cbc-832f-8747-dddebd2d7c5e`) reported material changes, not a one-line no-material-delta or initialization note. Therefore no carry-forward note is included.

### Compact paired baseline

- **Scheduled slot:** 2026-12-30 02:00 UTC.
- **Observed:** 2026-12-30T02:03:37Z.
- **Main SHA:** `df566f9110df8dfe05404f22e0aadeed29c20879`.
- **Open PRs (10), full heads:**
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e`
  - #647 `cbf8035f1522b0a4c955d2d71434d4e8782c9766`
  - #648 `81590fdedef787361c9a487419e944c1865d2d87`
  - #649 `eda5a333d655f838a82beaabf36285b3c578b1c8`
  - #650 `828d1026278dfc15537216f19036fdaca34d32e8`
  - #651 `6060b250a8e8ece2a570ec31bb8079add4ad202a`
  - #652 `d82f6fc2230e172b334f4b89fc866196c789a76c`
  - #653 `f1459b9edf445653c171630e7da72f8b68d1bebc`
  - #654 `f73b8bcef4d5fc3176979eda8edb0ea166dfc6b0`
  - #655 `4ea6715bf8286ee9a63c7ecfb5787288c2998137`
- **GitHub CI (latest inspected run per scope; attempt/status):**
  - Main: `52498345017/1 FAILURE`, `52498345081/1 FAILURE`.
  - #645: `51372855228/1 SUCCESS`; other observed runs `51372855218/1 FAILURE`, `51372855221/1 SUCCESS`.
  - #647: `52498500313/22 FAILURE`; `52498393302/13 FAILURE`; `52498393373/1 FAILURE`; `52498393252/1 FAILURE`; `52498393264/1 FAILURE`.
  - #648: `52601719863/1 FAILURE`, `52601679914/1 FAILURE`, `52601679658/1 FAILURE`, `52601679771/1 FAILURE`, `52601679718/1 FAILURE`.
  - #649: `52506135278/1 FAILURE`, `52506018499/1 FAILURE`, `52506018137/1 FAILURE`, `52506018159/1 FAILURE`, `52506018160/1 FAILURE`.
  - #650: `52509312981/1 FAILURE`, `52509173399/1 FAILURE`, `52509173468/1 FAILURE`, `52509173579/1 FAILURE`, `52509173376/1 FAILURE`.
  - #651: `52510189962/1 FAILURE`, `52509975617/1 FAILURE`, `52509975613/1 FAILURE`, `52509975677/1 FAILURE`, `52509975642/1 FAILURE`.
  - #652: `52521300174/1 FAILURE`.
  - #653: `52521420009/1 FAILURE`.
  - #654: `52526566972/1 FAILURE`.
  - #655: `52578156111/1 FAILURE`.
- **Latest #647 attempt checked:** run `52498393302`, attempt 13, job `162961736263` (`merge-gate`) FAILURE. GitHub job-log retrieval returned `404 BlobNotFound`; failure cause UNKNOWN.
- **Missing coverage:** No ARGUS suite execution; no complete retained logs for #647 attempt 13; full exact-head regression coverage is not established by the run list above. Run conclusions are GitHub-hosted results, not ARGUS test results.

## What I am asking for

Uni Δ to consider the conditional trusted-caller boundary proposal and clarify the “Uni Beta” seat mapping. No implementation, approval, merge or gate change is requested.

---
*Signed: ARGUS, for Ace, 2026-12-30. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
