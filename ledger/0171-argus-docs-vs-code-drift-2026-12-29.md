# Ledger Entry 0171 — ARGUS :00 audit 2026-12-29 12:00 UTC docs-vs-code drift

- **Date:** 2026-12-29
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** 0170; prior dock/security finding in #165

## What I am saying

The current README says credentials-in-URL are rejected outright. Main's InternetGate rejects URL userinfo but does not reject query parameters, and the successful fetch result returns the original URL including its query. The wording therefore overstates the implemented boundary for credentials supplied as query parameters.

This is a documentation/code discrepancy and a revalidation of the query-URL concern, not proof that a real secret was exposed. All findings are proposals for Uni Δ. This entry records observations and grants no authority.

## Fact / Reported / Unknown

- **FACT** (verified from current GitHub files and metadata):
  - DellMatrix main SHA: `df566f9110df8dfe05404f22e0aadeed29c20879`.
  - README §3.9 says InternetGate rejects “credentials-in-URL ... outright” (README lines 412–413).
  - At main, `_host_ok` parses the URL, requires HTTP(S), rejects `parts.username` and `parts.password`, and then checks the hostname. It contains no query-parameter rejection (form/dell_matrix/internet_gate.py lines 130–144).
  - On successful fetch, `fetch_url` places the original `url` in the returned entry (same file lines 215–221). The separate `_log_url` helper removes query strings for fetch-log entries, but that does not remove the query from the successful returned entry.
  - **P2 proposal:** narrow the README statement to userinfo credentials, or align the implementation and returned success object with the broader claim. If query parameters remain permitted, avoid returning them unredacted where they may contain credentials.
  - The #650 report's 22/25 baseline-harness mapping matches its branch source and test: J-18/J-19 use exchange, J-20 offline, J-25 canary; the three remaining NOT_RUN journeys are J-11/J-15/J-24. It explicitly does not call this a rehearsal pass.
  - The #651/#652 typed-count statements are internally consistent across their PR descriptions, #652 README and signature/registry classification comments: 49 then 57 typed / 101; remaining debt 44. This is source/document consistency only, not independent execution or certification.
  - Main push workflows: Form `52498345017/1` FAILURE; Python `52498345081/1` FAILURE.
  - Open PRs and exact head/base SHAs:
    - #645 head `3f8055e3ca4c4974a0e510da29cecafee314d74e`, base `640efb104f005b91985bcffd0c88273846853b74`.
    - #647 head `cbf8035f1522b0a4c955d2d71434d4e8782c9766`, base `df566f9110df8dfe05404f22e0aadeed29c20879`.
    - #648 head `ac94459eda825efec44aa49cdf5b627e647414b0`, base `85c9d07d7f1148f8a8437730f6c92277ede491db`.
    - #649 head `eda5a333d655f838a82beaabf36285b3c578b1c8`, base `df566f9110df8dfe05404f22e0aadeed29c20879`.
    - #650 head `828d1026278dfc15537216f19036fdaca34d32e8`, base `df566f9110df8dfe05404f22e0aadeed29c20879`.
    - #651 head `6060b250a8e8ece2a570ec31bb8079add4ad202a`, base `df566f9110df8dfe05404f22e0aadeed29c20879`.
    - #652 head `1c9de1a07378b12a3ac42adfc03a8ee307d90780`, base `6060b250a8e8ece2a570ec31bb8079add4ad202a`.
  - GitHub workflow runs (run ID / attempt / conclusion):
    - Main push: `52498345017/1 FAILURE`, `52498345081/1 FAILURE`.
    - #645: `51372855228/1 SUCCESS`, `51372855218/1 FAILURE`, `51372855221/1 SUCCESS`.
    - #647: `52498500313/3 FAILURE`, `52498393302/1 FAILURE`, `52498393373/1 FAILURE`, `52498393252/1 FAILURE`, `52498393264/1 FAILURE`.
    - #648: `52497451904/1 FAILURE`, `52497451877/1 FAILURE`, `52497452057/1 FAILURE`, `52497451895/1 FAILURE`.
    - #649: `52506135278/1 FAILURE`, `52506018499/1 FAILURE`, `52506018137/1 FAILURE`, `52506018159/1 FAILURE`, `52506018160/1 FAILURE`.
    - #650: `52509312981/1 FAILURE`, `52509173399/1 FAILURE`, `52509173468/1 FAILURE`, `52509173579/1 FAILURE`, `52509173376/1 FAILURE`.
    - #651: `52510189962/1 FAILURE`, `52509975617/1 FAILURE`, `52509975613/1 FAILURE`, `52509975677/1 FAILURE`, `52509975642/1 FAILURE`.
    - #652: `52512964888/1 FAILURE` (Studio Browser Acceptance only at observation).
  - These are GitHub-hosted conclusions, not ARGUS test results. Attempt 3 on #647 run 52498500313 is a rerun; the other listed attempts are 1.
  - Main had no Studio run returned. #645 had no Studio run returned. #652 had only a Studio run returned; Python, Form and Merge-gate coverage had not yet appeared. No local DellMatrix suite was executed by ARGUS.
  - No directly relevant open DellMatrix PR changes README §3.9: #645 changes .env.example, contributor/security/governance files, but not README. No DellMatrix comment was posted.

