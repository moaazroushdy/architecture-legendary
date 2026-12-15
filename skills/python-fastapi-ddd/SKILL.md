# python-fastapi-ddd

Python placement map learned from Cosmic Python, FastAPI best practices, full-stack template.

Structure by bounded context, layered inside: domain/ (entities, value objects, events, ports as Protocols — zero framework imports), application/ (use-case services, unit of work), adapters/ (SQLAlchemy repositories, HTTP clients, message publishers), entrypoints/ (FastAPI routers = thin translation layer only). Repository + Unit of Work hide persistence; service layer owns transactions. FastAPI routers never contain business rules; Pydantic schemas are contracts at the edge, not domain objects. Django alternative: apps = bounded contexts, keep domain logic out of views/admin, enforce import boundaries with import-linter.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
