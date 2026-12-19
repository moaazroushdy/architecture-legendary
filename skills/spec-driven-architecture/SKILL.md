# spec-driven-architecture

Constitution -> specify -> clarify -> plan -> tasks -> implement -> converge (Spec Kit essence).

Constitution: non-negotiable principles once per project (modular monolith first, Postgres default, no domain->infrastructure dependency). Specify: what/why, user stories, invariants, no tech. Clarify: max 5 questions that change architecture. Plan: contexts, data model, contracts, ripple map. Tasks: vertical slices, each with a verification. Implement test-first per slice. Converge: re-read spec vs code, list drift, loop until converged. Spec is source of truth; code serves the spec. Ceremony scales with blast radius: a button fix needs one paragraph, a new bounded context needs the full loop.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **spec-driven-architecture** — Constitution - specify - clarify - plan - tasks - implement - converge Spec Kit essence.
- **Candidates:** generate diverse implementation/skill candidates differing by boundary, contract, algorithm, instruction structure, example, and guardrail; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** correctness/task success 35, simplicity/maintainability 20, performance/cost 15, safety 15, regression resistance 15.
- **Hard gates:** contracts frozen; tests/evals pass; no secret leakage; no unrelated feature removal; errors surfaced honestly.
- **Evidence:** benchmark/test suite, diff/ripple review, runtime evidence, regression ledger; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the integrated system in its real environment, not isolated snippets; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
