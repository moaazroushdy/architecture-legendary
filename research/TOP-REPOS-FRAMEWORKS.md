# Top repos & frameworks (verified 2026-12-15 via GitHub API)
| Repo | Stars | License | Essence taken |
|---|---:|---|---|
| fastapi/fastapi | 105,404 | MIT | Thin entrypoints, contracts at edge |
| django/django | 90,126 | BSD-3 | Apps as contexts, batteries included |
| jasontaylordev/CleanArchitecture | 20,757 | MIT | Layered .NET template, dependency rule |
| ardalis/CleanArchitecture | 18,568 | MIT | Clean + vertical slice pragmatism |
| zhanymkanov/fastapi-best-practices | 18,404 | none stated | Conventions; essence only, no copy |
| abpframework/abp | 14,478 | LGPL-3.0 | Modular DDD layers, Domain.Shared/Contracts split |
| kgrzybek/modular-monolith-with-ddd | 14,179 | MIT | Module = bounded context, enforced boundaries |
| dotnet/eShop | 11,073 | MIT | Reference microservices when extraction is earned |
| nopSolutions/nopCommerce | 10,194 | NOASSERTION | Real commerce monolith; essence only |
| litestar-org/litestar | 8,609 | MIT | Layered ASGI alternative |
| OrchardCMS/OrchardCore | 8,241 | BSD-3 | Modular multi-tenant .NET |
| elsa-workflows/elsa-core | 7,949 | MIT | Workflow as explicit module |
| ivanpaulovich/clean-architecture-manga | 4,387 | Apache-2.0 | Use cases as organizing structure |
| cosmicpython/code | 2,753 | NOASSERTION | Repository/UoW/service layer in Python; essence only |
| fastapi/full-stack-fastapi-template | 46,481 | MIT | Production template shape |
| LuckyPennySoftware/MediatR | 11,840 | NOASSERTION | Mediator slices; check current license before use |
ABP layering (official docs): Domain.Shared <- Domain <- Application.Contracts <- Application; EF Core/MongoDB integration packages; HttpApi + Web hosts; module packages declare dependencies explicitly, hostable as monolith or microservice.
