# Rule 01 — Solution structure and layers

Binding for every generated solution. If another skill or agent says otherwise, this rule wins.

## Placeholders (used in all rules)

| Placeholder | Meaning | Example |
|---|---|---|
| `{Project}` | PascalCase project name: namespace root and project prefix | `OrderHub` |
| `{project}` | kebab-case of `{Project}` | `order-hub` |
| `{db}` | database name: `{Project}` lower-cased, no hyphens (PostgreSql and its container); SqlServer uses `{Project}` as is | `orderhub` |
| `{Entity}` / `{entity}` | Singular entity, PascalCase / camelCase | `User` / `user` |
| `{Feature}` / `{feature}` | Plural entity, PascalCase / kebab-case | `Users` / `users` |
| `{Engine}` | `SqlServer` or `PostgreSql` (from `.scaffold.json`) | `SqlServer` |
| `{ApiRoutePrefix}` | controller route prefix: `api`, or `api/v{version:apiVersion}` [versioning] | `api/v{version:apiVersion}` |
| `{ApiHttpsPort}`, `{ApiHttpPort}`, `{AppHost…Port}`, … | local ports picked per machine in preflight (rule 07, "Ports"), from `.scaffold.json` `ports` | `7123` |

Optional parts depend on `.scaffold.json`: **[auth]** = `"auth": true`, **[aspire]** = `"aspire": true`, **[docker]** = `"databaseHosting": "Docker"` (requires [aspire]), **[versioning]** = `"apiVersioning": true` (URL-segment versions, rule 03). Anything not marked is always generated.

## Root layout (exact)

The root is the output folder the user chose. Each production project is a plain folder at the root, next to the `.slnx`. **Every test project lives under `Test/`** (`Test/{Project}.<X>.Tests/`), so the root lists only production projects. Don't use a `src/` folder or any other grouping folder.

```
<root>/
├── {project}-api.slnx
├── .scaffold.json            # scaffold choices, read by add-feature (see scaffold-api skill)
├── CLAUDE.md                 # guidance for future work in this repo
├── README.md
├── .claude/                  # rules, skills, agents copied from the scaffolder
├── .artifacts/               # implementation plans, one folder per feature (rule 10); committed. Created with a `.gitkeep`
├── .editorconfig  .gitignore  .gitattributes  global.json  nuget.config  dotnet-tools.json
├── Directory.Build.props  Directory.Build.targets  Directory.Packages.props
├── scripts/test.ps1  scripts/normalize-line-endings.ps1
├── .dockerignore                     [docker]
├── deploy/Dockerfile  deploy/docker-compose.yaml  deploy/.env.example   [docker] hand-written production files (rule 07); `deploy/.env` is git-ignored
├── {Project}.AppHost/                [aspire]
├── {Project}.ServiceDefaults/
├── {Project}.API/
├── {Project}.Logging/
├── {Project}.Services/
├── {Project}.Contracts/
├── {Project}.Infrastructure/
├── {Project}.Repository/
├── {Project}.Domain/
├── {Project}.Configuration/
├── {Project}.Messages/
├── {Project}.Validators/
└── Test/
    └── {Project}.<X>.Tests/          # see "Test projects"
```

## Solution folders (`.slnx`) — exact names and order

```xml
<Solution>
  <Folder Name="/1. API/">            AppHost [aspire], ServiceDefaults, API
  <Folder Name="/2. Business/">       Logging, Services
  <Folder Name="/3. Data/">           Contracts
  <Folder Name="/4. Infrastructure/"> Infrastructure, Repository
  <Folder Name="/5. Domain/">         Domain
  <Folder Name="/6. Shared/">         Configuration, Messages, Validators
  <Folder Name="/7. Tests/">          every *.Tests project
</Solution>
```

Create the solution with `dotnet new sln --format slnx -n {project}-api`. Add each project as soon as it's created with `dotnet sln {project}-api.slnx add <csproj> --solution-folder "<folder name without slashes>" --include-references false`. Without `--include-references false`, the .NET 10 SDK also adds every referenced project to the same solution folder.

