# Database decision matrix
| Need | Choose | Why / watch out |
|---|---|---|
| Users, orders, money, permissions, reporting | PostgreSQL | Constraints, joins, ACID, JSONB for flexible parts |
| Whole-document read/write, variable shape, sharding | MongoDB | Document model; multi-doc transactions exist but model to avoid them |
| Cache, sessions, rate limits, leaderboards | Redis | Speed; not system of record by default |
| Full-text / faceted search | Elasticsearch/OpenSearch | Projection fed by events; never source of truth |
| Ordered event fan-out, replay, CDC, streaming | Kafka | Distributed commit log; not a database, no point queries |
| Task queue, complex routing, RPC-ish jobs | RabbitMQ / DB-backed worker | Simpler operations at modest volume |
| Files/images | Object storage (S3/MinIO) | Metadata in DB, bytes in storage |
| Analytics | Warehouse/ClickHouse | Fed by CDC/Kafka, separate from OLTP |
Rule: one system of record per bounded context. Every extra store is a consistency problem you chose on purpose, with outbox/CDC as the bridge.
