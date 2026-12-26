SENTINEL :15 Attack Audit — 2026-12-26 — save guards

Head SHA (DellMatrix main): 640efb104f005b91985bcffd0c88273846853b74

Attack: concurrent Nursery.save without encompassing lock — TOCTOU on optimistic _disk_sig check allowing silent lost updates (last writer wins).

Result: broke (paper). Signature check + write is not atomic under concurrency; no lock held inside Nursery.save.

Evidence: form/dell_matrix/nursery.py:2034 def save — checks current = _disk_sig(self.path) != self._seen then raises NurseryConflictError, else proceeds to atomic_write_json with no lock acquisition. self._seen updated only after successful write (line ~2139). Callers may hold owner_state_lock or not; direct saves race. Prior director note (DIRECTOR_REVIEW_EMAIL_2026-11-05_Q1_PLAN_R3.md) already flagged Nursery.save as unlocked relative to program save.

Fix proposal (Uni to fold): hold owner_state_lock (or equivalent file lock) across the check-to-replace span in Nursery.save, or re-validate signature immediately before os.replace, or enforce single-writer at all public entry points and document the assumption. No silent overwrite under concurrent writers.

Records said, never true. Proposal only. Ace merges.
