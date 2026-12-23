# ADR-0002: Separate derived model from user layout

**Status:** Accepted

**Context:** The model is regenerated on every edit. User positioning must persist (like Visual Studio `.cd` files) and be shared by the team.

**Decision:** The model is never persisted (except as a cache or docs snapshot). Layouts live in `.gorchitect/diagrams/*.gorch.json`, are committed, and are merged with the model at render time.

**Consequences:**
- ✅ Regeneration can never overwrite user work.
- ✅ Diagrams are reviewable, versioned artifacts.
- ❌ Requires stable IDs and rename handling ([ADR-0003](0003-stable-ids-and-fingerprints.md)).
