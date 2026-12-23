# Product Overview

## Problem

- In Go, the structure of a codebase is hard to see just by reading code. Interfaces are satisfied implicitly, embedding hides composition, and packages grow without limits.
- Existing tools fall short:
  - **Static generators** (goplantuml, go-callvis, godepgraph): one-off images, not interactive, not live.
  - **Architecture linters** (arch-go, go-arch-lint, go-cleanarch): enforce rules but don't visualize anything.
  - **GoLand diagrams**: limited and proprietary.
  - **Visual Studio Class Designer**: the right UX, but not available for Go.

## Vision

A Visual Studio-style class designer for Go, built for architects: live, interactive and Go-aware. Diagrams are saved as files in the repo and render the same in the editor, in docs and in CI.

## Target users

| User | Need |
|---|---|
| Go developer | Understand the code they're editing; navigate by structure |
| Architect / tech lead | Define and enforce layering; communicate design |
| New team member | Onboard quickly with curated diagrams |
| Docs maintainer | Embed always-current diagrams in internal docs |

## Goals

1. Live type and architecture diagrams for Go, updated as the user edits.
2. User-arranged layouts that persist, survive refactors and are shared through git.
3. Architecture rules as code, with live feedback and CI enforcement.
4. One renderer reused across VS Code, Astro docs and CLI exports.
5. Fully open source, local-only, no telemetry by default.

## Non-goals (v1)

- Generating or editing code from the diagram (no round-trip designer).
- Languages other than Go.
- Runtime tracing or profiling. All analysis is static.
- A hosted or SaaS offering.

## Success metrics

| Metric | Target |
|---|---|
| Incremental diagram update after an edit | ≤ 500 ms p95 (single-package change) |
| Initial load, 100k LOC module | ≤ 5 s (warm Go build cache) |
| Layout loss on rename refactors | 0 in test suite scenarios |
| Adoption | Marketplace + Open VSX installs, GitHub stars, docs-site usage |
