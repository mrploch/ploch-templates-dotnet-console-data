---
trigger: glob
description: "Integration tests: never validate a feature with itself; assert through CreateRootDbContext()"
globs: "**/*IntegrationTests/**/*.cs, **/*IntegrationTest*.cs"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-data plugin. Re-run the script to update; local edits are overwritten. -->

# Integration Testing Standards

Rules for writing and modifying integration tests built on the `Ploch.Data` integration-testing fixtures, in `ploch-data` itself or in an application that uses it. Applies to any test that inherits from `DataIntegrationTest<TDbContext>` or `GenericRepositoryDataIntegrationTest<TDbContext>`. An integration test that does not use those fixtures (a standalone migrations test, say) follows only the `writing-dotnet-tests` rule; `CreateRootDbContext()` and the repository helpers below do not exist there.

## Golden Rule — Do Not Validate a Feature Using the Feature Itself

When a test exercises a **write** operation via the Generic Repository (Add / Update / Delete / UoW.CommitAsync), do **not** use the Generic Repository to read the data back for the assertion phase. Doing so validates code that is under test with code that is under test.

**Validate with a plain `DbContext` obtained from the root service provider.** That is the only way to prove the entity was actually persisted and re-hydrated from the database, not served from the change tracker.

## The Three Roles of a DbContext in an Integration Test

A single test typically touches the database in three distinct phases. Choose the **right instance** for each phase:

| Phase | Purpose | Use |
|-------|---------|-----|
| **Arrange** | Seed data that is not part of the system under test | `DbContext` property (the base-class-provided instance) |
| **Act** | Exercise the feature under test | `CreateUnitOfWork()` / `CreateReadWriteRepositoryAsync<T, TId>()` / the specific repository interface being tested |
| **Assert** | Read back to verify the effect | `CreateRootDbContext()` — a fresh context from a new scope |

### Why a fresh DbContext is required for the Assert phase

- EF Core's `DbContext` is a **unit of work with an identity map**. Once an entity is tracked, subsequent queries against the same context can return the cached in-memory copy instead of re-hydrating from the database.
- The `ScopedServiceProvider` exposed by `DataIntegrationTest` resolves to the **same scoped instance** as the `DbContext` property and the scoped `Create*Repository*` helpers. Resolving a `DbContext` from it gives you the *already tracked* context, not a fresh one.
- `CreateUnitOfWork()` is different: `UnitOfWork<TDbContext>` creates its **own async DI scope and its own `DbContext`**, so it does not share the test's scoped context. Do not mix a scoped repository's writes with `CreateUnitOfWork().CommitAsync()` — the unit of work saves nothing for them.
- `CreateRootDbContext()` creates a brand-new context from `IDbContextFactory<TDbContext>` resolved from `RootServiceProvider`, outside any scope, sharing the same in-memory database. It is the correct way to get an isolated context; dispose it when done.

Failing to use a fresh context hides real bugs — missing column mappings, broken relational configuration, precision loss, incorrect audit handling, or entities that never actually reached the database.

## Required Pattern — Testing a Write Operation

```csharp
[Fact]
public async Task Delete_by_id_should_remove_entity()
{
    // Arrange — seed via the plain DbContext (this code is NOT under test).
    var ct = TestContext.Current.CancellationToken;
    var actualEntity = new TestEntity { Name = "ToDelete" };
    await DbContext.TestEntities.AddAsync(actualEntity, ct);
    await DbContext.SaveChangesAsync(ct);
    actualEntity.Id.Should().BeGreaterThan(0);

    // Clear the change tracker so the seeded entity is not tracked when the
    // tested operation runs. Without this, EF Core can short-circuit queries
    // and the DeleteAsync call may behave as if the entity were already loaded.
    DbContext.ChangeTracker.Clear();

    // Act — exercise the code under test (Generic Repository + Unit of Work).
    using var unitOfWork = CreateUnitOfWork();
    var repository = unitOfWork.Repository<TestEntity, int>();
    await repository.DeleteAsync(actualEntity.Id, ct);
    await unitOfWork.CommitAsync(ct);

    // Assert — verify via a fresh DbContext, NOT via the repository.
    await using var rootDbContext = CreateRootDbContext();
    var result = await rootDbContext.TestEntities.FindAsync([actualEntity.Id], ct);
    result.Should().BeNull();
}
```

### Checklist

