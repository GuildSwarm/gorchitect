# ADR-0001: Go analysis engine, TypeScript clients

**Status:** Accepted

**Context:** Accurate Go analysis (types, implicit interfaces, generics, SSA) is only available through `go/types` and `golang.org/x/tools`. VS Code extensions and Astro are TypeScript. gopls doesn't expose a full type/relationship model.

**Decision:** Analysis runs in a standalone Go binary. All UIs are TypeScript clients that talk to it.

**Consequences:**
- ✅ Correct, fast analysis; the engine can be reused by CLI, CI and other editors.
- ✅ Analysis is independent of gopls versions.
- ❌ Binaries must be shipped for each platform (see [ADR-0006](0006-npm-binary-distribution.md)).
- ❌ Two languages in one repo.
