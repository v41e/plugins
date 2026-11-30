---
name: find
description: Use when authoritative information, its owner or read-only placement advice needs locating.
---

# Find

## Purpose

Find the smallest verified source/owner set that answers the request, including
placement advice based on scope, authority and useful lifetime.

## Input

Question, supplied paths/links or selected surface, current owner and applicable
instructions. A repository is optional.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state Locate {
        direction TB
        state "Selected source and owner" as Locate_1
        state "Relevant instructions and candidates" as Locate_2
        [*] --> Locate_1
        Locate_1 --> Locate_2
        Locate_2 --> [*]
    }

    state Verify {
        direction TB
        state "Read owned evidence" as Verify_1
        state "Check facts and coverage" as Verify_2
        [*] --> Verify_1
        Verify_1 --> Verify_2
        Verify_2 --> [*]
    }

    state Answer {
        direction TB
        state "Minimum useful pointers" as Answer_1
        state "Limits and next action" as Answer_2
        [*] --> Answer_1
        Answer_1 --> Answer_2
        Answer_2 --> [*]
    }

    [*] --> Locate
    Locate --> Locate: another relevant lead
    Locate --> Verify: candidates found
    Locate --> Answer: discovery blocked or no candidate
    Verify --> Locate: resolvable evidence gap within scope
    Verify --> Answer: sufficient evidence or explicit limits
    Answer --> [*]
```

- **Locate:** use the explicitly selected surface first, otherwise the current
  owner. Follow relevant local `AGENTS.md` routing through matching children.
- **Verify:** read owned evidence; distinguish implemented behavior, accepted
  decisions, proposals and history. Follow relevant linked records regardless of
  open/closed state.
- **Answer:** stop at sufficient verified context. Repeat discovery only for a
  relevant lead or resolvable gap in the original question.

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
