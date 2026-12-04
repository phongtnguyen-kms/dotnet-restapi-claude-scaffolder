# Rule 06 — Test-first, xUnit v3, coverage gate (≥ 90%)

## Test-first is mandatory

For every class with logic, in this order:

1. **Red**: write the test class first. Running `dotnet test --project <Tests project>` must show the new tests failing, or failing to compile because the type doesn't exist yet.
2. **Green**: write the smallest production code that makes them pass.
3. **Refactor**: clean up while the tests stay green.

**How it is carried out (no shortcuts, also in the initial scaffold):**

- Tests and the production code they cover are never written in the same step or tool call. Order: (a) write only the tests; (b) run `dotnet test --project <Tests project>` and read the output: it must show failures or compile errors that name the missing types/members, and a test that passes at this point is fixed or removed (a test that can't fail proves nothing); (c) only then write the production code; (d) run again until green; (e) refactor.
- Batching is allowed only across classes of the same layer, with the same sequence for the whole batch (all tests, one red run, all code, one green run). A layer's tests and code are never merged into one write.
- Every red and green run is recorded in a **Red/Green log** (layer, test project, red result as "N failed / compile errors", green result as "N passed"). The scaffold report (and every `add-feature`/`modify-feature` report) shows the log. A layer without a recorded red run is not finished.
- A deferred layer (see `scaffold-api`, Phase 3: Infrastructure, Repository, Services, API) gets its red run when its tests are written in Phase 4/5, not never.

Exempt from red-first: `{Project}.Architecture.Tests` (it asserts structure that already exists). Generating code without its tests "to add later" is not allowed. A unit of work counts as finished only when `dotnet build` has 0 warnings, `dotnet test` passes, and the coverage gate holds.

## Stack (exact)

- **xUnit v3** (`xunit.v3`) on **Microsoft.Testing.Platform**. `global.json` sets `"test": { "runner": "Microsoft.Testing.Platform" }`. Don't use `Microsoft.NET.Test.Sdk` or `xunit.runner.visualstudio`; they're the VSTest path and don't work on the .NET 10 SDK with xUnit v3.
- **Shouldly** for assertions (`result.ShouldBe(...)`, `await Should.ThrowAsync<NotFoundException>(...)`). FluentAssertions isn't allowed (it has a commercial license since v8). Plain `Assert.*` is allowed only in Architecture.Tests.
- **NSubstitute** for test doubles of interfaces. Don't use Moq or hand-written fakes.
- **SQLite in-memory** (`Microsoft.EntityFrameworkCore.Sqlite`, `DataSource=:memory:`, connection kept open for the test's lifetime, `EnsureCreated()`) for Infrastructure, Repository and API tests. No Docker, no Testcontainers, no SQL Server or PostgreSQL in tests, and no EF InMemory provider.
- On SQLite the DbContext stores `DateTimeOffset` with `DateTimeOffsetToBinaryConverter` (rule 04), which keeps only 0.1 ms. A value read back (e.g. `CreatedAt` from a `GET`) can differ from the in-memory value returned on create by up to 0.1 ms. Tests that compare a read-back timestamp with a create response use `ShouldBe(expected, TimeSpan.FromMilliseconds(1))` (and compare the rest of the DTO with `with { CreatedAt = …, UpdatedAt = … }`); SQL Server and PostgreSQL keep the full microsecond value.
- Test files start with `using Xunit;`. xUnit v3 doesn't add it as a global using.
- Async tests pass `TestContext.Current.CancellationToken` to every async call (analyzer xUnit1051 is an error under `TreatWarningsAsErrors`). That includes calls on NSubstitute substitutes: in setups and verifications (`Received`, `DidNotReceive…`) use `Arg.Any<CancellationToken>()`, never `default` or an omitted token.
- `Shouldly` also defines a `SortDirection`, so a test file that uses `{Project}.Contracts.Core.SortDirection` adds `using SortDirection = {Project}.Contracts.Core.SortDirection;`.
- `{Project}.Logging.Extensions.LoggingServiceCollectionExtensions` has the same name as a Microsoft class; where both namespaces are imported, use a `using` alias or the full name.
- Snippets in the rules omit implicit usings; add the ones the compiler asks for (e.g. `Microsoft.EntityFrameworkCore.Infrastructure` and `Microsoft.EntityFrameworkCore.Diagnostics` in `ApiFactory`, `Xunit` in `TestSupport`).

## Coverage gate — part of `dotnet test`

- `Directory.Build.targets` (rule 02) adds coverlet.MTP arguments to every test project. Each `{Project}.X.Tests` measures **only** `{Project}.X`, and the run fails when **line coverage < 90%** (MTP exit code 14).
- Excluded from coverage: `**/Migrations/*.cs`, `**/Program.cs`, auto-properties, and members with `[ExcludeFromCodeCoverage]`, `[GeneratedCode]` (Mapperly output, regex generators) or `[CompilerGenerated]`.
- `[ExcludeFromCodeCoverage]` is allowed **only** on `{Project}DbContextFactory`. Using it anywhere else to pass the gate is a violation.
- Cobertura output goes to `coverage/<TestProject>/`. `pwsh scripts/test.ps1` runs everything and writes the merged HTML report to `coverage/report/index.html`.
- `{Project}.Architecture.Tests` sets `<CollectCoverage>false</CollectCoverage>` and doesn't reference coverlet.MTP.
- A production project with zero coverable lines makes its test project fail (it can't reach 90% of nothing). That's why Messages, ServiceDefaults and AppHost have no test project (rule 01).

## Conventions

- Test class: `{ClassUnderTest}Tests`, `public sealed`, in the folder that mirrors the class under test. Tests of the composed host (pipeline headers, correlation id, deny-by-default, the Development-only Swagger UI / OpenAPI / health endpoints) test `Program`: they live in `Test/{Project}.API.Tests/ProgramTests.cs`. No `Cross/` or other folder without a production counterpart. Each Development-host test creates and disposes its own `ApiFactory` (see `EnsureDatabase` below).
- Test method: `{Method}_{Scenario}_{ExpectedResult}`, e.g. `CreateAsync_EmailAlreadyUsed_ThrowsConflictException`. This overrides the "When…Then…" style suggested by the C# Expert agent. Exception: `{Project}.Architecture.Tests` has no method under test, so its methods are named `{Rule}_{Expectation}`, e.g. `Entities_DeriveFromBaseEntity`.
- AAA with `// Arrange`, `// Act`, `// Assert` comments. One behavior per test, no branching in tests. Use `[Theory]` + `[InlineData]` for value variations.
- Shared setup goes in private helper methods or a fixture class in `TestSupport/`, never in base test classes with logic.
- Tests are independent and run in parallel. Every database test gets its own SQLite connection.

## What each test project covers (minimum)

| Project | Must test |
|---|---|
| Services.Tests | every public service method: happy path, not found, conflict, and each filter/sort mapping into `PageRequest`; mapper output through the service; [auth] login success, wrong password, unknown email, inactive user |
| Contracts.Tests | every validator: one valid case + one failing case per rule (`TestValidate` + `ShouldHaveValidationErrorFor`); `{Project}Response.Ok/Paged`; `PagedResult.TotalPages` (0, exact, remainder); **construct every positional DTO/record** (`{Entity}Dto`, `LoginResponse`, `PaginationMeta`, …) in `{Entity}DtoTests`: record constructors are coverable lines and count only in the project that declares them, so without it Contracts falls under 90% |
| Repository.Tests | `EntityRepository` members incl. `includeDeleted`, soft vs hard delete, paging + sort both directions, unknown sort key throws; each feature repository's extra queries; **SortMap keys equal `{Entity}ListQuery.SortFields`**; `UnitOfWork.SaveChanges` |
| Infrastructure.Tests | audit fields on add/modify (with `Substitute.For<TimeProvider>()` whose `GetUtcNow()` returns a fixed time; [auth] plus a substituted `IAuditUserProvider`), `UpdatedAt == CreatedAt` on insert ([auth] `UpdatedBy == CreatedBy` too), `UpdatedAt` moves on modify while `CreatedAt` (and [auth] `CreatedBy`) stay unchanged, `DateOnly`/`TimeOnly` columns round-trip and sort (only when an entity has such a field; Users has none), audit timestamps are truncated to microseconds, the soft-delete query filter, unique filtered index allows reuse after soft delete, `DateTimeOffset` columns sort and compare correctly, `UtcDateTimeOffsetConverter` turns `+07:00` into offset 0 (test the converter directly), ids are non-empty and increase in creation order (SqlServer: compare `new SqlGuid(id)` values, which is SQL Server's `uniqueidentifier` order; PostgreSql: `Id.Version == 7`, tested on `UuidV7ValueGenerator`, with ≥ 5 ms between creations and an ordinal comparison of `Id.ToString()`, because UUID v7 is only ordered across milliseconds) |
| API.Tests | per controller endpoint through `WebApplicationFactory<Program>`: status code, envelope shape, `Location` on 201, ProblemDetails `code` + `traceId` on 400/404/409; kebab-case route; `ApiExceptionHandler` mapping incl. 500 hides details; `ProblemDetailsCustomization` (incl. camelCase keys for MVC binding errors, e.g. `?sortDirection=Sideways` gives `errors.sortDirection`); `KebabCaseParameterTransformer`; correlation and security headers; `DatabaseMigrationExtensions` (Development migrates, Production is a no-op, and a database that doesn't exist yet is created with an Information log: use a file-based SQLite path in a temp folder that doesn't exist yet, check the file exists afterwards and delete it in the test's cleanup); the OpenAPI document (it is mapped only in Development, so host `Add{Project}OpenApi()` + the controllers + the `KebabCaseParameterTransformer` convention on a `TestServer` and assert title, description and every feature's paths); Swagger UI is served anonymously in Development [auth: also with the fallback policy]; [auth] 401 without token, 403 with the wrong role, login, admin seeder (idempotent, skipped without config); [auth] unit tests for `ActiveUserValidator`, `HttpAuditUserProvider`, `AddJwtAuth` (incl. the Development random key), `BearerSecuritySchemeTransformer` and `AdminSeederExtensions`; the token helper uses `DateTimeOffset` (`.UtcDateTime` only at the framework call) |
| Logging.Tests | correlation id accept/reject/generate, the middleware sets the header, performance tracker timing and levels, `SerilogService` delegates (use a Serilog test sink: `LoggerConfiguration().WriteTo.Sink(...)` with an in-test `ILogEventSink`) |
| Configuration.Tests | `AddAppOptions` binds each section; invalid values fail validation (`IOptions<T>.Value` throws `OptionsValidationException`) |
| Validators.Tests | every helper |
| Architecture.Tests | see below |

### Required in addition (partial update, concurrency, versioning)

| Project | Must also test |
|---|---|
| Contracts.Tests | `Update{Entity}RequestValidator`: an empty request is valid; each sent field is still validated (empty string, too long, invalid email/enum fail) |
| Services.Tests | `UpdateAsync` with only one field changes only that field (every other field keeps its value); a request with every field `null` changes nothing; a unique field sent unchanged isn't re-checked, changed to a taken value → `ConflictException`; `UpdateAsync`/`DeleteAsync` with a stale token → `PreconditionFailedException` (and nothing saved), unknown id → `NotFoundException` before the token check |
| Infrastructure.Tests | `RowVersion` is set on insert, replaced on every modify and on soft delete; two contexts on the same SQLite connection: the second save of a stale entity throws `DbUpdateConcurrencyException` |
| API.Tests | `GET`/`POST`/`PUT` send `ETag` equal to `"<rowVersion>"`; `PUT` and `DELETE` without `If-Match` → 428 `PRECONDITION_REQUIRED`; stale, malformed, `*` and `W/"…"` values → 412 `PRECONDITION_FAILED`; `PUT` with only `firstName` changes only it and returns a new ETag; the old ETag is then stale; `ETags.Format/TryParse` (Format equals the dashed `rowVersion`; Parse accepts upper-case and dash-less Guids, rejects unquoted, `W/` and `*`); `ApiExceptionHandler` maps `DbUpdateConcurrencyException` to 412 |
| API.Tests [versioning] | routes are `/api/v1/{feature}`; `/api/v2/{feature}` and a path without a version return 404 `NOT_FOUND` for a signed-in caller (401 for anonymous with [auth]); `api-supported-versions` header is present; the document `/openapi/v1.json` contains the versioned paths |

## First generation: full test run with coverage report

At the end of every `scaffold-api` run, `pwsh scripts/test.ps1` runs the **complete** suite (all test projects, gate on), and the agent shows the per-assembly coverage table plus the path `coverage/report/index.html`. This is the same command later changes use; the scaffold is never reported done on a partial or per-project run.

## API test host (exact pattern, `Test/{Project}.API.Tests/TestSupport/ApiFactory.cs`)

```csharp
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    private readonly SqliteConnection _connection = new("DataSource=:memory:");

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        _connection.Open();
        builder.UseEnvironment("Testing");
        builder.UseSetting("ConnectionStrings:Default", "DataSource=:memory:");
        builder.UseSetting("Jwt:SigningKey", new string('k', 64));          // [auth]
        builder.UseSetting("RateLimiting:AuthPermitsPerMinute", "1000");    // [auth]
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<DbContextOptions<{Project}DbContext>>();
            services.RemoveAll<IDbContextOptionsConfiguration<{Project}DbContext>>();
            // The SQLite model differs from the engine's migration snapshot (DateTimeOffset converter), which EF reports as
            // PendingModelChangesWarning when a Development host migrates; tests ignore it.
            services.AddDbContext<{Project}DbContext>(options => options
                .UseSqlite(_connection)
                .ConfigureWarnings(w => w.Ignore(RelationalEventId.PendingModelChangesWarning)));
        });
    }

    /// <summary>
    /// Creates the schema; call once per factory before the first request. Not for a host in the Development environment:
    /// that host migrates itself inside <c>Main</c> (needs <c>InitialCreate</c> to exist), and EnsureCreated would then fail
    /// with "table already exists".
    /// </summary>
    public void EnsureDatabase()
    {
        using IServiceScope scope = Services.CreateScope();
        scope.ServiceProvider.GetRequiredService<{Project}DbContext>().Database.EnsureCreated();
    }

    protected override void Dispose(bool disposing)
    {
        base.Dispose(disposing);
        _connection.Dispose();
    }
}
```

[auth] `TestSupport/TokenFactory.cs`: `Task<string> CreateTokenAsync(ApiFactory factory, Role role)` inserts an active user with that role through `IUnitOfWork` (because `ActiveUserValidator` checks every token's user), then issues a JWT for it with the factory's signing key. Authorized endpoints are called with `client.DefaultRequestHeaders.Authorization = new("Bearer", token)`.

## Architecture tests (`Test/{Project}.Architecture.Tests/LayerRulesTests.cs`)

1. Every production `.csproj`'s `ProjectReference`s are allowed by the dependency table in rule 01. Parse `<root>/{Project}.<X>/{Project}.<X>.csproj` with `XDocument`; find the root by walking up from the test output to the `.slnx`. Also check that every `*.Tests` project is under `<root>/Test/` and that no `*.Tests` folder sits at the root.
2. For every loadable assembly, no type depends on a forbidden project namespace (`NetArchTest`, `HaveDependencyOnAny`).
3. Every entity in `{Project}.Domain.Entities` derives from `BaseEntity`.
4. Every non-abstract type named `*Controller` inherits `ApiControllerBase`, and every non-abstract `ControllerBase` subtype is named `*Controller`.
5. The API doesn't use minimal APIs (no dependency on `Microsoft.AspNetCore.Builder.EndpointRouteBuilderExtensions`).
6. `{Project}.API.Program` is a class with a static `Main`.
7. Services, Repository and Contracts don't depend on `Microsoft.AspNetCore.Mvc`.

Architecture.Tests references every production project except AppHost, so it can load their assemblies.
