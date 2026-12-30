# Agents

Use the [README](README.md) for context, ownership, and coordination.

## Writing Style

- Write in US English. Lead with the takeaway. Use descriptive headings, short
  sections, and **bold** key points.
- Use bullets for options, numbered steps for procedures, and tables for
  comparisons. Keep each section focused on one question.
- Use `- **Key**: value` for recurring fields and commands. Write standalone
  rules as direct sentences without labels.
- Preserve the author's meaning and uncertainty. Recheck dated claims before
  citing them.

### Mermaid

Use [Mermaid](https://mermaid.js.org/intro/syntax-reference.html) proactively.
Choose the simplest diagram that answers the question. Explain the takeaway
beside it and check the rendered result in the intended viewer.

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

### Callouts

Use [callouts](https://obsidian.md/help/callouts) only in compatible viewers. If
support is uncertain or unavailable, use a bold label such as **Warning**. Put
the callout marker (e.g., `> [!warning]`) on its own line and prefix each body
line with `>`.

| Intent | Callout types and aliases |
| ------ | ------------------------- |
| Context | `note`, `abstract` (`summary`, `tldr`), `info`, `example`, `quote` (`cite`) |
| Action | `todo`, `tip` (`hint`, `important`), `question` (`help`, `faq`) |
| Outcome | `success` (`check`, `done`), `failure` (`fail`, `missing`), `bug` |
| Risk | `warning` (`caution`, `attention`), `danger` (`error`) |

## Guardrails

- Update the existing source and link to it from related notes. Keep the current
  folder structure, file names, and metadata unless asked to change them.
- Distinguish proposals, examples, and placeholders from approved decisions.
  Cite sources beside claims and preserve the reasoning behind decisions.
- Prefer relative links within the collection and verified URLs elsewhere. Check
  affected links and headings after edits.
