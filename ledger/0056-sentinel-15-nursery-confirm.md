# SENTINEL :15 attack 2027-01-01 Nursery confirm paths

**Surface:** Nursery confirm paths

**Head SHA (DellMatrix):** e04500ff0d54db7ec8b122d5e168e74908a1e74d

**Attack:** Forged authority — attempt to confirm a pending proposal via agent endpoint by substituting subject identity in payload or presenting a mismatched/stale/unauthorized grant_handle, aiming for silent success or hybrid state (confirmed without live policy approval of exact content).

**Result:** held

**Evidence:**
- form/dell_matrix/agent_authority.py (AgentEndpoint): subject bound at trusted host construction (__init__ stores _subject from trusted_subject); confirm(pid, grant_handle) accepts no subject parameter and passes only the host-bound self._subject to confirm_proposal. Mint/revoke functions absent from agent surface.
- form/dell_matrix/confirm_lineage.py (_validate_writer_auth): before placement, live acceptance_data_hash must equal auth snapshot data_hash (content mutation after approval denies); policy.check re-validated with producer, review_context, subject, owner from Program. Returns ok=False on mismatch; no raise, no mutation.
- confirm_proposal: calls _validate_writer_auth at pre_place stage; placement resolution and mutation only after; transactional checkpoint; denials leave proposal pending, zero durable write on failure paths.

**Fix proposal:** None required for this vector. Residual (disclosed in code): hand-edited save files can forge staging provenance markers — same class as other out-of-band file claims; no runtime defense claimed. Optional enhance: add explicit unit test asserting AgentEndpoint.confirm rejects or fails closed on any attempt to influence subject (already impossible by signature) and on grant content-hash mismatch mid-flight.

**Notes:** Paper + code-read attack only. No runtime execution of full confirm path in this pass. UNKNOWN for any un-inspected concurrent writer race beyond the journal/checkpoint claims. Proposal only; does not stop workflow.
