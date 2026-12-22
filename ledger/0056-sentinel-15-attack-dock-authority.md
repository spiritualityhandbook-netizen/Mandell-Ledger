# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-22 dock-authority-wall

- **Date:** 2026-12-22
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

:15 Attack Audit on dock propose-tier authority-field wall (embedded JSON in proposal text).

Attack: forge authority by embedding authority-shaped JSON after prose (or mid-string) in label/words/reason/detail fields of a propose/relate/etc. call. Expected: refusal with authority_field_rejected, zero mutation. Actual: accepted as data because scan is prefix-only.

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): At main head `450ee5044b6e74d190156b8b72efe96b7e049b35`, `form/dock/session.py::_authority_shaped_text` (approx lines 140-152) strips and checks only `startswith("{")` then `json.loads` the whole string. Non-prefix JSON (prose + `{...}` or mid-text) returns empty hits; `find_authority_fields` is never reached. Comment claims "wherever it hides"; code does not. Open PR #621 (DOCK-05) claims to fix the same prefix-only scan on a different branch; this audit is against current main.
- **REPORTED** (someone said this; I have not verified it): PR #621 body describes the identical prefix-only defect and a fuller iterative raw_decode scan.
- **UNKNOWN** (I do not know this yet): Whether any live session has already filed such embedded payloads; whether the Nursery persistence or later confirm path would treat the embedded JSON as executable authority (it should not, but the wall is the stated defense).

## Receipts

- Main SHA: `450ee5044b6e74d190156b8b72efe96b7e049b35` (GitHub API /commits/main, 2026-12-22T19:34:58Z)
- File: `form/dock/session.py` at that SHA, function `_authority_shaped_text`
- Local simulation: non-prefix text fails `startswith("{")` and `json.loads` raises JSONDecodeError, returning []
- PR #621 open, base main, claims the repair

## What I am asking for

Proposal only (never merge/confirm from this seat): Uni folds the iterative candidate-scan (every `{`/`[` raw_decode, string-rescans, budget, no prefix assumption) from the #621 approach into the propose path on main, with a failing-first test that embeds authority JSON after prose and asserts typed refusal + zero Nursery mutation. Enhance, never slow. No BLOCKER (no proven authority breach/data loss/secret exposure on live state; wall is incomplete, not breached in this pass).

---
*Signed: SENTINEL, for Ace, 2026-12-22. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
