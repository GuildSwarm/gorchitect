# Diagram Layout Format (`*.gorch.json`)

A **user-authored** file that stores which elements a diagram shows and where the user placed them. It is committed to git. It's the equivalent of Visual Studio's `.cd` file.

## Location

```
.gorchitect/
├── config.yaml                 # layers & rules (committed)
├── diagrams/*.gorch.json       # layouts (committed)
└── .cache/                     # model cache (gitignored)
```

## Example

```json
{
  "$schema": "https://gorchitect.dev/schema/diagram-v1.json",
  "version": 1,
  "kind": "types",
  "name": "Domain model",
  "layout": { "algorithm": "elk-layered", "direction": "DOWN", "grid": 10 },
  "nodes": {
    "github.com/acme/shop/internal/order.Order": {
      "x": 120, "y": 80, "w": 220, "h": 160,
      "collapsed": false,
      "pinned": true,
      "hiddenMembers": ["CreatedAt"],
      "color": "#4F8EF7",
      "fingerprint": "f:ID,Items,Status|m:Cancel,Total"
    }
  },
  "edges": {
    "github.com/acme/shop/internal/order.Service->github.com/acme/shop/internal/order.Repository#uses": {
      "waypoints": [[300, 200], [300, 260]]
    }
  },
  "groups": [
    { "id": "core", "label": "Core domain", "x": 100, "y": 60, "w": 600, "h": 400 }
  ],
  "notes": [
    { "id": "n1", "text": "Aggregate root", "x": 120, "y": 20, "attachedTo": "github.com/acme/shop/internal/order.Order" }
  ],
  "orphans": {}
}
```

| Field | Notes |
|---|---|
| `kind` | `types` · `entities` · `packages` · `calls` · `routes` · … (which view) |
| `nodes` | Map keyed by element ID. Elements listed here are shown in the diagram |
| `w`, `h` | Stored so rendering is identical everywhere (REN-4) |
| `pinned` | Re-layout never moves the node |
| `fingerprint` | Snapshot used to match renames |
| `orphans` | Entries whose element disappeared; same shape as `nodes` |

## Rules

1. **Identity.** Entries are linked to elements only by [stable ID](model-schema.md#ids).
2. **Placement.** Auto-layout places only new nodes, using ELK with existing nodes fixed. "Re-layout" moves everything that isn't pinned.
3. **Deterministic output.** Keys are sorted, collections are maps keyed by ID, coordinates are integers snapped to `grid`, there are no timestamps, and indentation is 2 spaces. The same content always gives the same bytes (LAY-5).
4. **Shared vs per-user.** Zoom, pan, selection and the last open diagram are stored in VS Code `workspaceState`, never in this file.
5. **Writes.** Debounced after drag end; atomic (temp + rename); file watched for external changes.
6. **Versioning.** `version` is bumped on breaking changes. The engine migrates older files on load and writes the current version.

## Rename handling

The fingerprint is the sorted field and method names: `f:<fields>|m:<methods>`.

When an ID in `nodes` is missing from the model:

```mermaid
flowchart TD
  A["layout node ID missing from model"] --> B{"new IDs in same package<br/>with fingerprint similarity ≥ 0.6?"}
  B -- "exactly one best" --> M["move entry to new ID"]
  B -- none --> C{"match in any package?<br/>(package moved)"}
  B -- ambiguous --> O["move to orphans"]
  C -- "exactly one best" --> M
  C -- "none / ambiguous" --> O
  O --> R{"later"}
  R -- "ID reappears" --> RS["restore to nodes"]
  R -- "cleanup" --> DEL["delete"]
```

Similarity is the Jaccard index of fingerprint members. Orphans are restored automatically on undo or branch switch, and removed by `diagram/cleanup` or the matching command.

## Node lifecycle

```mermaid
stateDiagram-v2
  [*] --> New: element added to diagram
  New --> Placed: autoPlace
  Placed --> Placed: user drags / resizes
  Placed --> Pinned: pin
  Pinned --> Placed: unpin
  Placed --> Orphan: element gone, no match
  Pinned --> Orphan: element gone, no match
  Orphan --> Placed: ID reappears
  Orphan --> [*]: cleanup
  Placed --> [*]: removed from diagram
```

The `pinned` flag is kept while a node is orphaned and restored with it.
