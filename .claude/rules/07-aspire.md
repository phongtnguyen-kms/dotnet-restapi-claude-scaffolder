# Rule 07 — Aspire (AppHost and ServiceDefaults), database hosting, ports

- **Database hosting is the user's choice** (`.scaffold.json` `"databaseHosting"`), asked during the interview, never assumed:
  - `"Local"` (default, and the only option without Aspire): the developer's own installed server. Its connection string lives in the API's user-secrets (rule 05). Nothing needs a container runtime.
  - `"Docker"` **[docker]** (only with `"aspire": true`): the AppHost starts the database as an Aspire container resource and passes the connection string to the API. Needs Docker Desktop (or another Docker-compatible runtime) running whenever the AppHost runs.
- In both modes: no hand-written Dockerfile or docker-compose file, and tests never use containers (no Testcontainers; tests use SQLite, rule 06). Aspire is the only thing that may start a container.
- **Docker compose [docker]**: with Docker hosting, the AppHost also declares a Docker Compose environment, and `aspire publish` **generates** `docker-compose.yaml` (database container with its volume + the API as a container image built by the .NET SDK, so there is still no Dockerfile) into `deploy/compose/`. The file is generated output: never edit it by hand; change the AppHost and publish again. Local hosting has no compose file.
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
    <!-- [docker] the compose environment API is marked experimental; use the exact ID the compiler reports (ASPIRECOMPUTE001 expected) and list it in rule 02. -->
    <NoWarn>$(NoWarn);ASPIRECOMPUTE001</NoWarn>                    <!-- [docker] -->

  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../{Project}.API/{Project}.API.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" />
    <PackageReference Include="Aspire.Hosting.SqlServer" />      <!-- [docker] SqlServer; PostgreSql: Aspire.Hosting.PostgreSQL -->
    <PackageReference Include="Aspire.Hosting.Docker" />         <!-- [docker] -->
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

        // Only used by `aspire publish` (writes deploy/compose); `dotnet run` starts the resources below as before.
        builder.AddDockerComposeEnvironment("compose");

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

| Placeholder | `.scaffold.json` key | Default | Used in |
|---|---|---|---|
| `{ApiHttpsPort}` | `apiHttps` | 7080 | API launchSettings (rule 03) |
| `{ApiHttpPort}` | `apiHttp` | 5080 | API launchSettings |
| `{AppHostHttpsPort}` | `appHostHttps` | 17080 | AppHost launchSettings [aspire] |
| `{AppHostHttpPort}` | `appHostHttp` | 15080 | AppHost launchSettings [aspire] |
| `{OtlpHttpsPort}` | `otlpHttps` | 21080 | AppHost launchSettings [aspire] |
| `{OtlpHttpPort}` | `otlpHttp` | 19080 | AppHost launchSettings [aspire] |
| `{ResourceServiceHttpsPort}` | `resourceServiceHttps` | 22080 | AppHost launchSettings [aspire] |
| `{ResourceServiceHttpPort}` | `resourceServiceHttp` | 20080 | AppHost launchSettings [aspire] |

Selection (deterministic for a given machine state): for offset `n = 0, 1, 2, … 99`, try every needed port at `default + n`. The first `n` where **all** of them can be bound on loopback wins, so the ports keep their pattern (e.g. 7081/5081/17081…). A port is free when this succeeds (PowerShell 7, any OS; it also catches Windows reserved port ranges):

```powershell
try { $l = [System.Net.Sockets.TcpListener]::new([System.Net.IPAddress]::Loopback, $port); $l.Start(); $l.Stop(); $true } catch { $false }
```

Selection reserves nothing, so two scaffolds started at the same time pick the same ports. Scaffold one solution at a time. If no offset up to 99 works, ask the user for a base port. The [docker] database container uses Aspire's own dynamic host port and needs no entry.

## Generating the compose file [docker]

From the root, with the Aspire CLI installed (`aspire --version`): `aspire publish -o deploy/compose`. It writes `docker-compose.yaml` and a `.env` template whose parameters (e.g. the database password) are left empty. `.env*` is git-ignored (rule 02), so passwords never get committed; commit `docker-compose.yaml`. Run it with `docker compose --env-file deploy/compose/.env -f deploy/compose/docker-compose.yaml up -d` after filling `.env`. The scaffolder runs the publish at the end of generation when the CLI is present; otherwise it says so and the README documents the command. Aspire's compose publishing is deployment-by-file only (no `aspire deploy` is assumed). Verify the package API on every Aspire version bump (rule 02).

## Running

- Through the AppHost the API listens on a dynamic port; the port in the API's launchSettings is a proxy that Aspire opens in front of it, and the AppHost doesn't print the API's URL. Find it in the dashboard (resource `api`), or call the proxied launchSettings port. The `http` AppHost profile needs `ASPIRE_ALLOW_UNSECURED_TRANSPORT=true` (set in its launchSettings above); without it the AppHost aborts at start.
- With Aspire: `dotnet run --project {Project}.AppHost` opens the dashboard; the API is the `api` resource ([docker]: and the database is `sql`/`postgres`, so Docker must be running).
- Without Aspire, or the API on its own: `dotnet run --project {Project}.API --launch-profile https`, then Swagger UI at `https://localhost:{ApiHttpsPort}/swagger`.
- Adding another project later: reference it from the AppHost and add a `builder.AddProject<Projects.X>("name")` line. Add `.WithReference(api)` if it calls the API.
