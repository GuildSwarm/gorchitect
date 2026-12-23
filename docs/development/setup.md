# Development Setup

> Planned setup. Update this once the code exists.

## Prerequisites

| Tool | Version |
|---|---|
| Go | latest two releases (NFR-5) |
| Node.js | current LTS |
| pnpm | latest |
| VS Code | latest stable (for extension development) |

## Repo layout

See the [README](../../README.md#planned-repository-layout).

## Common tasks

| Task | Command |
|---|---|
| Install JS deps | `pnpm install` |
| Build all | `pnpm build` (TS) · `go build ./...` in `engine/` |
| Run engine on a project | `go run ./engine/cmd/gorchitect model --scope ./... ` |
| Debug the extension | Open the repo in VS Code → F5 ("Run Extension") |
| Test | See [testing](testing.md) |

## Local loop

```mermaid
flowchart LR
  A["edit engine (Go)"] --> B["go build → bin/gorchitect"]
  B --> D["F5 Extension Dev Host<br/>gorchitect.enginePath = bin/gorchitect"]
  C["edit TS packages"] --> W["pnpm dev (watch)"]
  W --> D
  D --> T["try on sample Go project<br/>testdata/sample-app"]
```

## Conventions

- Conventional Commits (`feat:`, `fix:`, …), used to generate the changelog.
- Schemas in `@gorchitect/schema` are the source of truth; Go structs are generated from or validated against them in CI.
- Every user-visible feature references its F-/requirement ID in the PR description.
