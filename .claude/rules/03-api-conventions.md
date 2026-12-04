# Rule 03 — API conventions (REST, envelope, errors, paging, OpenAPI)

## REST and routing

- Controllers only (`ControllerBase`). **No minimal APIs** (`MapGet`/`MapPost`/`MapGroup`…) and no top-level statements.
- Every controller is `public sealed`, derives from `ApiControllerBase`, and has `[Route("{ApiRoutePrefix}/[controller]")]`. The kebab-case transformer turns `OrderItemsController` into `/api/order-items` (`/api/v1/order-items` [versioning]). Snippets below write `api/...`; with versioning read `api/v{version:apiVersion}/...`.
- **API versioning is optional** (`"apiVersioning"` in `.scaffold.json`, asked in the interview). Without it: no `v1` in routes and no `Asp.Versioning` package. With it: see "API versioning [versioning]" below.
- Route parameters: `{id:guid}`. Extra literal segments are written in kebab-case (`[HttpPost("{id:guid}/reset-password")]`).
- Query parameters and JSON properties are camelCase. Only path segments are kebab-case.
- Standard endpoints for every feature (exact):

| Action | Verb + route | Success | Body |
|---|---|---|---|
| `List` | `GET api/{feature}` | 200 | `{Project}Response<IReadOnlyList<{Entity}Dto>>` with `meta` |
| `GetById` | `GET api/{feature}/{id:guid}` | 200 + `ETag` | `{Project}Response<{Entity}Dto>` |
| `Create` | `POST api/{feature}` | 201 + `Location` + `ETag` | `{Project}Response<{Entity}Dto>` |
| `Update` | `PUT api/{feature}/{id:guid}` + `If-Match` | 200 + new `ETag` | `{Project}Response<{Entity}Dto>` |
| `Delete` | `DELETE api/{feature}/{id:guid}` + `If-Match` | 204 | none (soft delete) |

### Partial update (PUT)

`PUT` here updates **only the fields present in the body**. Every property of `Update{Entity}Request` is nullable (`string?`, `bool?`, `Role?`, …); `null` or an absent property means "leave unchanged". Consequences, all fixed:

- No "required" validation on update: validators wrap each property's rules in `.When(x => x.Prop is not null)`. A property that *is* sent is still validated (a sent `firstName: ""` fails `NotEmpty()`, a sent email must be valid, max lengths apply). An empty body is valid and changes nothing: EF sees no change, so no `UPDATE` runs and `RowVersion` and `UpdatedAt` stay as they were (the returned `ETag` is unchanged).
- Optional (nullable) entity fields cannot be cleared to `null` through update; this is the accepted limit of "null = unchanged". A feature that needs clearing is a `/modify-feature` change (e.g. a dedicated action).
- Uniqueness is re-checked only when a unique field is sent **and** differs from the stored value.
- The OpenAPI summary says "Updates the supplied fields of a {entity}."

### Optimistic concurrency (row version + ETag)

Every entity has `BaseEntity.RowVersion` (a `Guid` the DbContext replaces on every insert and update, rule 04) configured as an EF concurrency token, so the same code works on SQL Server, PostgreSQL and SQLite.

- Every `{Entity}Dto` implements `Contracts/Core/IVersionedDto` (`Guid RowVersion { get; }`) and exposes `rowVersion`. The strong `ETag` response header is the quoted version: `ETag: "3f2b6c1e-…"` (`Guid.ToString("D")`, the same spelling as the `rowVersion` JSON property; parsing accepts any Guid spelling, any case).
- `GetById`, `Create` and `Update` send the `ETag` header. `List` doesn't (each item carries `rowVersion`).
- `Update` and `Delete` **require** `If-Match` with the entity's current ETag: missing → **428** `PRECONDITION_REQUIRED`; malformed or not the current value → **412** `PRECONDITION_FAILED`. `If-Match: *` and weak (`W/`) values are not supported (412).
- The service compares the header value with the loaded entity's `RowVersion` (fast, friendly path). A concurrent write between load and save is caught by EF (`DbUpdateConcurrencyException`) and mapped to the same 412.
- `If-None-Match` / 304 caching is not implemented.

### `API/Routing/KebabCaseParameterTransformer.cs`

```csharp
using System.Text.RegularExpressions;

namespace {Project}.API.Routing;

/// <summary>Turns route tokens such as [controller] into kebab-case: OrderItems -> order-items.</summary>
public sealed partial class KebabCaseParameterTransformer : IOutboundParameterTransformer
{
    public string? TransformOutbound(object? value)
        => value?.ToString() is { } text ? KebabRegex().Replace(text, "$1-$2").ToLowerInvariant() : null;

    [GeneratedRegex("([a-z0-9])([A-Z])")]
    private static partial Regex KebabRegex();
}
```

## Success envelope

### `Contracts/Core/{Project}Response.cs`

