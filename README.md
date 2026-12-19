# Architecture Legendary — Boundaries Before Code

![Hero](assets/hero.png)

**Your project is not slow because of the framework. It is slow because nobody decided where things belong.**
This repo distills ABP, Clean Architecture (Jason Taylor / Ardalis), dotnet/eShop, Modular Monolith with DDD, Cosmic Python, FastAPI best practices, ECC, Superpowers and Spec Kit (stars/licenses verified 2026-12-15) into **12 skills**, templates, a pipeline and QC gates — for .NET and Python.

![Skill map](assets/skill-map.png)

## The default answer (until evidence says otherwise)
| Question | Default |
|---|---|
| Shape | Modular monolith: modules = bounded contexts, one deploy |
| Database | PostgreSQL (+JSONB); Mongo only for document-shaped data |
| Kafka | Only for fan-out / replay / CDC / high event throughput — it is not a database |
| Placement | By ownership (bounded context), never by file type |
| Before coding | Spec + ripple dependency analysis + agent council critique |

## The 12 skills
1. [architecture-decision-council](skills/architecture-decision-council/SKILL.md) — multi-agent propose/analyze/critique
2. [ripple-dependency-analysis](skills/ripple-dependency-analysis/SKILL.md) — blast radius before code
3. [spec-driven-architecture](skills/spec-driven-architecture/SKILL.md) — constitution to converge
4. [ddd-strategic-design](skills/ddd-strategic-design/SKILL.md) — contexts and language
5. [ddd-tactical-design](skills/ddd-tactical-design/SKILL.md) — aggregates and value objects
6. [modular-monolith-first](skills/modular-monolith-first/SKILL.md) — boundaries without network
7. [dotnet-abp-clean-architecture](skills/dotnet-abp-clean-architecture/SKILL.md) — ABP/Clean placement map
8. [python-fastapi-ddd](skills/python-fastapi-ddd/SKILL.md) — Cosmic Python placement map
9. [database-decision-matrix](skills/database-decision-matrix/SKILL.md) — Postgres/Mongo/Redis/Kafka
10. [messaging-kafka-outbox](skills/messaging-kafka-outbox/SKILL.md) — outbox/inbox/saga
11. [feature-placement-map](skills/feature-placement-map/SKILL.md) — auth/files/billing/search where
12. [architecture-qc-gates](skills/architecture-qc-gates/SKILL.md) — fitness functions in CI

## Research (essence, own words, attributed)
- [Top repos & frameworks](research/TOP-REPOS-FRAMEWORKS.md)
- [Database decision](research/DATABASE-DECISION.md)
- [Agent systems: ECC / Superpowers / Spec Kit](research/AGENT-SYSTEMS-ESSENCE.md)
- [YouTube essence](research/YOUTUBE-ESSENCE.md)

## Templates
[ABP .NET structure](templates/DOTNET-ABP-STRUCTURE.md) · [Python structure](templates/PYTHON-STRUCTURE.md) · [ADR](templates/ADR.md) · [Ripple report](templates/RIPPLE-REPORT.md) · [Constitution](templates/CONSTITUTION.md) · [Master prompt](prompts/MASTER-PROMPT.md)

## Honest limits
No architecture guarantees scale or speed; defaults are starting points reversed by measured evidence. Stars/licenses change — re-verify. LGPL/NOASSERTION sources studied for essence only. Marketing: [marketing/LAUNCH.md](marketing/LAUNCH.md), no fake proof.

MIT — star it if it saves you one rewrite ⭐

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** architecture
- **Stage map:** decision → bounded context/placement → data/API contract → implementation → tests → performance/security → final benchmark
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.
