# Master prompt
Design the architecture for: <product, users, scale evidence>.
Run: 1) Spec (what/why, invariants) 2) Council: proposer gives 3 options, domain/data/operator analyze, skeptic critiques with cheapest killing experiment, judge decides + ADR. 3) Bounded contexts + placement map for every feature. 4) Database decision from the matrix with consistency story. 5) Ripple report for the riskiest change. 6) Folder structure (.NET ABP or Python) + QC gates. Label assumptions; no microservices/Kafka/Mongo without measured need.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../skills/bounded-hill-climbing/SKILL.md). Apply them to **Master prompt** — Master prompt Design the architecture for: <product, users, scale evidence. Run: 1 Spec what/why, invariants 2 Council: proposer gives 3 options, domain/data/operator analyze, skeptic critiques with cheapest killing expe
- **Candidates:** generate diverse model/feature candidates differing by data source, feature set, model family, blend, calibration, and explanation; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** unseen accuracy 40, interval calibration 20, robustness 15, explanation/completeness 15, latency/cost 10.
- **Hard gates:** no leakage; time/unseen split; asking vs executed data labelled; uncertainty shown; lawful data use.
- **Evidence:** holdout/time-split metrics, error slices, calibration/coverage, latency and completeness checks; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify current-price accuracy and explanation in the real user flow; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
