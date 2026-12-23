---
name: orchestrate
description: Use when the caller explicitly requests dispatching engineering work through project-owned tasks across an ordered project list.
---

# Orchestrate Projects

Dispatch the caller's engineering assignment through project-owned tasks in
order.

## Input

Explicit dispatch request, ordered projects, assignment, requested execution
settings and applicable scope/delivery/production boundaries.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Resolve
    Resolve --> Dispatch: project and assignment identified
    Resolve --> Held: identity ambiguous
    Dispatch --> Observe: create or continue once
    Observe --> Observe: running, setup or timeout
    Observe --> Next: confirmed outcome
    Observe --> Held: shared failure or uncertain running state
    Next --> Resolve: independent next project authorized
    Next --> [*]: no eligible next project
    Held --> [*]: report unresolved and unstarted work
```

1. **Resolve**. Identify the exact owner and task through the
   [harness adapter](references/harnesses/codex.md). Continue only an unfinished
   task for the same project and assignment. Titles and linked Issues/PRs cannot
   establish a match. Partial discovery cannot establish absence.
2. **Dispatch**. Continue that match or create a task only when authorized. Send
   one standalone owner prompt preserving the assignment, requested finish,
   known checkout/revision, pending evidence, and authority. Pass execution
   settings through supported tool arguments.
3. **Observe**. Wait for that task alone. Record its confirmed outcome. Never
   redispatch on setup delays or timeouts.
4. **Next**. Check authorization and independence in the caller's order before
   advancing.
5. **Held**. On a stop, report blockers, unresolved and unstarted work, and
   required human actions.

## Output

Ordered project/task identities, outcomes, blockers, unstarted projects and
required human actions.

## Rules

- Discussion or a matching idle task does not authorize dispatch. Keep caller
  order; do not scout/rank replacement work or restart accepted phases.
- Preserve signing and separate commit/push/PR/merge/release/deployment grants;
  newer restrictions override earlier grants.
- Dependent work stays held. Shared permission failures, interruption or
  exhausted budget stop dispatch.
- Local subagents cannot replace project-owned tasks. Never edit child repos
  from the umbrella context or bypass a worker's denied action.
