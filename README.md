# V41e Plugins

## Overview

Public Agent Plugins and Codex marketplace metadata for v41e. The marketplace
distributes three independently installable plugins:

| Plugin | Purpose |
| ------ | ------- |
| [Locus](plugins/locus/README.md) | Find, place, publish and preserve information in its proper owner across local and connected surfaces. |
| [Iter](plugins/iter/README.md) | Advance engineering loops from ideas to reviewed delivery; brief work or explicitly dispatch projects. |
| [Forma](plugins/forma/README.md) | Inform structural code design, assessment and refactoring within the selected engineering method. |

## Layout

```text
├── plugins/
│   ├── locus/                        # Find, place and preserve information
│   ├── iter/                         # Engineering loops, briefs and dispatch
│   └── forma/                        # Code design, assessment and refactoring
├── .agents/plugins/marketplace.json  # Installation catalogue
└── ARCHITECTURE.md                   # Distribution and integration boundaries
```

## Getting Started

### Prerequisites

Use an agent client that supports Agent Plugins v1 and Agent Skills. The Codex
commands below require a CLI installation with plugin support.

### How to Use

Point a compatible client at the selected package root under
[`plugins/`](plugins/) using the client's installation process.

With Codex:

```sh
codex plugin marketplace add https://github.com/v41e/plugins
codex plugin add locus@v41e
codex plugin add iter@v41e
codex plugin add forma@v41e
```

Install the plugins you need. Follow the client's reload process after
installation or updates; restart the desktop app for Codex desktop use.

## Contributing

Please read the [CONTRIBUTING](CONTRIBUTING.md) guide for details on how to
contribute. Pull requests, bug reports, and feature requests are welcome!

## License

This project is licensed under the terms of the [LICENSE](LICENSE).
