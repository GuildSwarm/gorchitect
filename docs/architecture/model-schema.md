# Model Schema

The model is **derived** from source code. It is never edited by users and never committed, except as an optional docs snapshot. TS types and the JSON Schema live in `@gorchitect/schema`.

## Structure

```mermaid
erDiagram
  MODEL ||--o{ PACKAGE : contains
  MODEL ||--o{ ELEMENT : contains
  MODEL ||--o{ EDGE : contains
  PACKAGE ||--o{ ELEMENT : declares
  ELEMENT ||--o{ FIELD : has
  ELEMENT ||--o{ METHOD : has
  ELEMENT ||--o{ EDGE : "from / to"
```

## IDs

Stable, fully qualified Go names. They contain no file paths or line numbers (MOD-6).

| Element | Format | Example |
|---|---|---|
| Package | `<importPath>` | `github.com/acme/shop/internal/order` |
| Type | `<importPath>.<Type>` | `github.com/acme/shop/internal/order.Order` |
| Field | `<importPath>.<Type>.<Field>` | `…/order.Order.Items` |
| Method | `<importPath>.<Type>.<Method>` | `…/order.Service.Place` |
| Function | `<importPath>.<Func>` | `…/order.NewService` |
| Edge | `<from>-><to>#<kind>` | `…/order.Service->…/order.Repository#uses` |

To parse an ID, split the import path at its last `/`, then split the rest on `.`. The receiver kind (pointer/value) is **not** part of the ID, so changing it keeps the layout.

## Element kinds

`package` · `struct` · `interface` · `defined` (e.g. `type Status int`) · `alias` · `func`

## Edge kinds

| Kind | Meaning |
|---|---|
| `imports` | Package → package |
| `embeds` | Type embeds type (composition) |
| `implements` | Type (or `*T`) satisfies interface |
| `has` | Field of type |
| `uses` | Appears in a method/func signature |
| `instantiates` | Generic instantiation |
| `calls` | Call graph (v2) |

## Example

```json
{
  "version": 1,
  "module": "github.com/acme/shop",
  "commit": "a1b2c3d",
  "revision": 42,
  "packages": [
    { "id": "github.com/acme/shop/internal/order", "name": "order", "dir": "internal/order" }
  ],
  "elements": [
    {
      "id": "github.com/acme/shop/internal/order.Order",
      "kind": "struct",
      "package": "github.com/acme/shop/internal/order",
      "name": "Order",
      "exported": true,
      "loc": { "file": "internal/order/order.go", "line": 12, "col": 6 },
      "typeParams": [],
      "fields": [
        { "name": "ID", "type": "string", "embedded": false, "tags": { "json": "id" } }
      ],
      "methods": [
        { "name": "Total", "signature": "func() Money", "pointerReceiver": true }
      ],
      "fingerprint": "f:ID,Items,Status|m:Cancel,Total"
    }
  ],
  "edges": [
    {
      "id": "github.com/acme/shop/internal/order.Order->github.com/acme/shop/internal/order.Item#has",
      "from": "github.com/acme/shop/internal/order.Order",
      "to": "github.com/acme/shop/internal/order.Item",
      "kind": "has"
    }
  ]
}
```

`commit` is set only in snapshots (DOC-3).

## Diff

```json
{
  "revision": 43,
  "added":   { "elements": [ /* full */ ], "edges": [ /* full */ ] },
  "changed": { "elements": [ /* full */ ], "edges": [] },
  "removed": { "elements": [ "id" ], "edges": [ "id" ] }
}
```
