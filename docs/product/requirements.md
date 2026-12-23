# Requirements

Priority: **M** = must (MVP), **S** = should (v1), **C** = could (later).

## Model: `MOD`

| ID | Requirement | P |
|---|---|---|
| MOD-1 | Analyze Go modules and workspaces (`go.work`) with full type information | M |
| MOD-2 | Include unsaved editor buffers in the analysis (overlays) | M |
| MOD-3 | Detect implicit interface implementations (value + pointer receivers) across packages | M |
| MOD-4 | Represent embedding as composition | M |
| MOD-5 | Support generics: type parameters, constraints, instantiations | M |
| MOD-6 | Give every element a stable ID made from fully qualified Go names, independent of files and lines ([format](../architecture/model-schema.md#ids)) | M |
| MOD-7 | Give every element a source location (repo-relative path, line, column) | M |
| MOD-8 | Re-analyze incrementally: changed packages and their reverse dependencies only | M |
| MOD-9 | Send model changes as diffs, not full snapshots | M |

## Layout persistence: `LAY`

| ID | Requirement | P |
|---|---|---|
| LAY-1 | Store layouts in `.gorchitect/diagrams/*.gorch.json`, separate from the generated model | M |
| LAY-2 | Link layout entries to elements by stable ID (MOD-6) only | M |
| LAY-3 | Never let auto-layout move user-placed or pinned nodes; auto-place only new elements | M |
| LAY-4 | Keep layouts through renames via fingerprint matching; keep unmatched entries as orphans, never silently delete them | M |
| LAY-5 | Serialize the same content to the same bytes (sorted keys, map-by-ID, grid-snapped ints, no timestamps) so files merge well in git | M |
| LAY-6 | Commit the shared layout; keep view state (zoom, pan, selection) per user, uncommitted | M |
| LAY-7 | Support multiple named diagrams per project, each with its own subset of elements | M |
| LAY-8 | Version the format, publish a JSON Schema and ship migrations | M |
| LAY-9 | Write files atomically (temp + rename), debounce saves after drag ends, reload on external change | M |

## Design review: `REV`

| ID | Requirement | P |
|---|---|---|
| REV-1 | Compare the models of two git refs, or a ref and the working tree, by stable ID; never modify the user's working tree or index | M |
| REV-2 | Report added, removed and changed elements and relationships | M |
| REV-3 | Build the entity view from the domain layer; never require struct tags | S |
| REV-4 | Report likely duplicate functions and types as candidates with both locations; never fail `gorchitect check` because of them by default | C |
| REV-5 | Include renamed elements, new or fixed rule violations, and changes to the rules themselves in the diff | S |
| REV-6 | List functions and methods whose body changed, without showing the code | M |
| REV-7 | Rank changes by risk and show why each one is ranked high; let users mark critical packages in `config.yaml` | S |
| REV-8 | Expose layers, rules, structure and check results to AI agents in a machine-readable form, locally only | S |
| REV-9 | Link changed elements to decision records | C |

## Rendering: `REN`

| ID | Requirement | P |
|---|---|---|
| REN-1 | Keep the renderer free of editor APIs; host behavior goes through a `DiagramHost` interface | M |
| REN-2 | Produce static SVG output (no JS) and an interactive mode from the same code | S |
| REN-3 | Theme through gorchitect's own CSS variables, mapped to VS Code and Starlight; support dark and light | M |
| REN-4 | Render the same diagram identically in every environment; sizes come from the layout file, not runtime text measurement | M |
| REN-5 | Stay smooth with 500+ nodes (virtualization, clustering, level of detail) | S |
| REN-6 | Support keyboard navigation and meet WCAG AA contrast | S |

## VS Code: `VSC`

| ID | Requirement | P |
|---|---|---|
| VSC-1 | Activate on `workspaceContains:go.mod` / `go.work` | M |
| VSC-2 | Show an architecture tree view in a dedicated activity bar container | M |
| VSC-3 | Open `*.gorch.json` in a custom visual editor (save, undo/redo, dirty state, "Reopen as text") | M |
| VSC-4 | Navigate both ways: diagram → source and cursor → diagram highlight | M |
| VSC-5 | Report rule violations in the Problems panel | S |
| VSC-6 | Validate `*.gorch.json` and config files through `contributes.jsonValidation` | M |
| VSC-7 | Ship platform-specific VSIX packages with the engine binary bundled | M |
| VSC-8 | Restart the engine automatically on crash; show status in the status bar | M |

## Docs (Astro): `DOC`

| ID | Requirement | P |
|---|---|---|
| DOC-1 | Provide `@gorchitect/astro` with an MDX `<Diagram>` component and a ```` ```gorchitect ```` Markdown fence | S |
| DOC-2 | Render static SVG by default; `interactive` opt-in hydrates an island | S |
| DOC-3 | Read data from a live engine run or a published snapshot that includes the commit SHA | S |
| DOC-4 | Build source links from a configurable URL template (GitHub, GitLab, Gitea, …) | S |
| DOC-5 | Support ad-hoc diagrams (focus + depth) that need no saved layout | S |
| DOC-6 | Provide a Starlight theme mapping | S |

## CLI: `CLI`

| ID | Requirement | P |
|---|---|---|
| CLI-1 | `gorchitect model` outputs the model as JSON | M |
| CLI-2 | `gorchitect serve` runs the JSON-RPC engine over stdio | M |
| CLI-3 | `gorchitect check` enforces rules; non-zero exit on violations; SARIF output | S |
| CLI-4 | `gorchitect export` renders saved diagrams to SVG/Mermaid with the user's layout | S |
| CLI-5 | Distribute via `go install`, GitHub Releases, and npm platform packages (`optionalDependencies`) | S |
| CLI-6 | `gorchitect diff` reports structural changes between git refs as text or JSON | M |

## Non-functional: `NFR`

| ID | Requirement | P |
|---|---|---|
| NFR-1 | Incremental update ≤ 500 ms p95; initial load ≤ 5 s for 100k LOC (warm cache) | M |
| NFR-2 | Engine memory ≤ 500 MB for 100k LOC | S |
| NFR-3 | Windows, macOS, Linux on amd64 and arm64 | M |
| NFR-4 | Local only: code never leaves the machine; no telemetry by default | M |
| NFR-5 | Support the two latest Go releases (matching Go's support policy) | M |
| NFR-6 | Version the protocol and schemas; reject incompatible versions with a clear error | M |
| NFR-7 | Open source under [Apache-2.0](../../LICENSE) | M |
