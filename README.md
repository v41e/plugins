# V41e Plugins

This public marketplace distributes [Locus](plugins/locus/README.md),
[Iter](plugins/iter/README.md), and [Forma](plugins/forma/README.md) as
independently installable Agent Plugins with Codex metadata.

## Layout

```text
├── plugins/
│   ├── locus/ ## Find, place and preserve information
│   ├── iter/ ## Engineering loops, briefs and dispatch
│   └── forma/ ## Code design, assessment and refactoring
├── .agents/plugins/marketplace.json ## Installation catalog
└── ARCHITECTURE.md ## Distribution and integration boundaries
```

## Getting Started

1. Choose a package under [`plugins/`](plugins/) and a client that supports
   Agent Plugins v1 and Agent Skills.

2. Install the selected package using your client's installer or the
   [Codex CLI](https://developers.openai.com/codex/cli/reference/). For a local
   install, point your client at the package root. For Codex, use a CLI version
   with plugin support to register the marketplace.

   ```sh
   codex plugin marketplace add \
     https://github.com/v41e/plugins
   ```

   Run only the commands for the plugins you want.

   ```sh
   codex plugin add locus@v41e
   codex plugin add iter@v41e
   codex plugin add forma@v41e
   ```

3. Reload your client after installation or updates. Restart the Codex desktop
   app if you use it.

4. Try the first request in the selected plugin's README and check the result.

## Work Tracking

| Type | Resource | Use for |
| ---- | -------- | ------- |
| GitHub project | [V41e Agents & Plugins](https://github.com/users/v41e/projects/2) | Priorities and progress across plugins |

## Contributing

Please read the [CONTRIBUTING](CONTRIBUTING.md) guide for details on how to
contribute. Pull requests, bug reports, and feature requests are welcome!

## License

This project is licensed under the terms of the [LICENSE](LICENSE).
