# Rule 07 — Aspire (AppHost and ServiceDefaults), database hosting, ports

- **Database hosting is the user's choice** (`.scaffold.json` `"databaseHosting"`), asked during the interview, never assumed:
  - `"Local"` (default, and the only option without Aspire): the developer's own installed server. Its connection string lives in the API's user-secrets (rule 05). Nothing needs a container runtime.
  - `"Docker"` **[docker]** (only with `"aspire": true`): the AppHost starts the database as an Aspire container resource and passes the connection string to the API. Needs Docker Desktop (or another Docker-compatible runtime) running whenever the AppHost runs.
- In both modes tests never use containers (no Testcontainers; tests use SQLite, rule 06). In development only Aspire starts containers.
- **Production deployment files [docker]**: with Docker hosting the solution also ships hand-written, committed `deploy/Dockerfile`, `deploy/docker-compose.yaml`, `deploy/.env.example` and a root `.dockerignore` (see "Production Docker files" below). They are independent of the AppHost: Aspire is for local development, the compose file is for deployment. No `Aspire.Hosting.Docker`, no `AddDockerComposeEnvironment`, no `aspire publish`. Local hosting has none of these files.
- **ServiceDefaults is always generated**, with or without Aspire, because the API calls `AddServiceDefaults()`/`MapDefaultEndpoints()` for OpenTelemetry and health checks.
- **AppHost only when `"aspire": true`.** When it exists, it's the startup project, and other projects (UIs, workers) can later be added to the same dashboard with `builder.AddProject<…>()`.

## ServiceDefaults — from the pinned template

Generate it with the official template, installed into a throwaway hive so the user's machine is left untouched:

```bash
dotnet new install Aspire.ProjectTemplates::13.6.5 --debug:custom-hive "<scratch>/aspire-hive"
dotnet new aspire-servicedefaults -n {Project}.ServiceDefaults -o {Project}.ServiceDefaults --no-restore --debug:custom-hive "<scratch>/aspire-hive"
```

Delete `{Project}.ServiceDefaults/obj` afterwards (the template run leaves restore output there). Then make exactly these edits:

1. In `{Project}.ServiceDefaults.csproj`, remove every `Version="…"` attribute (CPM supplies the versions, rule 02). Remove `TargetFramework`, `ImplicitUsings` and `Nullable`; they come from `Directory.Build.props`. Keep `IsAspireSharedProject` and the `FrameworkReference`.
2. [auth] only: in `Extensions.cs`, `MapDefaultEndpoints`, append `.AllowAnonymous()` to both `app.MapHealthChecks(...)` calls. Auth makes every endpoint require authentication by default, and health checks must stay reachable for the AppHost.
3. In `Extensions.cs`, delete the line `using Microsoft.Extensions.ServiceDiscovery;`. The template never uses it (`AddServiceDiscovery` lives in `Microsoft.Extensions.DependencyInjection`), and the code-style build (rule 02) fails on it with IDE0005. Verified on Aspire.ProjectTemplates 13.6.5; on a template bump, run the code-style build and remove only what IDE0005 reports.
4. Leave everything else as generated, including the `Microsoft.Extensions.Hosting` namespace and the template comments. It's vendor code.

## AppHost — written by hand (exact)

`{Project}.AppHost/{Project}.AppHost.csproj`:

```xml
<Project Sdk="Aspire.AppHost.Sdk/13.6.5">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <UserSecretsId>{project}-apphost</UserSecretsId>
    <!-- Runs with the NuGet dashboard instead of the Aspire CLI bundle, so `dotnet run` works without the Aspire CLI. -->
    <NoWarn>$(NoWarn);ASPIRE010</NoWarn>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../{Project}.API/{Project}.API.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" />
    <PackageReference Include="Aspire.Hosting.SqlServer" />      <!-- [docker] SqlServer; PostgreSql: Aspire.Hosting.PostgreSQL -->
  </ItemGroup>
</Project>
```

