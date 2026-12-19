# python-fastapi-ddd

Python placement map learned from Cosmic Python, FastAPI best practices, full-stack template.

Structure by bounded context, layered inside: domain/ (entities, value objects, events, ports as Protocols — zero framework imports), application/ (use-case services, unit of work), adapters/ (SQLAlchemy repositories, HTTP clients, message publishers), entrypoints/ (FastAPI routers = thin translation layer only). Repository + Unit of Work hide persistence; service layer owns transactions. FastAPI routers never contain business rules; Pydantic schemas are contracts at the edge, not domain objects. Django alternative: apps = bounded contexts, keep domain logic out of views/admin, enforce import boundaries with import-linter.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **python-fastapi-ddd** — Python placement map learned from Cosmic Python, FastAPI best practices, full-stack template.
- **Candidates:** generate diverse implementation/skill candidates differing by boundary, contract, algorithm, instruction structure, example, and guardrail; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** correctness/task success 35, simplicity/maintainability 20, performance/cost 15, safety 15, regression resistance 15.
- **Hard gates:** contracts frozen; tests/evals pass; no secret leakage; no unrelated feature removal; errors surfaced honestly.
- **Evidence:** benchmark/test suite, diff/ripple review, runtime evidence, regression ledger; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the integrated system in its real environment, not isolated snippets; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