### README solution tree (exact)

Every generated `README.md` has a `## 🗂️ Solution structure` section that opens with this tree, in a plain fenced code block (no language), followed by the dependency table below. Replace the placeholders. Without [aspire], drop the AppHost line, so ServiceDefaults takes `├──` and API stays `└──`. Pad the project names with spaces so every description starts in the same column, two spaces after the longest name (`{Project}.ServiceDefaults`). Folder names, their order and the descriptions are fixed; only the slnx file name and the project prefix change.

```
{project}-api.slnx
├── 1. API
│   ├── {Project}.AppHost          Aspire orchestration (startup project)
│   ├── {Project}.ServiceDefaults  OpenTelemetry, health checks, resilience, service discovery
│   └── {Project}.API              Controllers, HTTP pipeline, auth, OpenAPI, composition root
├── 2. Business
│   ├── {Project}.Logging          Serilog behind ILoggingService, correlation id
│   └── {Project}.Services         Business logic, Mapperly mappers
├── 3. Data
│   └── {Project}.Contracts        Request/response records, FluentValidation validators
├── 4. Infrastructure
│   ├── {Project}.Infrastructure   DbContext, entity configurations, migrations
│   └── {Project}.Repository       Repositories, Unit of Work
├── 5. Domain
│   └── {Project}.Domain           Entities, enums, field limits
├── 6. Shared
│   ├── {Project}.Configuration    Options classes
│   ├── {Project}.Messages         Error codes and messages
│   └── {Project}.Validators       Shared normalizers
└── 7. Tests                       Test/{Project}.<X>.Tests (one per production project with logic) + Architecture.Tests
```

Without [auth], the API description reads `Controllers, HTTP pipeline, OpenAPI, composition root`. A change that adds, removes or renames a project (rare; rule 10 plan required) updates this tree in the same change.

## Projects, responsibilities, internal folders

| Project | SDK | Responsibility | Folders and files (exact) |
|---|---|---|---|
| AppHost [aspire] | `Aspire.AppHost.Sdk/13.6.5` | Local orchestration. Startup project | `Program.cs`, `Properties/launchSettings.json`, `appsettings.json` (see rule 07) |
| ServiceDefaults | `Microsoft.NET.Sdk` | OpenTelemetry, health checks, resilience, service discovery | `Extensions.cs` (from the template, see rule 07) |
| API | `Microsoft.NET.Sdk.Web` | Controllers, HTTP pipeline, composition root | `Program.cs`, `Controllers/`, `Errors/`, `Validation/`, `Routing/`, `Startup/`, `OpenApi/`, `Auth/` [auth], `Seed/` [auth], `Versioning/` [versioning], `Properties/launchSettings.json`, `appsettings.json`, `appsettings.Development.json` |
| Logging | `Microsoft.NET.Sdk` + `FrameworkReference Microsoft.AspNetCore.App` | Serilog behind `ILoggingService`, correlation id | `Interfaces/`, `Services/`, `Middleware/`, `Extensions/` |
| Services | `Microsoft.NET.Sdk` | Business logic, Mapperly mappers | `Exceptions/`, `Mapping/` (`BaseEntityMapper.cs`), `Auth/` [auth], `{Feature}/`, `ServicesServiceCollectionExtensions.cs` |
| Contracts | `Microsoft.NET.Sdk` | Request/response records, FluentValidation validators | `Core/`, `Auth/` [auth], `{Feature}/`, `Validators/`, `Validators/Core/` |
| Infrastructure | `Microsoft.NET.Sdk` | DbContext, entity configurations, converters, id generator, migrations | `Database/`, `Database/Configuration/`, `Database/Converters/`, `Database/Migrations/` |
| Repository | `Microsoft.NET.Sdk` | Repositories, Unit of Work, DbContext registration | `Core/`, `Repositories/`, `EntityRepository.cs`, `EntityRepository.Utilities.cs`, `UnitOfWork.cs`, `RepositoryServiceCollectionExtensions.cs` |
| Domain | `Microsoft.NET.Sdk` | Entities, enums, field limits. No packages | `Core/`, `Entities/`, `Enums/`, `Constraints/` |
| Configuration | `Microsoft.NET.Sdk` | Options classes, binding and validation | `Options/`, `ConfigurationServiceCollectionExtensions.cs` |
| Messages | `Microsoft.NET.Sdk` | String constants only: error codes and messages | `ErrorCodes.cs`, `ErrorMessages.cs`, `ValidationMessages.cs`, `ResponseMessages.cs` |
| Validators | `Microsoft.NET.Sdk` | Shared normalizers and helpers with no framework dependency | `EmailNormalizer.cs` |

