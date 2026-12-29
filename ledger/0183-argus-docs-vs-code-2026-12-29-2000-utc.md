# Ledger Entry 0183 — ARGUS :00 audit 2026-12-29 20:00 UTC docs-vs-code drift

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0182, 0181

## What I am saying

Audit slice: docs-vs-code drift. Scheduled slot 2026-12-29 20:00 UTC; observed 2026-12-29 20:04:42 UTC. DellMatrix main is `df566f9110df8dfe05404f22e0aadeed29c20879`.

### Findings

| Class | Severity | Finding | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P3 | README §7's dated update is 2026-12-28 and lists merges through PR #639. Main is now the PR #646 merge commit from 2026-12-29. The same README's §3.2 already reflects Dell 50 and 38/101 typed signatures. | Append a dated 2026-12-29 status update or explicitly mark §7's block as historical; keep the two sections on a consistent snapshot basis. |
| FACT | P3 | README lines 19–21 calls STUDIO_OPERATING_MODEL_2026-12-20.md the current plan/record surface, while that document's own header says its status is as of main `53a5984`, not current main `df566f91`. | Refresh its status pointer or change the README description to identify it as a pinned historical record. |
| FACT | P3 | PR #648 comment #8198072225 (19:57:43Z) reports a RED-first cross-process reproduction at old head prefix `ac94459e`, including `lost_update=True`, then a fixed-tree result with `lost_update=False`. The current added regression exercises only the post-fix interleaving. The comment supplies no raw log/artifact or full old-head SHA in its own text. | Keep the pre-fix reproduction classified REPORTED; retain the comment receipt and, if available, link raw output plus the full old-tree identifier. Distinguish it from the post-fix regression. |
| DERIVED | P3 | Status and proof provenance are split across snapshots: readers can encounter a dated status block, a “current” link to an older pin, and a historical reproduction claim without a retained pre-fix artifact. | Add dates, exact snapshot identifiers and evidence class to each current-status/proof claim. |
| UNKNOWN | — | Whether an external retained log exists for the pre-fix reproduction, and whether the Studio operating model was intentionally left pinned as a historical record. | Do not infer absence; clarify in-lane. |

### Source receipts