```csharp
using System.Text.Json.Serialization;
using {Project}.Messages;

namespace {Project}.Contracts.Core;

/// <summary>Body of every successful response. Errors use ProblemDetails (RFC 9457) instead.</summary>
public sealed record {Project}Response<T>
{
    public bool Success { get; init; } = true;

    public string Message { get; init; } = ResponseMessages.Success;

    public T? Data { get; init; }

    /// <summary>Paging information; present only on list responses.</summary>
    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public PaginationMeta? Meta { get; init; }

    public string? TraceId { get; init; }
}

/// <summary>Factory methods for <see cref="{Project}Response{T}"/>.</summary>
public static class {Project}Response
{
    public static {Project}Response<T> Ok<T>(T data, string? traceId) => new() { Data = data, TraceId = traceId };

    public static {Project}Response<IReadOnlyList<T>> Paged<T>(PagedResult<T> page, string? traceId)
    {
        ArgumentNullException.ThrowIfNull(page);
        return new()
        {
            Data = page.Items,
            Meta = new PaginationMeta(page.Page, page.PageSize, page.TotalCount, page.TotalPages),
            TraceId = traceId,
        };
    }
}
```

`Contracts/Core/PaginationMeta.cs`: `public sealed record PaginationMeta(int Page, int PageSize, int TotalCount, int TotalPages);`

`Contracts/Core/PagedResult.cs`:

```csharp
public sealed record PagedResult<T>(IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount)
{
    public int TotalPages => PageSize <= 0 ? 0 : (int)Math.Ceiling(TotalCount / (double)PageSize);
}
```

Example list body:

```json
{ "success": true, "message": "Request is successful.", "data": [ { "id": "…", "email": "a@b.c" } ],
  "meta": { "page": 1, "pageSize": 20, "totalCount": 1, "totalPages": 1 }, "traceId": "00-…" }
```

### `API/Controllers/ApiControllerBase.cs`

```csharp
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using {Project}.Contracts.Core;

namespace {Project}.API.Controllers;

/// <summary>Base for every controller: wraps results in the standard envelope.</summary>
[ApiController]
[Produces("application/json")]
public abstract class ApiControllerBase : ControllerBase
{
    protected string TraceId => Activity.Current?.Id ?? HttpContext.TraceIdentifier;

    protected ActionResult<{Project}Response<T>> OkResponse<T>(T data) => Ok({Project}Response.Ok(data, TraceId));

    /// <summary>OK for a versioned entity DTO: also sets the ETag header.</summary>
    protected ActionResult<{Project}Response<T>> OkVersioned<T>(T data)
        where T : IVersionedDto
    {
        Response.Headers.ETag = ETags.Format(data.RowVersion);
        return Ok({Project}Response.Ok(data, TraceId));
    }

    protected ActionResult<{Project}Response<T>> CreatedVersioned<T>(string actionName, object routeValues, T data)
        where T : IVersionedDto
    {
        Response.Headers.ETag = ETags.Format(data.RowVersion);
        return CreatedAtAction(actionName, routeValues, {Project}Response.Ok(data, TraceId));
    }

    /// <summary>Reads the If-Match header: missing → 428; anything that isn't a quoted version → a token that never matches (412).</summary>
    protected Guid RequireIfMatch()
    {
        var header = Request.Headers.IfMatch.ToString();
        if (string.IsNullOrWhiteSpace(header))
        {
            throw new PreconditionRequiredException();
        }

        return ETags.TryParse(header, out Guid version) ? version : Guid.Empty;
    }

    protected ActionResult<{Project}Response<IReadOnlyList<T>>> PagedResponse<T>(PagedResult<T> page)
        => Ok({Project}Response.Paged(page, TraceId));

    protected ActionResult<{Project}Response<T>> CreatedResponse<T>(string actionName, object routeValues, T data)
        => CreatedAtAction(actionName, routeValues, {Project}Response.Ok(data, TraceId));
}
```

### `Contracts/Core/IVersionedDto.cs` and `API/Controllers/ETags.cs`

```csharp
namespace {Project}.Contracts.Core;

/// <summary>A DTO that carries its entity's concurrency token (sent as the ETag header).</summary>
public interface IVersionedDto
{
    Guid RowVersion { get; }
}
```

```csharp
namespace {Project}.API.Controllers;

/// <summary>Formats and parses strong ETags that wrap a row version.</summary>
public static class ETags
{
    public static string Format(Guid version) => $"\"{version:D}\"";

    /// <summary>True only for a quoted Guid in any standard spelling, case-insensitive (weak "W/" values and "*" are rejected).</summary>
    public static bool TryParse(string header, out Guid version)
    {
        ArgumentNullException.ThrowIfNull(header);
        var value = header.Trim();
        version = Guid.Empty;
        return value.Length > 2 && value[0] == '"' && value[^1] == '"' && Guid.TryParse(value[1..^1], out version);
    }
}
```

### Controller shape (every feature, exact pattern)

