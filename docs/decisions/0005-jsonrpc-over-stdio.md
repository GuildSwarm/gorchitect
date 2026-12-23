# ADR-0005: JSON-RPC over stdio between clients and engine

**Status:** Accepted

**Context:** Clients need request/response calls plus push notifications (model diffs, diagnostics) from a local process.

**Decision:** Use JSON-RPC 2.0 with LSP-style `Content-Length` framing over stdio. The protocol is versioned in `initialize`.

**Consequences:**
- ✅ Proven pattern (LSP); libraries available in Go and TS (`vscode-jsonrpc`).
- ✅ No ports, no network exposure (NFR-4).
- ❌ JSON overhead for large models; mitigated by diffs and scoped queries.
