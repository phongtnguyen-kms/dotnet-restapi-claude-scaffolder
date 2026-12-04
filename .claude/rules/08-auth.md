# Rule 08 — Authentication and authorization (JWT, role- and policy-based)

Applies only when `"auth": true`. Without auth, generate **none** of this: no JWT package, no `Auth/` folders, no `[Authorize]`, no `UseAuthentication/UseAuthorization/UseRateLimiter`, no `PasswordHash`/`Role` on `User`, no seeder, and every endpoint is anonymous.

## Model

- **Authentication**: a symmetric JWT (HS256) issued by the API's own `POST api/auth/login` (`api/v1/auth/login` [versioning]). There's **no logout and no refresh token**: a token is valid until it expires (`Jwt:ExpiryMinutes`, default 60), unless the user is deactivated (checked on every request, see below).
- **Authorization**: roles plus named policies. Controllers use `[Authorize(Policy = Policies.X)]`, never `[Authorize(Roles = "...")]` and never a bare role string.
- **Deny by default**: the fallback policy requires an authenticated user. Anonymous endpoints say so explicitly with `[AllowAnonymous]`. Side effect: an unmatched route answers an anonymous caller with 401 (and a signed-in one with 404). That is intended; tests and the README must not expect 404 for anonymous calls.

## Domain

- `Domain/Enums/Role.cs`: `public enum Role { Admin, User }`. These are the base roles; features may add more after asking the user.
- `User` gains `public string PasswordHash { get; set; } = string.Empty;` and `public Role Role { get; set; } = Role.User;`.

## Claims (`Contracts/Auth/AppClaims.cs`)

In Contracts, not API: `AuthService` (Services) writes the claims and the API reads them, and Services may not reference API (rule 01). Namespace `{Project}.Contracts.Auth`.

```csharp
public static class AppClaims
{
    public const string UserId = "sub";
    public const string Role = "role";
    public const string Email = "email";
}
```

The token carries `sub` (user id), `role`, `email`, `iat`, `nbf`, `exp`, `iss` and `aud`. Nothing else, and never the password hash.

## Policies (`API/Auth/Policies.cs`)

```csharp
/// <summary>Authorization policy names. Use with [Authorize(Policy = ...)]. Admin satisfies every policy.</summary>
public static class Policies
{
    /// <summary>Admin only.</summary>
    public const string Admin = "Admin";

    /// <summary>Any signed-in user (User or Admin).</summary>
    public const string User = "User";
}
```

A feature that needs another policy adds a constant here and one `.AddPolicy(...)` line. Every policy includes `Role.Admin`.

## `API/Auth/AuthServiceCollectionExtensions.cs`

