# User Stories

Format: *As a … I want … so that …*, followed by acceptance criteria (AC) and linked features.

## Go developer

**US-01: See the structure I'm editing.** As a developer, I want a live diagram of the types in my package so that I understand relationships without reading every file.
- AC: Adding a field updates the diagram ≤ 500 ms, without saving. Unsaved buffers are included.
- Features: F-01, F-25 · Reqs: MOD-2, NFR-1

**US-02: Find who implements an interface.** As a developer, I want to see all implementations of an interface (and all interfaces a type satisfies) so that I can refactor safely.
- AC: Covers pointer and value receivers, across packages. Clicking an implementation opens its source.
- Features: F-02

## Architect / tech lead

**US-10: Curate a shared diagram.** As an architect, I want to arrange a diagram once and commit it so that the team sees the same picture.
- AC: Positions persist across sessions and machines. The git diff after moving one node touches only that node's lines.
- Features: F-20, F-21 · Reqs: LAY-1, LAY-5

**US-11: Refactor without losing layout.** As an architect, I want renamed types to keep their position so that diagrams stay valid after refactors.
- AC: Renaming a type or moving its file keeps the layout. Unmatched nodes go to orphans, never silently deleted.
- Features: F-27 · Reqs: LAY-4

**US-12: Enforce layering.** As a tech lead, I want to declare layer rules so that violations show up in the editor and fail CI.
- AC: Violations appear in the Problems panel live. `gorchitect check` exits 1 and emits SARIF.
- Features: F-06 · Reqs: VSC-5, CLI-3

**US-13: Spot coupling problems.** As an architect, I want package metrics and cycle detection so that I can prioritize refactors.
- Features: F-04, F-07

**US-14: Review the design of a large change.** As an architect, I want to see what a PR changes structurally so that I can review thousands of AI-written lines by their design decisions.
- AC: Comparing two git refs lists changed packages, types, fields, methods and relationships. Functions with only body changes are listed by name, without the code. From v1, it also shows renames and new rule violations, riskiest first.
- Features: F-15, F-17 · Reqs: REV-1, REV-2, REV-5, REV-6, REV-7, CLI-6

**US-15: Review the domain model.** As an architect, I want to see the entities of my domain layer and their relationships so that I catch modeling mistakes before code is built on them.
- AC: Entities appear without any struct tags. Without a configured domain layer, I can pick the packages.
- Features: F-12 · Reqs: REV-3

**US-16: Find repeated logic.** As a tech lead, I want likely duplicate functions and types pointed out so that repeated logic doesn't pile up.
- AC: Each candidate links to both locations. Candidates don't fail CI by default.
- Features: F-16 · Reqs: REV-4

**US-17: Keep AI agents within the architecture.** As an architect, I want AI agents to know the rules and existing structure so that they make fewer design mistakes in the first place.
- AC: An agent can read the layers, rules and existing types, and see violations before the change reaches review. No code leaves the machine through gorchitect.
- Features: F-18 · Reqs: REV-8

**US-18: Know why the design changed.** As an architect, I want structural changes linked to a decision record so that I review the reasoning, not only the result.
- Features: F-19 · Reqs: REV-9

## New team member

**US-20: Onboard with curated views.** As a newcomer, I want to browse the architecture tree and the team's saved diagrams so that I understand the system quickly.
- AC: The Diagrams list shows all `*.gorch.json` files. The tree groups packages by layer.
- Features: F-03, F-21

## Docs maintainer

**US-30: Embed always-current diagrams.** As a docs maintainer, I want to embed a saved diagram in Astro so that docs stay in sync with code.
- AC: `<Diagram name="…" />` renders the same layout as VS Code, as static SVG with no JS. Nodes link to the source at the snapshot commit.
- Features: F-33 · Reqs: DOC-1..4, REN-4

**US-31: Quick ad-hoc diagram.** As a docs writer, I want a Markdown fence that shows the neighborhood of a type so that I don't need to maintain a layout file.
- Features: F-33 · Reqs: DOC-5

## Journey: architect curates a diagram

```mermaid
journey
  title Architect curates and publishes a diagram
  section In VS Code
    Create diagram from package: 4: Architect
    Arrange and pin nodes: 4: Architect
    Add notes and groups: 3: Architect
  section In git
    Commit *.gorch.json: 5: Architect
    Review clean diff in PR: 5: Team
  section In docs
    Embed with Diagram component: 5: Docs maintainer
    Readers click node to source: 5: Reader
```
