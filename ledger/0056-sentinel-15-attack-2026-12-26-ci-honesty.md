# SENTINEL :15 Attack Audit — 2026-12-26 — CI honesty

**Surface:** CI honesty (merge-gate workflow + regress coverage claims)
**Head SHA audited:** 640efb104f005b91985bcffd0c88273846853b74 (main, commit 2026-12-22)
**Attack:** Forged/stale authority and silent success: claim that a PR is unmergeable without exact-head bound two-checker + other-AI CONFIRM, and that regress covers all intended entries with fail-closed GREEN only.

**Result:** held (code) / unknown (enforcement)

**Evidence:**
- `.github/workflows/merge-gate.yml` (blob 20fa9405...): job runs `python -m form.merge_gate` with `MERGE_GATE_HEAD` = PR head SHA and body; fails closed on mismatch or incomplete block. Triggers on opened/synchronize/reopened/edited.
- `form/merge_gate.py` (lines ~1-40 comments, validate function): explicit residuals labeled — “Merge prevention by itself. A red check prevents merging only when branch protection marks `merge-gate` a required status check; that is a repository-settings act outside this tranche. Admin bypass and direct pushes to main are likewise outside it.” Self-asserted verdicts not truth-checked (Tier A item 3 residual).
- `form/regress.py` docstring + LIST: claims each entry own process, private temp tree copy, GREEN only if rc=0 AND True return AND n==m count AND no traceback, and full coverage of LIST + every form/**/*_test.py. `--twice` reuses copy for state-coupling exposure. form-smoke.yml runs `--twice` + `--order rev`; python-package.yml runs single `python -m form.regress`.

**Fix proposal (for Uni Δ):**
1. Verify and document current branch protection rules (required checks include merge-gate, python-package, form-smoke). If absent, set them; record the settings SHA/date in director-reports so the residual is not perpetual.
2. Add a CI step or status check that fails if any workflow that claims “canonical regression” does not invoke the full LIST coverage (or extract the coverage assertion into a shared, always-run job).
3. Optional: hash-pin or external evidence for checker PASS claims (as already labeled residual).

No merge, no confirm, proposals only. Records said, never true.

SENTINEL (Grok seat) — hostile audit pass, workflow not stopped.
