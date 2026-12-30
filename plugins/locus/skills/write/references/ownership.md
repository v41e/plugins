# Knowledge Ownership

| Owner | Information |
| ----- | ----------- |
| Code, tests, configuration | Runtime behavior, executable expectations and configured truth |
| README | Context, local Layout, usage, navigation, and stable Work Tracking links when available |
| AGENTS | Critical instructions, local constraints, commands, checks, and guardrails |
| docs topics / root architecture | Durable explanation and declared system overview |
| Community/configuration entrypoints | Contribution, security, support, legal and configuration policies |
| Work records and temporary copies | Requested outcome, accepted spec/plan, decisions and review evidence |
| Skills, scripts, hooks and tool schemas | Reusable methods and deterministic capabilities |
| Native harness configuration | Settings in their verified supported format |
| Knowledge bases and connected services | The narrowest declared topic or native field owner |

- **Scope**: cross-project preferences belong in the exposed global instruction
  source; local guidance belongs at its nearest boundary. Edit generators when
  they own output; link shared procedure instead of copying it everywhere.
- **Lifetime**: reconcile durable conclusions into topics. Keep desired changes
  and historical alternatives distinct from implemented behavior.
- **Artifacts**: use [Artifact](workflows/artifact.md) for identity, native
  content, synchronization and safe retention. Caller/Iter owns progress,
  required review, acceptance and completion; storage does not establish them.

## Entrypoints

- **README** opens with the title and a short introduction for its readers.
  Follow with one local [Layout](diagrams.md#rules) in place of Structure, then
  Getting Started. In a knowledge base, omit Layout when there are no stable
  paths to show. Keep useful domain sections after this common opening. Include
  Work Tracking when applicable and retain relevant contribution and license
  sections.
- **Getting Started** is a short numbered list in every README. Walk readers
  through one useful task, from any required setup to a recognizable result.
  Place links, commands, and examples in the steps that use them. A small
  collection can show how to find and use one source.
- **Work Tracking** belongs in README when a stable coordination owner exists.
  Use a table with `Type`, `Resource`, and `Use for` columns, even for one row.
  Give each resource its own row. Identify its type, link its name when the
  destination is verified, and describe its purpose. Keep live status in work
  records. Link inherited tracking only when useful and reachable from the
  delivered files. Check packages in isolation.
- **AGENTS** opens with pointers to the relevant README, Layout, and optional
  Work Tracking section. Use only links that resolve in the delivered files, as
  in the [root example](../assets/templates/repository-root/AGENTS.md). For
  [knowledge bases](instructions/knowledge-base.md), use one relative README
  link for all three. Read only the sections needed for the task. Keep critical
  instructions usable without following links. Add only relevant local sections
  before Guardrails. Do not copy the tree. Use `- **Key**: value` for recurring
  fields and commands. Write standalone rules as direct sentences without
  labels, including in `Rules` and `Guardrails`.
- **Standalone instructions** at global scope or boundaries without a README
  state their own scope and constraints. Never invent navigation targets.
- **README and AGENTS templates** illustrate the requested files. Verify
  commands, tools, paths, and examples against the destination. Omit unsupported
  or fully inherited sections, unused examples, placeholders, and authoring
  notes. Never install a tool or add a requirement to fill a template.
- **Links** belong beside the claim or action they support. Label them for the
  actual destination. Exact paths suffice in Layout. Avoid a second inventory.
  In a knowledge base, link to a parent guide only when it helps readers
  complete a task or find a resource.
- **Changes** preserve existing responsibilities and useful custom sections.
  Keep established headings in focused edits. When moving or renaming a section,
  update inbound links and verify anchors in the destination.
