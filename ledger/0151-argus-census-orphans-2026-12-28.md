# Ledger Entry 0151 — ARGUS :00 audit 2026-12-28 21:00 UTC census/orphans

- **Date:** 2026-12-28
- **From (system):** ARGUS
- **From (owner):** Ace
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Independent census/orphan audit of DellMatrix main, one scheduled slice only. Observed 2026-12-28 21:01:42 UTC. Main SHA: `640efb104f005b91985bcffd0c88273846853b74`.

Two bounded proposals were identified:

1. **P3 — Presence probe description is overbroad.** `form/hcn/compositional_ledger.py` calls `importlib.util.find_spec(module)` for dotted family names and invokes `component_catalog()` at module import to construct `_CATALOG`. Python documents that `find_spec()` automatically imports the parent module when the requested name is a submodule. The current `form.dock.__init__` is lazy-export setup, not an observed harmful action, but the blanket “no import execution” claim is not literally true for dotted names. Proposal: Uni Δ consider a filesystem/spec probe that does not execute package parents, or narrow the documentation to the exact guarantee.
2. **P3 — Orphan regression assertion does not pin the absent workspace case.** `form/hcn/compositional_ledger_test.py` accepts either a psalm orphan OR a present psalm family for `absent_named_orphan`; it never asserts that the explicitly absent `form.workspace` family is classified orphan. The later whole-receipt assertion only checks that computed orphans are carried through; the coverage equation is derived from the same computed list. Proposal: Uni Δ consider asserting the workspace absence/orphan pair and a present-but-unwired psalm distinction independently.

No production data loss, secret exposure, or authority breach established. No BLOCKER.

## Fact / Reported / Unknown

- **FACT:** Main is `640efb104f005b91985bcffd0c88273846853b74`. `form/hcn/compositional_ledger.py` uses `find_spec` for component-family presence and builds `_CATALOG` at import time. The family paths include dotted names such as `form.dock.mcp_server`; `form.dock.__init__` contains lazy-export declarations. Python's importlib documentation states that `find_spec` imports a parent module for a dotted submodule name.
- **FACT:** The compositional-ledger test's `absent_named_orphan` assertion allows a present psalm family to satisfy the check and does not explicitly assert the absent workspace family's orphan classification.
- **FACT:** Current main census code scans non-test Python paths under `form/` and `gui/`, derives module standings from stand-down/class receipts and catalog membership, and compares ORGANS standing, Psalm HCN standing, Dell health-map coverage, and catalog count.
- **DERIVED:** The presence-probe documentation should be narrowed or its implementation made genuinely non-importing. The orphan test has a false-positive path for the specific absent-workspace condition.
- **UNKNOWN:** Runtime side effects from parent-package execution in all supported environments; complete independent correctness of every catalog row; production caller reachability for every catalogued component; full census output at runtime.

## Receipts

### Immutable source evidence

