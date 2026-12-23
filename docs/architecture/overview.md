# Architecture Overview

## Components

```mermaid
flowchart TB
  subgraph VSC["VS Code"]
    EXT["packages/vscode<br/>tree view · custom editor"]
    WV["Webview<br/>packages/diagram"]
    EXT <-->|postMessage| WV
  end
  subgraph DOCS["Astro docs"]
    AST["packages/astro<br/>Diagram · md fence"]
    DGM["packages/diagram"]
    AST --> DGM
  end
  CI["CLI / CI"]
  ENG["engine (Go)<br/>load · analyze · model · layout I/O · rules · export"]
  SRC[("Go source + overlays")]
  GOR[(".gorchitect/<br/>config · diagrams")]

  EXT <-->|"JSON-RPC / stdio"| ENG
  AST -->|"build time: model or snapshot"| ENG
  CI --> ENG
  ENG -->|reads| SRC
  ENG <-->|"reads / writes"| GOR
```

| Component | Lang | Responsibility | Doc |
|---|---|---|---|
| `engine` | Go | Analysis, model, diffs, layout file I/O, rules, export, CLI | [engine.md](engine.md) |
| `packages/schema` | TS | Types + JSON Schemas for model, layout, config, protocol | [model-schema.md](model-schema.md), [layout-format.md](layout-format.md) |
| `packages/core` | TS | Merge model + layout → view model; ELK auto-layout; fingerprint matching | [renderer.md](renderer.md) |
| `packages/diagram` | TS | Static SVG + interactive renderer, theming, `DiagramHost` | [renderer.md](renderer.md) |
| `packages/vscode` | TS | Extension host glue | [vscode.md](../integrations/vscode.md) |
| `packages/astro` | TS | Astro integration | [astro.md](../integrations/astro.md) |
| `packages/cli-npm` | — | Engine binaries on npm | [cli.md](../integrations/cli.md) |

## Package dependencies (TS)

```mermaid
flowchart LR
  schema["@gorchitect/schema"] --> core["@gorchitect/core"]
  core --> diagram["@gorchitect/diagram"]
  diagram --> vscode["vscode extension"]
  diagram --> astro["@gorchitect/astro"]
  schema --> vscode
  clinpm["@gorchitect/cli (npm binaries)"] --> astro
```

Arrows mean "is used by". `vscode` bundles the engine binary directly ([ADR-0006](../decisions/0006-npm-binary-distribution.md)).

## Data flows

### Live editing (VS Code)

```mermaid
sequenceDiagram
  actor U as User
  participant X as Extension
  participant E as Engine
  participant W as Webview (core + diagram)
  U->>X: types in editor
  X->>X: debounce ~300 ms
  X->>E: document/didChange (overlay)
  E->>E: re-check affected packages, compute diff
  E-->>X: model/didChange {revision, diff}
  X-->>W: diff
  W->>W: applyDiff, autoPlace new nodes, render
  U->>W: drag node (drag end)
  W->>X: onLayoutChange(patch)
  X->>E: diagram/updateLayout
  E->>E: atomic write of *.gorch.json
```

### Docs build (Astro)

```mermaid
sequenceDiagram
  participant A as Astro build
  participant I as gorchitect integration
  participant E as Engine (CLI)
  participant R as core + diagram
  A->>I: render page with Diagram / fence
  alt live mode (once per build, cached)
    I->>E: gorchitect model
    E-->>I: model JSON
  else snapshot mode
    I->>I: read snapshot JSON
  end
  I->>I: load *.gorch.json
  I->>R: mergeView + renderSvg
  R-->>A: static SVG (+ island if interactive)
```

## Key principles

- **Model ≠ layout.** The model is derived and disposable; the layout is authored by the user and persisted ([ADR-0002](../decisions/0002-separate-model-and-layout.md)).
- **Editor-agnostic engine and renderer** ([ADR-0001](../decisions/0001-go-engine-ts-clients.md), [ADR-0004](../decisions/0004-host-agnostic-renderer.md)).
- **The engine owns file I/O**, so CLI, VS Code and docs all see the same diagrams.

## Tech stack

| Area | Choice |
|---|---|
| Engine | Go, `golang.org/x/tools` (`go/packages`, `go/types`, `go/ssa`, `go/callgraph`) |
| Protocol | JSON-RPC 2.0, LSP-style framing over stdio |
| Frontend | TypeScript, React, React Flow (xyflow), ELK.js |
| Monorepo | pnpm workspaces (+ Turborepo optional) |
| Testing | See [testing](../development/testing.md) |
| Docs | Astro + Starlight |
