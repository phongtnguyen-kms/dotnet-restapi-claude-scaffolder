# 🏛️ Architecture & design decisions

Back to [README.md](README.md). What every generated solution contains by default. Exact code lives in `.claude/rules/`.

## Architecture

- **Clean (layered) architecture**, not a classic 3-layer. 12 projects in 7 solution folders. Dependencies point inward, Domain depends on nothing.
- Controllers → Services → Repository (Unit of Work) → EF Core. Controllers hold no logic, services never touch `HttpContext` or the DbContext.
- Allowed project references are a fixed table (rule 01). `Architecture.Tests` (NetArchTest) fails the build if a layer breaks it.
- Composition root is `API/Program.cs` with an explicit `Main`. No top-level statements, no minimal APIs.

## API design

- REST controllers, kebab-case routes, camelCase JSON, enums as strings.
- **Versioning (optional)**: URL segment, `/api/v1/users`. No default version: a missing or unknown version is 404. Version names live in one list (`ApiVersionNames.All`) that drives OpenAPI documents and Swagger UI. Breaking changes go into a new version.
- Success envelope `{ success, message, data, meta, traceId }`. Errors are ProblemDetails (RFC 9457) with `code` + `traceId`.
- List endpoints: `page`, `pageSize` (≤ 100), `search`, `sortBy` (whitelist), `sortDirection`, typed filters.
- **Partial `PUT`**: only sent fields change. **Optimistic concurrency**: `ETag` out, `If-Match` required on `PUT`/`DELETE` (428 missing, 412 stale).
- OpenAPI via `Microsoft.AspNetCore.OpenApi` + Swagger UI, Development only.
- Security headers, CORS from config, rate-limited login.

## Data access

- **EF Core** (SQL Server or PostgreSQL), **Repository + Unit of Work**. Services use only `IUnitOfWork`, one `SaveChanges` per write.
- Ids generated client-side: sequential GUID (SQL Server) or UUID v7 (PostgreSQL).
- Audit columns (`CreatedAt`, `UpdatedAt`, `RowVersion`, + `CreatedBy`/`UpdatedBy` with auth) filled by the DbContext. **Soft delete** by global query filter. Unique indexes ignore deleted rows.
- Dates by meaning: `DateTimeOffset` (UTC), `DateOnly`, `TimeOnly`. Never `DateTime`. "Now" from `TimeProvider`.
- Migrations: `InitialCreate` generated, never hand-edited. Auto-applied in Development only. Production: one-shot `migrate` container (Docker hosting) or your deployment.
- No raw SQL or provider-specific functions, so the same code runs on both engines and on SQLite in tests.

## Cross-cutting

- Mapping: **Mapperly** (compile-time, unmapped target member = build error). Validation: **FluentValidation** run by a global filter.
- Logging: **Serilog** behind `ILoggingService`, correlation id on every entry. Config via validated options. Secrets only in user-secrets or environment variables.
- Auth (optional): JWT HS256, roles + named policies, deny-by-default, active-user check per request, seeded first admin.
- Aspire (optional): ServiceDefaults always (OpenTelemetry, health checks). AppHost optional, DB local or Docker. Hand-written `Dockerfile` + compose for production with Docker hosting.

## How tests are generated

- **Test-first is mandatory**: write tests, see them fail (red), write code, see green, refactor. Every red/green run is recorded in a log in the final report.
- xUnit v3 on Microsoft.Testing.Platform, Shouldly, NSubstitute. SQLite in-memory for Infrastructure, Repository and API tests. No Docker or Testcontainers in tests.
- One test project per production project with logic. API tests run the real host through `WebApplicationFactory`.
- **Coverage gate** wired into `dotnet test`: ≥ 90% line coverage per production assembly, else exit code 14. `pwsh scripts/test.ps1` runs all and writes an HTML report.
- Build has 0 warnings, also under the IDE code-style analyzers. Test names: `{Method}_{Scenario}_{ExpectedResult}`.

## Change workflow

- After the first scaffold, every source change starts with a plan in `.artifacts/<feature>/<plan>.md`. You approve or revise before code is touched (rule 10).