```csharp
/// <summary>{Feature} management.</summary>
[Route("{ApiRoutePrefix}/[controller]")]
[ApiVersion("1.0")]                                           // [versioning]
[Authorize(Policy = Policies.Admin)]                          // [auth]; omit without auth
[ProducesResponseType(StatusCodes.Status401Unauthorized)]     // [auth]
[ProducesResponseType(StatusCodes.Status403Forbidden)]        // [auth]
public sealed class {Feature}Controller : ApiControllerBase
{
    private readonly I{Entity}Service _{entity}Service;

    public {Feature}Controller(I{Entity}Service {entity}Service)
    {
        _{entity}Service = {entity}Service;
    }

    /// <summary>Lists {feature} with paging, filtering and sorting.</summary>
    [HttpGet]
    [ProducesResponseType<{Project}Response<IReadOnlyList<{Entity}Dto>>>(StatusCodes.Status200OK)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<{Project}Response<IReadOnlyList<{Entity}Dto>>>> List(
        [FromQuery] {Entity}ListQuery query, CancellationToken cancellationToken)
        => PagedResponse(await _{entity}Service.ListAsync(query, cancellationToken));

    /// <summary>Gets one {entity} by id.</summary>
    [HttpGet("{id:guid}")]
    [ProducesResponseType<{Project}Response<{Entity}Dto>>(StatusCodes.Status200OK)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<{Project}Response<{Entity}Dto>>> GetById(Guid id, CancellationToken cancellationToken)
        => OkVersioned(await _{entity}Service.GetAsync(id, cancellationToken));

    /// <summary>Creates a {entity}.</summary>
    [HttpPost]
    [ProducesResponseType<{Project}Response<{Entity}Dto>>(StatusCodes.Status201Created)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status409Conflict)]
    public async Task<ActionResult<{Project}Response<{Entity}Dto>>> Create(
        Create{Entity}Request request, CancellationToken cancellationToken)
    {
        {Entity}Dto created = await _{entity}Service.CreateAsync(request, cancellationToken);
        return CreatedVersioned(nameof(GetById), new { id = created.Id }, created);
    }

    /// <summary>Updates the supplied fields of a {entity}; omitted fields stay unchanged. Requires the current ETag in If-Match.</summary>
    [HttpPut("{id:guid}")]
    [ProducesResponseType<{Project}Response<{Entity}Dto>>(StatusCodes.Status200OK)]
    [ProducesResponseType<ValidationProblemDetails>(StatusCodes.Status400BadRequest)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status409Conflict)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status412PreconditionFailed)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status428PreconditionRequired)]
    public async Task<ActionResult<{Project}Response<{Entity}Dto>>> Update(
        Guid id, [FromHeader(Name = "If-Match")] string? ifMatch, Update{Entity}Request request, CancellationToken cancellationToken)
        => OkVersioned(await _{entity}Service.UpdateAsync(id, RequireIfMatch(), request, cancellationToken));

    /// <summary>Soft-deletes a {entity}. Requires the current ETag in If-Match.</summary>
    [HttpDelete("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status404NotFound)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status412PreconditionFailed)]
    [ProducesResponseType<ProblemDetails>(StatusCodes.Status428PreconditionRequired)]
    public async Task<IActionResult> Delete(Guid id, [FromHeader(Name = "If-Match")] string? ifMatch, CancellationToken cancellationToken)
    {
        await _{entity}Service.DeleteAsync(id, RequireIfMatch(), cancellationToken);
        return NoContent();
    }
}
```

The `ifMatch` parameter exists only so OpenAPI documents the header; the value is read through `RequireIfMatch()`. Controllers hold no logic: they bind, call one service method and wrap the result. No `try/catch`, and they never use repositories or the DbContext.

## Pagination, filtering, sorting

Query string, all camelCase: `?page=1&pageSize=20&search=ann&sortBy=email&sortDirection=Asc&isActive=true`.

| Parameter | Default | Rule |
|---|---|---|
| `page` | 1 | ≥ 1 |
| `pageSize` | 20 | 1–100 |
| `search` | null | ≤ 100 chars; case-insensitive "contains" across the feature's text fields |
| `sortBy` | `createdAt` | must be in the feature's `SortFields` (case-insensitive) |
| `sortDirection` | `Desc` | `Asc` or `Desc` (enum, sent as a string) |
| typed filters | null | one nullable property per filterable field (e.g. `isActive`, `role`); exact match |

### `Contracts/Core/SortDirection.cs`

```csharp
public enum SortDirection
{
    Asc,
    Desc,
}
```

### `Contracts/Core/PagedQuery.cs`

```csharp
/// <summary>Paging, search and sorting shared by every list endpoint (bound from the query string).</summary>
public abstract record PagedQuery
{
    public const int DefaultPage = 1;
    public const int DefaultPageSize = 20;
    public const int MaxPageSize = 100;
    public const int MaxSearchLength = 100;
    public const string DefaultSortBy = "createdAt";

    public int Page { get; init; } = DefaultPage;

    public int PageSize { get; init; } = DefaultPageSize;

    /// <summary>Case-insensitive "contains" filter across the resource's text fields.</summary>
    public string? Search { get; init; }

    public string SortBy { get; init; } = DefaultSortBy;

    public SortDirection SortDirection { get; init; } = SortDirection.Desc;
}
```

### `Contracts/Validators/Core/PagedQueryValidator.cs`

```csharp
public abstract class PagedQueryValidator<TQuery> : AbstractValidator<TQuery>
    where TQuery : PagedQuery
{
    protected PagedQueryValidator(IReadOnlyCollection<string> sortFields)
    {
        RuleFor(q => q.Page).GreaterThanOrEqualTo(PagedQuery.DefaultPage);
        RuleFor(q => q.PageSize).InclusiveBetween(1, PagedQuery.MaxPageSize);
        RuleFor(q => q.Search).MaximumLength(PagedQuery.MaxSearchLength);
        RuleFor(q => q.SortDirection).IsInEnum();
        RuleFor(q => q.SortBy)
            .Must(sortBy => sortFields.Contains(sortBy, StringComparer.OrdinalIgnoreCase))
            .WithMessage(_ => string.Format(CultureInfo.InvariantCulture, ValidationMessages.SortByNotAllowed, string.Join(", ", sortFields)));
    }
}
```

