# Superpowers Integration

Map unmet engineering needs to selected Superpowers methods.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Selected design work is unsettled | `superpowers:brainstorming` | Decisions and remaining human choices |
| A required plan is absent | `superpowers:writing-plans` | Executable steps without duplicating an accepted plan |
| A defect's cause is unclear | `superpowers:systematic-debugging` | Reproduction and supported diagnosis |
| Regression/acceptance proof is needed | `superpowers:test-driven-development` | Meaningful failing/passing evidence under repository policy |
| An accepted compatible plan is ready for Native execution | `superpowers:executing-plans` | Scoped execution in the owning context |
| SDD is selected or justified and delegation authorized | `superpowers:subagent-driven-development` | Delegated execution and its review evidence |
| Independent tasks warrant authorized parallel work | `superpowers:dispatching-parallel-agents` | Separate results and reconciled verification |
| Required code judgment is missing | `superpowers:requesting-code-review` | Judgment for the actual revision |
| Review requests corrections | `superpowers:receiving-code-review` | Evaluated findings and correction evidence |
| Branch integration needs the selected method | `superpowers:finishing-a-development-branch` | Delivery choice within repository policy and existing authority |
| Completion evidence is missing/stale | `superpowers:verification-before-completion` | Current evidence for the requested result |

## Composition

Follow installed contracts and caller/repository choices. Prefer Native when no
topology was selected. Use SDD when fresh task contexts and per-task review
justify authorized delegation; SDD is not parallel execution. No new chat is
needed. Accepted EGM content uses the
[compatible-plan handoff](egm.md#composition).

Reuse equivalent evidence where the selected method permits. Native execution
retains its required fresh whole-branch review when a subagent tool is
available; author execution does not replace independent judgment. Disclose
weaker self-review where the method permits it, and hold decisions requiring
unavailable independent evidence. Material corrections refresh affected judgment
required by the caller/repository; author checks alone do not supply it.

Executors can export rulings/deferred findings and delete ignored workspaces
before returning. Apply the [placement integration](locus.md) before deletion so
useful active/unsynced content and provenance survive independently. Hold
cleanup if preservation cannot be verified, including local-only work. Keep
provider reporting/checkpoints; this adds no separate Iter review pipeline.
