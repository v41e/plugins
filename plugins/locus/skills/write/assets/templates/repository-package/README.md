# Package or Plugin Name

Use `<package>` to `<complete a task>` in `<application or runtime>`.

<!-- Use the package or plugin name as the title. Describe the audience and
purpose in one to three sentences. Adapt the examples to actual owners.
Preserve useful local sections and remove unsupported headings, unused examples,
placeholders, and authoring notes. -->

## Layout

<!-- Show named capabilities beneath actual containers, then stop. For plugins,
show the skill folders under skills/ and stop there. Link to skills/<name>/
where the usage example benefits from navigation. Adapt the paths below.
Describe each owner's role.
Use one local Layout in place of Structure. Avoid a duplicate inventory.
Show each child with its own layout by name and purpose only. -->

```text
├── <source>/
│   ├── <capability-a>/ ## <Role>
│   └── <capability-b>/ ## <Role>
└── <docs>/ ## Package guides
```

## Getting Started

<!-- Walk the reader through one real task in a short numbered list. Link the
relevant sources at each step. Replace the sample command and input with a
verified example. For a library, show a minimal import and call. For a service,
show how to reach it after startup. For a plugin, show installation and use.
Include prerequisites, setup, and the working directory. Leave build, test,
and check inventories in AGENTS. Omit steps that do not apply. -->

1. Open a terminal in `<working directory>` and complete `<required setup>`.

2. Run the command with a representative input.

   ```sh
   your-command sample-input
   ```

3. Check that the command returns `<expected result>`.

## Configuration

Set `<option>` to `<value>` when `<condition>`.

<!-- Optional: link the verified configuration owner, including an existing
CONFIGURATION.md. Keep names, defaults, constraints and examples in that owner;
preserve setup needed for first use. Omit when no relevant configuration exists. -->

<!-- Example shape, only when the owner exists:
See [Configuration](<local configuration path>) for required values, defaults
and operational constraints. Include required values in Getting Started.
Keep the full reference with its owner. -->

## Work Tracking

<!-- Omit this section unless the package has a distinct tracking owner.
Replace the example and link the resource name when a verified URL is available.
Link inherited tracking only when it resolves in this distribution. -->

| Type | Resource | Use for |
| ---- | -------- | ------- |
| Issue tracker | SDK backlog | Package bugs and feature requests |
