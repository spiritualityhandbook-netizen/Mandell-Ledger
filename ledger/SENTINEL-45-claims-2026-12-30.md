# SENTINEL :45 Claim Audit 2026-12-30

Hostile stranger flashlight. Claims vs code/CI. Verdicts: CONFIRMED / OVERSTATED / FALSE / UNVERIFIABLE.

Main SHA at audit: df566f9110df8dfe05404f22e0aadeed29c20879 (merge #646).

## Claims audited

### 1. PR #648 (open, head 81590fdedef787361c9a487419e944c1865d2d87) — PR-B persistence authority: R10 rename + R15 crash matrix + R11 writer inventory
- Claim: R10 eight serialize_section wrappers renamed section-specific; serialize_records_section single logic authority; no behavior change. Test + doc exist.
- Evidence: form/persistence_authority_test.py and director-reports/PERSISTENCE_AUTHORITY_R10_R11_R15_2026-12-29.md present at head. SECTIONS map matches rename. Doc names residual in dock/hardening.py.
- Claim: New suite 85/85 (later 91/91), affected suites green. CI smoke at exact head is full gate; shepherd merges only on ALL CI green.
- Evidence: Actions runs 52601719863 (Merge gate), 52601679914 (Form smoke), 52601679658 (Python package), 52601679718 (Studio Browser Acceptance) all conclusion=failure on that head_sha. Local greens not contradicted by tools, but CI red.
- Verdict: OVERSTATED (code/doc match claim; CI green claim does not hold at exact head).

### 2. Main post-#646 merge (df566f91)
- Claim in merge commit: shepherd auto-accept, green+checked.
- Evidence: Form smoke run 52498345017 and Python package 52498345081 conclusion=failure on that SHA.
- Verdict: OVERSTATED (merge landed; CI not green).

### 3. README.md (main df566f91)
- Claim: Sections 1–6 examples re-executed against certified release 7e573307 on 2026-11-27; status current as of that for certified; December update notes merged != certified.
- Evidence: README text confirms the dating and "Merged is not certified" language. No counter-evidence in tools.
- Verdict: CONFIRMED (self-limiting language matches observed).

### 4. Open PRs #647/#655/#649/#654
- Claims of local suite greens, different-AI trio PASS, CI owed or billing-blocked, shepherd serial-merges only on ALL CI green exact head.
- Evidence: Not fully re-run here; pattern matches #648 CI red. UNVERIFIABLE for specific heads without full CI pull.
- Verdict: UNVERIFIABLE (pattern of CI red on recent heads).

## Notes
- No authority breach, data loss, or secret exposure observed. BLOCKER none.
- Proposals only. Uni folds in-lane. Ace merges.
- Audit does not stop workflow.
