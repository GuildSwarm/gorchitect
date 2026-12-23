# Testing Strategy

| Layer | Tooling | What is tested |
|---|---|---|
| Engine unit / golden | Go `testing`, `testdata/<case>/` | Go source → expected model JSON (types, embedding, generics, implements) |
| Engine rename corpus | Go `testing` | Before/after source pairs → layout preserved or orphaned as expected (LAY-4) |
| Engine protocol | Go `testing` + fake client | JSON-RPC methods, revisions, version mismatch errors |
| Engine performance | Go benchmarks on pinned OSS modules | NFR-1, NFR-2 budgets; fail CI on > 20% regression |
| Layout encoding | Go + Vitest | Same content → byte-identical files in Go and TS (LAY-5) |
| `core` | Vitest | mergeView, autoPlace keeps fixed nodes, applyDiff, fingerprint matching |
| `diagram` | Vitest snapshots | `renderSvg` byte-identical output (REN-4) |
| Visual regression | Playwright screenshots | Interactive vs static output, dark/light themes |
| Extension | `@vscode/test-cli` | Activation, commands, custom editor save/undo, engine restart |
| Astro | Fixture Astro site + Playwright | Component, fence, snapshot mode, source links |
| End-to-end | `testdata/sample-app` | Same diagram renders identically in VS Code, Astro and CLI export |

## CI matrix

```mermaid
flowchart LR
  PR["pull request"] --> L["lint<br/>golangci-lint · eslint · schema check"]
  L --> U["unit + golden<br/>linux · macos · windows"]
  U --> V["visual + extension tests<br/>linux"]
  U --> P["benchmarks<br/>linux, compared to main"]
  V --> OK["merge"]
  P --> OK
```
