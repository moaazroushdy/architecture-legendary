# Python / FastAPI structure
```
src/product/
  contexts/orders/
    domain/        aggregates, value objects, events, ports (Protocols) — no framework imports
    application/   use-case services, unit of work
    adapters/      SQLAlchemy repositories, HTTP clients, publishers
    entrypoints/   FastAPI routers (thin), CLI, workers
  contexts/billing/  same shape
  shared_kernel/   only truly shared value objects (Money, TenantId)
tests/ unit (domain), integration (adapters), architecture (import-linter)
```
