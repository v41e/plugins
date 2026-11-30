# EGM Integration

Map missing design or planning evidence to selected EGM methods.

## Capabilities

| When | Capability | Result |
| ---- | ---------- | ------ |
| Selected exploration is needed | `egm:egm-brainstorm` | Concept and hypothesis review |
| Specification or implementation planning is missing | `egm:egm-draft` | Requested design/plan content using accepted predecessors |
| A specification-only artifact needs EGM review | `egm:egm-review`, `Step: feature_spec` | Full-file specification review without inventing a plan range |
| A combined specification/plan needs full EGM review | `egm:egm-review`, `Step: uninterrupted` or caller-selected combined preset | Review of both semantic ranges |
| A standalone plan needs EGM review | `egm:egm-review-loop`, `SemanticTarget: full file` | Plan actionability and source-reference evidence |

## Composition

Honor the selected preset and provider checkpoints. Design-only requests omit
unrequested planning. Use accepted notes/Issue content directly; pass an
accepted predecessor as `Context File` where supported. No extra brief is
required.

An accepted combined specification/plan can satisfy both outcomes. Pass it to
the selected executor without repeating authoring or equivalent review. Before
Superpowers execution, verify compatible `Task N` Markdown headings and a
reachable specification. Adapt only the required task structure, preserving
accepted intent, sections and source revision.

Review covers its actual artifact, scope and revision. Hypothesis review is not
final-document review; document review is not code or PR review. A retry cap or
`resolved` label does not accept residual material findings. Preserve their
dispositions and required human decisions before dependent work.

Use caller/repository working locations or temporary copies outside tracked
source, except provider-required ignored scratch. Preserve accepted content and
review targets through the selected [placement integration](locus.md).
