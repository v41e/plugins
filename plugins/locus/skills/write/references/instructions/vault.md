# Vault Instructions

## Templates

| Boundary | README | AGENTS |
| -------- | ------ | ------ |
| Root | [README](../../assets/templates/vault-root/README.md) | [AGENTS](../../assets/templates/vault-root/AGENTS.md) |
| Lane | [README](../../assets/templates/vault-lane/README.md) | [AGENTS](../../assets/templates/vault-lane/AGENTS.md) |

## Rules

- **Templates:** examples illustrate note, boundary and command formats; they do
  not prescribe a linter, metadata schema, retrieval tool or managed view. Keep
  only verified local equivalents and omit unsupported sections.
- **Existing vault:** preserve actual organization, names and note formats
  unless migration/reset is requested; entrypoint creation grants no
  reorganization.
- **Overview:** vault/lane purpose, audience and placement boundary.
- **Layout:** second README/AGENTS section. Use a shallow, descriptive,
  non-exhaustive tree of actual lanes/topic owners following the
  [layout convention](../diagrams.md#rules). Skip routine files unless they
  explain a meaningful boundary.
- **Links:** put useful owner/source links in the boundary or instruction they
  explain; omit mechanical links immediately below the tree.
- **Root:** README explains purpose and placement; AGENTS owns shared editing,
  retrieval and verification rules. Checks contains supported lint/link/template
  or other static validator commands, with working directory, setup, explicit
  fix variants and material effects. Keep retrieval instructions in Retrieval
  and manual source/output verification beside its maintenance rule. Omit
  unsupported command sections; invent no tooling or live verification.
- **Lane:** semantic title, purpose, immediate owners and neighboring
  boundaries. Lane AGENTS inherits shared rules and commands; add only
  meaningful local maintenance differences and omit unsupported or redundant
  sections.
- **Notes:** integrate in the narrowest topic owner. Structured knowledge goes
  to its known lane; unclassified capture goes to the established inbox.
- **New/reset PARA:** default lanes are `inbox`, `projects`, `areas`,
  `resources`, `archives`, `system`; use lowercase kebab-case names and nested
  folders over mixed separators.
- **Navigation:** canonical links resolve to files; preserve established note
  links/formats in focused refreshes. Keep repository tracking with its owner.
