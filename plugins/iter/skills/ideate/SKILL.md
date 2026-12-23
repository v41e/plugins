---
name: ideate
description: Use when an idea should be captured or explored without starting delivery.
---

# Ideate

Capture or explore a possibility, then park it independently of delivery.

## Input

Problem, possibility or question; intended owner, exploration request and
recording authority.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Capture
    Capture --> Explore: exploration requested
    Explore --> Capture: idea and open questions
    Capture --> Preserve: requested idea outcome ready
    Preserve --> Parked: recorded or retained pending publication
    Parked --> [*]
```

1. **Capture**. Record the possibility, its owner, and open questions. Use
   [Locus](references/integrations/locus.md) or an available equivalent if the
   owner needs discovery.
2. **Explore**. When requested, use [EGM](references/integrations/egm.md) or an
   available equivalent to refine the proposal and identify what remains
   uncertain.
3. **Preserve**. Use Locus or an equivalent within the recording grant. Retain
   the idea locally if publication is pending.
4. **Parked**. Report the location, unresolved questions, and publication
   status. Stop before delivery.

## Output

Parked idea/proposal, owning location, open questions and any pending
publication.

## Rules

- Capture requires no additional brief, design or Issue. A later request to
  build enters `iter:deliver`.
- Preserve local-only scope and provider checkpoints. Recording grants no
  implementation or delivery authority.
