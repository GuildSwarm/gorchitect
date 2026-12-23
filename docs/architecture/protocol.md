# Engine Protocol

JSON-RPC 2.0 over stdio with LSP-style framing (`Content-Length: N\r\n\r\n{json}`). Started with `gorchitect serve`.

## Typical session

```mermaid
sequenceDiagram
  participant C as Client
  participant E as Engine
  C->>E: initialize {protocolVersion, root}
  E-->>C: {engineVersion, capabilities}
  C->>E: diagram/open {name}
  E-->>C: {layout, model}
  C->>E: model/subscribe {scope}
  loop while editing
    C->>E: document/didChange
    E-->>C: model/didChange {revision, diff}
    E-->>C: rules/didChangeDiagnostics
  end
  C->>E: shutdown
```

## Lifecycle

| Method | Dir | Purpose |
|---|---|---|
| `initialize` | C→E | `{ protocolVersion, root, capabilities }` → `{ protocolVersion, engineVersion, capabilities }` |
| `shutdown` | C→E | Graceful stop |

The engine rejects requests whose `protocolVersion` major doesn't match its own (NFR-6).

## Workspace

| Method | Dir | Purpose |
|---|---|---|
| `document/didChange` | C→E | `{ path, content }` overlay for an unsaved buffer |
| `document/didClose` | C→E | Drop the overlay |
| `workspace/didChangeFiles` | C→E | Files created/changed/deleted on disk |

## Model

| Method | Dir | Purpose |
|---|---|---|
| `model/get` | C→E | `{ scope?: { packages?, focus?, depth? } }` → model |
| `model/subscribe` | C→E | Start receiving diffs for a scope |
| `model/didChange` | E→C | `{ revision, diff }` ([diff format](model-schema.md#diff)) |
| `model/locate` | C→E | `{ path, line, col }` → element ID at the cursor |
| `model/compare` | C→E | `{ base, head? }` git refs → structural changes and rule violations (v1); no `head` means the working tree |

## Diagrams

| Method | Dir | Purpose |
|---|---|---|
| `diagram/list` | C→E | All `*.gorch.json` files |
| `diagram/open` | C→E | `{ name }` → `{ layout, model }` |
| `diagram/create` | C→E | `{ name, kind, elements? }` |
| `diagram/updateLayout` | C→E | Partial layout patch; engine persists it atomically |
| `diagram/didChange` | E→C | File changed externally (git pull, manual edit) |
| `diagram/cleanup` | C→E | Remove orphans |

## Rules & export

| Method | Dir | Purpose |
|---|---|---|
| `rules/check` | C→E | → diagnostics |
| `rules/didChangeDiagnostics` | E→C | Live violations |
| `export/render` | C→E | `{ name, format }` → content |

## Conventions

- All paths are relative to the workspace root, using `/` separators.
- Every model response carries a monotonically increasing `revision`. Clients drop out-of-order diffs.
- Errors use standard JSON-RPC codes; domain errors are in the range `-32100..-32199`.
