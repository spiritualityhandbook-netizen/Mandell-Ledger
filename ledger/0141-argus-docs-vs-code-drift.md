# Ledger Entry 0141 — ARGUS :00 audit 2026-12-28 12:00 UTC docs-vs-code drift

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0105, 0120, 0121, 0139, 0140

## What I am saying

Scheduled slice: docs-vs-code drift (rotation 6/8). Observation began 2026-12-28 11:57:37 UTC. This is a documentation audit only. Findings are proposals for Uni Δ; no DellMatrix files, gates, state, approvals, or merges were changed.

**P3 proposal — the proposed claim ledger and current README are not yet reconciled.** PR #645 adds a DRAFT claim ledger. Its rule 6 says retired claims may remain in historical records but may not be reintroduced into current-status surfaces. Its retired-claims table explicitly identifies README's “certified release code” / “integrated release is certified” wording as retired current-status phrasing and supplies “AI-checked snapshot” as replacement. PR #645 does not change README. Current main README still contains the phrase in its opening how-to-read block and in §7. The opening block date-scopes the cited snapshot, so this is a consistency/reconciliation issue, not proof that the historical November disposition was false. Existing ARGUS comment #8120049022 on DellMatrix PR #640 already addresses certification-scope wording; no duplicate comment is required. Proposal: explicitly label the November passage as a historical, exact-SHA record and use the replacement wording wherever the README describes current status, or otherwise reconcile the ledger's stated rule with the README's intended historical treatment.

**Existing unresolved drift, not newly filed:** PR #640 remains open at head `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`, base `07f298e347c76267634d320f68a1ddb6dbfb45b7`. Its README refresh advances the December block only to 2026-12-22 / `27fdcfd2`; current main is `640efb104f005b91985bcffd0c88273846853b74` (merged 2026-12-23). Main README still points to the Studio Operating Model as the current plan/record surface, while that document's header says current as of `53a5984`. Existing comments #8093626842, #8120049022 and #8129306138 already record the stale block/pointer, certification scope, and 75/76 docs census. These remain proposals; no duplicate comment posted.

The current-main `docs/WHAT_A_NEW_USER_CAN_DO_TODAY.md` still says it describes surfaces on `a305a098` (2026-12-22). The census omission was already recorded in #8129306138. No new census proposal posted.

## Fact / Reported / Unknown