The exact file list for every feature is in the `add-feature` skill. The base files are listed in rules 03–07.

## Dependency rules (enforced by `{Project}.Architecture.Tests`)

| Project | May reference (ProjectReference) |
|---|---|
| AppHost | API |
| ServiceDefaults | nothing |
| API | every project except AppHost |
| Logging | nothing |
| Services | Messages, Repository, Validators, Contracts, Domain, Infrastructure, Logging, Configuration |
| Contracts | Domain, Messages |
| Validators | Domain, Contracts, Messages |
| Infrastructure | Configuration, Contracts, Domain |
| Repository | Domain, Infrastructure, Logging |
| Domain | nothing |
| Configuration | nothing |
| Messages | nothing |

- Dependencies point inward. Domain depends on nothing.
- Code uses only namespaces of projects it may reference. Transitive access doesn't count as permission.
- Don't add a ProjectReference that the table doesn't allow. If a feature seems to need one, move the code to the right layer instead.

## Test projects

| Test project | Covers | Notes |
|---|---|---|
| `{Project}.API.Tests` | API | WebApplicationFactory + SQLite in-memory (rule 06) |
| `{Project}.Services.Tests` | Services | NSubstitute for `IUnitOfWork`, repositories and loggers |
| `{Project}.Contracts.Tests` | Contracts | validators and response helpers |
| `{Project}.Infrastructure.Tests` | Infrastructure | DbContext against SQLite in-memory |
| `{Project}.Repository.Tests` | Repository | repositories and UnitOfWork against SQLite in-memory. Also references Contracts, so a test can compare each repository's sort map with `{Entity}ListQuery.SortFields` (rule 06); test projects aren't bound by the dependency table |
| `{Project}.Logging.Tests` | Logging | |
| `{Project}.Configuration.Tests` | Configuration | |
| `{Project}.Validators.Tests` | Validators | |
| `{Project}.Architecture.Tests` | — | NetArchTest layer rules. No coverage gate |

- AppHost, ServiceDefaults and Messages have **no** test project; they have no logic to test.
- Domain gets `{Project}.Domain.Tests` only once an entity has a method with logic (auto-properties alone don't count). A project with no coverable lines would fail the coverage gate. Because the gate measures the whole Domain assembly, Domain.Tests also constructs every entity once to cover constructor initializers.
- Location: `Test/{Project}.<X>.Tests/{Project}.<X>.Tests.csproj`. Project references from a test project go up two levels: `<ProjectReference Include="../../{Project}.<X>/{Project}.<X>.csproj" />`.
- Test folders mirror the production project's folders.

## Naming

- Project: `{Project}.{Purpose}`. Root namespace = project name. Namespace = folder path.
- Controller `{Feature}Controller`, service `I{Entity}Service`/`{Entity}Service`, repository `I{Entity}Repository`/`{Entity}Repository`, mapper `{Entity}Mapper`, configuration `{Entity}Configuration`, validator `{RequestType}Validator`, test class `{ClassUnderTest}Tests`.
- Explicit `Program` class with `Main` in API and AppHost. No top-level statements.
