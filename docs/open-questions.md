# Open Questions

| # | Question | Options | Notes |
|---|---|---|---|
| Q1 | Is the name available? | — | Check GitHub org, VS Code Marketplace, Open VSX, npm `@gorchitect`, domain `gorchitect.dev` |
| Q2 | License | **Decided: Apache-2.0** | Chosen over MIT; adds a patent grant. See [LICENSE](../LICENSE) |
| Q3 | Interactive renderer base | React Flow · Cytoscape.js · custom SVG | React Flow favored (SSR support, ecosystem); verify performance at 1000+ nodes |
| Q4 | Mermaid/PlantUML export fidelity | Structure only · include layout hints | Mermaid ignores positions |
| Q5 | Should test files and `_test` packages be included? | Off by default · toggle | Affects implementation map noise |
| Q6 | Vendored and external modules | Hide · show as collapsed nodes | Show stdlib/external as leaf nodes only? |
| Q7 | Fingerprint threshold | 0.6 Jaccard (initial) | Tune with real refactor corpus |
| Q8 | Multi-root VS Code workspaces | One engine per root · one engine with multiple roots | |
| Q9 | Use gopls for anything? | No · navigation fallback | ADR-0001 keeps the engine independent |
| Q10 | Governance | Solo maintainer · org with maintainers | Decide before 0.1 public release |
| Q11 | How to detect duplicates (F-16)? | Same signature · normalized syntax tree · call similarity | Must keep false positives low |
| Q12 | How do AI agents get context (F-18)? | CLI with JSON output · MCP server · generated instructions file | Should work with several agents |
