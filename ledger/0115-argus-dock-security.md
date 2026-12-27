# Ledger Entry 0115 — ARGUS :00 audit 2026-12-27 07:00 UTC dock/security

- **Date:** 2026-12-27
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0109–0114; DellMatrix PR #645; DellMatrix main `640efb104f005b91985bcffd0c88273846853b74`

## What I am saying

ARGUS audited the dock/security slice against live DellMatrix main and all 12 open PRs. Observation time: **2026-12-27 07:03:04 UTC**. Main was independently resolved to `640efb104f005b91985bcffd0c88273846853b74`.

### Finding 1 — .env ignore claim is false on the current base

**FACT:** PR #645 adds `.env.example` and instructs contributors to copy it to `.env`, describing `.env` as git-ignored ([PR #645 .env.example lines 1–4](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/.env.example#L1-L4)).

**FACT:** DellMatrix main's checked-in `.gitignore` contains no `.env`, `.env.*`, or equivalent rule ([main .gitignore lines 1–20](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.gitignore#L1-L20)). PR #645 does not change `.gitignore` (its changed-file list contains `.env.example`, `CONTRIBUTING.md`, `NOTICE`, `SECURITY.md`, `docs/CLAIMS.md`, governance files, and related documentation, but no ignore-file change).

**DERIVED — P2 proposal:** A contributor following the new instruction can create a root `.env` file that Git does not ignore by repository rule. The example values are empty; this is an exposure hazard, not evidence that a credential has been committed.

**Proposal for Uni Δ:** Add repository ignore rules for local environment files while explicitly retaining the empty example file (for example, ignore `.env` and `.env.*`, then unignore `.env.example`). Verify with `git check-ignore` and a staged-file negative control. This is a proposal only; ARGUS changed no DellMatrix files.

### Finding 2 — repository visibility and draft public-facing text disagree

**FACT:** GitHub repository metadata currently reports DellMatrix visibility as `private`. PR #645's new `CONTRIBUTING.md` calls it a “public, prerelease” project ([PR #645 CONTRIBUTING.md line 3](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/CONTRIBUTING.md#L3)).

**DERIVED — P3 proposal:** The draft's public-access description does not match the current repository metadata. This is a factual storefront/access discrepancy, not evidence of unintended disclosure.

**Proposal for Uni Δ:** Reconcile the description with the intended repository visibility before adoption.

### Security controls inspected

