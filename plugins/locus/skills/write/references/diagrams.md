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

- Use a flat, top-down `stateDiagram-v2` for workflow phases, decisions, rework,
  and exits. Follow it with numbered steps named after the phases. Explain
  actions, evidence, and results in the steps.
- Use verified or explicitly proposed states, contracts, and paths. Label
  assumptions, estimates, consequential transitions, failures, and retry
  outcomes. Never invent recovery steps. State units and scoring scales when
  relevant.
- Keep contracts with their owners. Explain how to read the diagram without
  repeating nodes and arrows. Combine views only when they answer different
  questions.
- Use supported syntax and consult the selected type's reference when
  unfamiliar. Parse the diagram, then preview it in the intended host when
  possible. Parsing alone cannot verify layout or host compatibility. State
  preview limits and use a simpler supported view when necessary.
- For paired entrypoints, keep the local Layout tree in README only. Use fenced
  `text` trees with `├──`, `└──`, and `│`. Write `path/ ## description` with one
  space on each side of `##`. Never pad paths to align descriptions. Show actual
  relevant paths and put useful owner links beside the tree. Avoid duplicate
  maps or invented folders.
- When a child directory has its own README or equivalent entrypoint describing
  its layout, list that directory and its purpose, then stop. Leave descendants
  to the child layout. Expand grouping folders only far enough to expose the
  named owners.
