SENTINEL :15 Attack Audit — 2026-12-27 — Dock tiers/grants

Head SHA: 640efb104f005b91985bcffd0c88273846853b74 (main)

Attack: Forged authority / stale writes / hybrid state / silent success on dock tiers/grants.

Vectors tested (paper):
- Dock seat with tier outside none/read/propose (e.g. "execute").
- Declare perceives including "grant_handle" or "credential" (never classes).
- Perceive never class after dock.
- Lease skill in NEVER set.
- Room egress of non-knowledge class.
- AgentEndpoint.confirm with forged subject (no parameter exists).

Result: HELD.

Evidence (file:line at head):
- form/dock/composition.py: dock_seat checks tier in _TIERS else authority_increase_refused; never data class refuse; min_tier check; all returns authority_granted=none.
- form/dock/composition.py: perceive rechecks never and declaration.
- form/dock/composition.py: lease_skill refuses NEVER; room_egress only KNOWLEDGE_CLASSES.
- form/dell_matrix/agent_authority.py: AgentEndpoint.__slots__ and confirm only accepts pid, grant_handle; subject bound at __init__ from trusted host; no payload subject.

Fix proposal: None. Surface holds against the vectors. Continue rotation. Optional: add fixture for concurrent dock_seat race if multi-thread threat model expands (current single-process).

BLOCKER: no.

Proposal only. Uni folds if desired. Do not merge from this seat.
