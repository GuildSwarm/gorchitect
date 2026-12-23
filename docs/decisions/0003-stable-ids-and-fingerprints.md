# ADR-0003: Stable Go-qualified IDs + fingerprints for renames

**Status:** Accepted

**Context:** Layout entries must stay attached to code elements through edits and refactors. File paths and line numbers change constantly.

**Decision:** IDs are fully qualified Go names (`<importPath>.<Type>[.<Member>]`), with no receiver kind and no file info. Each element also gets a fingerprint (sorted field and method names). A missing ID is matched to a new one by fingerprint similarity; if nothing matches, the entry is kept as an orphan.

**Consequences:**
- ✅ Layouts survive file moves, line shifts, receiver changes and most renames.
- ✅ Orphans prevent silent data loss and restore themselves on undo or branch switch.
- ❌ Renaming a type together with most of its members can't be matched; the user re-adds it.
- ❌ Moving a package changes every ID in it; cross-package fingerprint matching handles common cases.