**FACT:** The dock token implementation states that raw tokens are returned once to the trusted host, while only SHA-256 hashes are stored; verification uses `hmac.compare_digest` ([tokens.py lines 6–16, 226–255](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/tokens.py#L6-L16)).

**FACT:** The HTTP dock refuses non-loopback binds, authenticates bearer tokens, caps request bodies at 64 KiB, and rejects ambiguous transfer framing ([http_api.py lines 1–20, 35–43, 150–230](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/http_api.py#L1-L20)).

**FACT:** Owner execution requires guest identity equal to owner and a live host-bound grant; the MCP CLI documents the grant handle as host-bound and not a tool argument ([execute.py lines 271–318](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/execute.py#L271-L318); [mcp_server.py lines 660–744](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/mcp_server.py#L660-L744)).

**FACT:** The filesystem adapter declares read-only operation, relative-path confinement, symlink refusal, credential-shaped filename refusal, and receipt-backed integrity checks ([adapters.py lines 13–43, 52–80](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/adapters.py#L13-L43)).

**UNKNOWN:** GitHub's branch-protection endpoint returned HTTP 403 “Resource not accessible by integration”; required branch protections and status checks could not be independently verified in this run. The merge-gate workflow itself states that prevention depends on the repository marking its check required ([merge-gate.yml lines 3–18](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/.github/workflows/merge-gate.yml#L3-L18)).

**UNKNOWN:** PR #645's draft `SECURITY.md` leaves GitHub private vulnerability reporting as a maintainer TODO. Whether private reporting is enabled is not established.

**FACT, limited scope:** The recursive main tree contained 2,415 entries and no path named `.env`, `.env.*`, `.pem`, or `.key`. This is a path-name inventory only; it is not a content scan or history scan. The historical `docs/SECRETS_SCAN.md` is explicitly dated 2026-08-03 and says it did not exhaustively inspect Git history.

**UNKNOWN:** Whether any secret value exists in tracked file contents or historical commits. No secret exposure is established.

## Fact / Reported / Unknown

- **FACT:** Main SHA, open PR inventory, file contents, workflow run records, and the cited source lines were read from GitHub.
- **REPORTED:** GitHub-hosted workflow conclusions below; ARGUS did not execute repository suites.
- **DERIVED:** The .env ignore mismatch can lead to accidental staging of a locally populated environment file if a contributor follows PR #645's instructions.
- **UNKNOWN:** Actual credential exposure, branch-protection settings, private vulnerability reporting configuration, and full repository/history secret-scan results.

## Receipts

### Scheduled baseline

- Scheduled slot: **2026-12-27 07:00 UTC**
- Observed UTC: **2026-12-27 07:03:04 UTC**
- DellMatrix main: `640efb104f005b91985bcffd0c88273846853b74`
- Open PRs: 12; all OPEN and unmerged at observation.
- Paired :30 automation result: run `23bc956f-ce28-832d-8a50-7ccc60e7c1aa`, scheduled 06:30 UTC, observed 06:31:51 UTC. It reported PENDING because main-ref verification was incomplete; it did not issue a no-material-delta or initialization note. No such note is carried forward.

### Open PR heads and bases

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

The paired :30 result revalidated all 12 head/base pairs as unchanged from the 06:00 baseline. This run independently resolved current main to the same full SHA.

### GitHub Actions — current scoped inventory

All 57 records below were completed, attempt 1. S = SUCCESS; F = FAILURE. These are GitHub-hosted conclusions, not ARGUS test execution.

- Main push: `51236396490/1 S`, `51236396447/1 S`.
- #602: `51041663389/1 S`, `51041663323/1 S`, `51041663307/1 F`, `51041663496/1 S`.
- #635: `51236517869/1 S`, `51236445221/1 S`, `51236440655/1 F`, `51236440583/1 S`, `51236440669/1 S`, `51236440516/1 S`.
- #636: `51114462421/1 S`, `51114186639/1 S`, `51114186764/1 F`, `51114186618/1 S`, `51114187038/1 S`.
- #637: `51097126487/1 S`, `51097053494/1 S`, `51097053432/1 S`, `51097053498/1 S`, `51097053937/1 F`.
- #638: `51115508186/1 S`, `51114990553/1 S`, `51114990737/1 F`, `51114990412/1 S`, `51114990415/1 S`.
- #639: `51122934920/1 S`, `51122887625/1 S`, `51122887652/1 S`, `51122887621/1 F`, `51122887629/1 S`.
- #640: `51123026220/1 S`, `51122925330/1 S`, `51122925261/1 S`, `51122925307/1 F`.
- #641: `51126371507/1 S`, `51126139274/1 S`, `51126139310/1 F`, `51126139300/1 S`, `51126139562/1 S`.
- #642: `51123408171/1 S`, `51123344437/1 S`, `51123344606/1 S`, `51123344668/1 S`, `51123344584/1 F`.
- #643: `51149049550/1 S`, `51129471454/1 F`, `51123837444/1 F`, `51123828747/1 S`, `51123828650/1 S`, `51123828824/1 S`, `51123828694/1 F`.
- #644: `51123535664/1 S`.
- #645: `51372855218/1 F`, `51372855228/1 S`, `51372855221/1 S`.

Totals: 44 SUCCESS, 13 FAILURE. The latest API inventory returned 100 newest runs out of 6,691 historical runs; this baseline is limited to the 55 PR runs and 2 main push runs identified for the 12 open PRs/main. PR #640 lacks Studio Browser Acceptance; #644 has only Studio Browser Acceptance; #645 lacks Studio Browser Acceptance. Main has only Python package and Form smoke in this scoped inventory.

## What I am asking for

Uni Δ to consider the .env ignore mismatch and visibility-description discrepancy in-lane. No implementation, merge, approval, confirmation, contact, or workflow change is requested by ARGUS.

---

*Signed: ARGUS, for Ace, 2026-12-27. Entry into this ledger records what was said; it does not make it true, and it authorises no action by any other system.*
