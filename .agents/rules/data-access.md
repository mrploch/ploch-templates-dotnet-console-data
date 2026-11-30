---
trigger: glob
description: "Data access through Ploch.Data generic repositories and IUnitOfWork; DI registration; query patterns"
globs: "**/*.Data*/**/*.cs, **/Data/**/*.cs, **/Data.*/**/*.cs, **/*Repository*.cs, **/*DbContext*.cs, **/UseCases*/**/*.cs, **/Commands/**/*.cs"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-data plugin. Re-run the script to update; local edits are overwritten. -->

# Data Access Standards

Rules for consuming `Ploch.Data.GenericRepository` libraries in MrPloch projects. Verified against the published Ploch.Data 4.0.1 packages. Covers repository injection, Unit of Work usage, query reuse, and testing. For DbContext and entity configuration setup, see `data-project.md`. For entity design, see `domain-model.md`.

## Repository Interface Hierarchy

The `Ploch.Data.GenericRepository` package provides a layered interface hierarchy. Choose the most restrictive interface that satisfies the consumer's needs:

| Interface | Purpose | Use When |
|-----------|---------|----------|
| `IQueryableRepository<TEntity>` | Exposes `IQueryable<TEntity> Entities` and `GetPageQuery()` | Direct LINQ access needed (rare) |
| `IReadRepositoryAsync<TEntity>` | Read operations without typed ID: `GetAllAsync()`, `FindFirstAsync()`, `CountAsync()`, `GetPageAsync()` | Reading entities where ID type does not matter |
| `IReadRepositoryAsync<TEntity, TId>` | Adds `GetByIdAsync(TId id, ...)` | Reading entities by typed primary key |
| `IWriteRepositoryAsync<TEntity, TId>` | `AddAsync()`, `UpdateAsync()`, `DeleteAsync()` | Write-only access (uncommon) |
| `IReadWriteRepositoryAsync<TEntity, TId>` | Combines read + write | Full CRUD on one entity type, obtained from `unitOfWork.Repository<TEntity, TId>()` |

**Constraint:** All entities used with repositories **must** implement `IHasId<TId>` from `Ploch.Data.Model`.

## Choosing Between Repository and Unit of Work

### Direct Repository Injection

Inject read repositories (`IReadRepositoryAsync<TEntity, TId>`, `IReadRepositoryAsync<TEntity>`, `IQueryableRepository<TEntity>`) directly for **reads**:

```csharp
public class ListProfilesUseCase(IReadRepositoryAsync<SystemProfile, int> profileRepository)
{
    public async Task<IList<SystemProfile>> ExecuteAsync(CancellationToken ct = default)
    {
        return await profileRepository.GetAllAsync(cancellationToken: ct);
    }
}
```

- Prefer `IReadRepositoryAsync<TEntity, TId>` for read-only consumers.
- **Repositories never save.** `AddAsync`, `UpdateAsync` and `DeleteAsync` only stage changes in the repository's `DbContext`; something must call `SaveChangesAsync`.
- Do **not** write through a directly injected `IReadWriteRepositoryAsync<TEntity, TId>` and then call `IUnitOfWork.CommitAsync()`: `UnitOfWork<TDbContext>` opens its **own DI scope and `DbContext`**, so it does not see (or save) changes staged through repositories injected into the same scope. Take write repositories from `unitOfWork.Repository<TEntity, TId>()`.

### Unit of Work Injection