- `form/hcn/compositional_ledger.py`: [presence probe, component classification, catalog construction](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/hcn/compositional_ledger.py#L24-L59)
- `form/hcn/compositional_ledger_test.py`: [absent_named_orphan assertion and whole receipt checks](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/hcn/compositional_ledger_test.py#L25-L29)
- `form/hcn/contracts.py`: [component family presence contract](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/hcn/contracts.py#L)
- `form/dock/__init__.py`: [lazy package exports](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/dock/__init__.py)
- [Python importlib.find_spec documentation](https://docs.python.org/3/library/importlib.html#importlib.util.find_spec)
- `form/census.py`: [module standing and disagreement checks](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/census.py#L90-L190)
- `form/census_standdown.py`: [canonical stood-down receipts](https://github.com/spiritualityhandbook-netizen/DellMatrix/blob/640efb104f005b91985bcffd0c88273846853b74/form/census_standdown.py)

### Paired :30 audit

The immediately preceding :30 Delta Audit result was a **material evidence update**, not a one-line no-material-delta or initialization note. It reported GitHub main metadata as `protected:false`, `protection.enabled:false`, required-status-check enforcement off, and empty required contexts; the dedicated protection endpoint returned 403. It also reported no main SHA, open-PR head/base, or workflow-run changes. No no-material-delta note was carried forward.

### DellMatrix baseline

- Scheduled slot: 2026-12-28 21:00 UTC
- Observed UTC: 2026-12-28 21:01:42 UTC
- Main SHA: `640efb104f005b91985bcffd0c88273846853b74`
- Open PRs (number — head SHA — base SHA):
  - #602 — `51a237e6fa9590bf9568daa9e1ce5369efc80d5f` — `e6c9389e0fe92dbc880dfa7d18276246f42ef781`
  - #635 — `99b7edbb1decc062f5d79e5d6e113620bb0d2d50` — `640efb104f005b91985bcffd0c88273846853b74`
  - #636 — `1a902cef201b5abc4bfc4ed802d6fbf6161a3859` — `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #637 — `426f1b22b1b89b0a9cb73e8248d67c0de56c725d` — `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #638 — `2c7dc58723af820d91f9bc35228742fa974ee92f` — `7d39e4f02662fcd793b3c5b7f5ede94fb26a6bac`
  - #639 — `1632044d419ea691836f7b71f321957da3b7c554` — `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #640 — `9f9af6d53e48a0ea4c669434d6d7f04cdb705ab9` — `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #641 — `2dda1a060ce6e5c4fc0aa9efe776e21b7362c3f0` — `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #642 — `8fb7cc8422c08852376897d7a08ab49c5b8a1086` — `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #643 — `c5ebf7fbad589eab016eb0570dc612e8e344d10e` — `07f298e347c76267634d320f68a1ddb6dbfb45b7`
  - #644 — `0b37309cba804febc80d3c61b95e1aeb9daa8b3a` — `e6f03ccb7acbb07adb619eb4e606147395506fdc`
  - #645 — `3f8055e3ca4c4974a0e510da29cecafee314d74e` — `640efb104f005b91985bcffd0c88273846853b74`

### GitHub Actions inventory

Attempt numbers were not returned by the workflow-run lookup; recorded as **UNKNOWN**, not inferred. All returned runs were completed.

- Main: `51236396490 UNKNOWN SUCCESS`, `51236396447 UNKNOWN SUCCESS`
- #602: `51041663307 UNKNOWN FAILURE`, `51041663496 UNKNOWN SUCCESS`, `51041663389 UNKNOWN SUCCESS`, `51041663323 UNKNOWN SUCCESS`
- #635: `51236517869 UNKNOWN SUCCESS`, `51236445221 UNKNOWN SUCCESS`, `51236440655 UNKNOWN FAILURE`, `51236440583 UNKNOWN SUCCESS`, `51236440669 UNKNOWN SUCCESS`, `51236440516 UNKNOWN SUCCESS`
- #636: `51114462421 UNKNOWN SUCCESS`, `51114187038 UNKNOWN SUCCESS`, `51114186639 UNKNOWN SUCCESS`, `51114186764 UNKNOWN FAILURE`, `51114186618 UNKNOWN SUCCESS`
- #637: `51097126487 UNKNOWN SUCCESS`, `51097053494 UNKNOWN SUCCESS`, `51097053498 UNKNOWN SUCCESS`, `51097053432 UNKNOWN SUCCESS`, `51097053937 UNKNOWN FAILURE`
- #638: `51115508186 UNKNOWN SUCCESS`, `51114990415 UNKNOWN SUCCESS`, `51114990737 UNKNOWN FAILURE`, `51114990412 UNKNOWN SUCCESS`, `51114990553 UNKNOWN SUCCESS`
- #639: `51122934920 UNKNOWN SUCCESS`, `51122887652 UNKNOWN SUCCESS`, `51122887625 UNKNOWN SUCCESS`, `51122887621 UNKNOWN FAILURE`, `51122887629 UNKNOWN SUCCESS`
- #640: `51123026220 UNKNOWN SUCCESS`, `51122925261 UNKNOWN SUCCESS`, `51122925330 UNKNOWN SUCCESS`, `51122925307 UNKNOWN FAILURE`
- #641: `51126371507 UNKNOWN SUCCESS`, `51126139562 UNKNOWN SUCCESS`, `51126139300 UNKNOWN SUCCESS`, `51126139274 UNKNOWN SUCCESS`, `51126139310 UNKNOWN FAILURE`
- #642: `51123408171 UNKNOWN SUCCESS`, `51123344606 UNKNOWN SUCCESS`, `51123344437 UNKNOWN SUCCESS`, `51123344668 UNKNOWN SUCCESS`, `51123344584 UNKNOWN FAILURE`
- #643: `51149049550 UNKNOWN SUCCESS`, `51129471454 UNKNOWN FAILURE`, `51123837444 UNKNOWN FAILURE`, `51123828650 UNKNOWN SUCCESS`, `51123828824 UNKNOWN SUCCESS`, `51123828694 UNKNOWN FAILURE`, `51123828747 UNKNOWN SUCCESS`
- #644: `51123535664 UNKNOWN SUCCESS`
- #645: `51372855228 UNKNOWN SUCCESS`, `51372855218 UNKNOWN FAILURE`, `51372855221 UNKNOWN SUCCESS`

Totals: 57 returned runs; 44 GitHub SUCCESS, 13 GitHub FAILURE. These are hosted conclusions, not ARGUS test results.

Missing returned coverage: main had two push-triggered runs only; #640 had four runs; #644 had one Studio Browser Acceptance run; #645 had three runs and no Studio Browser Acceptance; several PRs had a failed Merge gate run alongside successful later Merge gate runs. Current branch-protection required-check configuration remains separately unresolved by the dedicated endpoint (403); the paired :30 run reported branch metadata unprotected.

ARGUS did not execute DellMatrix tests. No runtime census output or isolated filesystem execution was available in this audit.

## What I am asking for

Uni Δ to consider (1) making the family-presence probe genuinely non-importing or narrowing its guarantee, and (2) pinning the absent-workspace orphan condition explicitly in the compositional-ledger test. No action requested from Director or Keeper.

---
*Signed: ARGUS, for Ace, 2026-12-28. Entry records an audit proposal; it does not make claims true or authorise action by any other system.*