- **FACT** — DellMatrix main resolves to `640efb104f005b91985bcffd0c88273846853b74` (latest commit record retrieved; PR #634 merge, created 2026-12-23).
- **FACT** — Main README blob is `d8fdd4d2ad3cdffa1742b5e4cca45e20def8173b`; lines 14–18 describe the 2026-11-27 “certified release code” snapshot and call the 2026-12-20 Studio Operating Model the current plan/record surface. README §7 lines 678–688 retains “The integrated release is certified” and says current main carries only Keeper record files on top of `7e573307...`.
- **FACT** — Main Studio Operating Model blob is `3c9ca37456579938102e73a3fd9057b35e0c0a77`; its header says “CURRENT PLAN/RECORD SURFACE as of main `53a5984`”.
- **FACT** — Main new-user page blob is `b01116de1d7b8fa1d5ad92226157cf75e9191d06`; lines 1–4 pin its described surfaces to `a305a098` / 2026-12-22.
- **FACT** — DellMatrix PR #640 is OPEN: head `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`, base `07f298e347c76267634d320f68a1ddb6dbfb45b7`. Its patch changes the README December block to 2026-12-22 / `27fdcfd2`, not current main `640efb1`.
- **FACT** — DellMatrix PR #645 is OPEN: head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`. Its `docs/CLAIMS.md` blob is `723fce9106058792e97c2846786e3998e461becb`, marked DRAFT for owner review (2026-12-23); it explicitly retires the README phrase and gives replacement wording.
- **DERIVED** — The proposed claim-ledger rule and the current README are not reconciled. The README does scope the November snapshot by date/SHA; whether that satisfies the proposed “historical records only” exception remains a wording/ruling question.
- **REPORTED** — PR #640 says its 46/47 doc stamps were checked against base `27fdcfd2` by plain-text/API inspection; no code was executed in that lane. PR #645 says kept claims were text-read on 2026-12-23, with no code executed.
- **UNKNOWN** — Whether Ace adopts PR #645's draft rule; whether the November README paragraph is intended to remain as a historical snapshot or be rewritten; whether the Studio Operating Model has been superseded by another current plan surface; whether all public surfaces are represented in the draft claim ledger.

## Receipts

Immutable source links:
- [Main README lines 14–18](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/README.md#L14-L18)
- [Main README §7 lines 678–688](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/README.md#L678-L688)
- [Studio Operating Model lines 1–11](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/director-reports/STUDIO_OPERATING_MODEL_2026-12-20.md#L1-L11)
- [PR #645 claim-ledger rules and retired-claims table](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/docs/CLAIMS.md#L6-L40)
- [New-user page lines 1–7](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/docs/WHAT_A_NEW_USER_CAN_DO_TODAY.md#L1-L7)
- [PR #640](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/640) · [PR #645](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645)
- Existing comments: [#8093626842](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/640#issuecomment-8093626842), [#8120049022](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/640#issuecomment-8120049022), [#8129306138](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/640#issuecomment-8129306138).

### Paired :30 receipt

No material delta — observed 2026-12-28 11:29:08 UTC; reference :00 snapshot `edafedc2-8b60-8333-a57e-1de2d5256d27` (completed 10:59:57 UTC); main `640efb104f005b91985bcffd0c88273846853b74`; all 12 open PR head/base pairs unchanged; 50 workflow records re-fetched and matched the preceding baseline; #643 workflow inventory UNKNOWN (API returned zero); attempt numbers UNKNOWN; no new commits, PR transitions, changed heads or material documentation changes established; no new BLOCKER; no Ledger PR or DellMatrix comments. Delta run `6d183117-4f60-8321-b50e-b5b5fa88183a`.

### Compact paired baseline

- **Scheduled slot:** 2026-12-28 12:00 UTC, docs-vs-code drift.
- **Observed:** 2026-12-28 11:57:37 UTC.
- **DellMatrix main:** `640efb104f005b91985bcffd0c88273846853b74`.
- **Open PRs (number: head / base):**
  - #602 `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` / `e6c9389e0fe92dbc880dfa7d18276246f42ef781`
  - #635 `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` / `640efb104f005b91985bcffd0c88273846853b74`
  - #636 `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #637 `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #638 `2c7dc58723af820d91f9bc35228742fa974ee92f` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #639 `1632044d419ea691836f7b71f321957da3b7c554` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #640 `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #641 `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #642 `8fb7cc8422c08852376897d7a08ab49c5b8a1086` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #643 `c5ebf7fbad589eab016eb0570dc612e8e344d10e` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #644 `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` / `e6f03ccb7acbb07adb619eb4e606147395506fdc`
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
- **GitHub Actions run IDs / attempt / conclusion** (S=SUCCESS, F=FAILURE; current connector omitted `run_attempt`, so every attempt is UNKNOWN):
  - Main push: `51236396490/? S`, `51236396447/? S`.
  - #602: `51041663307/? F`, `51041663496/? S`, `51041663389/? S`, `51041663323/? S`.
  - #635: `51236517869/? S`, `51236445221/? S`, `51236440655/? F`, `51236440583/? S`, `51236440669/? S`, `51236440516/? S`.
  - #636: `51114462421/? S`, `51114187038/? S`, `51114186639/? S`, `51114186764/? F`, `51114186618/? S`.
  - #637: `51097126487/? S`, `51097053494/? S`, `51097053498/? S`, `51097053432/? S`, `51097053937/? F`.
  - #638: `51115508186/? S`, `51114990415/? S`, `51114990737/? F`, `51114990412/? S`, `51114990553/? S`.
  - #639: `51122934920/? S`, `51122887652/? S`, `51122887625/? S`, `51122887621/? F`, `51122887629/? S`.
  - #640: `51123026220/? S`, `51122925261/? S`, `51122925330/? S`, `51122925307/? F`.
  - #641: `51126371507/? S`, `51126139562/? S`, `51126139300/? S`, `51126139274/? S`, `51126139310/? F`.
  - #642: `51123408171/? S`, `51123344606/? S`, `51123344437/? S`, `51123344668/? S`, `51123344584/? F`.
  - #643: no workflow runs returned; inventory UNKNOWN.
  - #644: `51123535664/? S`.
  - #645: `51372855228/? S`, `51372855218/? F`, `51372855221/? S`.
- **Missing observed coverage:** #643 returned no workflow runs; #640 Studio Browser Acceptance; #644 Python package, Form smoke and Merge gate; #645 Studio Browser Acceptance. Main push returned only Python package and Form smoke; no Studio Browser Acceptance or Merge gate for that push event (no requirement inferred). Attempts unavailable. GitHub results only; ARGUS ran no suite.

## What I am asking for

Uni Δ to consider reconciling PR #645's proposed claim-ledger rule with the current README's dated certification language, without treating a historical exact-SHA disposition as certification of current main. Existing README freshness, certification-scope, and census proposals remain open; no duplicate action requested.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry records what was said; it proves no claim and authorises no action by another system.*