`{Project}.AppHost/Program.cs`, **Local** hosting:

```csharp
namespace {Project}.AppHost;

/// <summary>
/// Local orchestration: starts the API with the Aspire dashboard. The database is the developer's own server; its
/// connection string is read by the API from its user-secrets, so nothing here needs Docker.
/// </summary>
public static class Program
{
    public static void Main(string[] args)
    {
        IDistributedApplicationBuilder builder = DistributedApplication.CreateBuilder(args);

        builder.AddProject<Projects.{Project_}_API>("api")
            .WithHttpHealthCheck("/health");

        builder.Build().Run();
    }
}
```

`{Project}.AppHost/Program.cs`, **[docker]** hosting:

```csharp
namespace {Project}.AppHost;

/// <summary>
/// Local orchestration: starts a {Engine} container and the API with the Aspire dashboard. The container keeps its data
/// in a named volume and survives AppHost restarts. Needs a running Docker runtime.
/// </summary>
public static class Program
{
    // The API reads ConnectionStrings:Default; WithReference passes it as ConnectionStrings__Default, which beats user-secrets.
    private const string ApiConnectionName = "Default";

    public static void Main(string[] args)
    {
        IDistributedApplicationBuilder builder = DistributedApplication.CreateBuilder(args);

        IResourceBuilder<SqlServerDatabaseResource> database = builder.AddSqlServer("sql")   // PostgreSql: builder.AddPostgres("postgres"), IResourceBuilder<PostgresDatabaseResource>
            .WithDataVolume()
            .WithLifetime(ContainerLifetime.Persistent)
            .AddDatabase("db", "{Project}");                           // PostgreSql: "{db}"

        builder.AddProject<Projects.{Project_}_API>("api")
            .WithReference(database, ApiConnectionName)
            .WaitFor(database)
            .WithHttpHealthCheck("/health");

        builder.Build().Run();
    }
}
```

The container's password is generated by Aspire and kept in the AppHost's user-secrets (`{project}-apphost`); the scaffolder never sets it. With [docker], `dotnet run --project {Project}.API` on its own has no database until the user sets `ConnectionStrings:Default` in the API's user-secrets (the README says so).

Add `using Aspire.Hosting.ApplicationModel;` when the compiler can't find `IResourceBuilder<…>` or the resource types (snippets omit usings, rule 06).

`Projects.{Project_}_API` is the generated type name: dots in the project name become underscores (`OrderHub.API` → `Projects.OrderHub_API`).

`{Project}.AppHost/appsettings.json`:

```json
{
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning", "Aspire.Hosting.Dcp": "Warning" } }
}
```

