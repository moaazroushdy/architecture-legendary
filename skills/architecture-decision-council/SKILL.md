# architecture-decision-council

Multi-agent propose / analyze / critique before any irreversible architecture decision.

Roles: Proposer (2-3 real options, never one), Domain Analyst (bounded contexts, invariants), Data Analyst (access patterns, consistency), Skeptic/Critic (failure modes, distributed tax, what breaks at 10x), Operator (deploy, observability, cost, on-call), Judge (scores, decides, records ADR). Rules: independent first pass (no anchoring), every claim needs evidence or a labelled assumption, critic must name the cheapest experiment that could kill the favourite, judge may not invent a fourth option without sending it back through critique. Output: decision + rejected options + reversal trigger.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
