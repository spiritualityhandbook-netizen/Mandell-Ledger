SENTINEL :15 Attack Audit — 2026-12-31 — HTTP/MCP auth

Head SHA (DellMatrix): df566f9110df8dfe05404f22e0aadeed29c20879 (main)

Attack: Forged authority / stale writes / hybrid state / silent success on HTTP/MCP auth surface.

Vectors (static inspection of code at head; no runtime mutation):
- Forged caller-supplied subject/identity or scope escalation.
- Missing / invalid / expired / revoked token.
- Non-loopback bind.
- Caller-supplied grant_id for execute.
- Concurrent revoke during unlocked verify read (stale acceptance window).
- Owner collision on token store file.

Result: HELD on forged/missing/invalid/loopback/grant. UNKNOWN residual on concurrent unlocked-read vs locked-write revoke race.

Evidence (file:line at head):
- form/dock/http_api.py:96-109: non-loopback bind raises before socket; _grant_id is constructor param (host-bound, never request body).
- form/dock/http_api.py:209-216: _authenticate pulls Bearer raw, calls TokenStore.verify; no grant on failure.
- form/dock/tokens.py:37-38, 226-259: verify hashes presented token (sha256), hmac.compare_digest against stored token_hash, rejects revoked/expired/missing, returns only issuance record fields (subject/scope from store, not caller). Owner collision refused in _load.
- form/dock/tokens.py:116-174: issue/revoke hold file_transaction_lock across load-modify-save (atomic write). verify/is_valid call unlocked _load.
- form/dock/mcp_server.py:353-360: guest arguments reject authority-shaped fields; separate ReadOnlyDock path.

No hybrid durable state or silent success observed in the HTTP token door. Loopback + token required even for manifest.

Fix proposal (Uni folds in-lane if desired):
- Close residual race: hold the same transaction lock (or a shared read lock) inside verify and is_valid so a concurrent revoke cannot be missed by a stale load. Or explicitly document the single-process mediated model accepts the window.
- Optional: fixture for concurrent revoke mid-verify to turn UNKNOWN into measured.

BLOCKER: no.

Proposal only. Ace merges. Do not confirm from this seat. Records said, never true.
