# modular-monolith-first

Boundaries without the network; extract only on measured pain.

Default shape for a new product: one deployable, modules = bounded contexts, each module owns its tables/schema, public contract only (no internal imports, enforced in CI), integration events via outbox even in-process. Extract a service only when measured: independent scaling, independent release cadence blocked, team autonomy, or fault isolation requirement. Microservices from day one usually means boundaries guessed wrong at network prices (distributed monolith). Strangler-fig extraction when the day comes: contract already exists, so extraction changes adapters, not domain.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