The feature query (`Contracts/{Feature}/{Entity}ListQuery.cs`) derives from `PagedQuery`, declares `public static readonly IReadOnlyList<string> SortFields = ["createdAt", …];` (always including `createdAt`) and its typed filter properties. Its validator:

```csharp
public sealed class {Entity}ListQueryValidator : PagedQueryValidator<{Entity}ListQuery>
{
    public {Entity}ListQueryValidator()
        : base({Entity}ListQuery.SortFields)
    {
        // Rules for the typed filters, e.g. RuleFor(q => q.Role).IsInEnum();
    }
}
```

The repository's sort map uses the same keys (rule 04), and a Repository test checks that they match.

## Request validation (FluentValidation)

- One validator per request/query record, in `Contracts/Validators/`, named `{RecordName}Validator`, `public sealed`.
- Every validator derives from `Contracts/Validators/Core/BaseValidator<T>` (`public abstract class BaseValidator<T> : AbstractValidator<T>`, whose constructor sets `RuleLevelCascadeMode = CascadeMode.Stop;`), never from `AbstractValidator<T>` directly; `PagedQueryValidator<TQuery>` derives from it too. Each property reports only its first failing check.
- Field limits come from `Domain/Constraints/{Entity}Constraints.cs`, never inline numbers. Custom messages come from `Messages/ValidationMessages.cs`; otherwise FluentValidation's default messages are used.
- Registered with `services.AddValidatorsFromAssemblyContaining<PagedQuery>();` in `Program`.
- `API/Validation/ValidationFilter.cs` (global MVC filter) validates every action argument that has a registered `IValidator<T>` and throws `FluentValidation.ValidationException` on failure (usings: `FluentValidation`, `FluentValidation.Results`, `Microsoft.AspNetCore.Mvc.Filters`):

```csharp
public sealed class ValidationFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        foreach (var argument in context.ActionArguments.Values)
        {
            if (argument is null)
            {
                continue;
            }

            Type validatorType = typeof(IValidator<>).MakeGenericType(argument.GetType());
            if (context.HttpContext.RequestServices.GetService(validatorType) is not IValidator validator)
            {
                continue;
            }

            ValidationResult result = await validator.ValidateAsync(new ValidationContext<object>(argument), context.HttpContext.RequestAborted);
            if (!result.IsValid)
            {
                throw new ValidationException(result.Errors);
            }
        }

        await next();
    }
}
```

- `Update{Entity}RequestValidator` follows "Partial update" above: each rule sits in `.When(x => x.Prop is not null)` (or `.When(x => x.Prop.HasValue)` for value types), with no required rule.
- Business rules that need the database (uniqueness, existence) live in services and throw `ConflictException` / `NotFoundException`, not in validators.

## Errors — ProblemDetails (RFC 9457)

Every error response is `application/problem+json`. On top of the standard fields it always carries two extensions: `code` (from `Messages/ErrorCodes.cs`) and `traceId`. Validation errors add `errors: { "<camelCaseField>": ["message"] }`.

### `Messages/ErrorCodes.cs` (base set; features add their own)

```csharp
public static class ErrorCodes
{
    public const string ValidationFailed = "VALIDATION_FAILED";
    public const string Unauthorized = "UNAUTHORIZED";
    public const string Forbidden = "FORBIDDEN";
    public const string NotFound = "NOT_FOUND";
    public const string MethodNotAllowed = "METHOD_NOT_ALLOWED";
    public const string Conflict = "CONFLICT";
    public const string PreconditionFailed = "PRECONDITION_FAILED";
    public const string PreconditionRequired = "PRECONDITION_REQUIRED";
    public const string TooManyRequests = "TOO_MANY_REQUESTS";
    public const string Unexpected = "UNEXPECTED_ERROR";
    public const string InvalidCredentials = "INVALID_CREDENTIALS";   // [auth]
}
```

Feature codes are `{ENTITY}_{FIELD}_TAKEN` for uniqueness conflicts (e.g. `USER_EMAIL_TAKEN`).

### Base message constants (`Messages/`, exact; features append)

```csharp
public static class ResponseMessages
{
    public const string Success = "Request is successful.";
}

public static class ErrorMessages
{
    public const string ValidationFailed = "One or more validation errors occurred.";
    public const string Unexpected = "An unexpected error occurred.";
    public const string NotFound = "{0} '{1}' was not found.";                        // string.Format(entityName, id)
    public const string PreconditionFailed = "The resource was changed by someone else. Fetch it again and retry with the new ETag.";
    public const string PreconditionRequired = "The If-Match header with the resource's current ETag is required.";
    public const string MissingConnectionString =
        "Connection string 'Default' is missing. Set ConnectionStrings:Default in user-secrets or ConnectionStrings__Default.";
    public const string InvalidCredentials = "Invalid email or password.";            // [auth]
    public const string InvalidToken = "The token is no longer valid.";               // [auth]
}

public static class ValidationMessages
{
    public const string SortByNotAllowed = "sortBy must be one of: {0}.";
    public const string RangeStartAfterEnd = "'{0}From' must be earlier than or equal to '{0}To'.";
    public const string PasswordComplexity = "Must contain an upper-case letter, a lower-case letter and a digit.";   // [auth]
}
```

