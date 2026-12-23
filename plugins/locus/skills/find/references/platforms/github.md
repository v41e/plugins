# GitHub Adapter

Find the smallest relevant contract, coordination or delivery evidence.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Work contract is needed | Issue and relevant comments | Problem, decisions and accepted spec/plan snapshots |
| Coordination state is needed | Existing Project item | State interpreted from verified metadata/policy |
| Delivery evidence is needed | Existing PR, checks/reviews | Verification, deviations and observed delivery |

## Composition

Follow explicitly named Issues/PRs regardless of state. Otherwise consult Work
Tracking in the root README or the existing repository declaration. In a table,
match `Type` and `Use for` to the request and follow the relevant `Resource`
link. Missing tracking context is not evidence that no work exists. Search
repository-scoped open work when useful. In a cross-repository Project, filter
to the exact repository first.

Resolve status meanings from metadata/policy. Exclude completed work only when
that meaning is unambiguous; unknown state remains visible. Read completed or
archived history when explicitly named, directly depended upon, or needed to
explain current durable truth.

For work-state questions, read only the owning Issue, current Project item and
linked PR needed for the judgment. Otherwise select the strongest match; when
ambiguous, return compact pointers before loading many bodies/comments. Missing
or capped discovery remains Unknown/Partial.

After delivery, verify current behavior against code, tests or owned docs when
that is the question; historical records alone do not establish current truth.
