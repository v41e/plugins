# Iter

Iter guides engineering work from idea to delivery, with supporting briefs and
authorized project dispatch.

## Layout

```text
└── skills/
    ├── ideate/ ## iter:ideate — capture, explore and park
    ├── deliver/ ## iter:deliver — advance engineering work
    ├── brief/ ## iter:brief — status, focus and retrospective
    ├── orchestrate/ ## iter:orchestrate — authorized project dispatch
    └── using/ ## iter:using — choose a capability
```

## Getting Started

1. Install `iter@v41e` and reload your client.
2. Choose a skill with [Using](skills/using/) or try an
   [invocation example](#invocation-examples). For a first request, ask “Use
   `iter:ideate` to park the idea of a CSV export in this chat.”
3. Check that the reply captures the idea and any open questions without
   starting implementation.

## Invocation Examples

| Intent | Example prompt |
| ------ | -------------- |
| [Capture only](skills/ideate/) | Use `iter:ideate` to park this idea. No exploration or implementation. |
| Explore an idea | Use `iter:ideate` with `egm:egm-brainstorm` to explore this idea, then park it. |
| [Start a feature](skills/deliver/) | Use `iter:deliver`'s Feature workflow for Issue #123, EGM for needed design/planning and Superpowers for execution. Stop at required human checkpoints. |
| Diagnose a bug | Use `iter:deliver`'s Bug workflow for this failure. Diagnose only; do not fix or publish. |
| Resume accepted work | Resume `iter:deliver` for Issue #123 from the accepted plan. Implement locally; no commit or publication. |
| [Status brief](skills/brief/) | Use `iter:brief` to summarize current blockers without changing work state. |
| [Project dispatch](skills/orchestrate/) | Use `iter:orchestrate` to dispatch the approved assignment to the listed projects in order. |
| One provider step | Use `egm:egm-draft` to turn this accepted concept into a specification. Stop there. |
