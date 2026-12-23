# Knowledge Base Instructions

Use this guide for a shared drive, team handbook, Obsidian vault, or subfolder
such as a vault lane. Edit an individual note without creating new entrypoints.

## Templates

| Scope | README | AGENTS |
| ----- | ------ | ------ |
| Collection or subfolder | [README](../../assets/templates/knowledge-base/README.md) | [AGENTS](../../assets/templates/knowledge-base/AGENTS.md) |

## Rules

Apply the shared
[README and AGENTS responsibilities](../ownership.md#entrypoints) and
[Layout convention](../diagrams.md#rules).

### README

- **Introduction.** Name the audience and explain what belongs in this
  collection or folder.
- **Layout.** Show the immediate owners. Keep project decisions with the project
  and reusable findings with their topic.
- **Getting Started.** Use a short numbered list for one real task, such as
  checking a guide against an approved decision. Link the relevant sources, show
  how to verify the result, and point to AGENTS for maintenance commands.
- **Boundaries or Conventions.** Add these after Getting Started only when
  readers need help deciding where a note belongs.
- **Work Tracking.** Use the shared table format only for stable coordination
  resources owned here. Leave repository status and acceptance in work records.

### AGENTS

- **Scope.** Use the template as written for a new standalone collection with a
  sibling README. Keep one relative README link. Without a README, state the
  scope directly. Preserve existing local constraints.
- **Writing Style.** Keep both tables in standalone instructions so they work
  without Locus. Match the Mermaid table to [Views](../diagrams.md#views).
  Reserve callouts for compatible viewers. Use bold labels when support is
  uncertain or unavailable.
- **Local practices.** Add sections only for established needs. Writing Notes
  can cover naming, metadata, and sources. Retrieval can describe search, scoped
  fallbacks, and limits.
- **Checks.** List supported static validators, setup, and working directory.
  Separate read-only commands from fix commands and describe what each fix
  changes. Keep manual verification with the maintenance rule.
- **Guardrails.** Put brief local rules here. Subfolders inherit shared rules
  and commands. Leave the writing tables with the parent unless the folder must
  stand alone.

## Notes and Local Constraints

- **Placement.** Open the source and nearest instructions before editing. Update
  the narrowest topic and link to it. Route unclassified captures to the
  existing inbox when available. Cite sources beside claims.
- **Changes.** Update only the requested files. Preserve folders, names,
  metadata, note formats, and links. Keep native documents in their original
  format. Edit generated views at their source and verify the result. Check
  entrypoint links against actual files. Reorganization, tool changes, and
  configuration changes need separate scope.
- **Retention.** Reconcile useful findings and unfinished work before archival.
  Retain captures and recovery evidence through reconciliation and required
  acceptance. Archiving and deletion each require authority.
- **PARA.** Only for a new PARA vault or an explicit PARA reset, default to
  `inbox`, `projects`, `areas`, `resources`, `archives`, and `system`. Use
  lowercase kebab-case names and nested folders. Preserve existing structures
  elsewhere.
