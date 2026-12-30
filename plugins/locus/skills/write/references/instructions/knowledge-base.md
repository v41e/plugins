# Knowledge Base Instructions

Use this guide for collections, folders, and individual notes. Edit a note
without creating new entrypoints.

## Templates

| Template | When to use it |
| -------- | -------------- |
| [README](../../assets/templates/knowledge-base/README.md) | Introduce a collection or guide readers through a folder. |
| [AGENTS](../../assets/templates/knowledge-base/AGENTS.md) | Set shared maintenance rules or explain a local exception. |

## Rules

Apply the shared
[README and AGENTS responsibilities](../ownership.md#entrypoints) and
[Layout convention](../diagrams.md#rules).

### README

- Introduce the collection's audience and purpose under the title. Link to each
  main folder's README from the root.
- Give each main folder a README that explains its purpose and first task. Add a
  deeper README only for a distinct workflow or collection.
- Show stable paths in Layout. Stop at folders with their own README. Omit the
  tree when it adds no useful choices.
- Walk readers through one task in short, numbered Getting Started steps. Link
  to the sources they need and end with a check that works without sample data.
- Keep useful local sections. Include Work Tracking only for stable coordination
  resources. Keep live status in the tracker.

### AGENTS

- Keep shared rules and commands at the root. Subfolders inherit them. Add local
  instructions only for distinct maintenance needs.
- Preserve local constraints. Use one relative link to the sibling README when
  available. Otherwise, state the scope directly.
- Keep both Writing Style tables in standalone instructions. Inherit them
  elsewhere. Match the Mermaid table to [Views](../diagrams.md#views). Use
  callouts only in compatible viewers and bold labels otherwise.
- Include only relevant local sections. In Checks, give the working directory,
  prerequisites, and supported commands. Separate read-only checks from fixes
  and explain what each fix changes.
- Keep Guardrails brief. Put manual checks beside the rules they verify.

## Notes and Local Constraints

- **Placement**: Read the source and nearest instructions. Search before adding
  a note. Update the most specific match and link to it from related notes.
  Follow local conventions for new material.
- **Writing**: Lead with the main point. Preserve the author's meaning and
  uncertainty. Cite sources beside claims and recheck facts that may have
  changed.
- **Changes**: Update only the requested files. Preserve names, structure,
  metadata, links, and native formats. Edit generated content at its source.
  Verify the result and affected links. Reorganization, tool changes, and
  configuration changes need separate scope.
- **Retention**: Reconcile useful findings and unfinished work before archival.
  Retain captures and recovery evidence through reconciliation and required
  acceptance. Archiving and deletion each require authority.
