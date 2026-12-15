# spec-driven-architecture

Constitution -> specify -> clarify -> plan -> tasks -> implement -> converge (Spec Kit essence).

Constitution: non-negotiable principles once per project (modular monolith first, Postgres default, no domain->infrastructure dependency). Specify: what/why, user stories, invariants, no tech. Clarify: max 5 questions that change architecture. Plan: contexts, data model, contracts, ripple map. Tasks: vertical slices, each with a verification. Implement test-first per slice. Converge: re-read spec vs code, list drift, loop until converged. Spec is source of truth; code serves the spec. Ceremony scales with blast radius: a button fix needs one paragraph, a new bounded context needs the full loop.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
