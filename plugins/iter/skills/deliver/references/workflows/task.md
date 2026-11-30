# Task

## Purpose

Complete a bounded change, investigation or assessment without adding a feature
pipeline.

## Input

Requested result and acceptance, owning checkout/record, supplied approach or
plan, current evidence and permitted actions.

## Workflow

Resume the first unmet phase. Reuse sufficient scope/approach; Prepare adds
review and human decisions only for material unsettled choices.

```mermaid
stateDiagram-v2
    direction TB
    state Prepare {
        direction TB
        state "Bounded outcome and approach" as Prepare_1
        state "Review material choices" as Prepare_2
        state "Accept when required and record" as Prepare_3
        [*] --> Prepare_1
        Prepare_1 --> Prepare_2
        Prepare_2 --> Prepare_3
        Prepare_3 --> [*]
    }

    state Work {
        direction TB
        state "Perform selected work" as Work_1
        state "Verify and reuse required review" as Work_2
        state "Preserve evidence" as Work_3
        [*] --> Work_1
        Work_1 --> Work_2
        Work_2 --> Work_3
        Work_3 --> [*]
    }

    state "Shared native delivery workflow" as Delivery

    [*] --> Prepare
    Prepare --> Prepare: scope or approach needs correction
    Prepare --> Work: sufficient inputs and work authority
    Work --> Work: scoped correction requested
    Work --> Prepare: material scope or approach changes
    Work --> Delivery: requested publication and applicable acceptance
    Delivery --> Work: correction requested
    Delivery --> [*]: requested result observed
```

- **Prepare:** establish only missing constraints and an actionable approach.
  Existing accepted inputs need no new document, design cycle or approval.
- **Work:** use the selected implementation or analytical method and the review
  required for that result. Investigations/assessments stop with evidence,
  verdict and uncertainty; they do not authorize repairs. A requested review is
  itself judgment, not a trigger for automatic review-of-review.
- **Delivery:** use [delivery](delivery.md) only when the requested finish needs
  publication/integration; otherwise return the supported local result. Direct
  documentation placement can use its owning capability without this loop.
- **Records:** preserve material accepted approach changes and review outcomes
  with their revision when authorized. A small task needs no extra Issue.

## Output

Bounded result or verdict, exact evidence, remaining decisions and observed
publication/delivery state when requested.

## Rules

- Rework the affected phase; material scope changes return to agreement.
- Human local acceptance gates publication. Preserve unsynced/active evidence; a
  saved report does not establish engineering completion.
