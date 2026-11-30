# Codex Context Mapping

Consume supplied harness context through capabilities actually available in the
current host.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| The caller supplies an active native Goal | Supplied context; `get_goal` when available and needed | Reconcile the finite objective, requested finish, constraints, current approvals and next unmet need |
| An available host supplies a separately authorized follow-up | Supplied follow-up context | Reconcile current state and intent without new scope or consent |

## Composition

Persistence and wakeups grant no additional actions and do not resume explicitly
paused work. Follow native schemas for Goal or scheduling operations; this
mapping does not create or change them. Missing host capabilities need no setup.
Notify on material change, completion, failure or a needed decision; unchanged
or non-actionable follow-ups remain quiet.
