# Features

Phases: **MVP** (0.1–0.2) · **v1** (0.3–0.4) · **v2** (0.5+) · **Later**. See [roadmap](roadmap.md).

## Views

| ID | Feature | Description | Phase |
|---|---|---|---|
| F-01 | Type diagram | Structs, interfaces, defined types, fields, methods, generics, embedding (composition), field/usage relations | MVP |
| F-02 | Implementation map | Interface ↔ implementations, both directions, across packages | MVP |
| F-03 | Architecture tree | Module → package → file → type tree; grouped by user-defined layers | MVP (tree), v1 (layers) |
| F-04 | Package graph | Import dependencies between packages, with cycle detection | v1 |
| F-05 | Focus mode | Show the N-hop neighborhood of a selected element | v1 |
| F-06 | Architecture rules | Layer/import rules in `.gorchitect/config.yaml`; live violations + CI check | v1 |
| F-07 | Coupling metrics | Afferent/efferent coupling, instability, abstractness, "zone of pain" chart | v2 |
| F-08 | Call graph | Calls from a chosen entry point (handler, `main`, test) | v2 |
| F-09 | Concurrency view | Goroutine launches, channels with senders/receivers, `sync` usage | v2 |
| F-10 | HTTP route map | Route → handler → service → repository (net/http, chi, gin, echo, fiber) | v2 |
| F-11 | DI graph | Dependency graphs for wire, fx, dig | v2 |
| F-12 | Entity view | Domain model: the entities and value types in the domain layer and their relationships. Uses the configured layers, or packages the user picks. Struct tags (`json`, `db`, `gorm`) are optional extra detail | v1 |
| F-13 | C4 diagrams | Generated context / container / component views | Later |
| F-14 | Hotspots | Git churn × complexity overlay | Later |
| F-15 | Architecture diff | Structural changes between two git refs, for PR review: packages, types, fields, methods, relationships and rule violations. Also lists functions whose body changed, without showing the code | MVP (text), v1 (visual, renames, rules) |
| F-16 | Duplicate detection | Functions and types that likely repeat existing ones, reported as candidates to review | v2 |
| F-17 | Risk ranking | Order the architecture diff by risk: domain layer, rule violations, exported API, and critical packages set in `config.yaml` | v1 |
| F-18 | Agent context | Give AI coding agents the layers, rules, existing structure and check results while they code | v1 |
| F-19 | Decision links | Link structural changes to the decision record (ADR) that explains them | v2 |

## Diagram editing

| ID | Feature | Phase |
|---|---|---|
| F-20 | Drag, resize, collapse nodes; saved positions | MVP |
| F-21 | Multiple named diagrams per project (`*.gorch.json`) | MVP |
| F-22 | Add/remove elements to a diagram (from tree, code, or context menu) | MVP |
| F-23 | Auto-place new elements without moving user-placed ones; pin nodes | MVP |
| F-24 | Re-layout command (respects pinned nodes) | MVP |
| F-25 | Click element → open source; cursor in code → highlight element | MVP |
| F-26 | Hide members, colors, groups, notes, edge waypoints | v1 |
| F-27 | Layout survives renames (fingerprint matching, orphans) | MVP |
| F-28 | Undo/redo, save, dirty state (VS Code custom editor) | MVP |

## Surfaces

| ID | Surface | Phase |
|---|---|---|
| F-30 | VS Code extension (Marketplace + Open VSX) | MVP |
| F-31 | CLI: model, export, check, diff, serve | MVP (model, serve, diff), v1 (export, check) |
| F-32 | Exports: SVG, Mermaid (v1); PNG, PlantUML, D2 (later) | v1 / Later |
| F-33 | Astro integration: MDX component, Markdown code fence, Starlight theme | v1 |
| F-34 | Web Component (`<gorchitect-diagram>`) for other doc tools | Later |
| F-35 | Other editors (GoLand, Neovim) using the same engine | Later |
