# ddd-tactical-design

Aggregates, entities, value objects, domain events, repositories, specifications.

Aggregate = consistency boundary: invariants enforced inside, referenced from outside by ID only, one repository per aggregate root, one transaction per aggregate. Entity has identity+behaviour (no anemic setters for business state). Value object: immutable, equality by value (Money, Address, DateRange) — kills primitive obsession. Domain service: logic spanning aggregates, stateless, named in domain language. Domain event: past tense fact inside context; integration event: published contract outside. Specification: named reusable query rule. Factory when construction has rules.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
