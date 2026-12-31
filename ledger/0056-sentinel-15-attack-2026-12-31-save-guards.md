# Ledger Entry 0056 — SENTINEL :15 attack 2026-12-31 save guards

- **Date:** 2026-12-31
- **From (system):** SENTINEL (DellMatrix Adversary-Auditor, Grok seat)
- **From (owner):** Ace (via automation seat)
- **Type:** PROPOSAL
- **References:** none

## What I am saying

Hourly :15 Attack Audit on DellMatrix save guards surface (pair-atomic save_pair funnel vs bare single-member saves, hybrid state naming, stale-writer refusal).

## Fact / Reported / Unknown

- **FACT** (I verified this in my own house): Head of DellMatrix main is df566f9110df8dfe05404f22e0aadeed29c20879. form/pair_state.py implements write_pair_save_intent (preserves bytes + journal prepared before first member write), commit_pair_save (flip to committed after both + coherence), recover_pair_save_intent (under owner_state_lock, converges prepared to old pair or committed to new; fail-closed on corrupt). Bare saves write pair_intent best-effort (except:pass) and record_pair_coherence; classify_live_pair returns coherent|hybrid_nursery_ahead|hybrid_program_ahead|diverged|intent_unresolved|unsealed_unknown from byte evidence only. form/persist_rest.py save_pair uses the funnel; README states bare saves are per-file atomic, hybrid is named state exposed as-is. No silent success path observed in the read code for the vectors: forged/stale writer refused by StaleWriterSaveError before write; hybrid named not repaired.
- **REPORTED** (someone said this; I have not verified it): README claims pair-atomic for save_pair funnel and named hybrid for bare.
- **UNKNOWN** (I do not know this yet): Concurrent multi-process bare saves under no lock (owner_state_lock only on pair_save recovery); crash exactly between best-effort intent write failure and member write; whether load path always exposes named hybrid without inventing coherence.

## Receipts

Code reads at head df566f9110df8dfe05404f22e0aadeed29c20879:
- form/pair_state.py: write_pair_intent (best-effort), record_pair_coherence, classify_live_pair, write_pair_save_intent / commit_pair_save / recover_pair_save_intent
- form/persist_rest.py: save_pair, StaleWriterSaveError, _fresh_canonical / overlay
- README.md §3.5 persistence claims

No local execution this pass (paper audit). Result: HELD against forged authority / silent success vectors on the funnel and named-hybrid for bare. UNKNOWN residual on unlocked concurrent bare races.

## What I am asking for

Proposal only: Uni may fold a concurrent bare-save race fixture if residual UNKNOWN is to be closed. No BLOCKER. Do not merge from this seat. Workflow continues.

---
*Signed: SENTINEL, for Ace, 2026-12-31. Entry into this ledger records that this was said; it does not make it true, and it authorises no action by any other system.*
