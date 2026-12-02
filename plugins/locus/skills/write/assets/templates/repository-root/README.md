# <!-- Project Name -->

<!-- Adapt verified local content; preserve useful established sections. Remove
unsupported or redundant headings, unused examples and authoring notes. -->

## Overview

<!-- Explain what this project does, who it serves and when to use it in
1-3 sentences. Keep this purpose distinct from its Layout or usage routing. -->

## Layout

<!-- Expand grouping folders until named functional owners are visible; stop
before their internals. Adapt illustrative names to actual paths. Omit routine
CI/community files; link owners in their relevant context.
If a child README/AGENTS or equivalent entrypoint describes its own layout,
show that directory and its purpose only; leave descendants to the child layout. -->

```text
├── packages/
│   ├── <package-a>/ ## Named component and purpose
│   └── <package-b>/ ## Distinct component and purpose
└── docs/ ## Domain explanations
```

## Getting Started

<!-- Shortest real first use: a library call, CLI invocation, service startup
or plugin installation/use. Include necessary prerequisites, setup and working
directory; verification only when needed to reach that first result. Preserve
useful existing instructions, but do not substitute a build/test/check inventory
for usage. Remove steps that do not apply. -->

<!-- Example shape for a CLI; replace it with the real library/service/plugin
first-use path. Keep only steps needed to reach a useful result:
Prerequisite: <supported runtime/tool and necessary credentials or input>.
Run from <working directory>:
```sh
<verified install or setup command, if required>
<verified invocation using a small representative input>
```
Expected result: <observable output or running behavior>.
For a library, show a minimal import/call instead; for a plugin, show its actual
installation and first invocation. A build command alone is not first use. -->

<!-- Fill the shortest actual use path; omit setup when none is required. -->

1. **Prepare:**
   <!-- Necessary prerequisite/install/setup and working directory. -->

2. **Use:**

   ```sh
   <!-- Verified first invocation with representative input. -->
   ```

   <!-- Replace the shell block with a minimal import/call for a library. -->

3. **Result:** <!-- Observable useful output or running behavior. -->

## Configuration

<!-- Optional: link the verified configuration owner, including an existing
CONFIGURATION.md. Keep names, defaults, constraints and examples in that owner;
preserve setup needed for first use. Omit when no relevant configuration exists. -->

<!-- Example shape, only when the owner exists:
See [Configuration](<local configuration path>) for required values, defaults
and operational constraints. Mention a required first-use value in Quickstart;
do not duplicate the configuration reference here. -->

## Contributing

<!-- Link CONTRIBUTING.md only when it exists. -->

<!-- When present: See [Contributing](CONTRIBUTING.md) for the development
workflow and contribution expectations. Do not invent acceptance policy. -->

## License

<!-- State verified terms and link the existing license; omit unsupported facts. -->

<!-- Example shape after reading the license:
Released under <verified terms>; see [License](LICENSE). -->
