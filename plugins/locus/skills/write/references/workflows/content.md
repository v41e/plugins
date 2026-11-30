# Content

## Purpose

Edit the meaning, structure and navigation of durable information in its owner.

## Input

Content/evidence, destination and editing scope, sources, authority and nearest
instructions.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Resolve
    state Resolve {
        direction TB
        state "Owner, sources and authority" as Resolve_Owner
        state "Relevant guidance and template" as Resolve_Guidance
        [*] --> Resolve_Owner
        Resolve_Owner --> Resolve_Guidance
        Resolve_Guidance --> [*]
    }
    state Reconcile {
        direction TB
        state "Edit meaning and structure" as Reconcile_Content
        state "Keep contracts, sources and useful sections" as Reconcile_Preserve
        [*] --> Reconcile_Content
        Reconcile_Content --> Reconcile_Preserve
        Reconcile_Preserve --> [*]
    }
    state Place {
        direction TB
        state "Authorized local or native write" as Place_Write
        state "Inspect uncertain result" as Place_Inspect
        [*] --> Place_Write
        Place_Write --> Place_Inspect
        Place_Inspect --> [*]
    }
    state Verify {
        direction TB
        state "Check facts, examples and navigation" as Verify_Content
        state "Verified content or unresolved questions" as Verify_Result
        [*] --> Verify_Content
        Verify_Content --> Verify_Result
        Verify_Result --> [*]
    }
    Resolve --> Reconcile
    Reconcile --> Reconcile: resolvable content change
    Reconcile --> Place: requested write authorized
    Place --> Verify
    Verify --> Reconcile: correction or concurrent edit
    Verify --> [*]: verified result or pending state
```

Load only relevant guidance:

| When | Reference |
| ---- | --------- |
| Scope, authority or useful lifetime is unclear | [Ownership](../ownership.md) |
| Creating/refreshing repository entrypoints | [Repository instructions](../instructions/repository.md) |
| Creating/refreshing documentation | [Documentation instructions](../instructions/documentation.md) |
| Creating/refreshing vault content | [Vault instructions](../instructions/vault.md) |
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