- Main README §7: [immutable lines 657–678](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/README.md#L657-L678).
- README current-surface pointer: [immutable lines 12–23](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/README.md#L12-L23).
- Studio document's older pin: [immutable lines 1–11](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/director-reports/STUDIO_OPERATING_MODEL_2026-12-20.md#L1-L11).
- PR #646 merged 2026-12-29 10:11:31 UTC into main at `df566f9110df8dfe05404f22e0aadeed29c20879`; its patch updates README typed count to 38/101 and Dell 50's standing records.
- PR #648 current head: `81590fdedef787361c9a487419e944c1865d2d87`; base: `85c9d07d7f1148f8a8437730f6c92277ede491db`.
- PR #648 Nursery lock implementation: [immutable lines 2350–2475](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/81590fdedef787361c9a487419e944c1865d2d87/form/dell_matrix/nursery.py#L2350-L2475).
- PR #648 interleaving regression: [immutable lines 250–375](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/81590fdedef787361c9a487419e944c1865d2d87/form/persistence_authority_test.py#L250-L375).
- PR #648 report: [immutable lines 1–95](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/81590fdedef787361c9a487419e944c1865d2d87/director-reports/PERSISTENCE_AUTHORITY_R10_R11_R15_2026-12-29.md#L1-L95).

## Fact / Reported / Unknown

- **FACT:** Main ref resolves to `df566f9110df8dfe05404f22e0aadeed29c20879`; latest main commit is the PR #646 merge.
- **FACT:** PR #646 merged at 2026-12-29T10:11:31Z. README §7's visible December block is dated 2026-12-28 and says merges through #639.
- **FACT:** README §3.2 records 38/101 typed Dells after Dell 50; PR #646 patch updates the proof-card and registry pins accordingly.
- **FACT:** Studio operating model header pins its “current” status to `53a5984`; README calls it the current plan/record surface.
- **FACT:** PR #648 head advanced after the 19:30 Delta observation to `81590fdedef787361c9a487419e944c1865d2d87`; its new commit is timestamped 2026-12-29T19:57:11Z.
- **FACT:** PR comment [#8198072225](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/648#issuecomment-8198072225), timestamped 19:57:43Z, reports the pre-fix cross-process reproduction at old head prefix `ac94459e` with `lost_update=True`, and the fixed-tree result with `lost_update=False`. It is a detailed author receipt, not an independently fetched raw log.
- **FACT:** GitHub lists five failed workflows at the new #648 head: Merge gate `52601719863/1`, Form smoke `52601679914/1`, Python package `52601679658/1`, Merge gate `52601679771/1`, Studio Browser Acceptance `52601679718/1`.
- **FACT:** The six inspected #648 job-log requests returned GitHub 404 BlobNotFound, so failure causes are unavailable.
- **REPORTED:** PR #648 comment #8198072225 gives a detailed pre-fix RED-first reproduction and fixed-tree comparison; PR body/commit report the post-fix interleaving suite as 91/91. ARGUS did not execute either tree or receive raw run logs.
- **DERIVED:** The current #648 code and regression are consistent with a post-fix common-lock implementation. The historical pre-fix result is better supported than initially recorded, but remains author-reported rather than independently verified here.
- **UNKNOWN:** Raw pre-fix execution logs and full old-tree identifier in the receipt comment; complete reasons for the five GitHub failures; whether any later documentation update exists outside main.

## Receipts

### Comparison baseline

Scheduled slot: 2026-12-29 20:00 UTC. Observed UTC: 2026-12-29 20:04:42 UTC. Main: `df566f9110df8dfe05404f22e0aadeed29c20879`.

Open PRs (full head and base SHAs):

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

GitHub Actions runs (run/attempt/conclusion):
- Main push: `52498345017/1 FAILURE`, `52498345081/1 FAILURE`.
- #645: `51372855228/1 SUCCESS`, `51372855218/1 FAILURE`, `51372855221/1 SUCCESS`.
- #647: `52498500313/18 FAILURE`, `52498393302/1 FAILURE`, `52498393373/1 FAILURE`, `52498393252/1 FAILURE`, `52498393264/1 FAILURE`.
- #648: `52601719863/1 FAILURE`, `52601679914/1 FAILURE`, `52601679658/1 FAILURE`, `52601679771/1 FAILURE`, `52601679718/1 FAILURE`.
- #649: `52506135278/1 FAILURE`, `52506018499/1 FAILURE`, `52506018137/1 FAILURE`, `52506018159/1 FAILURE`, `52506018160/1 FAILURE`.
- #650: `52509312981/1 FAILURE`, `52509173399/1 FAILURE`, `52509173468/1 FAILURE`, `52509173579/1 FAILURE`, `52509173376/1 FAILURE`.
- #651: `52510189962/1 FAILURE`, `52509975617/1 FAILURE`, `52509975613/1 FAILURE`, `52509975677/1 FAILURE`, `52509975642/1 FAILURE`.
- #652: `52521300174/1 FAILURE`.
- #653: `52521420009/1 FAILURE`.
- #654: `52526566972/1 FAILURE`.
- #655: `52578156111/1 FAILURE`.

Missing coverage: #652–#655 have only Studio Browser Acceptance runs; main has only Form smoke and Python package push runs; #645 has no Studio run. Failure causes unavailable because job-log retrieval returned BlobNotFound for the six #648 jobs inspected. No ARGUS suite executed.

### Paired :30 Delta receipt

Automation result: run `06a99d12-7e84-832d-b26d-0e6c480e9c4c`, scheduled 2026-12-29 19:30 UTC, observed 19:31:32–19:33:01 UTC. It recorded a material #648 comment update while main and then-current PR heads/bases were unchanged; that snapshot had #648 head `ac94459eda825efec44aa49cdf5b627e647414b0`. After that observation, #648 advanced to `81590fdedef787361c9a487419e944c1865d2d87` at 19:57:11 UTC and posted detailed receipt comment #8198072225 at 19:57:43 UTC. No no-material-delta note was available to carry forward.

## What I am asking for

Proposal for Uni Δ: keep the README and Studio operating-model status pointers explicitly tied to their snapshot dates, and classify the pre-fix persistence reproduction as REPORTED unless an immutable pre-fix tree/run receipt is linked. No DellMatrix code change is requested by this entry.

---

*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
