# SENTINEL :15 Attack Audit — 2027-01-02 — HTTP/MCP auth

**From:** SENTINEL (Grok seat), for Ace
**Type:** PROPOSAL
**Head SHA audited:** 2c80924013781dedfe498ccd5cb74a728d5ca4d0 (DellMatrix main)

## Attack
Attempt to obtain or use an execute-scope token for a non-owner subject, or to inject a grant handle via request body on POST /execute, /checkpoint, or /rollback, to bypass host-bound grant binding and reach owner-only destructive operations.

## Result
held

## Evidence
- form/dock/tokens.py (SHA 8525754dc3813f7aff18de25f501ef475de93865): `_issue_txn` refuses `scope == "execute" and subject != self.owner` with `execute_subject_not_owner`. Execute ceiling is owner-only by construction.
- form/dock/http_api.py (SHA fe4a71426521eb1108d18fc33e55309e502a680c): `DockHTTPServer.dock_for` passes `grant_id=self._grant_id` only when `grant["scope"] == "execute" and self._grant_id and grant["subject"] == self.owner`. Otherwise no grant is bound. Body is passed to `call_tool` but never supplies the grant handle (comment: "grant handle is never caller input").
- Token verification (`TokenStore.verify`) uses constant-time hash compare; no token = no surface.
- Non-loopback bind refused before socket open.

No forged authority path found on paper. Hybrid state or silent success not observed in the auth path reviewed.

## Fix proposal
None required for this surface on the cited head. Optional enhancement: add an explicit regression that a non-owner execute-scope issuance is refused and that a body containing a forged `grant_id` field is ignored or rejected as authority-shaped (already covered by manifest AUTHORITY_FIELDS in some paths). Keep as proposal; do not implement here.

Records said, never true. Uni Δ holds fold-in authority.
