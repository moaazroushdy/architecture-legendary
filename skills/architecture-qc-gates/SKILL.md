# architecture-qc-gates

Fitness functions: boundaries enforced by CI, not by hope.

Gates: dependency rules tested (NetArchTest/import-linter), no cross-module table access, public contract snapshot tests, migration safety (expand-contract), API/event schema compatibility, load test on the hot path, observability checklist (structured logs, traces, metrics, health), ADR for every irreversible decision, ripple report for high blast-radius changes, spec-converge drift check. A gate that never fails is decoration; a rule without a gate is a wish.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
