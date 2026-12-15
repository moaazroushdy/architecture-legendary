# messaging-kafka-outbox

Events without dual-write bugs: outbox, inbox, idempotency, sagas.

Never write DB + publish message as two uncoordinated operations. Transactional outbox: event row in same DB transaction, relay publishes. Inbox/idempotent consumer: dedupe by event ID, safe retries. Ordering: per aggregate/key, not global. Saga for multi-context workflows: choreography for simple, orchestration when the flow must be visible/debuggable; every step needs a compensating action. Schema evolution: additive only, versioned contracts, consumer-driven contract tests. Kafka when: multiple consumers, replay, CDC, high sustained throughput. Otherwise a DB table + worker is the honest architecture.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
