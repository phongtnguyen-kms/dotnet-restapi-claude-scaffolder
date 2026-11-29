# Rule 05 — Logging (Serilog), configuration, user secrets

## Logging project

Serilog sits behind three interfaces. Services, repositories and the Unit of Work log only through `ILoggingService`. Only the API exception handler (a singleton) and `Program`/startup code use `ILogger<T>`.

### Interfaces (`Logging/Interfaces/`, exact)

```csharp
/// <summary>Application logging with the request's correlation id attached to every entry.</summary>
public interface ILoggingService
{
    void LogInformation(string messageTemplate, params object[] args);

    void LogWarning(string messageTemplate, params object[] args);

    void LogError(string messageTemplate, params object[] args);

    void LogError(Exception exception, string messageTemplate, params object[] args);

    void LogDebug(string messageTemplate, params object[] args);

    /// <summary>Adds a property to every entry written until the returned scope is disposed.</summary>
    IDisposable BeginScope(string name, object value);
}

/// <summary>Holds the correlation id of the current request (scoped).</summary>
public interface ICorrelationService
{
    string CorrelationId { get; }

    void SetCorrelationId(string correlationId);
}

/// <summary>Times an operation; dispose the returned tracker to log how long it took.</summary>
public interface IPerformanceLogger
{
    IDisposable TrackOperation(string operationName, string context = "");

    IDisposable TrackDatabaseOperation(string operationName, string context = "");
}
```

### Implementations (`Logging/Services/`)

- `SerilogService : ILoggingService`. Its constructor takes `(ICorrelationService correlation, Serilog.ILogger logger)` and keeps `logger.ForContext("CorrelationId", correlation.CorrelationId)`. Each method delegates to the matching Serilog method. `BeginScope` returns `Serilog.Context.LogContext.PushProperty(name, value)`. `Add{Project}Logging` registers `services.TryAddSingleton<Serilog.ILogger>(_ => Log.Logger)`, so tests can pass their own logger.
- `CorrelationService : ICorrelationService` holds a string, which starts as a new `Guid.NewGuid().ToString("N")`.
- `PerformanceLogger : IPerformanceLogger` returns a private sealed tracker that times with `Stopwatch` and, on dispose, logs `"{OperationName} ({Context}) took {ElapsedMs}ms"` at Information. Database operations log at Debug, or at Warning when they take over 500 ms (`const int SlowDatabaseOperationMs = 500`).

### `Logging/Middleware/CorrelationIdMiddleware.cs`

- Header `X-Correlation-ID`. Takes the incoming value if it's present, 1–64 characters and only `[A-Za-z0-9-_]`; otherwise generates one.
- Sets `ICorrelationService`, adds the response header, and pushes `CorrelationId` onto `LogContext` for the rest of the request.

### `Logging/Extensions/LoggingServiceCollectionExtensions.cs`

```csharp
public static class LoggingServiceCollectionExtensions
{
    private const string ConsoleTemplate = "[{Timestamp:HH:mm:ss} {Level:u3}] [{CorrelationId}] {Message:lj}{NewLine}{Exception}";

    /// <summary>Registers ILoggingService, ICorrelationService and IPerformanceLogger (all scoped).</summary>
    public static IServiceCollection Add{Project}Logging(this IServiceCollection services)
    {
        ArgumentNullException.ThrowIfNull(services);

        services.TryAddSingleton<Serilog.ILogger>(_ => Log.Logger);
        services.AddScoped<ICorrelationService, CorrelationService>();
        services.AddScoped<ILoggingService, SerilogService>();
        services.AddScoped<IPerformanceLogger, PerformanceLogger>();
        return services;
    }

    /// <summary>Serilog from the "Serilog" configuration section, console sink; writes to other providers so OpenTelemetry export keeps working.</summary>
    public static IHostBuilder Add{Project}Serilog(this IHostBuilder builder)
        => builder.UseSerilog(
            (context, configuration) => configuration
                .ReadFrom.Configuration(context.Configuration)
                .Enrich.FromLogContext()
                .WriteTo.Console(outputTemplate: ConsoleTemplate),
            writeToProviders: true);

    public static IApplicationBuilder UseCorrelationId(this IApplicationBuilder app) => app.UseMiddleware<CorrelationIdMiddleware>();
}
```

`Program` calls `builder.Logging.ClearProviders()` before `AddServiceDefaults()` (rule 03); otherwise Development prints every entry twice (Serilog console plus the default console provider). OpenTelemetry logging stays registered because ServiceDefaults adds it afterwards.

