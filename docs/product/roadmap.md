# Roadmap

```mermaid
flowchart LR
  M0["M0 Foundations"] --> M1["M1 Live MVP<br/>0.1"]
  M1 --> M2["M2 Diagrams as files<br/>0.2"]
  M2 --> M3["M3 Architecture<br/>0.3"]
  M2 --> M4["M4 Docs and export<br/>0.4"]
  M3 --> M5["M5 Behavior views<br/>0.5+"]
  M4 --> M6["M6 Later<br/>1.x"]
  M5 --> M6
```

M3 and M4 can run in parallel once diagram files (M2) are stable.

| Milestone | Scope | Exit criteria | Release |
|---|---|---|---|
| **M0 Foundations** | Monorepo, `schema` package, engine loads a module and emits model JSON, `gorchitect model`, `gorchitect serve` | Model JSON for a real project matches the schema; CI green on 3 OSes | — |
| **M1 Live MVP** | VS Code tree view (F-03), type diagram webview (F-01, F-02), source navigation (F-25), live updates with overlays (MOD-2, MOD-8) | Edit a struct → diagram updates ≤ 500 ms | 0.1 |
| **M2 Diagrams as files** | `*.gorch.json` (LAY-*), custom editor (VSC-3), multiple diagrams, pin/re-layout, rename matching + orphans | Layout survives rename/move refactor tests; clean git diffs | 0.2 |
| **M3 Architecture** | Package graph + cycles (F-04), focus mode (F-05), layers + rules (F-06), Problems panel, `gorchitect check`, metrics (F-07), styling/notes/groups (F-26) | Rules fail CI on violation; SARIF uploads to GitHub | 0.3 |
| **M4 Docs & export** | Static `renderSvg`, `@gorchitect/astro` (DOC-*), npm binaries (CLI-5), `gorchitect export` SVG/Mermaid | Starlight sample site renders diagrams identical to VS Code | 0.4 |
| **M5 Behavior views** | Call graph (F-08), concurrency (F-09), routes (F-10), DI (F-11), entities (F-12) | Each view validated on 2+ real OSS Go projects | 0.5+ |
| **M6 Later** | C4 (F-13), hotspots (F-14), arch diff (F-15), Web Component (F-34), other editors (F-35), more export formats | — | 1.x |
