# Project Name

Use `<project>` to `<complete a task>` when `<situation>`.

<!-- Use the project name as the title. Describe the audience and
purpose in one to three sentences. Adapt the examples to actual owners.
Preserve useful local sections and remove unsupported headings, unused examples,
placeholders, and authoring notes. -->

## Layout

<!-- Expand grouping folders until named functional owners are visible; stop
before their internals. For a marketplace, show plugin folders and leave the
skill folders to the plugin READMEs. Adapt paths to actual names. Omit routine
CI/community files; link owners in their relevant context.
Describe each owner's role.
Use one local Layout in place of Structure. Avoid a duplicate inventory.
Show each child with its own layout by name and purpose only. -->

```text
├── packages/
│   ├── <package-a>/ ## <Role>
│   └── <package-b>/ ## <Role>
└── docs/ ## Domain explanations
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

<!-- Omit this section without a coordination owner. Replace the examples with
the actual project or other stable resources. Link names in Resource, e.g.,
[Product roadmap](<verified project URL>). Preserve useful milestone naming and
selection rules. Keep status in work records and procedures in the workflow. -->

| Type | Resource | Use for |
| ---- | -------- | ------- |
| GitHub project | Product roadmap | Priorities and progress |
| GitHub milestones | Release targets | Group issues by target version |

## Contributing

See `CONTRIBUTING.md` for the development workflow and contribution
expectations.

<!-- Omit this section without a contribution guide. Link the verified owner,
e.g., [Contributing](CONTRIBUTING.md). Do not invent acceptance policy. -->

## License

See `LICENSE` for the terms of use.

<!-- State verified terms and link the existing license, e.g.,
[License](LICENSE). Omit this section without verified terms. -->
