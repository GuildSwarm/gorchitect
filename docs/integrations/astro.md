# Astro Integration (`@gorchitect/astro`)

Embeds gorchitect diagrams in Astro / Starlight internal docs. It uses the same renderer as VS Code, so a layout arranged in the editor looks the same in the docs.

## Install & configure

```sh
npm i @gorchitect/astro      # pulls the engine binary via optionalDependencies
```

```js
// astro.config.mjs
import starlight from '@astrojs/starlight';
import gorchitect from '@gorchitect/astro';

export default defineConfig({
  integrations: [
    starlight({ title: 'Shop internals' }),
    gorchitect({
      project: '../',                         // Go module root (live mode)
      // snapshot: './gorchitect-model.json', // snapshot mode
      diagrams: '../.gorchitect/diagrams',
      sourceLink: 'https://github.com/acme/shop/blob/{sha}/{path}#L{line}',
      theme: 'starlight',                     // 'starlight' | 'default'
    }),
  ],
});
```

| Option | Description |
|---|---|
| `project` | Live mode: run the engine at build time. Needs the source and the `go` toolchain on PATH (`go/packages` calls `go list`) |
| `snapshot` | Snapshot mode: read a model exported by the code repo's CI (`gorchitect model --snapshot`). No Go needed; works when docs live in another repo |
| `diagrams` | Folder with `*.gorch.json` |
| `sourceLink` | URL template: `{sha}`, `{path}`, `{line}` (DOC-4) |
| `theme` | Token mapping (DOC-6) |

## Data sources

```mermaid
flowchart LR
  subgraph CODE["Code repo CI"]
    G["gorchitect model --snapshot"] --> S[("model snapshot JSON + SHA")]
  end
  SRC[("Go source")] -->|"live mode"| I["@gorchitect/astro"]
  S -->|"snapshot mode"| I
  L[(".gorchitect/diagrams")] --> I
  I --> P["pages: static SVG / islands"]
```

## Usage

**MDX component**

```mdx
import { Diagram } from '@gorchitect/astro/components';

<Diagram name="domain-model" />               {/* static SVG */}
<Diagram name="order-flow" interactive />     {/* hydrated island, client:visible */}
```

**Markdown fence** (remark plugin added by the integration)

````md
```gorchitect
diagram: domain-model
```

```gorchitect
focus: order.Service
depth: 2
kind: types
```
````

The second fence is an **ad-hoc diagram**: no layout file, auto-placed (DOC-5).

## Behavior

- Static SVG by default, with zero JS (DOC-2). `interactive` adds pan/zoom/expand as an Astro island.
- Read-only: `DiagramHost.editable = false`; clicking a node opens `sourceLink`.
- Shows a caption with "Generated from `<sha>`" when a commit is known.
- Build fails with a clear error if a referenced diagram doesn't exist.

## Later

- Content Layer loader: packages/types as a collection, auto-generated reference pages.
