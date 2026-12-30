# Locus

Locus finds, places and preserves information in its proper owner.

## Layout

```text
├── skills/
│   ├── find/ ## locus:find — locate authoritative sources
│   ├── write/ ## locus:write — place and preserve information
│   └── using/ ## locus:using — choose a capability
└── examples/
    └── knowledge-map/ ## Generic discovery-map starting point
```

## Getting Started

1. Install `locus@v41e` and reload your client.
2. Choose a skill with [Using](skills/using/) or ask [Find](skills/find/)
   directly. For example, ask “Use `locus:find` to locate the editing
   instructions for this folder.”
3. Check the source or any gaps in the result. If you want an edit, tell
   [Write](skills/write/) what to change and where.

## Knowledge Bases

Use the [README](skills/write/assets/templates/knowledge-base/README.md)
template to introduce a collection or folder. Put shared maintenance rules in
[AGENTS](skills/write/assets/templates/knowledge-base/AGENTS.md). Subfolders
inherit them. Both templates work without Locus.

See the
[knowledge base guide](skills/write/references/instructions/knowledge-base.md)
for navigation, local exceptions, and individual notes.

## Configuration

Cross-destination discovery uses an optional private knowledge map. Copy the
[example](examples/knowledge-map/AGENTS.md) outside this public package and
provide its directory or `AGENTS.md` path explicitly or through
`KNOWLEDGE_MAP_PATH`. Local discovery works without a map. The
[map adapter](skills/find/references/platforms/knowledge-map.md) defines default
locations and lookup behavior.
