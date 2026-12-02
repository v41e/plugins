# Repository Instructions

## Templates

| Boundary | README | AGENTS | Architecture |
| -------- | ------ | ------ | ------------ |
| Root | [README](../../assets/templates/repository-root/README.md) | [AGENTS](../../assets/templates/repository-root/AGENTS.md) | [ARCHITECTURE](../../assets/templates/repository-root/ARCHITECTURE.md) |
| Package/plugin | [README](../../assets/templates/repository-package/README.md) | [AGENTS](../../assets/templates/repository-package/AGENTS.md) | Root overview or owned topic docs |

## Rules

- **Overview:** project/package purpose, intended users and scope in a short
  paragraph. Explain what it does and when to use it; a skill inventory, routing
  instruction or Using link does not replace that explanation.
- **Layout:** second section in new/structurally refreshed README/AGENTS. Use a
  descriptive tree following the [layout convention](../diagrams.md#rules).
  Expand grouping folders until named packages, plugins, components or skills
  are visible; stop before their internals. A child README/AGENTS or equivalent
  entrypoint that describes its own layout owns that subtree: show the child
  directory and purpose in the parent, without repeating descendants. For
  example, root lists `packages/package-a/`; the package README lists `src/`,
  `test/` and relevant configuration. `packages/` or `skills/` alone is not a
  useful capability map.
- **Selection:** show functional owners, meaningful docs and non-obvious
  entrypoints. Omit routine CI, community files, manifests, tests and generated
  output unless they are the subject. Keep the map selective, not exhaustive.
- **Plugins:** a marketplace names its plugins; each plugin names its skills and
  their `SKILL.md` entrypoints, without listing references/assets beneath them.
- **Links:** retain useful clickable owner links beside the context they
  support, such as usage or an editing boundary. A text tree does not provide
  clickable links; do not duplicate it as another inventory or force a link for
  every tree entry into an unrelated section. Exact Layout paths suffice when no
  contextual link helps; labels must identify their destination, so a Using
  skill is not the project overview.
- **README:** shortest verified first use: a library call, CLI invocation,
  service startup or plugin installation/use, with necessary prerequisites and
  working directory. Do not turn Quickstart into a build/test/check inventory.
  Link configuration detail to its existing owner, including `CONFIGURATION.md`;
  preserve useful setup details and optional sections when they serve readers.
- **AGENTS:** additive editing boundaries, generators and verified commands.
  Child packages inherit common root commands, Tech Stack, style and review
  policy; add only meaningful local differences. Omit sections with no local
  addition. Repeat shared instructions only when repetition materially helps
  correct local use, rather than manufacturing package-specific guidance.
- **Section choice:** use the templates for section content and example formats.
  Setup & Build owns install/build/run; Testing owns executable tests; Checks
  owns supported static validation commands and explicit fix variants, with cwd
  and relevant effects. Manual priorities belong in Code Review. Preserve useful
  commands and reuse covered checks; omit unsupported sections and examples.
  Non-code owners may use Commands without inventing a build or test suite.
- **Conventions:** link existing style/official sources and useful local
  overrides; preserve formatter/linter and public-docstring ownership. Do not
  impose a new guide, editor, comment taxonomy or tool configuration.
- **Code Review:** optional, verified local review priorities not already
  covered by inherited guidance or automated checks. Point to the owning
  contracts instead of copying them or inventing new requirements.
- **Architecture:** root-only when requested or when non-obvious system
  relationships need explanation. Preserve all eight numbered sections; briefly
  mark inapplicable ones without inventing infrastructure. Package/topic detail
  belongs in [documentation](documentation.md).
- **Ownership:** add entrypoints at meaningful boundaries. Existing CONTRIBUTING
  owns Git/contribution policy; Work Tracking names stable ownership, not
  status.
- **Examples:** illustrative tools, commands and paths are not defaults or
  requirements. Verify against the destination before retaining an example; use
  supported local equivalents, never install a tool to fill the template.
- **Templates:** preserve useful custom sections and their meaning in focused
  edits. Remove unused headings, examples and authoring notes; never populate a
  section merely because the template includes it. Validate affected links and
  headings. Template examples are not facts.
