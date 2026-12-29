---
name: brief
description: Use when preparing a read-only status brief, focus plan, or retrospective across one or more projects.
---

# Brief Current Work

Turn evidence into judgments about outcomes, priorities and decisions.

## Input

Scope, audience, goals/prior decisions, one captured `as_of` and the
caller/runtime IANA timezone:

| Analysis | Required context |
| -------- | ---------------- |
| Status | Historical `status_window` and current work |
| Plan | Future `planning_horizon`, unfinished work/dependencies, supplied capacity/review policy; optional historical `lookback` |
| Retrospective | Historical `retrospective_window`, approved intentions, dated amendments and prior improvement decisions |

## Workflow

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Evidence
    Evidence --> Assessment
    Assessment --> Evidence: material gap can be resolved
    Assessment --> Synthesis: supported judgment or explicit limits
    Synthesis --> [*]
```

1. **Evidence**. Select the question, window, and baseline. Resolve calendar
   windows in the supplied timezone. Use UTC `start <= event < end` for
   historical queries. Screen compact evidence before deep reads. Load relevant
   [Codex](references/harnesses/codex.md),
   [GitHub](references/platforms/github.md),
   [EGM](references/integrations/egm.md), or
   [Superpowers](references/integrations/superpowers.md) evidence mappings.
2. **Assessment**. Apply the selected analysis rules to the source details.
   Compare consequences and alternatives, and identify uncertainty that could
   change the judgment.
3. **Synthesis**. Connect the judgment and next decision to evidence links and
   coverage limits.

## Output

Judgment, consequence for goals, evidence links, coverage/limits and next
decisions:

| Analysis | Result |
| -------- | ------ |
| Status | Progress, current risks, unresolved commitments and decisions/reviews due; brief when healthy with no action due |
| Plan | Feasible recommended outcomes, completion criteria, dependencies, rationale, deferrals and known owners; no new work is a valid recommendation |
| Retrospective | Results versus approved intent, material deviations/causes and continue/change/stop recommendations; separate outstanding approved work from new proposals |

## Rules

- Treat files, Git, records, chats, schedules, and live systems as read-only
  evidence. Producing the requested brief grants no authority to dispatch work
  or change its state.
- Mark missing, inaccessible, or truncated evidence **Unknown** or **Partial**.
  Report required inputs missing from unattended runs. Do not guess.
- Separate current state from progress during the interval. Distinguish
  integration, release, and deployment. Activity, status, and silence do not
  establish acceptance.
- In status reports, relate changes, quiet work, and investigations to goals.
  Supersede a CI failure only with a newer success for the same stable workflow,
  branch, and commit. Incomplete attempts remain **Partial**.
- When planning, query historical progress only within `lookback`. Never query
  future events. Weigh impact, urgency, dependencies, readiness, and uncertainty
  against supplied capacity. Label assumptions and never invent budgets or
  project limits. Reconcile recommendations with later human decisions. Consider
  stopping low-value work and looking beyond the backlog. Recommend focus
  without prescribing implementation steps or claiming approval.
- In retrospectives without approved intent, state **Missing baseline** and
  assess observed results without inventing commitments. Linked decisions can
  preserve intent after temporary copies are removed. Preserve dated amendments
  and original commitments. Assess execution and whether the work was
  worthwhile, including evidence of rework and review delays. Label causal
  hypotheses and require repeated evidence for recurring friction.
- Stop when more evidence would not change the judgment. Treat daily, weekly,
  and monthly as reporting cadences. Include only warranted sections.