### Exceptions (`Services/Exceptions/`)

| Exception | Constructor | HTTP | code |
|---|---|---|---|
| `NotFoundException` | `(string entityName, Guid id)`; message `ErrorMessages.NotFound` formatted | 404 | `NOT_FOUND` |
| `ConflictException` | `(string code, string message)` | 409 | the given code |
| `PreconditionFailedException` | `()`; message `ErrorMessages.PreconditionFailed` | 412 | `PRECONDITION_FAILED` |
| `PreconditionRequiredException` | `()`; message `ErrorMessages.PreconditionRequired` | 428 | `PRECONDITION_REQUIRED` |
| `Microsoft.EntityFrameworkCore.DbUpdateConcurrencyException` | thrown by `SaveChanges` | 412 | `PRECONDITION_FAILED` (message `ErrorMessages.PreconditionFailed`) |
| `AuthenticationFailedException` [auth] | `()`; message `ErrorMessages.InvalidCredentials` | 401 | `INVALID_CREDENTIALS` |
| `FluentValidation.ValidationException` | thrown by `ValidationFilter` | 400 | `VALIDATION_FAILED` |

All are `public sealed` and derive from `Exception`. Don't add other exception types without a matching row here.

### `API/Errors/ApiExceptionHandler.cs`

An `IExceptionHandler` registered with `services.AddExceptionHandler<ApiExceptionHandler>()`. It:

1. Returns `false` for `OperationCanceledException` (client went away; logged at Debug).
2. Maps the table above with a `switch` expression to a `ProblemDetails`/`ValidationProblemDetails` that has `Status`, `Detail = exception.Message` and `Extensions["code"]`. Validation errors are grouped by `JsonNamingPolicy.CamelCase.ConvertName(error.PropertyName)`, with `Detail = ErrorMessages.ValidationFailed`.
3. Maps `BadHttpRequestException` to its own status code with code `VALIDATION_FAILED`.
4. Anything else: logs the exception at Error with `ILogger<ApiExceptionHandler>` (the one allowed `ILogger` use, because the handler is a singleton) and returns 500 with `ErrorMessages.Unexpected`. Exception details never leave the server.
5. Writes through `IProblemDetailsService.TryWriteAsync`.

Usings beyond the implicit ones: `Microsoft.AspNetCore.Diagnostics`, `Microsoft.AspNetCore.Mvc`, `Microsoft.EntityFrameworkCore`, `System.Text.Json`, `FluentValidation`.

### `API/Errors/ProblemDetailsCustomization.cs`

`services.AddProblemDetails(options => options.CustomizeProblemDetails = ProblemDetailsCustomization.Apply);`. This one hook covers handler errors, MVC model-binding 400s and empty 401/403/404/405/429 responses (through `UseStatusCodePages`):

```csharp
public static class ProblemDetailsCustomization
{
    private static readonly Dictionary<int, string> CodesByStatus = new()
    {
        [StatusCodes.Status400BadRequest] = ErrorCodes.ValidationFailed,
        [StatusCodes.Status401Unauthorized] = ErrorCodes.Unauthorized,
        [StatusCodes.Status403Forbidden] = ErrorCodes.Forbidden,
        [StatusCodes.Status404NotFound] = ErrorCodes.NotFound,
        [StatusCodes.Status405MethodNotAllowed] = ErrorCodes.MethodNotAllowed,
        [StatusCodes.Status409Conflict] = ErrorCodes.Conflict,
        [StatusCodes.Status412PreconditionFailed] = ErrorCodes.PreconditionFailed,
        [StatusCodes.Status428PreconditionRequired] = ErrorCodes.PreconditionRequired,
        [StatusCodes.Status429TooManyRequests] = ErrorCodes.TooManyRequests,
        [StatusCodes.Status500InternalServerError] = ErrorCodes.Unexpected,
    };

    public static void Apply(ProblemDetailsContext context)
    {
        ArgumentNullException.ThrowIfNull(context);
        ProblemDetails problem = context.ProblemDetails;
        problem.Instance ??= context.HttpContext.Request.Path;
        problem.Extensions.TryAdd("traceId", Activity.Current?.Id ?? context.HttpContext.TraceIdentifier);
        if (problem.Status is { } status && CodesByStatus.TryGetValue(status, out var code))
        {
            problem.Extensions.TryAdd("code", code);
        }

        if (problem is ValidationProblemDetails validation)
        {
            CamelCaseKeys(validation);
        }
    }

    // MVC model-binding failures ([ApiController]) bypass ApiExceptionHandler and key errors by property name (PascalCase).
    private static void CamelCaseKeys(ValidationProblemDetails problem)
    {
        List<KeyValuePair<string, string[]>> original = problem.Errors.ToList();
        problem.Errors.Clear();
        foreach (KeyValuePair<string, string[]> error in original)
        {
            var name = JsonNamingPolicy.CamelCase.ConvertName(error.Key);
            problem.Errors[name] = problem.Errors.TryGetValue(name, out var existing) ? [.. existing, .. error.Value] : error.Value;
        }
    }
}
```

## JSON

- `System.Text.Json` defaults (camelCase). Enums are serialized as strings for both MVC and OpenAPI:
  `AddControllers(...).AddJsonOptions(o => o.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()))` **and**
  `services.ConfigureHttpJsonOptions(o => o.SerializerOptions.Converters.Add(new JsonStringEnumConverter()))`. OpenAPI reads the second one; without it, enums are documented as integers.