```csharp
public static IServiceCollection AddJwtAuth(this IServiceCollection services, IHostEnvironment environment)
{
    // Development without Jwt:SigningKey: a random key per start, so no secret is ever committed.
    services.PostConfigure<JwtOptions>(jwt =>
    {
        if (environment.IsDevelopment() && string.IsNullOrWhiteSpace(jwt.SigningKey))
        {
            jwt.SigningKey = Convert.ToHexString(RandomNumberGenerator.GetBytes(32));
        }
    });

    services.AddHttpContextAccessor();
    services.AddScoped<IAuditUserProvider, HttpAuditUserProvider>();
    services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
    services.AddOptions<JwtBearerOptions>(JwtBearerDefaults.AuthenticationScheme)
        .Configure<IOptions<JwtOptions>>((bearer, jwtOptions) =>
        {
            JwtOptions jwt = jwtOptions.Value;
            bearer.MapInboundClaims = false;
            bearer.Events = new JwtBearerEvents { OnTokenValidated = ActiveUserValidator.ValidateAsync };
            bearer.TokenValidationParameters = new TokenValidationParameters
            {
                ValidIssuer = jwt.Issuer,
                ValidAudience = jwt.Audience,
                IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.SigningKey)),
                ValidateIssuer = true,
                ValidateAudience = true,
                ValidateLifetime = true,
                RequireExpirationTime = true,
                ValidateIssuerSigningKey = true,
                ValidAlgorithms = [SecurityAlgorithms.HmacSha256],   // refuses "none" and other algorithms
                ClockSkew = TimeSpan.FromSeconds(30),
                NameClaimType = AppClaims.UserId,
                RoleClaimType = AppClaims.Role,
            };
        });

    services.AddAuthorizationBuilder()
        .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build())
        .AddPolicy(Policies.Admin, policy => policy.RequireRole(nameof(Role.Admin)))
        .AddPolicy(Policies.User, policy => policy.RequireRole(nameof(Role.User), nameof(Role.Admin)));

    return services;
}

public static IServiceCollection AddAuthRateLimiting(this IServiceCollection services, IConfiguration configuration)
{
    var permits = configuration.GetSection(RateLimitingOptions.SectionName).Get<RateLimitingOptions>()?.AuthPermitsPerMinute
        ?? new RateLimitingOptions().AuthPermitsPerMinute;
    return services.AddRateLimiter(limiter =>
    {
        limiter.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
        limiter.AddPolicy(RateLimitPolicies.Auth, context => RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions { PermitLimit = permits, Window = TimeSpan.FromMinutes(1) }));
    });
}
```

`API/Auth/RateLimitPolicies.cs`: `public static class RateLimitPolicies { public const string Auth = "auth"; }`.

## `API/Auth/ActiveUserValidator.cs`

`public static Task ValidateAsync(TokenValidatedContext context)`: it reads `sub`, resolves `IUnitOfWork` from `context.HttpContext.RequestServices`, and calls `context.Fail(ErrorMessages.InvalidToken)` unless `Users.Any(u => u.Id == id && u.IsActive)`. This is how deactivating a user takes effect without logout.

## `API/Auth/HttpAuditUserProvider.cs`

`IAuditUserProvider` returning `httpContextAccessor.HttpContext?.User.FindFirst(AppClaims.UserId)?.Value`.

## Login

- `Contracts/Auth/LoginRequest.cs`: `public sealed record LoginRequest(string Email, string Password);`
- `Contracts/Auth/LoginResponse.cs`: `public sealed record LoginResponse(string AccessToken, DateTimeOffset ExpiresAt, UserDto User);`
- `Contracts/Validators/LoginRequestValidator.cs`: Email `NotEmpty().EmailAddress().MaximumLength(UserConstraints.EmailMaxLength)`, Password `NotEmpty().MaximumLength(UserConstraints.PasswordMaxLength)`.
- `Services/Auth/IAuthService.cs` / `AuthService.cs`:
  - `Task<LoginResponse> LoginAsync(LoginRequest request, CancellationToken cancellationToken)`.
  - Normalizes the email, loads the user with `Users.GetByEmail`, and verifies with `IPasswordHasher<User>`. When the email is unknown it verifies against a static decoy hash, so a miss takes as long as a wrong password.
  - Throws `AuthenticationFailedException` for an unknown email, a wrong password or an inactive user, with the same message every time.
  - When `VerifyHashedPassword` returns `SuccessRehashNeeded`, re-hashes and saves.
  - Issues the token with `JsonWebTokenHandler.CreateToken(SecurityTokenDescriptor)`. Its constructor takes `(IUnitOfWork, IPasswordHasher<User>, IOptions<JwtOptions>, TimeProvider, ILoggingService)`. The time comes from `TimeProvider`.
  - Logs a Warning `"Failed login for {Email}"` on failure and an Information `"User {UserId} logged in"` on success.
- `API/Controllers/AuthController.cs`:

