# Engine (Go)

A single binary, `gorchitect`, that serves as both the CLI and the JSON-RPC server.

## Responsibilities

- Load packages with full type information (including overlays for unsaved buffers).
- Build the [model](model-schema.md) and compute diffs.
- Read and write [diagram layout files](layout-format.md) and `.gorchitect/config.yaml`.
- Evaluate architecture rules; produce diagnostics and SARIF.
- Compare the models of two git refs (architecture diff).
- Export diagrams (SVG via the shared renderer, Mermaid natively).

## Libraries

| Need | Library |
|---|---|
| Loading | `golang.org/x/tools/go/packages` (`NeedTypes`, `NeedSyntax`, `NeedTypesInfo`, `NeedDeps`, `Overlay`) |
| Types / implementations | `go/types` (`types.Implements`, method sets) |
| Syntax, tags, positions | `go/ast`, `go/token`, `reflect.StructTag` |
| Call graph (v2) | `golang.org/x/tools/go/ssa`, `go/callgraph/{cha,rta,vta}` |
| Rules (optional) | `golang.org/x/tools/go/analysis` |

## Pipeline

```mermaid
flowchart LR
  L["load<br/>go/packages + overlays"] --> X["extract elements<br/>types · funcs · generics"]
  X --> R["resolve relations<br/>embeds · implements · has · uses · imports"]
  R --> M["model + fingerprints"]
  M --> D["diff vs previous revision"]
  D --> N["notify clients<br/>model/didChange"]
```

- **Implementations:** for each interface, check every named type `T` and `*T` in the loaded scope with `types.Implements`. Index results by method-set signature to avoid an O(n²) blow-up.
- **Fingerprints** are computed per element (see [layout-format](layout-format.md#rename-handling)).

## Incremental strategy

```mermaid
flowchart TD
  C["file change / overlay"] --> H{"content hash changed?"}
  H -- no --> S["skip"]
  H -- yes --> I["invalidate package + reverse deps"]
  I --> RL["reload affected packages"]
  RL --> RR["re-resolve relations for affected elements"]
  RR --> DF["diff by ID → notify"]
```

1. Keep a per-package cache keyed by a hash of file contents + overlays.
2. On change: invalidate the package and its reverse dependencies, reload only those, re-run relation resolution for affected elements.
3. Diff old and new element/edge sets by ID → `added`, `removed`, `changed`.
4. Analyze lazily: load the package graph first, and load type detail only for packages in open diagrams or expanded tree nodes.

## Architecture diff

1. Load the model for each git ref from a temporary checkout, so the user's working tree is never touched (REV-1).
2. Compare elements and edges by [stable ID](model-schema.md#ids). From v1, match renames by fingerprint; until then a rename shows as removed + added. Compare a hash of each function body to list functions whose body changed (REV-6).
3. From v1, evaluate the rules on both models with the head's config and report new and fixed violations. Report any change to layers, rules or ignores in `config.yaml` too, so a change can't hide a violation by loosening the rules.

## Code layout

```
engine/
├── cmd/gorchitect/        # CLI entry (cobra or std flag)
└── internal/
    ├── load/              # go/packages wrapper, overlays, cache
    ├── model/             # model types, IDs, fingerprints, diff
    ├── analysis/
    │   ├── types/         # structs, interfaces, embedding, generics
    │   ├── implements/
    │   ├── deps/          # package graph, cycles
    │   ├── metrics/
    │   ├── entities/      # domain layer view
    │   ├── duplicates/    # v2
    │   └── callgraph/     # v2
    ├── compare/           # architecture diff between git refs
    ├── rules/             # config.yaml rules, SARIF
    ├── diagram/           # *.gorch.json read/write, migrations, deterministic encoding
    ├── rpc/               # JSON-RPC server
    └── export/            # mermaid, svg (via renderer bundle)
```

## Testing

- Golden-file tests: `testdata/<case>/` Go source → expected model JSON.
- Rename scenarios: before/after source pairs → layout preserved.
- Benchmarks on pinned large OSS modules (e.g. kubernetes subset, hugo) to track NFR-1.