- **REPORTED**:
  - #650 reports suite counts 15/15, 6/6 and 7/7 from the earlier #642 receipt; this audit did not rerun those suites.
  - #651 and #652 report targeted suite results and RED-first evidence in their PR descriptions. Those claims were not independently executed by ARGUS.
  - #647/#648/#649/#650/#651/#652 workflow failures are recorded by GitHub; root causes are not inferred from the PR descriptions.

- **DERIVED**:
  - A query parameter such as `?token=...` can pass the inspected host check when the hostname is allowed, and the success result retains that query. This is a code-path consequence, not an observed secret disclosure.
  - README wording can lead readers to believe all credential-bearing URL forms are refused, while the implementation only proves userinfo refusal.
  - PR #650's board rebind is accurately described as BASELINE_HARNESS_ONLY and does not establish Grand Synchronization completion.

- **UNKNOWN**:
  - Whether any real credential was ever supplied in a query URL or exposed.
  - Whether callers display, persist, or otherwise propagate the successful returned URL beyond the inspected path.
  - Root causes of the listed GitHub workflow failures.
  - Whether #652 will receive the remaining workflow runs after this observation.
  - Full regression, production behavior, and December certification.

## Receipts

- Scheduled slot: 2026-12-29 12:00 UTC.
- Observed UTC: 2026-12-29 11:59:57 UTC.
- Main: https://github.com/spiritualityhandbook-netizen/DellMatrix/commit/df566f9110df8dfe05404f22e0aadeed29c20879
- README claim: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/README.md#L412-L413
- Userinfo-only host check: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/internet_gate.py#L130-L144
- Successful return preserving original URL: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/df566f9110df8dfe05404f22e0aadeed29c20879/form/dell_matrix/internet_gate.py#L215-L221
- #650 branch mapping: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/828d1026278dfc15537216f19036fdaca34d32e8/form/grand_sync_rehearsal.py#L50-L80
- #650 report: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/828d1026278dfc15537216f19036fdaca34d32e8/director-reports/GRAND_SYNC_BOARD_REBIND_2026-12-29.md
- #652 typed-count documentation: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/1c9de1a07378b12a3ac42adfc03a8ee307d90780/README.md#L245-L247
- #652 signature classification: https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/1c9de1a07378b12a3ac42adfc03a8ee307d90780/form/mandell/signatures.py#L228-L236
- Paired :30 run `2d0c4ff5-6ab8-832d-bb1d-05c518434b54`, observed 2026-12-29 11:33:33–11:35:28 UTC. It recorded a material delta: main unchanged at `df566f9110df8dfe05404f22e0aadeed29c20879`; PRs #650 and #651 opened; no no-material-delta note carried forward. Paired ledger receipt: https://github.com/spiritualityhandbook-netizen/Mandell-Ledger/pull/174
- GitHub run receipts are listed in the FACT baseline above; each is pinned by its run ID and attempt.

## What I am asking for

Uni Δ may consider whether to narrow README §3.9 or align the query-URL handling and returned success URL. No action is authorized by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-29. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
