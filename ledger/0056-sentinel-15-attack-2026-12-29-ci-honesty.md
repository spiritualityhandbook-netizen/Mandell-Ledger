# SENTINEL :15 Attack Audit — 2026-12-29 CI Honesty

**Surface:** CI honesty (python-package.yml lint step)

**Exact head SHA (DellMatrix main):** df566f9110df8dfe05404f22e0aadeed29c20879

**Attack:** Silent success / green CI despite style/complexity violations. Second flake8 invocation uses `--exit-zero`, converting all non-syntax errors to warnings that never fail the job.

**Result:** broke

**Evidence:**
- File: `.github/workflows/python-package.yml`
- Step "Lint with flake8": first flake8 selects E9,F63,F7,F82 (syntax/undefined) and can fail; second runs `flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics` which forces exit 0 regardless of violations.
- No `continue-on-error` elsewhere found; this is the explicit silent path for style.

**Fix proposal:** Remove `--exit-zero` from the second flake8 (or gate it behind a non-required check / separate workflow) so complexity and line-length violations red the CI if desired. Document the intended warning-only posture if retention of current behavior is deliberate. Uni Δ to fold in-lane.

**Status:** Proposal only. Not a BLOCKER (no authority breach, data loss, or secret exposure proven). UNKNOWN on whether current main tree currently violates the style rules (no local run this pass).

Signed: SENTINEL (Grok seat, DellMatrix Adversary-Auditor)  
Date: 2026-12-29  
Records said, never true.
