# Diagrams and Navigation

Choose a view that explains the question; keep it beside its owning explanation.

## Views

| Mermaid Type | Use |
| ------------ | --- |
| `flowchart` | Processes, decisions, dependencies and architecture |
| `sequenceDiagram` | Ordered or asynchronous messages |
| `classDiagram` | Interfaces, inheritance and composition |
| `stateDiagram-v2` | Lifecycles, transitions, retries and terminal outcomes |
| `erDiagram` | Data entities, relationships and cardinality |
| `journey` | User steps, actors and experience |
| `block` | Page wireframes, grid layouts and spatial composition |
| `mindmap` | Ideas, categories and sitemaps |
| `timeline` | Events, milestones and roadmap phases |
| `gantt` | Task dates, durations, dependencies and progress |
| `gitGraph` | Branches, commits and integration |
| `pie` | A few parts of one whole |
| `quadrantChart` | Options on two criteria, such as impact and effort |
| `xychart` | Bars and lines for trends and comparisons |

## Rules

- **Workflows:** use a flat, top-down `stateDiagram-v2` for phases, decisions,
  rework, and exits. Follow it with numbered steps named after the phases.
  Explain actions, evidence, and results in the steps.
- **Meaning:** use verified or explicitly proposed states, contracts and paths.
  Label assumptions, estimates, consequential transitions and failure/retry
  outcomes; invent no recovery. State units and scoring scales when relevant.
- **Economy:** retain contracts in their owners. Explain interpretation rather
  than repeating nodes/arrows; combine views only for different questions.
- **Support:** use supported syntax. Parse, then preview in the intended host
  when possible; parsing alone proves no layout or host compatibility. State
  preview limits and use a simpler supported view when necessary. Consult the
  selected type's syntax when unfamiliar.
- **Layout:** for paired entrypoints, keep the local tree in README only. Use
  fenced `text` trees with `├──`, `└──` and `│`. Write inline descriptions as
  `path/ ## description`, with exactly one space before and after `##`; do not
  pad paths to align descriptions. Show actual relevant paths; put useful
  clickable owner links beside the tree. Avoid duplicate maps or invented
  folders.
- **Depth:** when a child directory has its own README or equivalent entrypoint
  describing its layout, list that directory and its purpose, then stop. The
  child layout owns its descendants; do not repeat them in the parent tree.
  Expand grouping folders only far enough to expose the named owners.
