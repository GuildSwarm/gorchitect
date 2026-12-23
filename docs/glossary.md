# Glossary

| Term | Meaning |
|---|---|
| **Engine** | The Go binary that analyzes code and serves the protocol |
| **Model** | Derived data: packages, elements, edges. Never edited by users |
| **Element** | A node in the model: package, struct, interface, defined type, alias, func |
| **Edge** | A relationship between elements (`imports`, `embeds`, `implements`, `has`, `uses`, …) |
| **Diagram** | A named view saved as `*.gorch.json`: a subset of elements + their layout |
| **Layout** | User-authored positioning and styling inside a diagram file |
| **View model** | Model merged with layout, ready to render |
| **Overlay** | Unsaved buffer content sent to the engine in place of the file on disk |
| **Fingerprint** | Sorted field and method names used to match renamed elements |
| **Orphan** | Layout entry whose element no longer exists; kept for recovery |
| **Pinned** | Node that re-layout never moves |
| **Host** | The environment running the renderer (VS Code webview, Astro, CLI) |
| **Snapshot** | Exported model with commit SHA, used for docs builds |
| **Layer** | Named group of packages defined in `config.yaml` for rules and grouping |
| **Entity** | A type in the domain layer, shown in the entity view |
| **Architecture diff** | Structural changes between two git refs, by element and relationship instead of by line |
