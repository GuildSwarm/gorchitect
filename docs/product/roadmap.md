# Roadmap

```mermaid
flowchart LR
  M0["M0 Foundations"] --> M1["M1 Live MVP + text diff<br/>0.1"]
  M1 --> M2["M2 Diagrams as files<br/>0.2"]
  M2 --> M3["M3 Design review<br/>0.3"]
  M2 --> M4["M4 Docs and export<br/>0.4"]
  M3 --> M5["M5 Behavior and duplicates<br/>0.5+"]
  M4 --> M6["M6 Later<br/>1.x"]
  M5 --> M6
```

A text-only architecture diff ships in M1 to test the core of the [vision](overview.md#vision) early on real PRs: reviewing design instead of every line. M3 builds on it with visuals and rules. M3 and M4 can run in parallel once diagram files (M2) are stable.

| Milestone | Scope | Exit criteria | Release |
|---|---|---|---|
| **M0 Foundations** | Monorepo, `schema` package, engine loads a module and emits model JSON, `gorchitect model`, `gorchitect serve` | Model JSON for a real project matches the schema; CI green on 3 OSes | — |
| **M1 Live MVP + text diff** | Text architecture diff (F-15) with `gorchitect diff`, VS Code tree view (F-03), type diagram webview (F-01, F-02), source navigation (F-25), live updates with overlays (MOD-2, MOD-8) | Structural changes in real PRs are listed correctly; edit a struct → diagram updates ≤ 500 ms | 0.1 |
| **M2 Diagrams as files** | `*.gorch.json` (LAY-*), custom editor (VSC-3), multiple diagrams, pin/re-layout, rename matching + orphans | Layout survives rename/move refactor tests; clean git diffs | 0.2 |
| **M3 Design review** | Visual architecture diff with rename matching and rule violations (F-15), risk ranking (F-17), agent context (F-18), layers + rules (F-06), entity view (F-12), package graph + cycles (F-04), focus mode (F-05), Problems panel, `gorchitect check` | A real PR can be reviewed in the visual diff; entity view works on a domain layer without struct tags; rules fail CI on violation; SARIF uploads to GitHub | 0.3 |
| **M4 Docs & export** | Static `renderSvg`, `@gorchitect/astro` (DOC-*), npm binaries (CLI-5), `gorchitect export` SVG/Mermaid, styling/notes/groups (F-26) | Starlight sample site renders diagrams identical to VS Code | 0.4 |
| **M5 Behavior and duplicates** | Call graph (F-08), concurrency (F-09), routes (F-10), DI (F-11), duplicate detection (F-16), coupling metrics (F-07), decision links (F-19) | Each feature validated on 2+ real OSS Go projects | 0.5+ |
| **M6 Later** | C4 (F-13), hotspots (F-14), Web Component (F-34), other editors (F-35), more export formats | — | 1.x |
