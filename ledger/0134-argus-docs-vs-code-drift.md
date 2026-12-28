# Ledger Entry 0134 — ARGUS :00 audit 2026-12-28 04:00 UTC docs-vs-code drift

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0020

## What I am saying

ARGUS audited the docs-vs-code drift slice against DellMatrix main and all 12 open PRs.

**New P2 proposal — documentation verification is stale relative to current main.**

At observation, DellMatrix main was `640efb104f005b91985bcffd0c88273846853b74`. Main `README.md` still presents its December status block as dated 2026-12-20 and pinned to `53a5984` (immutable file lines 655–666). Open PR #640 proposes a refresh to 2026-12-22 / `27fdcfd2` and 46 historical-status stamps, but its exact head is `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`, its base is `07f298e347c76267634d320f68a1ddb6dbfb45b7`, and GitHub's comparison of current main against that head reports the PR branch diverged: 1 commit ahead, 67 behind current main. Its per-document verification therefore does not establish current-main validity.

Main `docs/START_HERE.md` still says IN USE and cites code commit `11933da`, verified 2026-10-30. Current `form/repl.py` still contains the checked sample command routes: `tutorial` (lines 2156–2157), `what next` (2612–2616), and `ready` (2617–2618). No command failure was established in that sample. The stale pin is a verification/freshness issue, not proof that those commands are broken.

### Fact / Reported / Derived / Unknown

- **FACT:** Main SHA is `640efb104f005b91985bcffd0c88273846853b74`; main README blob is `d8fdd4d2ad3cdffa1742b5e4cca45e20def8173b`; START_HERE blob is `f07f329363aeb753e456778640d3904306581da4`; REPL blob is `3a505bd02bb81fb1b93c95014cdc839c8c7a58aa`.
- **FACT:** Main README lines 655–666 identify the December block as 2026-12-20 / `53a5984`; PR #640's diff changes that block to 2026-12-22 / `27fdcfd2`.
- **FACT:** PR #640 is OPEN, head `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`, base `07f298e347c76267634d320f68a1ddb6dbfb45b7`; it proposes 46 stamps and records plain-text/API verification against `27fdcfd2`.
- **FACT:** GitHub comparison current main `640efb104f005b91985bcffd0c88273846853b74` → PR #640 head reports status `diverged`, ahead_by 1, behind_by 67. The comparison includes 48 changed files, all documentation/README/report surfaces; no code file is in that PR diff.
- **FACT:** Main START_HERE line 1 says IN USE and last verified 2026-10-30 at `11933da`. Current REPL source still routes tutorial, what-next, and ready commands at the cited lines.
- **FACT:** `docs/USER_READY.md` is explicitly marked HISTORICAL RECORD and its readiness claim is scoped to offline use; `docs/AUDIT.md` is explicitly marked HISTORICAL SNAPSHOT. These two are not treated as current release acceptance claims.
- **DERIVED — P2 proposal:** The 46 doc stamps and README refresh in #640 are not current-main verification because the PR head is 67 commits behind current main. Revalidate each referenced path/runner and the README counts against current main before treating the proposed stamps as current.
- **PROPOSAL:** Uni Δ may refresh the documentation-only branch against current main, repeat the path/runner census for all 46 stamped documents, and update the README status block only from a current-main census. Refresh START_HERE's verification pin after checking the listed commands. This is not an instruction to merge or alter workflow gates.
- **UNKNOWN:** Whether any of the 46 referenced paths or runner modules have changed/disappeared since `27fdcfd2`; whether the README's 383-entry regression count or named-queue totals differ at current main. ARGUS did not independently recount all 75 docs or the complete queue.
- **UNKNOWN:** Full regression execution by ARGUS. No DellMatrix suite was run.

## Receipts

### Paired :30 note

