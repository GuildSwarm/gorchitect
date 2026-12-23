# CLI (`gorchitect`)

## Commands

| Command | Purpose | Phase |
|---|---|---|
| `gorchitect init` | Create `.gorchitect/` with `config.yaml`, a sample diagram, and `.gitignore` for `.cache/` | MVP |
| `gorchitect model [--scope pkg] [--snapshot]` | Print the model as JSON; `--snapshot` adds the commit SHA | MVP |
| `gorchitect serve` | JSON-RPC engine over stdio ([protocol](../architecture/protocol.md)) | MVP |
| `gorchitect diagram list\|new\|cleanup` | Manage diagram files | MVP |
| `gorchitect check [--format text\|json\|sarif]` | Enforce rules; exit 1 on violations | v1 |
| `gorchitect diff <base> [<head>] [--format text\|json]` | Show structural changes between git refs; without `<head>`, compare with the working tree | MVP |
| `gorchitect export <diagram> --format svg\|mermaid [-o file]` | Render with the saved layout | v1 |

## Config (`.gorchitect/config.yaml`)

```yaml
version: 1
layers:
  domain: ["internal/*/domain/..."]
  app:    ["internal/*/app/..."]
  infra:  ["internal/*/infra/...", "internal/platform/..."]
rules:
  - name: domain-is-pure
    from: domain
    deny: [app, infra]
  - name: app-not-infra
    from: app
    deny: [infra]
  - name: no-cycles
    noCycles: true
ignore:
  - "**/*_test.go"
  - "internal/mocks/..."
critical:                 # ranked first in the architecture diff (F-17)
  - "internal/payment/..."
```

Package patterns use Go's `...` wildcard syntax.

The layer named `domain` is the source for the [entity view](../product/features.md#views) (F-12).

## Rule evaluation

```mermaid
flowchart LR
  CFG["config.yaml<br/>layers + rules"] --> MAP["map packages to layers"]
  MODEL["package graph"] --> MAP
  MAP --> EVAL["evaluate deny / noCycles"]
  EVAL --> OUT{"violations?"}
  OUT -- no --> OK["exit 0"]
  OUT -- yes --> FAIL["report text / json / sarif<br/>exit 1"]
```

## CI example (GitHub Actions)

```yaml
- run: go install github.com/<org>/gorchitect/engine/cmd/gorchitect@latest
- run: gorchitect check --format sarif > gorchitect.sarif
- uses: github/codeql-action/upload-sarif@v3
  with: { sarif_file: gorchitect.sarif }
```

## Distribution (CLI-5)

| Channel | Notes |
|---|---|
| `go install` | Primary for Go users |
| GitHub Releases | goreleaser; all 6 OS/arch targets; checksums + signatures |
| npm | `@gorchitect/cli` + `@gorchitect/cli-<os>-<arch>` as `optionalDependencies` (esbuild pattern) |
| Homebrew / Scoop | Later |
