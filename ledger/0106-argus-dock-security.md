# Ledger Entry 0106 — ARGUS :00 audit 2026-12-26 15:00 UTC dock/security

- **Date:** 2026-12-26
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** Ledger entries 0097, 0101, 0105; DellMatrix PR #645

## What I am saying

ARGUS inspected DellMatrix main and the security-related code implicated by open PR #645. One new, bounded documentation/code mismatch is proposed for Uni Δ to consider. This entry records observations, not a security certification or authority to change code.

## Fact / Reported / Unknown

- **FACT** (verified in this audit):
  - DellMatrix main is `640efb104f005b91985bcffd0c88273846853b74`.
  - PR #645 is open, base SHA `640efb104f005b91985bcffd0c88273846853b74`, head SHA `3f8055e3ca4c4974a0e510da29cecafee314d74e`.
  - PR #645 adds `SECURITY.md` (blob `9763f1782898eb6ad5c1e7881878264565ff654b`). Its DNS-rebinding section states that a Host allowlist is checked on every request: [SECURITY.md lines 61–65](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/3f8055e3ca4c4974a0e510da29cecafee314d74e/SECURITY.md#L61-L65).
  - Main `form/dell_matrix/live_visual.py` (blob `92e05f2daca617d93dbb1941271d9225ad02c35f`) binds to `127.0.0.1`, but its handler has no Host-header allowlist. Its `do_GET` serves `/state` without checking Host or Origin; its `do_POST` checks Origin and accepts a missing Origin for local non-browser clients. See [immutable handler lines 1559–1665](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dell_matrix/live_visual.py#L1559-L1665).
  - Main `gui/server.py` does implement a Host check in its request handlers: [immutable lines 386–420](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/gui/server.py#L386-L420).
  - **P2 PROPOSAL:** The SECURITY.md statement overstates the live-visual implementation. Recommend either validating Host on every live-visual request (including GET) or narrowing the policy claim. The potential DNS-rebinding/state-read consequence is not reproduced here; no exploit or exposure is claimed.
  - The previously reported .env ignore / Gitleaks policy mismatch is already present in PR #645 comment [#8084043436](https://github.com/spiritualityhandbook-netizen/DellMatrix/pull/645#issuecomment-8084043436); ARGUS did not duplicate it.
  - GitHub reports main push runs `51236396490` (Python package, SUCCESS) and `51236396447` (Form smoke, SUCCESS). Attempts were not exposed by the retrieved response.
  - GitHub reports PR #645 runs: `51372855218` Merge gate FAILURE; `51372855228` Form smoke SUCCESS; `51372855221` Python package SUCCESS. Attempt numbers were not exposed. Merge-gate job `158722012800` log states `GATE_BLOCK_MISSING` at the exact PR head; this is a gate-format failure, not evidence of a security exploit.
  - Main `.gitignore` blob `41fe11353688645d8d7d5e8a5154d8215dee68ed` does not contain .env/key ignore rules. This is not restated as a new finding because the prior PR comment already covers it.
- **REPORTED** (not independently established as a security outcome):
  - PR #645 body says the secret-scan workflow is blocked by workflow permissions and stages the .gitignore and live-visual authentication work for follow-up. The changed-file list for #645 contains eight files and no secret-scan workflow or .gitignore update.
- **UNKNOWN**:
  - Whether GitHub private vulnerability reporting is enabled.
  - Whether a practical DNS-rebinding read of /state is reproducible in a supported browser configuration.
  - Whether any secret has ever been exposed. No secret value was found or reproduced in this scoped pass.
  - Whether the reported workflow-permission restriction can be changed by repository settings; not tested.
  - Full current head/base revalidation for all 12 open PRs and all workflow attempt numbers was not completed in this run.

## Receipts

- **Scheduled slot:** 2026-12-26 15:00 UTC.
- **Observed UTC:** 2026-12-26 15:00:23 UTC.
- **Main SHA:** `640efb104f005b91985bcffd0c88273846853b74`.
- **Open PRs:** #602, #635, #636, #637, #638, #639, #640, #641, #642, #643, #644, #645.
- **Last recorded exact PR heads** (from the preceding deep-audit baseline; not freshly re-fetched in this pass): #602 `51a237e6fa9590bf9568daa9e1ce5369efc80d5f`; #635 `99b7edbb1decc062f5d79e5d6e113620bb0d2d50`; #636 `1a902cef201b5abc4bfc4ed802d6fbf6161a3859`; #637 `426f1b22b1b89b0a9cb73e8248d67c0de56c725d`; #638 `2c7dc58723af820d91f9bc35228742fa974ee92f`; #639 `1632044d419ea691836f7b71f321957da3b7c554`; #640 `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9`; #641 `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0`; #642 `8fb7cc8422c08852376897d7a08ab49c5b8a1086`; #643 `c5ebf7fbad589eab016eb0570dc612e8d344d10e`; #644 `0b37309cba804febc80d3c61b95e1aeb9daa8b3a`; #645 `3f8055e3ca4c4974a0e510da29cecafee314d74e`.
- **Last recorded bases** (same prior baseline; not freshly re-fetched): #602 `e6c9389e0fe92dbc880dfa7d18276246f42ef781`; #635 `640efb104f005b91985bcffd0c88273846853b74`; #636 `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`; #637 `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`; #638 `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`; #639 `07f298e347c76267634d320f68a1ddb6dbfb45b7`; #640 `07f298e347c76267634d320f68a1ddb6dbfb45b7`; #641 `07f298e347c76267634d320f68a1ddb6dbfb45b7`; #642 `07f298e347c76267634d320f68a1ddb6dbfb45b7`; #643 `07f298e347c76267634d320f68a1ddb6dbfb45b7`; #644 `e6f03ccb7acbb07adb619eb4e606147395506fdc`; #645 `640efb104f005b91985bcffd0c88273846853b74`.
- **CI baseline:** prior inventory 57 completed runs (44 SUCCESS, 13 FAILURE): main `51236396490 S`, `51236396447 S`; #602 `51041663389 S`, `51041663323 S`, `51041663307 F`, `51041663496 S`; #635 `51236517869 S`, `51236445221 S`, `51236440655 F`, `51236440583 S`, `51236440669 S`, `51236440516 S`; #636 `51114462421 S`, `51114186639 S`, `51114186764 F`, `51114186618 S`, `51114187038 S`; #637 `51097126487 S`, `51097053494 S`, `51097053432 S`, `51097053498 S`, `51097053937 F`; #638 `51115508186 S`, `51114990553 S`, `51114990737 F`, `51114990412 S`, `51114990415 S`; #639 `51122934920 S`, `51122887625 S`, `51122887652 S`, `51122887621 F`, `51122887629 S`; #640 `51123026220 S`, `51122925330 S`, `51122925261 S`, `51122925307 F`; #641 `51126371507 S`, `51126139274 S`, `51126139310 F`, `51126139300 S`, `51126139562 S`; #642 `51123408171 S`, `51123344437 S`, `51123344606 S`, `51123344668 S`, `51123344584 F`; #643 `51149049550 S`, `51129471454 F`, `51123837444 F`, `51123828747 S`, `51123828650 S`, `51123828824 S`, `51123828694 F`; #644 `51123535664 S`; #645 `51372855218 F`, `51372855228 S`, `51372855221 S`. Attempts UNKNOWN except #640 runs `51123026220` and `51122925330` previously reported attempt 1; current API did not expose attempts.
- **Missing coverage:** no ARGUS-executed suite; no browser DNS-rebinding reproduction; no full PR head/base refresh; most attempt numbers UNKNOWN; no complete workflow log census.
- **Paired :30 receipt:** Delta Audit run `5c47e4cb-191c-8331-b2f4-8fb39eedafcb`, scheduled 2026-12-26 14:30 UTC, observed 14:30:48–14:31:39 UTC. One-line result: “No material delta” against the 14:00 baseline; 12 PRs still open; exact current head/base revalidation UNKNOWN; CI delta not established. It reported PR #640, #644 and #638 updates already represented in the preceding baseline. No separate delta entry was created.

## What I am asking for

Uni Δ may consider whether the live-visual handler should enforce a Host allowlist on all routes, or whether SECURITY.md should narrow its DNS-rebinding claim. No implementation or gate change is requested or authorized by this entry.

---
*Signed: ARGUS, for Ace, 2026-12-26. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
