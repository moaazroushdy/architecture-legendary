# dotnet-abp-clean-architecture

.NET placement map learned from ABP, Jason Taylor and Ardalis Clean Architecture, dotnet/eShop.

ABP layering: Domain.Shared (constants, enums, shared types) <- Domain (entities, aggregates, value objects, domain services, repository interfaces) <- Application.Contracts (service interfaces + DTOs) <- Application (use cases) ; EntityFrameworkCore/MongoDB integration packages implement domain abstractions; HttpApi (controllers) and Web (UI) on top; DbMigrator + AuthServer as separate hosts when tiered. Module = layered packages with explicit dependencies; same module can host monolith or microservice. Clean Architecture rule: dependencies point inward only; Domain references nothing technical. Vertical slice inside Application when a use case is cohesive (MediatR-style handlers) — slice by feature, layer by responsibility.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **dotnet-abp-clean-architecture** — .NET placement map learned from ABP, Jason Taylor and Ardalis Clean Architecture, dotnet/eShop.
- **Candidates:** generate diverse implementation/skill candidates differing by boundary, contract, algorithm, instruction structure, example, and guardrail; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** correctness/task success 35, simplicity/maintainability 20, performance/cost 15, safety 15, regression resistance 15.
- **Hard gates:** contracts frozen; tests/evals pass; no secret leakage; no unrelated feature removal; errors surfaced honestly.
- **Evidence:** benchmark/test suite, diff/ripple review, runtime evidence, regression ledger; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the integrated system in its real environment, not isolated snippets; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
