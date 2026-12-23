---
name: find
description: Use when authoritative information, its owner or read-only placement advice needs locating.
---

# Find

Find the smallest verified source/owner set that answers the request, including
placement advice based on scope, authority and useful lifetime.

## Input

Question, supplied paths/links or selected surface, current owner and applicable
instructions. A repository is optional.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Locate
    Locate --> Locate: another relevant lead
    Locate --> Verify: candidate
    Locate --> Answer: discovery blocked or no candidate
    Verify --> Locate: resolvable gap in scope
    Verify --> Answer: sufficient evidence or explicit limits
    Answer --> [*]
```

1. **Locate**. Use the explicitly selected surface first, otherwise the current
   owner. Follow relevant local `AGENTS.md` routing through matching children.
2. **Verify**. Check facts and coverage against owned evidence; distinguish
   implemented behavior, accepted decisions, proposals and history. Follow
   relevant linked records regardless of open/closed state.
3. **Answer**. Return the minimum useful pointers, limits, and next action once
   the context is sufficient. Repeat discovery only for a relevant lead or
   resolvable gap in the original question.

| When | Capability | Result |
| ---- | ---------- | ------ |
| Remote work/delivery context is needed | [GitHub](references/platforms/github.md) | Contract, coordination or review evidence |
| An owner outside this repository needs locating | [Knowledge map](references/platforms/knowledge-map.md) | Candidate owner to verify |

Other surfaces use native search/read and declared ownership; maps/adapters are
optional, not required storage.

## Output

Best pointers, why they match, minimum verified context, coverage/uncertainty
and next action. Label proposed placements; observed work state is not inferred
readiness. Return compact alternatives when ownership is ambiguous.

## Rules

- Read-only: no creation, editing, publication, synchronization or execution.
- Chat, memory and maps are leads; verify claims against their owner. Broader
  searches, siblings and unrelated history need a reason in the request.
- Missing/inaccessible/capped evidence is Unknown/Partial, not proof of absence.
  Say when nothing matches clearly rather than guessing.
- Requested changes belong to `locus:write`; engineering continuation belongs to
  its execution owner. Discovery authorizes neither.
