# Diagrams and Navigation

Choose a view that explains the question; keep it beside its owning explanation.

## Views

| Question | View |
| -------- | ---- |
| Lifecycle, phases, holds or retries | [stateDiagram-v2](https://mermaid.js.org/syntax/stateDiagram.html) |
| Actors and ordered/asynchronous handoffs | [sequenceDiagram](https://mermaid.js.org/syntax/sequenceDiagram.html) |
| Identity, relationships and cardinality | [erDiagram](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) |
| Interfaces, inheritance or composition | [classDiagram](https://mermaid.js.org/syntax/classDiagram.html) |
| Branches, commits and integration history | [gitGraph](https://mermaid.js.org/syntax/gitgraph.html) |
| Routing, dependencies or data flow | [flowchart](https://mermaid.js.org/syntax/flowchart.html) |
| Dated events / schedule dependencies | `timeline` / `gantt` |
| Concept grouping / user experience | `mindmap` / `journey` |

## Rules

- **Workflows:** default to top-down state diagrams. Group multi-activity phases
  in composite states; put rework between phases. Keep simple processes flat.
- **Meaning:** use verified or explicitly proposed states, contracts and paths.
  Label consequential transitions and failure/retry outcomes; invent no
  recovery.
- **Economy:** retain contracts in their owners. Explain interpretation rather
  than repeating nodes/arrows; combine views only for different questions.
- **Support:** use supported syntax. Parse, then preview in the intended host
  when possible; parsing alone proves no layout or host compatibility. Use a
  simpler supported view when necessary. Consult the selected type's syntax, not
  every manual.
- **Layout:** follow
  [Mermaid TreeView](https://mermaid.js.org/syntax/treeView.html) with
  meaningful hierarchy indentation or box-drawing characters (`├──`, `└──`,
  `│`). Write inline descriptions as `my-path/ ## my description`, with exactly
  one space before and after `##`; do not pad paths to align descriptions. Keep
  fenced `text` trees as the compatible default. Use a `mermaid` fence starting
  with `treeView-beta` only after verifying support in the intended host;
  TreeView is beta. Show actual relevant paths; put useful clickable owner links
  beside the tree. Avoid duplicate maps or invented folders.
- **Depth:** when a child directory has its own README, AGENTS or equivalent
  entrypoint describing its layout, list that directory and its purpose, then
  stop. The child layout owns its descendants; do not repeat them in the parent
  tree. Expand grouping folders only far enough to expose the named owners.
