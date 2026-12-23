# Release Process

## Versioning

- SemVer. **One version for everything**: engine, npm packages and VS Code extension are released together.
- Protocol and schema versions are independent integers, bumped only on breaking changes (NFR-6, LAY-8).
- Pre-1.0: minor versions may break; migrations for `*.gorch.json` are still required.

## Pipeline

```mermaid
flowchart TD
  T["git tag vX.Y.Z"] --> GR["goreleaser<br/>6 OS/arch binaries + checksums + signatures"]
  GR --> GH["GitHub Release"]
  GR --> NPM["npm: @gorchitect/cli-os-arch<br/>+ @gorchitect/cli"]
  T --> TS["build TS packages"]
  TS --> NPM2["npm: schema · core · diagram · astro"]
  GR --> VSIX["platform-specific VSIX<br/>(binary bundled)"]
  TS --> VSIX
  VSIX --> MP["VS Code Marketplace"]
  VSIX --> OVSX["Open VSX"]
  GH --> CL["changelog from Conventional Commits"]
```

## Targets

`windows-amd64` · `windows-arm64` · `darwin-amd64` · `darwin-arm64` · `linux-amd64` · `linux-arm64`

## Checklist

1. CI green on `main`, benchmarks within budget.
2. Schema/protocol version bumped and migration added if needed.
3. Tag → pipeline publishes all channels.
4. Smoke test: install the extension from Marketplace and Open VSX, `npm i @gorchitect/astro` on the fixture site, `go install`.
