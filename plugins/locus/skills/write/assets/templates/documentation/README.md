# Documentation

Use these guides to identify an import error and correct the affected file.

<!-- Describe the audience, scope, and distinction from package-local docs.
Adapt the examples to actual owners. Preserve useful local sections and remove
unsupported headings, unused examples, and authoring notes. -->

## Layout

<!-- Illustrative boundaries only: use actual relevant paths; omit missing or
routine entries. Preserve established names.
Use one local Layout in place of Structure. Avoid a duplicate inventory.
Show each child with its own layout by name and purpose only. -->

```text
├── errors.md ## Fixes by error code
└── format.md ## Column names and types
```

## Getting Started

<!-- Walk the reader through one real task in a short numbered list. Link the
relevant sources at each step. Replace the file names with links to real topics.
For a runnable example, include the verified command and expected output.
Link generated references to their source. -->

1. Look up the error message in `errors.md`.
2. Compare the rejected row with the example in `format.md`.
3. Correct the row and check that it matches the documented format.

## Work Tracking

<!-- Omit this section unless the docs have a distinct tracking owner.
Replace the example and link the resource name when a verified URL is available.
Link inherited tracking only when it resolves in this distribution. -->

| Type | Resource | Use for |
| ---- | -------- | ------- |
| Project board | Editorial calendar | Upcoming guides and reviews |
