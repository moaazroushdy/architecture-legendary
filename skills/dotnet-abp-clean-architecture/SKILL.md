# dotnet-abp-clean-architecture

.NET placement map learned from ABP, Jason Taylor and Ardalis Clean Architecture, dotnet/eShop.

ABP layering: Domain.Shared (constants, enums, shared types) <- Domain (entities, aggregates, value objects, domain services, repository interfaces) <- Application.Contracts (service interfaces + DTOs) <- Application (use cases) ; EntityFrameworkCore/MongoDB integration packages implement domain abstractions; HttpApi (controllers) and Web (UI) on top; DbMigrator + AuthServer as separate hosts when tiered. Module = layered packages with explicit dependencies; same module can host monolith or microservice. Clean Architecture rule: dependencies point inward only; Domain references nothing technical. Vertical slice inside Application when a use case is cohesive (MediatR-style handlers) — slice by feature, layer by responsibility.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
