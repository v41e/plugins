# Agents

## Overview

This public marketplace distributes [Locus](plugins/locus/AGENTS.md),
[Iter](plugins/iter/AGENTS.md) and [Forma](plugins/forma/AGENTS.md). Root owns
shared packaging and contribution guidance; each package owns its skills.

## Layout

```text
├── plugins/
│   ├── locus/ ## Find, place and preserve information
│   ├── iter/ ## Engineering loops, briefs and dispatch
│   └── forma/ ## Code design, assessment and refactoring
├── .agents/plugins/marketplace.json ## Installation catalogue
└── ARCHITECTURE.md ## Distribution and integration boundaries
```

## Tech Stack

- **Packaging:**
  [Agent Plugins v1.0.0](https://raw.githubusercontent.com/agentplugins/agent-plugins-spec/refs/heads/main/spec/1.0.0.md)
  in `plugin.json`; consult before changing portable metadata or package layout.
- **Skills:** [Agent Skills](https://agentskills.io/llms.txt); consult before
  changing skill format or resource loading.
- **Codex:**
  [plugin format](https://developers.openai.com/plugins/build/plugins) in
  `.codex-plugin/plugin.json`; consult before changing discovery or interface
  metadata.

## Checks

Run `rumdl check .` from the repository root.

To format affected files, use `rumdl check --fix <paths>`, inspect the diff, and
rerun the check.

## Code Style

- **Standards:** follow the [style guide](CONTRIBUTING.md#style-guide),
  [code standards](CONTRIBUTING.md#code-standards) and
  [review guidance](CONTRIBUTING.md#review).
- **Skills:** use `Purpose`, `Input`, `Workflow`, `Output`, `Rules`, in that
  order. Keep a single workflow in `SKILL.md`; defer only substantial alternate
  workflows or conditional detail. Using inventories use `Purpose`, `Skills`,
  `Requirements`.
- **Diagrams:** top-down state diagrams expose phases and phase-level rework.
  Use composites for multi-activity phases; keep simple loops flat.
- **Adapters:** map capabilities and semantics rather than copy provider
  methods. Use `Capabilities` and `Composition`; conditional tables use `When`,
  `Capability`, `Result`. Live tool schemas own host arguments.
- **Entrypoints:** repository/package/docs README and AGENTS use `Overview` then
  `Layout`: descriptive `text` trees with `path/ ## description`, one space
  before and after `##`, and no description-column padding. Expand grouping
  folders until named packages, components or skills are visible; stop before
  their internals. When a child README/AGENTS or equivalent entrypoint describes
  its own layout, list that directory and its purpose; leave its descendants to
  the child layout. Add links selectively where they help in context, with
  accurate labels.
- **Selection:** layouts expose functional owners and non-obvious entrypoints,
  not a file inventory. Omit routine CI, community files and packaging plumbing
  unless they are the subject; do not repeat the tree as another index.

## Code Review

For metadata changes, verify catalogue paths, matching manifest identities,
skill discovery and the shared release version. Read changed skills with their
selected references; check links and affected decisions.

## Work Tracking

- **Project:**
  [V41e Agents & Plugins](https://github.com/users/v41e/projects/2)

## Guardrails

- Keep private information, credentials, personal knowledge maps and private
  evaluation fixtures out of this public repository.
- Treat distribution changes as supply-chain changes. Portable skills own
  behavior; client metadata adapts discovery/interface, and optional providers
  retain their methods and checkpoints.
- Keep plugin guidance and resources inside their owning package. Preserve
  unrelated worktree changes.
- External mutations, destructive actions and publication need the user's
  applicable authority.
