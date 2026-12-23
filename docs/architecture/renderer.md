# Renderer (`@gorchitect/core` + `@gorchitect/diagram`)

Shared by VS Code, Astro docs and CLI exports. It must not depend on any editor API (REN-1).

```mermaid
flowchart LR
  MODEL["Model / diff"] --> MERGE["core.mergeView"]
  LAYOUT["*.gorch.json"] --> MERGE
  MERGE --> AUTO["core.autoPlace<br/>(new nodes only)"]
  AUTO --> VM["ViewModel"]
  VM --> SVG["renderSvg<br/>static SVG"]
  VM --> INT["Diagram component<br/>interactive"]
  SVG --> DOCS["Astro (default)"]
  SVG --> CLI["CLI export"]
  INT --> VSC["VS Code webview"]
  INT --> ISL["Astro island"]
```

## `@gorchitect/core`

Pure TypeScript with no DOM dependency; runs in Node and the browser.

```ts
mergeView(model: Model, layout: Layout): ViewModel        // applies layout, marks new nodes
autoPlace(view: ViewModel, opts): Promise<ViewModel>      // ELK.js, existing nodes fixed
matchRenames(layout: Layout, model: Model): LayoutPatch   // fingerprint matching → orphans
applyDiff(view: ViewModel, diff: ModelDiff): ViewModel
```

## `@gorchitect/diagram`

```ts
renderSvg(view: ViewModel, opts: { theme: Theme }): string     // static, no JS (REN-2)
<Diagram view={view} host={host} theme={theme} />              // interactive (React + React Flow)
```

Both draw nodes and edges with the same components, so static and interactive output look the same.

### Host interface

```ts
interface DiagramHost {
  readonly editable: boolean;
  openSource(loc: SourceLocation): void;          // VS Code: open editor | Docs: open URL
  onLayoutChange?(patch: LayoutPatch): void;      // VS Code: persist | Docs: undefined
  onSelect?(id: ElementId): void;
}
```

### Theming

The renderer reads only its own tokens (REN-3):

| Token | VS Code mapping | Starlight mapping |
|---|---|---|
| `--gorch-bg` | `--vscode-editor-background` | `--sl-color-bg` |
| `--gorch-fg` | `--vscode-editor-foreground` | `--sl-color-text` |
| `--gorch-node-bg` | `--vscode-editorWidget-background` | `--sl-color-gray-6` |
| `--gorch-border` | `--vscode-editorWidget-border` | `--sl-color-hairline` |
| `--gorch-accent` | `--vscode-focusBorder` | `--sl-color-accent` |
| `--gorch-font` | `--vscode-editor-font-family` | `--sl-font` |

Each kind has its own color (struct/interface/func/package), defined as tokens with defaults.

### Determinism (REN-4)

- Node `w`/`h` come from the layout file. New nodes are sized once using bundled font metrics (not DOM measurement), and that size is then saved.
- The same `ViewModel` + theme gives byte-identical SVG, which is checked with snapshot tests.

### Scale (REN-5)

Level of detail (members hidden when zoomed out), viewport culling, and collapsing packages into cluster nodes above a threshold.

### Later

A `<gorchitect-diagram>` Web Component wrapper for Docusaurus, VitePress, MkDocs and plain HTML (F-34).
