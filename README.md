# gorchitect

**Review the architecture, not every line.** Live, interactive architecture diagrams for Go, in VS Code, in your docs and in CI.

> **Status: design phase.** This repository holds the product and design documentation. The features below are planned; see the [roadmap](docs/product/roadmap.md).

## Vision

AI now writes code faster than anyone can review it line by line. Engineers should still own the engineering: the domain model, the architecture and the decisions behind them.

## Mission

Help engineers catch the most expensive mistakes first. A wrong domain entity or a dependency in the wrong direction leads to costly rework, while a flawed function body is usually cheap to fix later.

## How gorchitect helps

- **Keep the speed of AI without giving up the engineering.** AI writes the implementation; you stay the architect and own the design and its decisions.
- **Focus on what matters.** gorchitect abstracts away thousands of lines of code, leaving the structure and decisions that need your judgment.

| Expensive mistake | What you review instead of every line |
|---|---|
| Wrong domain model | Type diagrams and an entity view: entities, fields and relationships at a glance |
| Dependencies in the wrong direction | A package graph with cycle detection, plus layer rules checked live and in CI |
| Poor structure and coupling | Coupling metrics, interface implementations and call graphs |
| Design drift across large AI changes | An architecture diff showing what changed structurally between two git refs |

## Key features

- **Live**: diagrams update as you type, including unsaved changes.
- **Go-aware**: understands structs, interfaces, embedding, generics and implicit implementations.
- **Diagrams as files**: your layouts are saved in `.gorchitect/diagrams/*.gorch.json` and shared through git.
- **The same everywhere**: one renderer for VS Code, Astro/Starlight docs and CLI exports.
- **Local and private**: runs on your machine, with no telemetry by default.

## How it works

```mermaid
flowchart LR
  SRC[("Go code")] --> ENG["gorchitect engine (Go)"]
  LAY[(".gorchitect/diagrams<br/>*.gorch.json")] <--> ENG
  ENG --> VSC["VS Code<br/>live + editable"]
  ENG --> DOC["Astro docs<br/>static / interactive"]
  ENG --> CLI["CLI / CI<br/>check · export"]
```

## Documentation

| Area | Document |
|---|---|
| Product | [Overview](docs/product/overview.md) · [Features](docs/product/features.md) · [User stories](docs/product/user-stories.md) · [Requirements](docs/product/requirements.md) · [Roadmap](docs/product/roadmap.md) |
| Architecture | [Overview](docs/architecture/overview.md) · [Engine](docs/architecture/engine.md) · [Protocol](docs/architecture/protocol.md) · [Model schema](docs/architecture/model-schema.md) · [Layout format](docs/architecture/layout-format.md) · [Renderer](docs/architecture/renderer.md) |
| Integrations | [VS Code](docs/integrations/vscode.md) · [Astro](docs/integrations/astro.md) · [CLI](docs/integrations/cli.md) |
| Development | [Setup](docs/development/setup.md) · [Testing](docs/development/testing.md) · [Release](docs/development/release.md) |
| Decisions | [ADR index](docs/decisions/README.md) |
| Reference | [Glossary](docs/glossary.md) · [Open questions](docs/open-questions.md) |

## Planned repository layout

```
gorchitect/
├── engine/            # Go: analysis engine + CLI
├── packages/
│   ├── schema/        # @gorchitect/schema   – TS types + JSON Schemas
│   ├── core/          # @gorchitect/core     – merge model+layout, auto-layout, rename matching
│   ├── diagram/       # @gorchitect/diagram  – renderer (static SVG + interactive)
│   ├── vscode/        # VS Code extension
│   ├── astro/         # @gorchitect/astro    – Astro integration
│   └── cli-npm/       # engine binaries published to npm
└── docs/
```

## Project home

gorchitect has been intended for the [open-sw-dev-tools](https://github.com/open-sw-dev-tools) organization since the beginning. It is hosted under GuildSwarm for now and will move there later. It is, and always will be, open source.

## License

Licensed under the [Apache License 2.0](LICENSE).
