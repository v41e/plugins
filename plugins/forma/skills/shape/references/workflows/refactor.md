# Refactor

## Purpose

Make an authorized structural improvement while preserving observable behavior.

## Input

Requested change/scope, supported external contracts, current callers, accepted
approach and verification boundary.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    state Baseline {
        direction TB
        state "Behavior and ownership boundary" as Baseline_1
        state "Meaningful before-change proof" as Baseline_2
        [*] --> Baseline_1
        Baseline_1 --> Baseline_2
        Baseline_2 --> [*]
    }

    state Reshape {
        direction TB
        state "Selected structural change" as Reshape_1
        state "Migrate affected internal callers" as Reshape_2
        [*] --> Reshape_1
        Reshape_1 --> Reshape_2
        Reshape_2 --> [*]
    }

    state Verify {
        direction TB
        state "Repeat contract proof" as Verify_1
        state "Check structural benefit and affected sources" as Verify_2
        [*] --> Verify_1
        Verify_1 --> Verify_2
        Verify_2 --> [*]
    }

    [*] --> Baseline
    Baseline --> Reshape: sufficient evidence and change authority
    Reshape --> Verify: coherent change ready
    Verify --> Reshape: scoped correction needed
    Verify --> Baseline: boundary needs an owning decision
    Verify --> [*]: behavior preserved and requested structure achieved
```

Optional `caveman:safe-refactor` supplies compatible execution discipline;
Superpowers can own plan execution/verification. Use the caller's selected
method and review requirements.

## Output

Requested structural change, migrated callers, before/after evidence, concrete
benefit and remaining limits or decisions.

## Rules

- Preserve supported external contracts, serialization, observable identity,
  evaluation order, side effects and failure behavior. Internal interfaces may
  change when their callers migrate together.
- Preserve validation, error handling, useful documentation and safety. Keep
  intermediate changes coherent; separate behavior fixes or scope expansions.
- For infrastructure, preserve resource IDs/scopes, permissions and lifecycle;
  compare synthesized artifacts. This is verification guidance, not authority to
  deploy or change cloud resources.
- Repeat meaningful contract proof through the selected method. If no adequate
  preservation evidence is available, report the limit before risky changes;
  failed proof returns to the affected phase, not a completion claim.