### What to log

- Information: business events (`"User {UserId} created"`), SaveChanges counts, and timings.
- Warning: expected failures that matter (repeated failed logins, a skipped seed).
- Error: only unexpected exceptions, logged once by the API exception handler.
- Use structured templates with PascalCase named holes. Never use string interpolation in templates.
- **Never log** passwords, password hashes, tokens, signing keys, connection strings or whole request bodies. Emails may be logged only in auth warnings.

## Configuration project

### Options classes (`Configuration/Options/`)

Every options class is `public sealed`, has `public const string SectionName`, settable properties and DataAnnotations. The class, `SectionName` (`/// <summary>Configuration section name.</summary>`) and every property carry an XML `<summary>` (rule 09):

| Class | Section | Properties (validation) | When |
|---|---|---|---|
| `CorsOptions` | `Cors` | `string[] AllowedOrigins { get; set; } = [];` | always |
| `JwtOptions` | `Jwt` | `[Required] Issuer`, `[Required] Audience`, `[Required, MinLength(32)] SigningKey`, `[Range(5, 1440)] int ExpiryMinutes = 60` | [auth] |
| `SeedAdminOptions` | `SeedAdmin` | `Email`, `Password`, `FirstName = "System"`, `LastName = "Administrator"` (all optional: seeding is skipped when Email or Password is empty) | [auth] |
| `RateLimitingOptions` | `RateLimiting` | `[Range(1, 10000)] int AuthPermitsPerMinute = 10` | [auth] |

### `Configuration/ConfigurationServiceCollectionExtensions.cs`

```csharp
public static class ConfigurationServiceCollectionExtensions
{
    /// <summary>Name of the connection string read from user-secrets or ConnectionStrings__Default.</summary>
    public const string DefaultConnectionName = "Default";

    /// <summary>Binds every options class, validates DataAnnotations and fails at startup on invalid values.</summary>
    public static IServiceCollection AddAppOptions(this IServiceCollection services, IConfiguration configuration)
    {
        ArgumentNullException.ThrowIfNull(services);
        ArgumentNullException.ThrowIfNull(configuration);

        services.AddOptions<CorsOptions>().Bind(configuration.GetSection(CorsOptions.SectionName)).ValidateDataAnnotations().ValidateOnStart();
        // [auth] the same for JwtOptions, SeedAdminOptions, RateLimitingOptions
        return services;
    }
}
```

[auth] In Development only, when `Jwt:SigningKey` is empty, `AddJwtAuth` post-configures a random 32-byte key per start (rule 08). Then the API runs with no secret at all, and dev tokens simply become invalid after a restart. Outside Development, a missing key fails startup through `ValidateOnStart`.

## Secrets — user secrets only

- Secrets live **only** in user-secrets (local) or environment variables (deployed). Never in `appsettings*.json`, code, launchSettings or the README.
- Which project holds them: **`{Project}.API`** (`UserSecretsId = {project}-api`), even when the app runs through the Aspire AppHost. The API's own user-secrets load because the AppHost starts it in Development. With Local hosting the AppHost doesn't pass a connection string. [docker] The AppHost passes `ConnectionStrings__Default` for its container (rule 07), which overrides the API's user-secrets; the container password lives in the AppHost's user-secrets, generated by Aspire.
- Keys:

| Key | Required | Example value |
|---|---|---|
| `ConnectionStrings:Default` | yes | SqlServer: `Server=localhost;Database={Project};Trusted_Connection=True;TrustServerCertificate=True` · LocalDB: `Server=(localdb)\MSSQLLocalDB;Database={Project};Trusted_Connection=True` · PostgreSql: `Host=localhost;Port=5432;Database={db};Username=<user>;Password=<password>` |
| `Jwt:SigningKey` [auth] | outside Development | 64 random hex characters |
| `SeedAdmin:Email` / `SeedAdmin:Password` [auth] | to create the first admin | |

- Commands (used by the scaffolder and documented in the README):
  `dotnet user-secrets set "ConnectionStrings:Default" "<value>" --project {Project}.API`
- Deployed environments use `ConnectionStrings__Default`, `Jwt__SigningKey`, and so on.
- The scaffolder sets `ConnectionStrings:Default` itself (Local hosting only), using the value the user confirmed during the interview. It never invents or sets passwords; it prints the command for the user to run instead.
