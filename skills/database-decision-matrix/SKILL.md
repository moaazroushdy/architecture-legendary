# database-decision-matrix

Postgres by default; Mongo for document-shaped data; Kafka is not a database.

Decision by data shape + access pattern + consistency need, never by hype. PostgreSQL default: relationships, money/inventory/permissions, joins/reporting, constraints, JSONB for the flexible parts, pgvector/PostGIS extensions. MongoDB: whole-document read/write, highly variable shape, built-in sharding need. Redis: cache/session/rate-limit/queues-light, never system of record by default. Elasticsearch/OpenSearch: search projection fed from the source of truth. Kafka: ordered durable event log for fan-out/replay/CDC/streaming — complements databases, never replaces point-query storage. RabbitMQ: task queues and complex routing. Full matrix in research/DATABASE-DECISION.md.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
