# Task

Complete a bounded change, investigation or assessment without adding a feature
pipeline.

## Input

Requested result and acceptance, owning checkout/record, supplied approach or
plan, current evidence and permitted actions.

Resume the first unmet phase. Reuse sufficient scope/approach; Prepare adds
review and human decisions only for material unsettled choices.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Prepare
    Prepare --> Prepare: scope or approach needs correction
    Prepare --> Work: sufficient inputs and work authority
    Work --> Work: scoped correction requested
    Work --> Prepare: material scope or approach changes
    Work --> [*]: assessment or local result
    Work --> Delivery: publication authorized
    Delivery --> Work: correction requested
    Delivery --> [*]: result observed
```

1. **Prepare**. Establish only missing constraints and an actionable approach.
   Review material unsettled choices, obtain required human decisions, and
   record them. Existing accepted inputs need no new document, design cycle or
   approval.
2. **Work**. Use the selected implementation or analytical method. Verify the
   result, preserve evidence, and reuse sufficient review. Obtain any remaining
   review required for that result. Investigations/assessments stop with
   evidence, verdict and uncertainty; they do not authorize repairs. A requested
   review is itself judgment, not a trigger for automatic review-of-review.
3. **Delivery**. Use [delivery](delivery.md) only when the requested finish
   needs publication/integration; otherwise return the supported local result.
   Direct documentation placement can use its owning capability without this
   loop.

## Output

Bounded result or verdict, exact evidence, remaining decisions and observed
publication/delivery state when requested.

## Rules

- **Records:** preserve material accepted approach changes and review outcomes
  with their revision when authorized. A small task needs no extra Issue.
- Rework the affected phase; material scope changes return to agreement.
- Human local acceptance gates publication. Preserve unsynced/active evidence; a
  saved report does not establish engineering completion.