`{Project}.AppHost/Properties/launchSettings.json`. The port placeholders come from the preflight port check (below) and are stored in `.scaffold.json` `"ports"`:

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "https://localhost:{AppHostHttpsPort};http://localhost:{AppHostHttpPort}",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "DOTNET_ENVIRONMENT": "Development",
        "ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL": "https://localhost:{OtlpHttpsPort}",
        "ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL": "https://localhost:{ResourceServiceHttpsPort}"
      }
    },
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:{AppHostHttpPort}",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "DOTNET_ENVIRONMENT": "Development",
        "ASPIRE_ALLOW_UNSECURED_TRANSPORT": "true",
        "ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL": "http://localhost:{OtlpHttpPort}",
        "ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL": "http://localhost:{ResourceServiceHttpPort}"
      }
    }
  }
}
```

## Ports — chosen per machine, then fixed in the solution

Every local port the solution listens on is picked during preflight so it's free on the user's machine, then written into the launchSettings files and `.scaffold.json`. Later runs read them from there; nothing picks ports at run time.

| Placeholder | `.scaffold.json` key | Range start | Used in |
|---|---|---|---|
| `{ApiHttpsPort}` | `apiHttps` | 7000 | API launchSettings (rule 03) |
| `{ApiHttpPort}` | `apiHttp` | 5000 | API launchSettings |
| `{AppHostHttpsPort}` | `appHostHttps` | 17000 | AppHost launchSettings [aspire] |
| `{AppHostHttpPort}` | `appHostHttp` | 15000 | AppHost launchSettings [aspire] |
| `{OtlpHttpsPort}` | `otlpHttps` | 21000 | AppHost launchSettings [aspire] |
| `{OtlpHttpPort}` | `otlpHttp` | 19000 | AppHost launchSettings [aspire] |
| `{ResourceServiceHttpsPort}` | `resourceServiceHttps` | 22000 | AppHost launchSettings [aspire] |
| `{ResourceServiceHttpPort}` | `resourceServiceHttp` | 20000 | AppHost launchSettings [aspire] |

Selection (random, like the VS/CLI templates, so two solutions on one machine don't share ports): for every needed port draw a random number from its range (`Range start` column, `start` to `start + 299`: API http 5000–5299, API https 7000–7299, AppHost http 15000–15299, https 17000–17299, resource service http 20000–20299 / https 22000–22299, OTLP http 19000–19299 / https 21000–21299). Draw with `Get-Random -Minimum <low> -Maximum <low+300>`; ports within one solution must be distinct. Keep a draw only when it can be bound on loopback; redraw that port otherwise (up to 100 tries per port, then ask the user for a base port). A port is free when this succeeds (PowerShell 7, any OS; it also catches Windows reserved port ranges):

```powershell
try { $l = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, $port); $l.Start(); $l.Stop(); $true } catch { $false }
```

Selection reserves nothing, so a collision with another solution is possible but unlikely (1 in 300 per port); the user changes the launchSettings ports and `.scaffold.json` `ports` by hand if it happens. The [docker] database container uses Aspire's own dynamic host port and needs no entry.

## Production Docker files [docker]

Hand-written, committed, LF (rule 02). They don't depend on Aspire or the AppHost and are never regenerated; edit them like any source file (rule 10 applies). The build context is the **solution root**, because `Directory.*` and CPM files live there.

`.dockerignore` (root):

```
**/bin/
**/obj/
.git/
.vs/
.claude/
.artifacts/
coverage/
Test/
deploy/.env
**/appsettings.*.local.json
```

`deploy/Dockerfile` (`dotnet-ef` comes from `dotnet-tools.json`, so the bundle uses the pinned EF version; `{Project}`, `{project}` replaced; verify the bundle flags with a throwaway scaffold on every SDK/EF bump, rule 02):

```dockerfile
# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish {Project}.API/{Project}.API.csproj -c Release -o /out/api /p:UseAppHost=false
RUN dotnet tool restore  && dotnet tool run dotnet-ef migrations bundle --project {Project}.Infrastructure --startup-project {Project}.Infrastructure       --self-contained --force -o /out/efbundle

