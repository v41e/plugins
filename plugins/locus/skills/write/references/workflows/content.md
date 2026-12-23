# Content

Edit the meaning, structure and navigation of durable information in its owner.

## Input

Content/evidence, destination and editing scope, sources, authority and nearest
instructions.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Resolve
    Resolve --> Reconcile
    Reconcile --> Reconcile: resolvable content change
    Reconcile --> [*]: advice or dry run
    Reconcile --> Place: requested write authorized
    Place --> Verify
    Verify --> Reconcile: correction or concurrent edit
    Verify --> [*]: verified result or pending state
```

1. **Resolve**. Identify the owner, sources, scope, and write authority. Select
   applicable guidance and templates from the table below.
2. **Reconcile**. Edit meaning and structure against the sources. Preserve
   contracts, useful sections, and source links. For advice or a dry run, return
   the proposal here.
3. **Place**. Perform the authorized local or native write. Inspect uncertain
   results before retrying.
4. **Verify**. Read back the result. Check facts, examples, and navigation
   against the current owner. Report unresolved questions and pending changes.

### Guidance

Choose guidance by purpose. Project documentation mirrored to a shared drive
still follows the project documentation guide. Load templates only for the
Markdown entrypoints requested.

| When | Reference |
| ---- | --------- |
| Scope, authority or useful lifetime is unclear | [Ownership](../ownership.md) |
| Repository, package, or plugin entrypoints | [Repository instructions](../instructions/repository.md) |
| Project documentation | [Documentation instructions](../instructions/documentation.md) |
| Knowledge base entrypoints or notes, including shared drives, handbooks, and vaults | [Knowledge base instructions](../instructions/knowledge-base.md) |
| A visual explains the information better | [Diagrams](../diagrams.md) |

Other services keep their native formats and capabilities. Diagram choice is a
format decision; GitHub or another service is a destination, not a separate
content workflow.

## Output

Changed owners/paths, reconciliation, verified result or pending state. Identify
unresolved facts and useful content discarded by explicit replacement.

## Rules

- Verify facts against owned sources; distinguish implementation, accepted
  intent and proposals. Hold unresolved contradictions rather than choosing
  silently.
- Focused edits preserve useful sections and headings. Edit owning generators;
  check affected facts, links, commands/examples and generated output together.
- Stay within authorized scope. Explicit replacement applies only to named
  documents; resolve ambiguous scope before discarding useful/uncertain content.
- For moves, update navigation and retain the source until useful content and
  destination are verified. Publication needs an actual native write/read-back
  or a clear pending result; advice and dry runs stop before Place.
- Work-artifact operations use [Artifact](artifact.md), even during a content
  update.