## API versioning [versioning]

Only with `"apiVersioning": true`. **URL-segment** versioning (`/api/v1/users`), the structure the user chose; header and query-string versioning are not generated. Packages `Asp.Versioning.Mvc` + `Asp.Versioning.Mvc.ApiExplorer` (rule 02); the built-in `Microsoft.AspNetCore.OpenApi` stays the generator (no Swashbuckle generator, no `Asp.Versioning.OpenApi` prerelease).

- Route: `[Route("api/v{version:apiVersion}/[controller]")]`; every controller (including `AuthController` [auth]) carries `[ApiVersion("1.0")]`. Health (`/health`) and OpenAPI/Swagger paths are unversioned.
- Version 1.0 is the initial version. There is **no** default version: a request without a version, or with an unsupported one, is rejected (`AssumeDefaultVersionWhenUnspecified = false`). With URL-segment versioning both end as **404** `NOT_FOUND` (verified on Asp.Versioning 10.0.0: `/api/v2/users` matches no route), rendered through `ProblemDetailsCustomization`; an anonymous caller gets the auth fallback 401 first [auth]. `ReportApiVersions = true` adds `api-supported-versions` / `api-deprecated-versions` response headers.
- Adding a version later: new controller classes or actions with `[ApiVersion("2.0")]`, add the name to `ApiVersionNames.All`; the OpenAPI document and Swagger UI entry follow from that list. Retire one with `[ApiVersion("1.0", Deprecated = true)]` first. Breaking changes (rule 10, "Contract") go into a new version, not into the existing one.
- Group names are `v1`, `v2` (`GroupNameFormat = "'v'VVV"`); documents are served at `/openapi/v1.json`, `/openapi/v2.json`.

`API/Versioning/ApiVersionNames.cs`:

```csharp
namespace {Project}.API.Versioning;

/// <summary>OpenAPI document / API explorer group names, one per supported API version.</summary>
public static class ApiVersionNames
{
    public const string V1 = "v1";

    public static readonly IReadOnlyList<string> All = [V1];
}
```

`API/Versioning/ApiVersioningServiceCollectionExtensions.cs`:

```csharp
using Asp.Versioning;

namespace {Project}.API.Versioning;

public static class ApiVersioningServiceCollectionExtensions
{
    public static IServiceCollection AddApiVersioningSupport(this IServiceCollection services)
    {
        ArgumentNullException.ThrowIfNull(services);
        services.AddApiVersioning(options =>
            {
                options.DefaultApiVersion = new ApiVersion(1, 0);
                options.AssumeDefaultVersionWhenUnspecified = false;
                options.ReportApiVersions = true;
                options.ApiVersionReader = new UrlSegmentApiVersionReader();
            })
            .AddMvc()
            .AddApiExplorer(options =>
            {
                options.GroupNameFormat = "'v'VVV";
                options.SubstituteApiVersionInUrl = true;
            });
        return services;
    }
}
```

`Add{Project}OpenApi` registers one document per name: `foreach (var name in ApiVersionNames.All) services.AddOpenApi(name, options => …)` with the same transformers, the title `"{Project} API {name}"`. `Program` calls `services.AddApiVersioningSupport();` **after** `AddControllers` and before `Add{Project}OpenApi`, and Swagger UI lists one endpoint per name: `foreach (var name in ApiVersionNames.All) o.SwaggerEndpoint($"/openapi/{name}.json", name.ToUpperInvariant());`. The Package versions and this wiring come from the Asp.Versioning docs for v10; confirm with a throwaway scaffold (build, then fetch `/openapi/v1.json`) whenever versions are bumped.

## OpenAPI and Swagger UI

- The document is generated from code by `Microsoft.AspNetCore.OpenApi`. `GenerateDocumentationFile` lets .NET 10 add XML `<summary>` comments to the document, so every controller and action gets one.
- `API/OpenApi/OpenApiServiceCollectionExtensions.cs`:

```csharp
public static IServiceCollection Add{Project}OpenApi(this IServiceCollection services)
    => services.AddOpenApi(options =>
    {
        options.AddDocumentTransformer((document, _, _) =>
        {
            document.Info.Title = "{Project} API";
            document.Info.Description = "<one-line project description from .scaffold.json>";
            return Task.CompletedTask;
        });
        options.AddDocumentTransformer<BearerSecuritySchemeTransformer>();   // [auth]
    });
```

- [auth] `API/OpenApi/BearerSecuritySchemeTransformer.cs` (Microsoft.OpenApi v2 API, verified on .NET 10):

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.OpenApi;
using Microsoft.OpenApi;

namespace {Project}.API.OpenApi;