# One-shot job: applies every migration, then exits. Never part of the running API.
FROM mcr.microsoft.com/dotnet/runtime-deps:10.0 AS migrate
WORKDIR /app
COPY --from=build /out/efbundle .
USER $APP_UID
ENTRYPOINT ["/bin/sh", "-c", "./efbundle --connection \"$ConnectionStrings__Default\""]

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=build /out/api .
USER $APP_UID
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
ENTRYPOINT ["dotnet", "{Project}.API.dll"]
```

`deploy/docker-compose.yaml` (SqlServer shown; PostgreSql differences in the table below). Three services: `db`, `migrate` (runs once after `db` is healthy), `api` (starts after `migrate` succeeded):

```yaml
name: {project}
services:
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in deploy/.env}
    volumes:
      - db-data:/var/opt/mssql
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P \"$$MSSQL_SA_PASSWORD\" -Q 'SELECT 1' || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s
    restart: unless-stopped

  migrate:
    build: { context: .., dockerfile: deploy/Dockerfile, target: migrate }
    environment:
      ConnectionStrings__Default: Server=db;Database={Project};User Id=sa;Password=${DB_PASSWORD};TrustServerCertificate=True
    depends_on:
      db: { condition: service_healthy }
    restart: "no"

  api:
    build: { context: .., dockerfile: deploy/Dockerfile, target: final }
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__Default: Server=db;Database={Project};User Id=sa;Password=${DB_PASSWORD};TrustServerCertificate=True
      Jwt__SigningKey: ${JWT_SIGNING_KEY:?Set JWT_SIGNING_KEY in deploy/.env}      # [auth]
      SeedAdmin__Email: ${SEED_ADMIN_EMAIL:-}                                       # [auth]
      SeedAdmin__Password: ${SEED_ADMIN_PASSWORD:-}                                 # [auth]
      Cors__AllowedOrigins__0: ${CORS_ORIGIN:-}
    ports:
      - "${API_PORT:-8080}:8080"
    depends_on:
      migrate: { condition: service_completed_successfully }
    restart: unless-stopped

volumes:
  db-data:
```

| | SqlServer | PostgreSql |
|---|---|---|
| `db` image / data path | `mcr.microsoft.com/mssql/server:2022-latest`, `/var/opt/mssql` | `postgres:17`, `/var/lib/postgresql/data` |
| `db` environment | as above | `POSTGRES_DB: {db}`, `POSTGRES_USER: {db}`, `POSTGRES_PASSWORD: ${DB_PASSWORD:?…}` |
| `db` healthcheck | `sqlcmd` as above | `["CMD-SHELL", "pg_isready -U {db} -d {db}"]` |
| connection string | `Server=db;Database={Project};User Id=sa;Password=${DB_PASSWORD};TrustServerCertificate=True` | `Host=db;Database={db};Username={db};Password=${DB_PASSWORD}` |

`deploy/.env.example` (committed; every value empty or a placeholder, **never a real secret**; `.gitignore` keeps `.env*` ignored except this file, rule 02):

```
DB_PASSWORD=
JWT_SIGNING_KEY=
SEED_ADMIN_EMAIL=
SEED_ADMIN_PASSWORD=
CORS_ORIGIN=
API_PORT=8080
```

Without [auth], drop the `JWT_*` and `SEED_*` lines everywhere. Usage: copy to `deploy/.env`, fill it, then `docker compose --env-file deploy/.env -f deploy/docker-compose.yaml up -d --build`. TLS is terminated by a reverse proxy in front of the API (the container listens on plain HTTP 8080); `UseHttpsRedirection` stays and is then a no-op. The `db` port is deliberately not published. The scaffolder's verification runs `docker compose -f deploy/docker-compose.yaml config` (with a dummy `DB_PASSWORD`/`JWT_SIGNING_KEY`) when Docker is available, and `docker build -f deploy/Dockerfile --target final .` when the user agrees; otherwise it says so in the report.

## Running

- Through the AppHost the API listens on a dynamic port; the port in the API's launchSettings is a proxy that Aspire opens in front of it, and the AppHost doesn't print the API's URL. Find it in the dashboard (resource `api`), or call the proxied launchSettings port. The `http` AppHost profile needs `ASPIRE_ALLOW_UNSECURED_TRANSPORT=true` (set in its launchSettings above); without it the AppHost aborts at start.
- With Aspire: `dotnet run --project {Project}.AppHost` opens the dashboard; the API is the `api` resource ([docker]: and the database is `sql`/`postgres`, so Docker must be running).
- Without Aspire, or the API on its own: `dotnet run --project {Project}.API --launch-profile https`, then Swagger UI at `https://localhost:{ApiHttpsPort}/swagger`.
- Adding another project later: reference it from the AppHost and add a `builder.AddProject<Projects.X>("name")` line. Add `.WithReference(api)` if it calls the API.
