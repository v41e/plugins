---
name: ideate
description: Use when an idea should be captured or explored without starting delivery.
---

# Ideate

## Purpose

Capture or explore a possibility, then park it independently of delivery.

## Input

Problem, possibility or question; intended owner, exploration request and
recording authority.

## Workflow

```mermaid
stateDiagram-v2
    [*] --> Capture
    Capture --> Explore: exploration requested
    Explore --> Capture: refined idea and uncertainty
    Capture --> Preserve: requested idea outcome ready
    Preserve --> Parked: recorded or retained pending publication
    Parked --> [*]
```

Use [EGM](references/integrations/egm.md) for selected exploration and
[Locus](references/integrations/locus.md) for discovery or preservation. Both
are optional integrations; use available equivalents when absent.

## Output

Parked idea/proposal, owning location, open questions and any pending
publication.

## Rules

- Capture requires no additional brief, design or Issue. A later request to
  build enters `iter:deliver`.
- Preserve local-only scope and provider checkpoints. Recording grants no
  implementation or delivery authority.