/// <summary>Documents the JWT bearer scheme so Swagger UI shows the Authorize button.</summary>
public sealed class BearerSecuritySchemeTransformer : IOpenApiDocumentTransformer
{
    public Task TransformAsync(OpenApiDocument document, OpenApiDocumentTransformerContext context, CancellationToken cancellationToken)
    {
        ArgumentNullException.ThrowIfNull(document);
        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes ??= new Dictionary<string, IOpenApiSecurityScheme>();
        document.Components.SecuritySchemes[JwtBearerDefaults.AuthenticationScheme] = new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.Http,
            Scheme = "bearer",
            BearerFormat = "JWT",
        };
        document.Security ??= [];
        document.Security.Add(new OpenApiSecurityRequirement
        {
            [new OpenApiSecuritySchemeReference(JwtBearerDefaults.AuthenticationScheme, document)] = [],
        });
        return Task.CompletedTask;
    }
}
```

- Development only: `app.MapOpenApi()` (with `.AllowAnonymous()` [auth]) serves `/openapi/v1.json`, and
  `app.UseSwaggerUI(o => { o.SwaggerEndpoint("/openapi/v1.json", "{Project} API"); o.RoutePrefix = "swagger"; });` serves `/swagger` (one `SwaggerEndpoint` per `ApiVersionNames.All` entry [versioning]). `AddOpenApi()` without a name serves `/openapi/v1.json`.
- Swagger UI's Authorize button sends the bearer token; for `PUT`/`DELETE` it also shows the `If-Match` header field (paste the `ETag` value, quotes included).

## `API/Program.cs` (exact structure and order)

Usings the compiler needs beyond the implicit ones: `Microsoft.AspNetCore.Cors.Infrastructure`, `Microsoft.AspNetCore.Mvc.ApplicationModels`, `System.Text.Json.Serialization`, `FluentValidation`, and every project namespace the file uses. `CorsOptions` exists in both `Microsoft.AspNetCore.Cors.Infrastructure` and the Configuration project, so `Program` declares the alias `using CorsOptions = {Project}.Configuration.Options.CorsOptions;`.

```csharp
namespace {Project}.API;

/// <summary>API entry point.</summary>
public sealed class Program
{
    private const string CorsPolicyName = "default";
    private const string SwaggerPath = "/swagger";

    public static async Task Main(string[] args)
    {
        WebApplicationBuilder builder = WebApplication.CreateBuilder(args);
        ConfigureServices(builder);

        WebApplication app = builder.Build();
        await app.MigrateDatabaseInDevelopmentAsync();
        await app.SeedAdminAsync();                                   // [auth]
        ConfigurePipeline(app);

        await app.RunAsync();
    }

    private static void ConfigureServices(WebApplicationBuilder builder)
    {
        IServiceCollection services = builder.Services;
        // Serilog (writeToProviders) already writes to the console; the default console provider would print every entry twice.
        // ServiceDefaults re-adds OpenTelemetry logging after this.
        builder.Logging.ClearProviders();
        builder.AddServiceDefaults();
        builder.Host.Add{Project}Serilog();
        services.Add{Project}Logging();
        services.AddAppOptions(builder.Configuration);
        services.AddSingleton(TimeProvider.System);

        var connectionString = builder.Configuration.GetConnectionString(ConfigurationServiceCollectionExtensions.DefaultConnectionName)
            ?? throw new InvalidOperationException(ErrorMessages.MissingConnectionString);
        services.AddRepository(connectionString);
        services.AddHealthChecks().AddDbContextCheck<{Project}DbContext>("database");
        services.AddServices();
        services.AddValidatorsFromAssemblyContaining<PagedQuery>();

        services.AddJwtAuth(builder.Environment);                     // [auth]
        services.AddAuthRateLimiting(builder.Configuration);          // [auth]
        services.AddScoped<AdminSeeder>();                            // [auth]
        services.AddCors(cors => cors.AddPolicy(CorsPolicyName, policy => ConfigureCors(policy, builder.Configuration)));

        services.AddProblemDetails(options => options.CustomizeProblemDetails = ProblemDetailsCustomization.Apply);
        services.AddExceptionHandler<ApiExceptionHandler>();
        services.AddControllers(mvc =>
            {
                mvc.Filters.Add<ValidationFilter>();
                mvc.Conventions.Add(new RouteTokenTransformerConvention(new KebabCaseParameterTransformer()));
            })
            .AddJsonOptions(json => json.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter()));
        services.ConfigureHttpJsonOptions(json => json.SerializerOptions.Converters.Add(new JsonStringEnumConverter()));
        services.AddApiVersioningSupport();                           // [versioning]
        services.Add{Project}OpenApi();
    }

    private static void ConfigurePipeline(WebApplication app)
    {
        app.UseExceptionHandler();
        app.UseStatusCodePages();
        app.Use(AddSecurityHeadersAsync);
        app.UseCorrelationId();
        if (!app.Environment.IsDevelopment())
        {
            app.UseHsts();
        }

        app.UseHttpsRedirection();
        app.UseCors(CorsPolicyName);
        if (app.Environment.IsDevelopment())
        {
            // Static files: must run before authentication, or the [auth] fallback policy answers /swagger with 401.
            app.UseSwaggerUI(o => { o.SwaggerEndpoint("/openapi/v1.json", "{Project} API"); o.RoutePrefix = SwaggerPath.TrimStart('/'); });
        }

        app.UseAuthentication();                                      // [auth]
        app.UseAuthorization();                                       // [auth]
        app.UseRateLimiter();                                         // [auth]

        app.MapControllers();
        app.MapDefaultEndpoints();
        if (app.Environment.IsDevelopment())
        {
            app.MapOpenApi();                                         // [auth]: .AllowAnonymous()
        }
    }
}
```

### Where every method `Program` calls is defined

| Call | File | Code in |
|---|---|---|
| `AddServiceDefaults`, `MapDefaultEndpoints` | `ServiceDefaults/Extensions.cs` | template (rule 07) |
| `Add{Project}Serilog`, `Add{Project}Logging`, `UseCorrelationId` | `Logging/Extensions/LoggingServiceCollectionExtensions.cs` | rule 05 |
| `AddAppOptions`, `DefaultConnectionName` | `Configuration/ConfigurationServiceCollectionExtensions.cs` | rule 05 |
| `AddRepository` | `Repository/RepositoryServiceCollectionExtensions.cs` | rule 04 |
| `AddServices` | `Services/ServicesServiceCollectionExtensions.cs` | rule 09 |
| `AddJwtAuth`, `AddAuthRateLimiting` [auth] | `API/Auth/AuthServiceCollectionExtensions.cs` | rule 08 |
| `AdminSeeder`, `SeedAdminAsync` [auth] | `API/Seed/AdminSeeder.cs`, `API/Seed/AdminSeederExtensions.cs` | rule 08 |
| `Add{Project}OpenApi` | `API/OpenApi/OpenApiServiceCollectionExtensions.cs` | this rule |
| `AddApiVersioningSupport`, `ApiVersionNames` [versioning] | `API/Versioning/` | this rule |
| `ProblemDetailsCustomization.Apply`, `ApiExceptionHandler` | `API/Errors/` | this rule |
| `ValidationFilter`, `KebabCaseParameterTransformer` | `API/Validation/`, `API/Routing/` | this rule |
| `MigrateDatabaseInDevelopmentAsync` | `API/Startup/DatabaseMigrationExtensions.cs` | below |
| `ConfigureCors`, `AddSecurityHeadersAsync` | private methods of `Program` | below |

### Private helpers in `Program` (exact)

```csharp
private static void ConfigureCors(CorsPolicyBuilder policy, IConfiguration configuration)
    => policy.WithOrigins(configuration.GetSection($"{CorsOptions.SectionName}:{nameof(CorsOptions.AllowedOrigins)}").Get<string[]>() ?? [])
        .AllowAnyHeader()
        .AllowAnyMethod();