- [ ] Arrange seeded data with the plain `DbContext` property (not the repository).
- [ ] Call `DbContext.ChangeTracker.Clear()` between Arrange and Act when the seeded entity would otherwise remain tracked — always required before testing delete-by-id.
- [ ] Create the Unit of Work or repository with the `Create*` helpers and dispose/commit as appropriate.
- [ ] Obtain the verification context via `CreateRootDbContext()`. Never use `ScopedServiceProvider.GetRequiredService<TDbContext>()` — it returns the already-tracked instance.
- [ ] Query for the result directly on the root DbContext's `DbSet<T>` (or `Set<T>()`), not through a repository or a UoW.

## When Testing a Read Operation

Reading is safer, but the same principle applies in reverse: **seed via the plain `DbContext`**, call `DbContext.ChangeTracker.Clear()`, then exercise the read through the repository. Without the clear, a repository sharing that context can return the seeded instances with navigations already populated by fixup, so a missing `Include` still passes. The assertion can use the value returned by the repository call — the repository itself is the code under test, and its return value *is* the observable output.

You may still want to cross-check with `CreateRootDbContext()` to confirm eager-loading actually hit the database (e.g. navigation collections populated with the right counts).

## Equivalency Assertions for Entities

When asserting that a retrieved entity matches an expected one, prefer FluentAssertions' `BeEquivalentTo` / `ContainEquivalentOf` over a chain of property-level assertions — but configure it correctly.

**Call `.WithEntityEquivalencyOptions()`** from `Ploch.Data.EFCore.IntegrationTesting.FluentAssertions` on the options lambda **when the test project uses FluentAssertions 8**. That package (4.0.1) requires FluentAssertions >= 8.10.0, which needs a commercial licence; a project that pins FluentAssertions to `7.2.0` cannot reference it (NU1605). Under the 7.2 pin, configure the same options inline instead:

```csharp
result.Should().BeEquivalentTo(expected, options => options
    .WithoutStrictOrdering()
    .IgnoringCyclicReferences()
    .Using<DateTimeOffset>(ctx => ctx.Subject.Should().BeCloseTo(ctx.Expectation, TimeSpan.FromMilliseconds(1)))
    .WhenTypeIs<DateTimeOffset>()
    // Audit properties (CreatedTime, ModifiedTime, AccessedTime) are DateTimeOffset?, which the handler above
    // does not match.
    .Using<DateTimeOffset?>(ctx =>
    {
        if (ctx.Subject.HasValue && ctx.Expectation.HasValue)
            ctx.Subject.Value.Should().BeCloseTo(ctx.Expectation.Value, TimeSpan.FromMilliseconds(1));
        else
            ctx.Subject.Should().Be(ctx.Expectation);
    })
    .WhenTypeIs<DateTimeOffset?>());
```

FluentAssertions 7.2 has no option for treating a `null` collection as equal to an empty one, which `WithEntityEquivalencyOptions` does. Under the 7.2 pin, build the expected object with the same `null`/empty shape the database load produces, or exclude that navigation and assert it separately.

With a licensed FluentAssertions 8:

```csharp
using Ploch.Data.EFCore.IntegrationTesting.FluentAssertions;

result.Should().BeEquivalentTo(expected,
    options => options.WithEntityEquivalencyOptions());
```

### What `WithEntityEquivalencyOptions` solves

| Problem | Why it happens | What the extension does |
|---------|---------------|------------------------|
| **Collection ordering** | Databases do not guarantee row order for navigation collections | `WithoutStrictOrdering()` — match by value, not position |
| **Cyclic navigation properties** | EF Core populates inverse back-references (`BlogPost.Tag.BlogPosts.BlogPost…`) | `IgnoringCyclicReferences()` — stop at detected cycles |
| **`DateTimeOffset` precision loss** | `SqLiteDbContextCreationLifecycle` stores `DateTimeOffset` as a binary-encoded `long` (`DateTimeOffsetToBinaryConverter`), truncating to 0.1 ms; .NET keeps 100 ns ticks. Max observed delta ≈ 78 µs | Applies a **1ms tolerance** (10× the max rounding error) on every `DateTimeOffset` comparison |
| **Null vs empty collections** | A navigation collection that was not eager-loaded is `null` when the entity does not initialise it (the `domain-model` rule requires `= []`, which makes it empty), while the expected object may hold an empty collection | A custom `IEquivalencyStep` (`NullEmptyCollectionEquivalencyStep`) treats `null` as equivalent to an empty collection |

