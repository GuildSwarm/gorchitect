# VS Code Extension (`packages/vscode`)

## Engine lifecycle

- The engine binary is bundled per platform (`vsce package --target <platform>`) (VSC-7). The setting `gorchitect.enginePath` overrides it.
- It is spawned on activation with `gorchitect serve`, then `initialize` is called.
- It restarts automatically on crash with backoff; the status bar shows its state (VSC-8).

## Contributions

| Contribution | Value |
|---|---|
| Activation | `workspaceContains:go.mod`, `workspaceContains:go.work`, `onCustomEditor:gorchitect.diagram` |
| View container | Activity bar "gorchitect" → **Architecture** tree, **Diagrams** list |
| Custom editor | `gorchitect.diagram` for `*.gorch.json` (default), "Reopen as text" available |
| JSON validation | `*.gorch.json` → diagram schema; `.gorchitect/config.yaml` via the YAML extension schema association |
| Diagnostics | Rule violations → Problems panel (VSC-5) |

## Commands

| Command | Action |
|---|---|
| `gorchitect.newDiagram` | Create a diagram (pick kind, initial elements) |
| `gorchitect.addToDiagram` | Add the element under the cursor / tree selection |
| `gorchitect.showInDiagram` | Reveal the current symbol in the open diagram |
| `gorchitect.focus` | Open a focus view (N-hop) for the current symbol |
| `gorchitect.relayout` | Re-layout unpinned nodes |
| `gorchitect.compare` | Show the architecture diff against a git ref (v1) |
| `gorchitect.cleanupOrphans` | Remove orphans |
| `gorchitect.export` | Export the current diagram (SVG/Mermaid) |
| `gorchitect.restartEngine` | Restart the engine |

## Settings

| Setting | Default |
|---|---|
| `gorchitect.enginePath` | bundled |
| `gorchitect.liveUpdate` | `true` |
| `gorchitect.debounceMs` | `300` |
| `gorchitect.showUnexported` | `true` |
| `gorchitect.gridSize` | `10` |

## Webview

- Hosts `@gorchitect/diagram` with a `DiagramHost` that relays over `postMessage`:
  - `openSource` → `vscode.window.showTextDocument` at the location.
  - `onLayoutChange` → `diagram/updateLayout` (plus a VS Code undo stack entry).
- Strict CSP; scripts are bundled locally, with no remote content.
- Cursor sync and navigation:

```mermaid
sequenceDiagram
  participant Ed as Text editor
  participant X as Extension
  participant E as Engine
  participant W as Webview
  Ed->>X: onDidChangeTextEditorSelection
  X->>E: model/locate {path, line, col}
  E-->>X: element ID
  X->>W: highlight(id)
  W->>X: openSource(loc) on node click
  X->>Ed: showTextDocument at loc
```

- View state (zoom, pan) is kept in `workspaceState` (LAY-6).

## Publishing

- VS Code Marketplace (publisher via Azure DevOps) and Open VSX, both from CI on tag.
- Targets: `win32-x64`, `win32-arm64`, `darwin-x64`, `darwin-arm64`, `linux-x64`, `linux-arm64`.