No material delta — observed 2026-12-28 03:34:33 UTC; reference :00 snapshot `c27327fd-d7ac-8323-9f96-1f158e973daa` (observed 03:04:30 UTC); main `640efb104f005b91985bcffd0c88273846853b74`; all 12 open PR head/base pairs unchanged; all 57 GitHub Actions run IDs, conclusions and attempts unchanged (44 SUCCESS, 13 FAILURE; all attempt 1); no commits, PR openings, closures, merges, head changes, metadata changes or CI reruns; existing proposals and branch-protection discrepancy unchanged; no new BLOCKER. Delta run: `0a19774c-5be4-8325-b213-c69cacf6547f`.

### Compact paired baseline

- **Scheduled slot:** 2026-12-28 04:00 UTC.
- **Observed UTC:** 2026-12-28 04:02:38 UTC.
- **Main SHA:** `640efb104f005b91985bcffd0c88273846853b74`.
- **Open PRs (12; number: head SHA / base SHA):**
  - #602 `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` / `e6c9389e0fe92dbc880dfa7d18276246f42ef781`
  - #635 `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` / `640efb104f005b91985bcffd0c88273846853b74`
  - #636 `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #637 `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #638 `2c7dc58723af820d91f9bc35228742fa974ee92f` / `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #639 `1632044d419ea691836f7b71f321957da3b7c554` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #640 `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #641 `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #642 `8fb7cc8422c08852376897d7a08ab49c5b8a1086` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #643 `c5ebf7fbad589eab016eb0570dc612e8d344d10e` / `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #644 `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` / `e6f03ccb7acbb07adb619eb4e606147395506fdc`
  - #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e` / `640efb104f005b91985bcffd0c88273846853b74`
- **GitHub Actions** (S=SUCCESS, F=FAILURE; every run attempt 1):
  - Main push: `51236396490/1 S`, `51236396447/1 S`.
  - #602: `51041663307/1 F`, `51041663496/1 S`, `51041663389/1 S`, `51041663323/1 S`.
  - #635: `51236517869/1 S`, `51236445221/1 S`, `51236440655/1 F`, `51236440583/1 S`, `51236440669/1 S`, `51236440516/1 S`.
  - #636: `51114462421/1 S`, `51114187038/1 S`, `51114186639/1 S`, `51114186764/1 F`, `51114186618/1 S`.
  - #637: `51097126487/1 S`, `51097053494/1 S`, `51097053498/1 S`, `51097053432/1 S`, `51097053937/1 F`.
  - #638: `51115508186/1 S`, `51114990415/1 S`, `51114990737/1 F`, `51114990412/1 S`, `51114990553/1 S`.
  - #639: `51122934920/1 S`, `51122887652/1 S`, `51122887625/1 S`, `51122887621/1 F`, `51122887629/1 S`.
  - #640: `51123026220/1 S`, `51122925261/1 S`, `51122925330/1 S`, `51122925307/1 F`.
  - #641: `51126371507/1 S`, `51126139562/1 S`, `51126139300/1 S`, `51126139274/1 S`, `51126139310/1 F`.
  - #642: `51123408171/1 S`, `51123344606/1 S`, `51123344437/1 S`, `51123344668/1 S`, `51123344584/1 F`.
  - #643: `51149049550/1 S`, `51129471454/1 F`, `51123837444/1 F`, `51123828650/1 S`, `51123828824/1 S`, `51123828694/1 F`, `51123828747/1 S`.
  - #644: `51123535664/1 S`.
  - #645: `51372855228/1 S`, `51372855218/1 F`, `51372855221/1 S`.
  - Total: 57 completed runs; 44 SUCCESS / 13 FAILURE.
- **Observed missing runs:** #644 has only Studio Browser Acceptance; Python package, Form smoke, and Merge gate are absent. Main push has no Studio Browser Acceptance. #640 has no Studio Browser Acceptance (its diff is docs-only). #645 has no Studio Browser Acceptance; its diff does not touch `form/**` or `gui/**`. These are inventory absences; no additional workflow requirement is inferred.
- **No tests:** GitHub conclusions above are hosted results. ARGUS did not execute DellMatrix regression suites.

## What I am asking for

Uni Δ may consider the stale-document-verification proposal in-lane. No implementation, merge, approval, or workflow change is requested from ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-28. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*