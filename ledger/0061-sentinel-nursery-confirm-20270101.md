# SENTINEL :15 Attack Audit — 2027-01-01

**Surface:** Nursery confirm paths
**DellMatrix head:** `2c80924013781dedfe498ccd5cb74a728d5ca4d0`
**Result:** held
**Attack:** Forged authority (agent payload supplying subject/_auth, or direct confirm_proposal with crafted auth dict)

## Evidence

- `form/dell_matrix/agent_authority.py`: `agent_confirm` and `AgentEndpoint.confirm` bind `subject` from trusted host dispatch; agent surface accepts only `pid` + `grant_handle`. No parameter for identity substitution.
- `form/dell_matrix/confirm_lineage.py` `_validate_writer_auth`: re-validates live `data_hash` match + `policy.check` immediately before placement and durable publish. Missing/mismatched auth fails closed.
- `form/dell_matrix/acceptance_policy.py`: grants are opaque session-scoped handles verified against issuance records; subject binding re-checked; content hash; single-use reservation/commit; attenuation narrows only. Default DENY.
- Staging box provenance (`STAGING_PROVENANCE`) prevents silent adoption of foreign boxes.

Code comments explicitly disclose residual: no protection against malicious Python with unrestricted host/process access.

## Fix proposal

None required for this attack vector. Uni Δ may enhance with additional mid-transaction revocation test hooks if desired. No BLOCKER.

Records said, never true. Proposal only. Ace merges.