// A JSON API never needs to be framed, sniffed or to load sub-resources. Swagger UI (Development only) needs its scripts.
private static Task AddSecurityHeadersAsync(HttpContext context, RequestDelegate next)
{
    IHeaderDictionary headers = context.Response.Headers;
    headers.XContentTypeOptions = "nosniff";
    headers.XFrameOptions = "DENY";
    headers["Referrer-Policy"] = "no-referrer";
    if (!context.Request.Path.StartsWithSegments(SwaggerPath))
    {
        headers.ContentSecurityPolicy = "default-src 'none'; frame-ancestors 'none'";
    }

    return next(context);
}
```

### `API/Startup/DatabaseMigrationExtensions.cs` (exact)

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;
using Microsoft.EntityFrameworkCore.Storage;
using {Project}.Infrastructure.Database;

namespace {Project}.API.Startup;

/// <summary>Applies EF Core migrations at startup in Development only; other environments migrate during deployment.</summary>
public static class DatabaseMigrationExtensions
{
    public static async Task MigrateDatabaseInDevelopmentAsync(this WebApplication app)
    {
        ArgumentNullException.ThrowIfNull(app);
        if (!app.Environment.IsDevelopment())
        {
            return;
        }

        await using AsyncServiceScope scope = app.Services.CreateAsyncScope();
        {Project}DbContext context = scope.ServiceProvider.GetRequiredService<{Project}DbContext>();

        // A missing database is normal on a first run. Probing for it here is logged by EF at Debug; letting MigrateAsync
        // run into it logs a connection Error even though the database is created right after, which confuses developers.
        IRelationalDatabaseCreator creator = context.GetService<IRelationalDatabaseCreator>();
        if (!await creator.ExistsAsync())
        {
            app.Logger.LogInformation("The database does not exist yet. Creating it and applying migrations (Development only).");
            await creator.CreateAsync();
        }

        await context.Database.MigrateAsync();
    }
}
```

## `API/appsettings.json`

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": { "Microsoft.AspNetCore": "Warning", "Microsoft.EntityFrameworkCore": "Warning" }
    }
  },
  "AllowedHosts": "localhost",
  "Cors": { "AllowedOrigins": [] },
  "Jwt": { "Issuer": "{project}-api", "Audience": "{project}-api", "ExpiryMinutes": 60 },
  "RateLimiting": { "AuthPermitsPerMinute": 10 }
}
```

(`Jwt` and `RateLimiting` only [auth].) `appsettings.Development.json` sets `Serilog:MinimumLevel:Default` to `Debug` and `Serilog:MinimumLevel:Override:Microsoft.EntityFrameworkCore.Database.Connection` to `Fatal` (a missing database on first run is expected; `MigrateDatabaseInDevelopmentAsync` logs it as Information, and a real connection failure still throws). Connection strings and secrets are **never** in appsettings files (rule 05).

## `API/Properties/launchSettings.json`

Two profiles. `https`: `https://localhost:{ApiHttpsPort};http://localhost:{ApiHttpPort}`. `http`: `http://localhost:{ApiHttpPort}`. The ports are picked per machine (rule 07, "Ports"). Both have `"launchBrowser": true`, `"launchUrl": "swagger"` and `ASPNETCORE_ENVIRONMENT=Development`.
