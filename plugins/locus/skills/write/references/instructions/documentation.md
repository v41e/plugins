# Documentation Instructions

## Templates

| Entrypoint | Template |
| ---------- | -------- |
| docs/README.md | [README](../../assets/templates/documentation/README.md) |
| docs/AGENTS.md | [AGENTS](../../assets/templates/documentation/AGENTS.md) |

## Rules

- **Overview:** scope, audience and distinction from package-local owners.
- **Layout:** second section in new/structurally refreshed README/AGENTS. Use a
  descriptive tree following the [layout convention](../diagrams.md#rules). Name
  the actual topic owners, expanding grouping folders when needed; stop before
  topic internals. Omit routine entrypoint/maintenance files rather than hiding
  topics behind `docs/`.
- **Links:** keep useful source/owner links beside the claim or instruction they
  support, with labels matching the destination. Exact Layout paths suffice
  without links for every entry. No mechanical links or duplicated tree below
  Layout; never invent instructions to accommodate a link.
- **README:** explain the documentation scope and route to topics. Add a
  Quickstart only for a shortest useful first-use or orientation path; omit it
  when Layout already supplies enough orientation.
- **AGENTS:** additive maintenance boundaries, sources/generators and relevant
  commands. Inherit shared Tech Stack, commands, style and review rules; omit
  sections without real local additions. Do not restate shared commands unless
  repetition materially helps correct local use.
- **Section choice:** use the template for command formats and maintenance
  content. Commands owns supported docs build/serve/generation; executable tests
  may use Testing; Checks owns actual static validators and supported fix modes.
  Omit unsupported or fully inherited sections. Examples do not authorize new
  tooling, targets or requirements.
- **Maintenance:** verify changed claims against code, tests, configuration and
  approved decisions; check affected links, examples, commands and output. Edit
  generators at their source and inspect output. Keep source pointers beside
  their owning instruction. These maintenance duties do not replace executable
  Checks. Optional Code Review adds only substantive local review priorities.
- **Topics:** durable concepts, flows, contracts, guides and rationale.
  Code/tests own behavior and expectations; no prescribed topic template.
- **Placement:** use the nearest declared owner and link rather than copy. Keep
  docs flat until subjects need folders. Distributed packages may own local
  docs; root architecture follows [repository rules](repository.md).
- **Evidence:** distinguish implemented, accepted, proposed and verified-live
  state. Check version-sensitive claims against owning/current official sources.
- **Temporary work:** use its work-record owner and
  [Artifact](../workflows/artifact.md) for copies/sync. Reconcile durable
  outcomes into topics instead of retaining a parallel specification hierarchy.
- **Changes:** preserve useful headings in focused edits. Check affected facts,
  links, examples, commands and output; omit empty or redundant sections.
