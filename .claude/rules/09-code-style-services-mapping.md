# Rule 09 — Code style, services, Mapperly

General C# practice comes from the `csharp-dotnet` skill. The choices below are fixed so that every scaffold looks the same, and they win over that skill.

## Fixed C# choices

| Topic | Choice |
|---|---|
| Namespaces | File-scoped, matching the folder path. `using` directives above the namespace, System first |
| Dependency injection | **Explicit constructors** assigning `private readonly` fields named `_camelCase`. Don't use primary constructors on services, controllers, repositories or middleware. (Primary constructors are fine for `record` types.) |
| Classes | `sealed` unless designed for inheritance (`BaseRepository`, `EntityRepository`, `BaseEntityTypeConfiguration`, `ApiControllerBase`, `PagedQuery`, `PagedQueryValidator`, entities) |
| Visibility | Public: contracts, interfaces, services, repositories, controllers, options, exceptions. Internal: Mapperly mappers (including `BaseEntityMapper`) and EF configurations |
| DTOs/requests | Positional `sealed record` (`public sealed record UserDto(Guid Id, string Email, …)`). List queries are records with `init` properties (they derive from `PagedQuery`) |
| Async names | Service, auth and seeder methods end in `Async`. Repository and Unit of Work methods have no suffix (`Get`, `Insert`, `SaveChanges`) |
| Cancellation | Every async method takes `CancellationToken cancellationToken` as its **last** parameter and passes it down |
| `ConfigureAwait(false)` | Used in Services, Repository and Logging (library code); not in API |
| Dates and times | Chosen by meaning (rule 04): `DateTimeOffset` (stored as UTC) for every date+time value, `DateOnly` for a calendar date, `TimeOnly` for a time of day. Never `DateTime`. "Now" = injected `TimeProvider.GetUtcNow()` |
| `var` | **Only for built-in types** (`string`, `int`, `bool`, `long`, `double`, `decimal`, `char`, `byte`, `object`, … and arrays of them such as `string[]`; the compiler's IDE0007/IDE0008 result is authoritative: `var x = …`, `out var x`, `for (var i …)`, `foreach (var x in …)` for these). Every other type is written out: classes, records, structs (`Guid`, `DateTimeOffset`), collections, tuples, results of `await` and of method calls (`PageRequest request = new(…)`, `User user = await …`, `foreach (EntityEntry<BaseEntity> entry in …)`, `await using AsyncServiceScope scope`). Target-typed `new()` is the way to avoid repeating a long type. Lambda parameters stay implicit. This includes nullable built-ins (`var header = …` for a `string?`, `out var code`), `foreach (var argument in …)` over `object?` values, and built-in parts of a deconstruction (`(UserDto created, var etag) = …`). Parameters, fields and properties always keep their written type. `.editorconfig` enforces it (rule 02), and the snippets in the rules are already written this way |
| Null checks | `is null` / `is not null`. `ArgumentNullException.ThrowIfNull` / `ArgumentException.ThrowIfNullOrWhiteSpace` at public boundaries |
| Constants | No magic numbers or strings: limits in `Domain/Constraints`, messages in `Messages`, route/policy names in constants |
| XML docs | `<summary>` on every public type; on every controller action (it feeds OpenAPI), every options property and `SectionName`, and any public member whose name doesn't say what it does. Not required: constructors, and members of service/repository interfaces and their implementations that follow the standard shapes shown in rules 04 and 09 (`ListAsync`, `GetAsync`, `CreateAsync`, `Get`, `Insert`, …) |
| Comments | Explain *why*, never *what*. No commented-out code (except the vendor template in ServiceDefaults) |
| Length | Methods ≤ 30 lines, classes ≤ 200 lines; split by responsibility when exceeded |
| DRY, OOP, SOLID | Code follows DRY and the OOP/SOLID principles, so duplication is avoided as far as possible. Before writing a second copy of anything, move it to one place and reuse it: a base class (`BaseEntity`, `BaseRepository`, `BaseEntityTypeConfiguration`, `BaseValidator<T>`, `ApiControllerBase`), a shared helper or extension method, a constant, a generic type, or an interface with a single responsibility. Depend on abstractions (constructor-injected interfaces), keep each class to one responsibility (SRP), extend by adding types rather than editing working ones (OCP), keep derived types substitutable (LSP), keep interfaces small (ISP) and never `new` a collaborator inside a service (DIP). Prefer composition and small abstractions over copy-paste; don't add an abstraction that has only one use and no repeated code (YAGNI). Applies to tests too: shared setup goes in `TestSupport/` helpers (rule 06) |

## Services (`Services/{Feature}/`)

```csharp
/// <summary>Business operations for users.</summary>
public interface IUserService
{
    Task<PagedResult<UserDto>> ListAsync(UserListQuery query, CancellationToken cancellationToken);

    Task<UserDto> GetAsync(Guid id, CancellationToken cancellationToken);

    Task<UserDto> CreateAsync(CreateUserRequest request, CancellationToken cancellationToken);

    /// <param name="concurrencyToken">The caller's If-Match value (rule 03); must equal the stored RowVersion.</param>
    Task<UserDto> UpdateAsync(Guid id, Guid concurrencyToken, UpdateUserRequest request, CancellationToken cancellationToken);

    Task DeleteAsync(Guid id, Guid concurrencyToken, CancellationToken cancellationToken);
}
```

Implementation pattern (`public sealed class UserService : IUserService`):

```csharp
public UserService(IUnitOfWork unitOfWork, ILoggingService logger)          // [auth]: + IPasswordHasher<User>
{
    _unitOfWork = unitOfWork;
    _logger = logger;
}

public async Task<PagedResult<UserDto>> ListAsync(UserListQuery query, CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(query);
    PageRequest request = new(query.Page, query.PageSize, query.SortBy, query.SortDirection == SortDirection.Desc);
    PagedList<User> page = await _unitOfWork.Users.GetPaged(request, users => Filter(users, query), cancellationToken: cancellationToken)
        .ConfigureAwait(false);
    return new PagedResult<UserDto>(page.Items.Select(u => u.ToDto()).ToList(), query.Page, query.PageSize, page.TotalCount);
}

public async Task<UserDto> GetAsync(Guid id, CancellationToken cancellationToken)
    => (await FindAsync(id, cancellationToken).ConfigureAwait(false)).ToDto();

public async Task<UserDto> CreateAsync(CreateUserRequest request, CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(request);
    var email = EmailNormalizer.Normalize(request.Email);
    await EnsureEmailIsFreeAsync(email, excludeId: null, cancellationToken).ConfigureAwait(false);

    User user = request.ToEntity();
    user.Email = email;
    await _unitOfWork.Users.Insert(user, cancellationToken).ConfigureAwait(false);
    await _unitOfWork.SaveChanges(cancellationToken).ConfigureAwait(false);

    _logger.LogInformation("User {UserId} created", user.Id);
    return user.ToDto();
}

public async Task<UserDto> UpdateAsync(Guid id, Guid concurrencyToken, UpdateUserRequest request, CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(request);
    User user = await FindAsync(id, concurrencyToken, cancellationToken).ConfigureAwait(false);
    request.ApplyTo(user);                   // only the supplied (non-null) fields; see "Partial update" in rule 03
    await _unitOfWork.SaveChanges(cancellationToken).ConfigureAwait(false);
    _logger.LogInformation("User {UserId} updated", user.Id);
    return user.ToDto();
}

public async Task DeleteAsync(Guid id, Guid concurrencyToken, CancellationToken cancellationToken)
{
    User user = await FindAsync(id, concurrencyToken, cancellationToken).ConfigureAwait(false);
    _unitOfWork.Users.Delete(user);
    await _unitOfWork.SaveChanges(cancellationToken).ConfigureAwait(false);
    _logger.LogInformation("User {UserId} deleted", user.Id);
}

private async Task<User> FindAsync(Guid id, CancellationToken cancellationToken)
    => await _unitOfWork.Users.Get(id, cancellationToken: cancellationToken).ConfigureAwait(false)
        ?? throw new NotFoundException(nameof(User), id);

// Update/Delete: 404 first, then 412 when the caller's ETag is stale.
private async Task<User> FindAsync(Guid id, Guid concurrencyToken, CancellationToken cancellationToken)
{
    User user = await FindAsync(id, cancellationToken).ConfigureAwait(false);
    return user.RowVersion == concurrencyToken ? user : throw new PreconditionFailedException();
}

private static IQueryable<User> Filter(IQueryable<User> users, UserListQuery query)
{
    if (!string.IsNullOrWhiteSpace(query.Search))
    {
        var term = query.Search.Trim().ToLowerInvariant();
        users = users.Where(u => u.Email.ToLower().Contains(term)
            || u.FirstName.ToLower().Contains(term)
            || u.LastName.ToLower().Contains(term));
    }

    if (query.IsActive is not null)
    {
        users = users.Where(u => u.IsActive == query.IsActive);
    }

    return users;
}
```

### `Services/ServicesServiceCollectionExtensions.cs` (exact; one line per feature, alphabetical)

```csharp
using Microsoft.AspNetCore.Identity;                 // [auth]
using Microsoft.Extensions.DependencyInjection;
using {Project}.Domain.Entities;                     // [auth]
using {Project}.Services.Auth;                       // [auth]
using {Project}.Services.Users;

namespace {Project}.Services;

/// <summary>Registers the business services.</summary>
public static class ServicesServiceCollectionExtensions
{
    /// <summary>Registers every service as scoped (one per request, sharing the request's Unit of Work).</summary>
    public static IServiceCollection AddServices(this IServiceCollection services)
    {
        ArgumentNullException.ThrowIfNull(services);

        services.AddSingleton<IPasswordHasher<User>, PasswordHasher<User>>();   // [auth]
        services.AddScoped<IAuthService, AuthService>();                        // [auth]
        services.AddScoped<IUserService, UserService>();                        // add-feature inserts here, alphabetically
        return services;
    }
}
```
- Services never touch `HttpContext`, `ControllerBase`, `IActionResult` or the DbContext.

## Mapperly (`Services/{Feature}/{Entity}Mapper.cs`)

One static mapper per entity. `RequiredMappingStrategy.Target` plus `TreatWarningsAsErrors` makes any unmapped target member a build error, so every ignore is explicit:

### Shared `BaseEntity` ignores — declared once

The `BaseEntity` members (`Id`, `IsDeleted`, `CreatedAt`, `UpdatedAt`, `RowVersion`, plus `CreatedBy`/`UpdatedBy` [auth]) are set by EF Core and the DbContext, never by a request. They are ignored in one template mapping. Every mapping into an entity includes it with `[IncludeMappingConfiguration]` instead of repeating the ignores (verified on Mapperly 4.3.1 with `TreatWarningsAsErrors`).

`Contracts/Core/IEntityRequest.cs` (exact). Mapperly includes a configuration only when the request is assignable to its source type, so every `Create{Entity}Request` and `Update{Entity}Request` implements this marker:

```csharp
namespace {Project}.Contracts.Core;

/// <summary>Marks a request that is mapped into an entity, so the shared BaseEntity mapping rules apply to it.</summary>
public interface IEntityRequest;
```

`Services/Mapping/BaseEntityMapper.cs` (exact):

```csharp
using Riok.Mapperly.Abstractions;
using {Project}.Contracts.Core;
using {Project}.Domain.Core;

namespace {Project}.Services.Mapping;

/// <summary>Mapping rules shared by every entity mapper: BaseEntity members are never set from a request.</summary>
[Mapper(RequiredMappingStrategy = RequiredMappingStrategy.Target)]
internal static partial class BaseEntityMapper
{
    /// <summary>Configuration template only; included by entity mappers, never called.</summary>
    [MapperIgnoreTarget(nameof(BaseEntity.Id))]
    [MapperIgnoreTarget(nameof(BaseEntity.IsDeleted))]
    [MapperIgnoreTarget(nameof(BaseEntity.CreatedAt))]
    [MapperIgnoreTarget(nameof(BaseEntity.UpdatedAt))]
    [MapperIgnoreTarget(nameof(BaseEntity.RowVersion))]
    [MapperIgnoreTarget(nameof(BaseEntity.CreatedBy))]         // [auth]
    [MapperIgnoreTarget(nameof(BaseEntity.UpdatedBy))]         // [auth]
    public static partial void IgnoreBaseEntity(IEntityRequest source, BaseEntity target);
}
```

### Entity mapper (pattern)

```csharp
using Riok.Mapperly.Abstractions;
using {Project}.Contracts.Users;
using {Project}.Domain.Entities;
using {Project}.Services.Mapping;

namespace {Project}.Services.Users;

/// <summary>User entity / contract mapping (generated by Mapperly).</summary>
[Mapper(RequiredMappingStrategy = RequiredMappingStrategy.Target, EnumMappingStrategy = EnumMappingStrategy.ByName, AllowNullPropertyAssignment = false)]
[UseStaticMapper(typeof(BaseEntityMapper))]
internal static partial class UserMapper
{
    public static partial UserDto ToDto(this User user);

    [IncludeMappingConfiguration(nameof(@BaseEntityMapper.IgnoreBaseEntity))]
    [MapperIgnoreTarget(nameof(User.IsActive))]          // set by the service / default
    public static partial User ToEntity(this CreateUserRequest request);

    [IncludeMappingConfiguration(nameof(@BaseEntityMapper.IgnoreBaseEntity))]
    [MapperIgnoreTarget(nameof(User.Email))]             // fields the update does not change
    public static partial void ApplyTo(this UpdateUserRequest request, User user);
}
```

- Methods are always named `ToDto`, `ToEntity` and `ApplyTo`.
- **Partial update**: `Update{Entity}Request` properties are all nullable and `AllowNullPropertyAssignment = false` makes `ApplyTo` skip a `null` source property instead of overwriting the entity. Verified on Mapperly 4.3.1 with `TreatWarningsAsErrors`: `string?`, `bool?` and enum `?` sources onto non-nullable targets build without RMG diagnostics and skip `null` (the API test "PUT with only FirstName leaves the other fields unchanged" and a Services test per updatable field prove it in every scaffold). If another field type doesn't skip nulls, fix it with a private static conversion inside the mapper, never by hand-mapping in the service.
- Every entity mapper has `[UseStaticMapper(typeof(BaseEntityMapper))]`. Every `ToEntity`/`ApplyTo` starts with `[IncludeMappingConfiguration(nameof(@BaseEntityMapper.IgnoreBaseEntity))]`; the `@` tells Mapperly to resolve the full name in the other mapper. Never repeat a `BaseEntity` ignore in an entity mapper.
- Only feature-specific ignores follow, each with a trailing comment that says why.
- Both mistakes fail the build: a request without `IEntityRequest` gives `RMG093`, and a missing include gives `RMG012` for each BaseEntity member. No test is needed for them.
- `IgnoreBaseEntity` is generated code (`[GeneratedCode]`), so it adds nothing to coverage.
- [auth] `PasswordHash` is ignored on `ToEntity`/`ApplyTo` and set by the service after hashing. `Role` is mapped.
- No hand-written mapping code. When a value needs conversion, add a Mapperly `[MapProperty]` or a private static conversion method inside the mapper.
