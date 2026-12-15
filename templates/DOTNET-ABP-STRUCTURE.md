# .NET / ABP structure
```
src/
  Company.Product.Domain.Shared/     constants, enums, shared types
  Company.Product.Domain/            aggregates, entities, value objects, domain services, repository interfaces
  Company.Product.Application.Contracts/  service interfaces, DTOs, integration event contracts
  Company.Product.Application/       use cases (app services / MediatR slices)
  Company.Product.EntityFrameworkCore/    DbContext, mappings, repository implementations
  Company.Product.HttpApi/           controllers (thin)
  Company.Product.Web/               UI host (or separate frontend)
  Company.Product.DbMigrator/        migrations + seed
test/  Domain.Tests, Application.Tests, Architecture.Tests (NetArchTest)
```
Per module repeat the same package set; modules reference contracts only.
