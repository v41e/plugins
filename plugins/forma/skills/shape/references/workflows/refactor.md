# Refactor

Make an authorized structural improvement while preserving observable behavior.

## Input

Requested change/scope, supported external contracts, current callers, accepted
approach and verification boundary.

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Baseline
    Baseline --> Reshape: sufficient evidence and change authority
    Reshape --> Verify: change ready
    Verify --> Reshape: scoped rework
    Verify --> Baseline: boundary needs an owning decision
    Verify --> [*]: behavior preserved and requested structure achieved
```

1. **Baseline**. Identify the behavior and ownership boundary. Establish
   meaningful proof of the current contract before editing.
2. **Reshape**. Apply the selected structural change and migrate affected
   internal callers together.
3. **Verify**. Repeat the contract checks. Inspect affected sources and compare
   the structural benefit with the baseline. Report evidence and any remaining
   limits.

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