### Combine with targeted exclusions, not with extra manual configuration

When EF Core loads an entity, it back-fills inverse navigation references (e.g. `Tag.BlogPosts`) that your in-memory test setup did not populate. Exclude the affected properties, then chain `WithEntityEquivalencyOptions`:

```csharp
result.Should().BeEquivalentTo(expected, options => options
    .Excluding(p => p.Tags)
    .Excluding(p => p.Categories)
    .WithEntityEquivalencyOptions());
```

For path-based exclusions (e.g. the nested inverse navigation `Tag.BlogPosts` but not `BlogPost.Tags`), use the member-info overload:

```csharp
options.Excluding(info => info.Path.EndsWith(".BlogPosts"))
       .WithEntityEquivalencyOptions()
```

Works the same way with collection assertions:

```csharp
posts.Should().ContainEquivalentOf(expected, options =>
    options.Excluding(p => p.Categories).WithEntityEquivalencyOptions());
```

### Do not reinvent the wheel

If an equivalency test is failing due to ordering, cycles, `DateTimeOffset` mismatches, or null-vs-empty collections in a project that can use FluentAssertions 8, **do not** manually add `WithoutStrictOrdering()`, `IgnoringCyclicReferences()`, custom `DateTimeOffset` comparers, or `.Using<IEnumerable>()` handlers. Call `WithEntityEquivalencyOptions()` instead. (Under the FluentAssertions 7.2 pin the inline options above are the only route.) If the method does not cover your case, extend the method rather than papering over it per-test.

## Quick Reference

| I want to... | Use |
|--------------|-----|
| Seed data for a test | The base-class `DbContext` property |
| Exercise the code under test | `CreateUnitOfWork()` / `Create*Repository*<T, TId>()` |
| Verify the effect on the database | `CreateRootDbContext()` |
| Clear tracking state between Arrange and Act | `DbContext.ChangeTracker.Clear()` |
| Compare an in-memory entity with a DB-loaded one | `.BeEquivalentTo(expected, o => o.WithEntityEquivalencyOptions())` (FluentAssertions 8); under the 7.2 pin, the inline options above (ordering, cycles, `DateTimeOffset` and `DateTimeOffset?` tolerance) |

## Anti-Patterns — Do Not Do These

- ❌ `var ctx = ScopedServiceProvider.GetRequiredService<TestDbContext>();` to validate a write — this is the already-tracked context shared with the `DbContext` property and the scoped repositories, not a fresh one.
- ❌ `repository.GetByIdAsync(id)` to verify a write done via the same (or another) repository.
- ❌ Manually constructing a new `DbContext` with a new `DbContextOptions` — it will not share the in-memory SQLite connection and will see an empty database.
- ❌ Manually chaining `WithoutStrictOrdering().IgnoringCyclicReferences()...` in each test when FluentAssertions 8 is available — use `WithEntityEquivalencyOptions()`.
- ❌ Using `.Using<IEnumerable>().WhenTypeIs<IEnumerable>()` to handle null-vs-empty collections — this creates a nested `BeEquivalentTo` call that loses all configured options (DateTimeOffset tolerance, cyclic reference handling). The `NullEmptyCollectionEquivalencyStep` in `WithEntityEquivalencyOptions()` handles this correctly within the pipeline.
- ❌ Comparing `DateTimeOffset` values with `.Should().Be()` after a SQLite round-trip — the stored value is truncated to 0.1 ms.

## Related References

These paths are in the [ploch-data](https://github.com/mrploch/ploch-data) repository, not in the repository you are working in:

- `DataIntegrationTest<TDbContext>` — `src/Data.EFCore.IntegrationTesting/DataIntegrationTest.cs`
- `GenericRepositoryDataIntegrationTest<TDbContext>` — `src/Data.GenericRepository/Data.GenericRepository.EFCore.IntegrationTesting/GenericRepositoryDataIntegrationTest.cs`
- `EntitiesEquivalencyOptionsExtensions.WithEntityEquivalencyOptions` — `src/Data.EFCore.IntegrationTesting.FluentAssertions/EntitiesEquivalencyOptionsExtensions.cs`
- Broader guide: `docs/integration-testing.md` in ploch-data
- Workspace-wide .NET testing conventions: the `writing-dotnet-tests` rule, installed next to this one