```csharp
[Route("{ApiRoutePrefix}/[controller]")]
[ApiVersion("1.0")]                    // [versioning]
[AllowAnonymous]
public sealed class AuthController : ApiControllerBase
{
    // ctor with IAuthService

    /// <summary>Exchanges email and password for a JWT access token.</summary>
    [HttpPost("login")]
    [EnableRateLimiting(RateLimitPolicies.Auth)]
    [ProducesResponseType<{Project}Response<LoginResponse>>(StatusCodes.Status200OK)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status401Unauthorized)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status429TooManyRequests)]
    public async Task<ActionResult<{Project}Response<LoginResponse>>> Login(LoginRequest request, CancellationToken cancellationToken)
        => OkResponse(await _authService.LoginAsync(request, cancellationToken));
}
```

## Passwords

- Hashing uses `IPasswordHasher<User>` / `PasswordHasher<User>` from `Microsoft.Extensions.Identity.Core` (PBKDF2), registered as a singleton in `AddServices`. Don't use full ASP.NET Core Identity.
- `CreateUserRequest` carries `Password`, validated with `MinimumLength(UserConstraints.PasswordMinLength = 12)`, `MaximumLength(UserConstraints.PasswordMaxLength = 128)`, and at least one upper-case letter, one lower-case letter and one digit (`Matches`). Every validator derives from `BaseValidator<T>` (rule 03), which stops at the first failing check, so a bad password yields one `password` error, not one per failing check.
- `UpdateUserRequest` has no password. Password changes aren't part of the base scaffold.
- `UserDto` never contains the password or its hash.

## Admin seed (`API/Seed/AdminSeeder.cs`)

There are two pieces, so the seeding logic can be tested without starting the host:

- `public sealed class AdminSeeder` (registered as scoped in `Program` via `services.AddScoped<AdminSeeder>()`). Its constructor takes `(IUnitOfWork, IPasswordHasher<User>, IOptions<SeedAdminOptions>, ILoggingService)`, and it has `public async Task SeedAsync(CancellationToken cancellationToken)`:
  1. If `Email` or `Password` is empty, it returns without doing anything.
  2. If an active `Admin` already exists, it returns (idempotent).
  3. If a user already has that (normalized) email, it logs a Warning and returns. It never takes over an account.
  4. Otherwise it creates the user with `Role.Admin`, `IsActive = true` and the hashed password, saves through `IUnitOfWork`, and logs `"Seeded the first Admin account."`.
- The startup extension `public static class AdminSeederExtensions`, called once at startup after migrations. API tests call `AdminSeeder.SeedAsync` directly after `EnsureDatabase()`.

```csharp
/// <summary>Runs <see cref="AdminSeeder"/> at startup.</summary>
public static class AdminSeederExtensions
{
    public static async Task SeedAdminAsync(this WebApplication app)
    {
        ArgumentNullException.ThrowIfNull(app);
        await using AsyncServiceScope scope = app.Services.CreateAsyncScope();
        IServiceProvider services = scope.ServiceProvider;

        // Development has just migrated. Elsewhere migrations run during deployment, so seed only a reachable, fully migrated database.
        if (!app.Environment.IsDevelopment() && !await IsMigratedAsync(services.GetRequiredService<{Project}DbContext>()))
        {
            services.GetRequiredService<ILoggingService>()
                .LogWarning("Admin seed skipped: the database is unreachable or has pending migrations. It runs on the next start.");
            return;
        }

        await services.GetRequiredService<AdminSeeder>().SeedAsync(CancellationToken.None);
    }

    private static async Task<bool> IsMigratedAsync({Project}DbContext context)
        => await context.Database.CanConnectAsync() && !(await context.Database.GetPendingMigrationsAsync()).Any();
}
```

Because the seeder class and its extension class are two types, they go in two files: `API/Seed/AdminSeeder.cs` and `API/Seed/AdminSeederExtensions.cs`.

The README tells the user to set `SeedAdmin:Email` and `SeedAdmin:Password` in user-secrets, start the API once, then log in through Swagger UI (**Authorize**, then paste the token).

## Users endpoints with auth

All five standard endpoints use `[Authorize(Policy = Policies.Admin)]`.
