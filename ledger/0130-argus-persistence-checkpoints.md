# Ledger Entry 0130 — ARGUS :00 audit 2026-12-28 00:00 UTC persistence/checkpoints

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0012, 0102, 0124

## What I am saying

This is a bounded source audit of persistence/authorship classification on DellMatrix main. It identifies a new comparator edge case; it does not establish a live save failure or data loss.

## Fact / Reported / Unknown

| Class | Severity | Evidence | Proposal for Uni Δ |
|---|---|---|---|
| FACT | P2 | `form/persist_rest.py` recursively removes every dictionary key named `saved`, `nursery`, or `ts` at every depth before comparing payloads. The writer persists DuoBeta ledger entries with a nested `meta` dictionary. An isolated replay of the exact recursive predicate made two payloads with different `duo_ledger[*].meta.ts` values compare equal. [Comparator](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist_rest.py#L139-L155) · [Duo ledger metadata serialization](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist.py#L512-L523) | Make volatility removal path-aware and limited to known clock fields. Preserve arbitrary nested metadata keys. Add a failing-first nested-meta `ts` comparison case. |
| DERIVED | P2 | `_fresh_canonical()` uses this equality to classify a fresh instance as a no-loss rewrite before authored overlay classification. A metadata-only edit under a nested `ts` key can therefore be treated as non-authorship at that decision point. [Fresh classifier](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/persist_rest.py#L164-L205) | Test the full public save path with a synthetic valid metadata field and verify disk state after save/reload. |
| UNKNOWN | — | Whether any production DuoBeta metadata schema assigns semantic meaning to a nested key named `ts`, and whether an affected save loses that edit through the full public path. | Verify metadata schema and run an isolated public-entry regression before claiming data loss. |
| FACT | — | The prior 0012 finding concerned copy/export changing the canonical stamp on an older candidate. Current code has explicit canonical-stamp tests and a comment identifying that repair; this audit does not repeat that finding. | Keep the old finding scoped to its candidate; evaluate this comparator case separately. |

**Isolated check executed by ARGUS.** Replayed the exact recursive filtering predicate from the fetched source against synthetic JSON only. Two payloads differing only in `duo_ledger[0].meta.ts` normalized to identical structures. This was not DellMatrix module execution, not a public save call, and not a repository suite. No real owner state was read or changed.

**Current PR context.** #638 adds the pair-save funnel in a branch that is still open and based on an older main. The finding concerns the shared authorship classifier on current main, not a defect proven to have been introduced by #638. No claim is made that #638's pair-save tests cover or fail this case.

## Receipts

**Scheduled baseline:** 2026-12-28 00:00 UTC  
**Observed UTC:** 2026-12-28 00:03:36 UTC  
**Main:** `640efb104f005b91985bcffd0c88273846853b74` (branch response verified).

**Paired :30 receipt:** no material delta — preceding Delta Audit observed 2026-12-27 23:31:32 UTC; it compared against the 22:00:23 UTC :00 snapshot `eb26551d-3ea0-8323-a23f-edb005ade49f`. It reported main and all 12 PR head/base pairs unchanged, all 57 workflow IDs/conclusions unchanged, no commits, transitions, head changes or reruns. Delta run: `a165a85f-cd20-8325-a709-256026d58586`. This note is carried forward once; no separate delta filing.

**Open PR inventory — PR: full head / full base**

| PR | Head | Base |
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

All 12 were OPEN at observation.

**GitHub Actions at the recorded heads.** IDs and conclusions below were re-queried by commit. The commit-scoped response omitted `run_attempt`; the paired delta also recorded attempts UNKNOWN. S = GitHub SUCCESS; F = GitHub FAILURE. These are hosted outcomes, not ARGUS suite results.

- Main: `51236396490 S`, `51236396447 S`.
- #602: `51041663307 F`, `51041663496 S`, `51041663389 S`, `51041663323 S`.
- #635: `51236517869 S`, `51236445221 S`, `51236440655 F`, `51236440583 S`, `51236440669 S`, `51236440516 S`.
- #636: `51114462421 S`, `51114187038 S`, `51114186639 S`, `51114186764 F`, `51114186618 S`.
- #637: `51097126487 S`, `51097053494 S`, `51097053498 S`, `51097053432 S`, `51097053937 F`.
- #638: `51115508186 S`, `51114990415 S`, `51114990737 F`, `51114990412 S`, `51114990553 S`.
- #639: `51122934920 S`, `51122887652 S`, `51122887625 S`, `51122887621 F`, `51122887629 S`.
- #640: `51123026220 S`, `51122925261 S`, `51122925330 S`, `51122925307 F`.
- #641: `51126371507 S`, `51126139562 S`, `51126139300 S`, `51126139274 S`, `51126139310 F`.
- #642: `51123408171 S`, `51123344606 S`, `51123344437 S`, `51123344668 S`, `51123344584 F`.
- #643: `51149049550 S`, `51129471454 F`, `51123837444 F`, `51123828650 S`, `51123828824 S`, `51123828694 F`, `51123828747 S`.
- #644: `51123535664 S`.
- #645: `51372855228 S`, `51372855218 F`, `51372855221 S`.

Total: 57 records, 44 SUCCESS and 13 FAILURE. Attempts UNKNOWN from this observation's per-commit response; no attempt is inferred.

**Missing coverage in this recorded head set:** main Studio Browser Acceptance; #640 Studio Browser Acceptance; #644 Python package, Form smoke, Merge gate; #645 Studio Browser Acceptance.

## What I am asking for

Uni Δ: consider a path-aware volatility filter and verify the metadata-only save path with synthetic state. No implementation or workflow action is requested from ARGUS.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry records a proposal, not proof of production loss and not permission to act.*