Inject `IUnitOfWork` for **every write**, including writes to a single entity type:
- `CommitAsync()` is the call that persists changes (`SaveChangesAsync` on the unit of work's own `DbContext`).
- Changes to several entity types made through `unitOfWork.Repository<,>()` are saved together in one `SaveChangesAsync` call.
- `RollbackAsync()` reloads tracked entries from the database; it does not roll back a database transaction.

```csharp
public class CreateProfileUseCase(IUnitOfWork unitOfWork)
{
    public async Task<int> ExecuteAsync(CreateProfileRequest request, CancellationToken ct = default)
    {
        var profileRepo = unitOfWork.Repository<SystemProfile, int>();
        var tagRepo = unitOfWork.Repository<SystemProfileTag, int>();

        var profile = new SystemProfile { Name = request.Name };
        await profileRepo.AddAsync(profile, ct);

        foreach (var tagName in request.Tags)
        {
            await tagRepo.AddAsync(new SystemProfileTag { Name = tagName }, ct);
        }

        await unitOfWork.CommitAsync(ct);
        return profile.Id;
    }
}
```

### IUnitOfWork API

```csharp
public interface IUnitOfWork : IDisposable
{
    IReadWriteRepositoryAsync<TEntity, TId> Repository<TEntity, TId>()
        where TEntity : class, IHasId<TId>;

    TRepository Repository<TRepository, TEntity, TId>()
        where TRepository : IReadWriteRepositoryAsync<TEntity, TId>
        where TEntity : class, IHasId<TId>;

    Task<int> CommitAsync(CancellationToken cancellationToken = default);
    Task RollbackAsync(CancellationToken cancellationToken = default);
}
```

## Read Operations

```csharp
var all = await repository.GetAllAsync(cancellationToken: ct);                    // all, or with a filter predicate
var active = await repository.GetAllAsync(p => p.IsActive, cancellationToken: ct);
var profile = await repository.GetByIdAsync(profileId, cancellationToken: ct);    // typed primary key
if (profile is null) return Result.NotFound();
var existing = await repository.FindFirstAsync(s => s.Name == serviceName, cancellationToken: ct);
var page = await repository.GetPageAsync(pageNumber: 1, pageSize: 20, sortBy: p => p.Name,
    query: p => p.IsActive, cancellationToken: ct);
var total = await repository.CountAsync(p => p.IsActive, ct);

// Eager loading: several read methods take onDbSet, a Func<IQueryable<T>, IQueryable<T>> for Include() calls.
var withTags = await repository.GetByIdAsync(profileId,
    onDbSet: q => q.Include(p => p.Tags).Include(p => p.Categories), cancellationToken: ct);
```

## Write Operations

All write operations are staged through repositories and persisted **only** by `IUnitOfWork.CommitAsync()`. Nothing is saved implicitly. In the examples below, `repository` is `unitOfWork.Repository<TEntity, TId>()`, followed by `await unitOfWork.CommitAsync(ct);`.

### Add

```csharp
var entity = new SystemProfile { Name = "New Profile" };
await repository.AddAsync(entity, ct);
// entity.Id is populated after unitOfWork.CommitAsync()
```

### AddRange

```csharp
var entities = new[] { new Tag { Name = "A" }, new Tag { Name = "B" } };
await repository.AddRangeAsync(entities, ct);
```

### Update

```csharp
var existing = await repository.GetByIdAsync(id, cancellationToken: ct)
               ?? throw EntityNotFoundException.Create<SystemProfile, int>(id);
existing.Name = "Updated Name";
await repository.UpdateAsync(existing, ct);
```

`UpdateAsync` loads the tracked entity by id and copies **every scalar** from the argument, so pass a fully populated entity (fetch, modify, update). It throws `EntityNotFoundException` when the id does not exist.

### Delete

By entity or by ID:

```csharp
await repository.DeleteAsync(entity, ct);
await repository.DeleteAsync(entityId, ct); // throws EntityNotFoundException if the id does not exist
```

### Upsert Pattern

Check-then-add-or-update when a unique constraint exists beyond the primary key:

```csharp
var repository = unitOfWork.Repository<Entity, int>();
var existing = await repository.FindFirstAsync(s => s.Name == name, cancellationToken: ct);
if (existing != null)
{
    existing.Value = newValue;
    await repository.UpdateAsync(existing, ct);
}
else
{
    await repository.AddAsync(new Entity { Name = name, Value = newValue }, ct);
}
await unitOfWork.CommitAsync(ct);
```

The check and the insert are not atomic: two concurrent callers with the same `Name` can both see "not found" and both call `AddAsync`. Back the check with a unique index (`builder.HasIndex(e => e.Name).IsUnique()`) so the second commit fails with a `DataUpdateException` instead of writing a duplicate, then handle that conflict. Retry the whole upsert once in a **new** scope: the failed `DbContext` still tracks the rejected entity, so retrying in the same unit of work fails again. On the retry the read finds the winner's row and takes the update branch.

```csharp
try
{
    await UpsertAsync(name, newValue, ct); // the block above, in its own scope and unit of work
}
catch (DataUpdateException ex) when (IsUniqueKeyViolation(ex))
{
    // Log neither the key nor the exception: see Error Handling.
    logger.LogWarning("[EntityService] Upsert conflicted with a concurrent insert; retrying once");
    await UpsertAsync(name, newValue, ct);
}

// Only a unique-key violation means a concurrent insert won; every other save failure must propagate.
static bool IsUniqueKeyViolation(DataUpdateException ex) =>
    ex.GetBaseException() switch
    {
        SqliteException { SqliteExtendedErrorCode: 2067 or 1555 } => true, // SQLITE_CONSTRAINT_UNIQUE / _PRIMARYKEY
        SqlException { Number: 2601 or 2627 } => true,                     // SQL Server duplicate key
        _ => false,
    };
```

Where a single atomic statement is acceptable, use the provider's upsert instead (`INSERT ... ON CONFLICT` on SQLite and PostgreSQL, `MERGE` on SQL Server) through raw SQL; it bypasses the repository and auditing, so keep it in a custom repository. `INSERT ... ON CONFLICT` is atomic, but a plain SQL Server `MERGE` is not: two concurrent statements can both take the `WHEN NOT MATCHED` branch for the same absent key, and one fails on the unique index. Put the hint on the target table and end the statement with `;` (`MERGE <Table> WITH (HOLDLOCK) AS target USING ... ;`). Serialisable range locks can still deadlock concurrent writers: raw SQL throws `SqlException { Number: 1205 }` directly (not a `DataUpdateException`), so retry that.

## Reusable Queries (Specification Pattern Not Available)

**`Ploch.Data.GenericRepository.EFCore.Specification` is not published for Ploch.Data 4.0.1** (source only, [ploch-data#168](https://github.com/mrploch/ploch-data/issues/168)), so `GetAllBySpecificationAsync` / `GetBySpecificationAsync` are not available. Encapsulate reusable query logic with the repository arguments or a custom repository:

```csharp
public static class ProfileQueries
{
    public static Expression<Func<SystemProfile, bool>> NameContains(string text) =>
        p => p.Name.Contains(text);

    public static IQueryable<SystemProfile> WithTagsAndActions(IQueryable<SystemProfile> query) =>
        query.Include(p => p.Tags).Include(p => p.Actions!).ThenInclude(a => a.ApplicationMatching);
}

var profiles = await repository.GetAllAsync(
    ProfileQueries.NameContains(nameFilter),
    onDbSet: ProfileQueries.WithTagsAndActions,
    cancellationToken: ct);
```

- Keep shared predicates and `onDbSet` include chains in a `Queries` folder/namespace within the consuming project (e.g. `UseCases/Queries/`).
- For query logic that does not fit `query`/`onDbSet`, add a method to a custom repository (see [Custom Repository Registration](#custom-repository-registration)).
- Do not reference the unpublished Specification package from an application, and do not add a `ProjectReference` to the ploch-data source to get it.

## DI Registration

### Standard Registration

In the Data project's `ServiceCollectionRegistrations` class, call `AddRepositories<TDbContext>()` (namespace `Ploch.Data.GenericRepository.EFCore`) after registering the DbContext:

```csharp
public static IServiceCollection AddDataServices(
    this IServiceCollection services,
    Action<DbContextOptionsBuilder> configureOptions,
    IConfiguration configuration)
{
    return services
        .AddDbContext<{Product}DbContext>(configureOptions)
        .AddRepositories<{Product}DbContext>(configuration);
}
```

This single call registers, all **scoped** unless stated:
- `IQueryableRepository<TEntity>` as `QueryableRepository<TEntity>`
- `IReadRepositoryAsync<TEntity>` as `ReadRepositoryAsync<TEntity>`
- `IReadRepositoryAsync<TEntity, TId>` as `ReadRepositoryAsync<TEntity, TId>`
- `IWriteRepositoryAsync<TEntity, TId>` and `IReadWriteRepositoryAsync<TEntity, TId>` as `ReadWriteRepositoryAsync<TEntity, TId>`
- the synchronous `IReadRepository`/`IReadWriteRepository` equivalents
- `IUnitOfWork` as `UnitOfWork<TDbContext>`
- `DbContext` (transient, resolving `TDbContext`), `IAuditEntityHandler` and a no-op `IUserInfoProvider` (singletons)
- `RepositoriesConfiguration` bound from the `RepositoriesConfiguration` configuration section

It does **not** register the DbContext itself or `IDbContextFactory<TDbContext>`.

### One-Call Registration

To register the DbContext and the repositories together, use `AddDbContextWithRepositories`:

| Need | Call | Package |
|------|------|---------|
| SQLite or SQL Server, connection string from `ConnectionStrings:DefaultConnection` (or a `Func<string?>`) | `services.AddDbContextWithRepositories<TDbContext>(...)` | `Ploch.Data.GenericRepository.EFCore.SqLite` or `...EFCore.SqlServer` (namespace `Ploch.Data.GenericRepository.EFCore.DependencyInjection`) |
| Full control of the options, with a creation lifecycle | `services.AddDbContextWithRepositories<TDbContext, TLifecycle>(Action<DbContextOptionsBuilder>, IConfiguration?)` | `Ploch.Data.GenericRepository.EFCore` |

### ServicesBundle Registration

Ploch.Data 4.0.1 ships **no** `GenericRepositoriesServicesBundle<TDbContext>`. For applications using the `ServicesBundle` pattern from `Ploch.Common.DependencyInjection`, write a bundle that calls the registration API above:

```csharp
public class MyDataBundle : ServicesBundle
{
    public override void DoConfigure() =>
        Services.AddDbContext<MyDbContext>(options => options.UseSqlite(
                    Configuration.RequiredNotNull().GetConnectionString("DefaultConnection")))
                .AddRepositories<MyDbContext>(Configuration);
}
```

Register in application startup:

```csharp
services.AddServicesBundle(new MyDataBundle(), configuration);
```

### Custom Repository Registration

When extending the base repository with domain-specific logic, register the custom type with `AddCustomReadWriteAsyncRepository` after `AddRepositories`. It maps the custom interface and every generic repository interface for that entity to the custom type, so `unitOfWork.Repository<TEntity, TId>()` also returns it:

```csharp
public interface ICustomListsRepository : IReadWriteRepositoryAsync<List, int>;

public class CustomListsRepository(DbContext dbContext, IAuditEntityHandler auditEntityHandler)
    : ReadWriteRepositoryAsync<List, int>(dbContext, auditEntityHandler), ICustomListsRepository
{
    public override async Task UpdateAsync(List entity, CancellationToken ct = default)
    {
        // Custom logic before update
        await base.UpdateAsync(entity, ct);
    }
}

// Registration
services.AddCustomReadWriteAsyncRepository<ICustomListsRepository, CustomListsRepository, List, int>();

// Retrieve it through the unit of work so it shares the unit of work's DbContext
var lists = unitOfWork.Repository<ICustomListsRepository, List, int>();
```

## Error Handling

`IUnitOfWork.CommitAsync()` wraps EF Core save failures in exceptions from `Ploch.Data.GenericRepository` (namespace `Ploch.Data.GenericRepository.Exceptions`); repository reads do **not** wrap EF Core exceptions.

| Exception | When | Handling |
|-----------|------|----------|
| `EntityNotFoundException` | `UpdateAsync` / `DeleteAsync(id)` for an id that does not exist | Return not-found |
| `DataUpdateConcurrencyException` (derives from `DataUpdateException`) | Optimistic concurrency violation in `CommitAsync()` | Retry or notify user |
| `DataUpdateException` (derives from `DataAccessException`) | Any other save failure in `CommitAsync()` | Log and return error result |

Catch `DataUpdateConcurrencyException` before `DataUpdateException`. Return a fixed public message: `ToMinimalApiResult()` sends `Result` errors to the HTTP client. **Never log a save failure's exception or message**: SQL Server's duplicate-key (2601/2627), truncation (2628) and conversion (245) messages quote the offending value, which can be personal data (SQLite names only the table and column). Log the provider's exception type and error number instead.

```csharp
try
{
    await unitOfWork.CommitAsync(ct);
}
catch (DataUpdateConcurrencyException)
{
    logger.LogWarning("[UpdateProfileUseCase] Profile {ProfileId} was changed by another user", profileId);
    return Result.Conflict("The profile was changed by someone else. Reload it and try again.");
}
catch (DataUpdateException ex) when (IsUniqueKeyViolation(ex)) // see Upsert Pattern
{
    logger.LogWarning("[UpdateProfileUseCase] Profile {ProfileId} conflicts with an existing unique value", profileId);
    return Result.Conflict("Another profile already uses that value.");
}
catch (DataUpdateException ex)
{
    var cause = ex.GetBaseException();   // its message can quote column values: log only the type and number
    logger.LogError("[UpdateProfileUseCase] Failed to save profile {ProfileId}: {Cause} {ErrorNumber}", profileId,
        cause.GetType().Name, (cause as SqlException)?.Number ?? (cause as SqliteException)?.SqliteExtendedErrorCode);
    return Result.Error("The profile could not be saved.");
}
```

## Testing with Repositories

### Integration Test Setup

Derive integration tests from `GenericRepositoryDataIntegrationTest<TDbContext>` (package `Ploch.Data.GenericRepository.EFCore.IntegrationTesting`: in-memory SQLite, real DI registrations) and follow the **integration-testing** rule. Do not hand-build a fixture with `UseInMemoryDatabase` and `new ReadWriteRepositoryAsync<...>(DbContext)`: the in-memory provider hides relational behaviour.

### Unit Testing with Mocks

Mock the narrowest interface the use case takes. When mocking a repository method, pass `It.IsAny<...>()` for every optional parameter (`query`, `onDbSet`, `cancellationToken`): an expression tree cannot omit optional arguments.

```csharp
[Fact]
public async Task ExecuteAsync_should_add_the_profile_and_commit()
{
    var mockUow = new Mock<IUnitOfWork>();
    var mockRepo = new Mock<IReadWriteRepositoryAsync<SystemProfile, int>>();
    mockUow.Setup(u => u.Repository<SystemProfile, int>()).Returns(mockRepo.Object);
    mockUow.Setup(u => u.CommitAsync(It.IsAny<CancellationToken>())).ReturnsAsync(1);

    var useCase = new CreateProfileUseCase(mockUow.Object);
    await useCase.ExecuteAsync(new CreateProfileRequest("Test", Tags: []), TestContext.Current.CancellationToken);

    mockRepo.Verify(r => r.AddAsync(It.IsAny<SystemProfile>(), It.IsAny<CancellationToken>()), Times.Once);
    mockUow.Verify(u => u.CommitAsync(It.IsAny<CancellationToken>()), Times.Once);
}
```

## Application Layer Patterns

### Use Case Pattern

Encapsulate a single business operation in a use case class. Inject the narrowest repository interface needed:

```csharp
public class GetProfileDetailsUseCase(
    IReadRepositoryAsync<SystemProfile, int> profileRepository,
    ILogger<GetProfileDetailsUseCase> logger)
{
    public async Task<Result<ProfileDetails>> ExecuteAsync(int profileId, CancellationToken ct = default)
    {
        var profile = await profileRepository.GetByIdAsync(profileId, cancellationToken: ct);
        if (profile is null)
        {
            logger.LogDebug("[GetProfileDetailsUseCase] Profile {ProfileId} not found", profileId);
            return Result.NotFound();
        }

        return Result.Success(MapToDetails(profile));
    }
}
```

### Storage/Service Pattern

For infrastructure services that persist state, inject `IUnitOfWork`:

```csharp
public class DbStateStorage(IUnitOfWork unitOfWork) : IStateStorage
{
    public async Task SaveStateAsync(IEnumerable<ServiceInfo> services, CancellationToken ct = default)
    {
        var repository = unitOfWork.Repository<KnownService, int>();

        // Compare names the way the database does, or the dictionary misses a row the query returned and the insert
        // hits the unique index. OrdinalIgnoreCase matches a case-insensitive SQL Server collation only for ASCII
        // names (collations are linguistic); SQL Server '=' ignores trailing spaces, so Key trims ' ' (spaces only).
        // SQLite's default BINARY collation: Ordinal, no trim. Non-ASCII names: compare a normalised key column.
        var nameComparer = StringComparer.OrdinalIgnoreCase;
        static string Key(string name) => name.TrimEnd(' ');

        // One entry per name (last wins), so the loop never stages two writes for one row: an entity staged
        // with AddAsync has no generated ID until CommitAsync, so UpdateAsync cannot be used on it.
        var serviceList = services.GroupBy(s => Key(s.Name), nameComparer).Select(g => g.Last()).ToList();
        var names = serviceList.Select(s => s.Name).ToList();

        // One query for all existing rows. Name has a unique index, so a duplicate key here means bad data.
        var existingByName = (await repository.GetAllAsync(s => names.Contains(s.Name), cancellationToken: ct))
            .ToDictionary(s => Key(s.Name), nameComparer);

        foreach (var service in serviceList)
        {
            if (existingByName.TryGetValue(Key(service.Name), out var existing))
            {
                existing.Status = service.Status;
                await repository.UpdateAsync(existing, ct);
            }
            else
            {
                await repository.AddAsync(MapToEntity(service), ct);
            }
        }

        await unitOfWork.CommitAsync(ct);
    }
}
```

This example is last-writer-wins for one writer at a time. If saves can overlap, two inserts of the same new name race on the unique index: retry in a fresh unit of work from a new DI scope (`IServiceScopeFactory`), as in [Upsert Pattern](#upsert-pattern). A concurrency token catches an update based on a row read *before* another save committed: SQL Server generates one with `[Timestamp]`; on SQLite use an application-managed `[ConcurrencyCheck]` property changed on every update. Neither orders snapshots: if an older snapshot must never replace a newer state, store its timestamp or sequence number and make the write itself conditional, in one statement (`ExecuteUpdateAsync` filtered on `Sequence < incoming`, which bypasses the change tracker), or compare the stored sequence before saving, save with the sequence as the concurrency token, and after a conflict re-read in a fresh scope and compare again. Comparing without the token is not enough: two overlapping saves can both pass the check.

## Quick Reference

| I want to... | Use |
|--------------|-----|
| Read entities | `IReadRepositoryAsync<TEntity, TId>` |
| Write (one or several entity types) | `IUnitOfWork` → `Repository<TEntity, TId>()` → `CommitAsync()` |
| Encapsulate a complex query | Shared `query` predicates and `onDbSet` include chains, or a custom repository (Specifications are not published) |
| Register all repositories | `services.AddRepositories<TDbContext>(configuration)` |
| Register DbContext and repositories in one call | `services.AddDbContextWithRepositories<TDbContext>(...)` |
| Register with ServicesBundle | Inherit `ServicesBundle` and call `AddDbContext` + `AddRepositories` in `DoConfigure()` |
| Add custom repository logic | Inherit `ReadWriteRepositoryAsync<TEntity, TId>`, register with `AddCustomReadWriteAsyncRepository` |
| Test the data layer | `GenericRepositoryDataIntegrationTest<TDbContext>` (see the integration-testing rule) |
