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

Use the same [README](skills/write/assets/templates/knowledge-base/README.md)
and [AGENTS](skills/write/assets/templates/knowledge-base/AGENTS.md) templates
for a Markdown handbook, shared drive, or Obsidian vault. Adapt the README to
your collection. The pair works without Locus. In a subfolder, document only
what differs from the parent.

## Configuration

Cross-destination discovery uses an optional private knowledge map. Copy the
[example](examples/knowledge-map/AGENTS.md) outside this public package and
provide its directory or `AGENTS.md` path explicitly or through
`KNOWLEDGE_MAP_PATH`. Local discovery works without a map. The
[map adapter](skills/find/references/platforms/knowledge-map.md) defines default
locations and lookup behavior.
