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

- **Scope:** evidence sources stay read-only across files, Git, records, chats,
  schedules and live systems. Producing the requested brief grants no dispatch
  or work-state mutation.
- **Coverage:** missing/inaccessible/truncated evidence is **Unknown** or
  **Partial**. Report missing required unattended inputs rather than guessing.
- **Time:** current state is not interval progress. Distinguish integrated,
  released and deployed; activity/status/silence does not establish acceptance.
- **Status:** relate changes, quiet work and investigations to goals. Supersede
  CI failure only with newer success for the same stable workflow, branch and
  commit; incomplete attempts remain **Partial**.
- **Plan:** query historical progress only within `lookback`, never future
  events. Compare impact, urgency, dependencies, readiness and uncertainty
  against supplied capacity; label assumptions, invent no budgets or project
  limits. Reconcile earlier recommendations with later human decisions; consider
  stopping low-value work and opportunities beyond the backlog. Recommend focus,
  not implementation steps or approved commitments.
- **Retrospective:** without approved intent, state **Missing baseline** and
  assess observed results without inventing commitments; linked decisions can
  retain intent after temporary copies are removed. Preserve dated amendments
  rather than rewriting original commitments. Assess execution and whether the
  work was worthwhile, including evidenced rework/review delays; label causal
  hypotheses and require repeated evidence for recurring friction.
- **Finish:** stop when more evidence would not change the judgment. Daily,
  weekly and monthly are cadences, not workflows; use only warranted sections.
