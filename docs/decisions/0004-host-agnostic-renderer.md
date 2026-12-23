# ADR-0004: Host-agnostic shared renderer

**Status:** Accepted

**Context:** Diagrams must render in a VS Code webview, in Astro docs (static and interactive), and in CLI exports, and look identical in all of them.

**Decision:** `@gorchitect/core` (pure TS) and `@gorchitect/diagram` (React + React Flow, plus a pure `renderSvg`) contain no editor APIs. Environment-specific behavior goes through a `DiagramHost` interface. Theming uses `--gorch-*` tokens mapped per host. Node sizes come from the layout file.

**Consequences:**
- ✅ One implementation for all surfaces; docs need no JS by default.
- ✅ A Web Component wrapper can later cover other doc tools.
- ❌ Host features must be designed as interface methods, not reached directly.
- ❌ React is a dependency for interactive docs islands.
