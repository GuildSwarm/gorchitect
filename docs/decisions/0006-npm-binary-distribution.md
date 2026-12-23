# ADR-0006: Distribute engine binaries via npm platform packages

**Status:** Accepted

**Context:** Astro users install with npm and shouldn't need extra setup to get the engine. The VS Code extension needs a binary for each platform.

**Decision:**
- npm: `@gorchitect/cli` with `optionalDependencies` on `@gorchitect/cli-<os>-<arch>` (esbuild pattern).
- VS Code: platform-specific VSIX packages with the binary bundled.
- Also: `go install` and GitHub Releases (goreleaser).

**Consequences:**
- ✅ Installing works out of the box on all 6 targets.
- ❌ More release-pipeline complexity; all channels must publish the same version.
- ⚠️ Live analysis still needs the `go` toolchain on PATH (`go/packages` calls `go list`). Snapshot mode avoids this.
