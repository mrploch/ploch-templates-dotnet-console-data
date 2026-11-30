---
trigger: glob
description: "Data project (DbContext, entity configurations) standards"
globs: "**/*.Data/**, **/Data/**, **/*.Data.csproj"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-data plugin. Re-run the script to update; local edits are overwritten. -->

# Data Project Standards

Rules for creating and structuring EF Core Data projects in MrPloch repositories. A Data project contains the `DbContext`, entity type configurations, and DI registration for a domain model.

## Project Structure

```
src/
  Data/
    Configurations/
      {Entity}Configuration.cs        # One per entity
    {Product}DbContext.cs              # The DbContext class
    ServiceCollectionRegistrations.cs  # DI extension methods
    Ploch.{Product}.Data.csproj        # Project file
```

- **Project name:** `Ploch.{Product}.Data` (e.g. `Ploch.Lists.Data`, `Ploch.Tools.SystemProfiles.Data`).
- **Namespace:** `Ploch.{Product}.Data`.
- Entity configurations go in a `Configurations` subfolder with namespace `Ploch.{Product}.Data.Configurations`.
- The project **must** reference the corresponding Model project, `Ploch.{Product}.Model` (see [`project-naming.md`](./project-naming.md) — singular `Model` is mandatory).

## Project File (.csproj)

Required package references:
- `Microsoft.EntityFrameworkCore` — always required.
- `Microsoft.EntityFrameworkCore.Relational` — if using relational-specific features (e.g. `ToTable`, `HasColumnType`, `HasDefaultValueSql`).

Optional references:
- `Ploch.Data.GenericRepository.EFCore` or `Ploch.Data.EFCore` — for generic repository and Unit of Work integration.
- `Microsoft.EntityFrameworkCore.Proxies` — only if lazy loading proxies are required.

## DbContext Class

### Naming

- Name the class `{Product}DbContext` (e.g. `ListsDbContext`, `SystemProfilesDbContext`, `EditorConfigDbContext`).

### Constructors

```csharp
public class {Product}DbContext : DbContext
{
    protected {Product}DbContext()
    { }

    public {Product}DbContext(DbContextOptions<{Product}DbContext> options) : base(options)
    { }
}
```

- Include a `protected` parameterless constructor for EF Core tooling (migrations, design-time factory).
- The primary constructor takes `DbContextOptions<TContext>` — always use the strongly-typed generic variant, not `DbContextOptions`.
- If the project uses ASP.NET Identity, inherit from `IdentityDbContext<TUser>` instead of `DbContext`.

### DbSet Properties

- Declare a `DbSet<TEntity>` property for **every entity** that should be directly queryable.
- Use plural names for DbSet properties (e.g. `Lists`, `ListItems`, `SystemProfiles`).
- Include DbSet properties for derived types in TPH hierarchies if they need to be queried directly.
- Declare them as expression-bodied `Set<TEntity>()` properties. An auto-property (`{ get; set; }`) is never initialised in the constructor, so with nullable reference types it raises CS8618, which fails the build when warnings are errors.

```csharp
public DbSet<List> Lists => Set<List>();
public DbSet<ListItem> ListItems => Set<ListItem>();
```

### OnModelCreating

- **Always** use assembly scanning — do not configure entities inline.
- Call `base.OnModelCreating()` first, then apply configurations. EF Core configuration is last-one-wins, so this order lets the application's configurations override the base mappings (required when inheriting from `IdentityDbContext`; harmless for plain `DbContext`).

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
    modelBuilder.ApplyConfigurationsFromAssembly(typeof({Product}DbContext).Assembly);
}
```

### Audit Timestamp Tracking

If any entities implement `IHasAuditProperties` or `IHasAuditTimeProperties`, override `SaveChanges(bool)` and `SaveChangesAsync(bool, CancellationToken)` to set the timestamps. EF Core routes the other overloads (`SaveChanges()`, `SaveChangesAsync(CancellationToken)`) through these two, so overriding only the parameterless ones would let a caller of the `bool` overloads skip the timestamps:

```csharp
public override int SaveChanges(bool acceptAllChangesOnSuccess)
{
    SetAuditTimestamps();
    return base.SaveChanges(acceptAllChangesOnSuccess);
}

public override Task<int> SaveChangesAsync(bool acceptAllChangesOnSuccess, CancellationToken cancellationToken = default)
{
    SetAuditTimestamps();
    return base.SaveChangesAsync(acceptAllChangesOnSuccess, cancellationToken);
}

private void SetAuditTimestamps()
{
    var now = DateTimeOffset.UtcNow;
    foreach (var entry in ChangeTracker.Entries<IHasAuditTimeProperties>())
    {
        switch (entry.State)
        {
            case EntityState.Added:
                entry.Entity.CreatedTime = now;
                entry.Entity.ModifiedTime = now;
                break;
            case EntityState.Modified:
                entry.Entity.ModifiedTime = now;
                break;
        }
    }
}
```

## Entity Type Configurations

### One Class Per Entity

- Create one configuration class per entity implementing `IEntityTypeConfiguration<TEntity>`.
- Name the class `{Entity}Configuration` (e.g. `ListConfiguration`, `ProjectConfiguration`).
- Mark the class as `public` — configurations are referenced directly by provider projects and
  unit tests, so they are part of the Data project's supported surface. This is a deliberate
  workspace decision; do not "correct" it to `internal` on an analyser's or reviewer's advice.

```csharp
public class ListConfiguration : IEntityTypeConfiguration<List>
{
    public void Configure(EntityTypeBuilder<List> builder)
    {
        // Configuration here
    }
}
```

### What to Configure

**Always configure in Fluent API (in the configuration class):**
- Relationships (`HasOne`, `HasMany`, `WithOne`, `WithMany`).
- Delete behaviour (`OnDelete`) — always set explicitly; do not rely on EF Core conventions.
- Discriminators for TPH inheritance (`HasDiscriminator`).
- Indexes (`HasIndex`).
- Many-to-many join tables (`HasMany(...).WithMany(...)`).
- Enum-to-string conversions (`HasConversion<string>()`).

**Prefer Data Annotations on the entity (in the Model project):**
- `[Key]` for primary keys (when not following EF Core naming conventions).
- `[Required]` for required properties.
- `[MaxLength]` for string length constraints.

**Do not duplicate** — if a constraint is expressed via a Data Annotation on the entity, do not repeat it in the Fluent API configuration.

### Relationship Configuration Patterns

```csharp
// One-to-many
builder.HasMany(e => e.Items)
       .WithOne(e => e.List)
       .OnDelete(DeleteBehavior.Cascade);

// Many-to-many
builder.HasMany(e => e.Tags)
       .WithMany(e => e.SystemProfiles);

// Optional relationship between two entity types (an Item may have no Category).
// For a relationship from a type to itself, use the self-referential pattern below instead.
builder.HasOne(e => e.Category)
       .WithMany(c => c.Items)
       .IsRequired(false)
       .OnDelete(DeleteBehavior.SetNull);

// Self-referential hierarchy (for entities implementing IHierarchicalParentChildrenComposite).
// Restrict, not Cascade or SetNull: SQL Server rejects multiple cascade paths on a self-reference.
builder.HasOne(e => e.Parent)
       .WithMany(e => e.Children)
       .IsRequired(false)
       .OnDelete(DeleteBehavior.Restrict);
```

### TPH Discriminator Pattern

For entity inheritance hierarchies, configure the discriminator in the base entity's configuration:

```csharp
builder.HasDiscriminator<string>("discriminator_column")
       .HasValue<DerivedTypeA>(nameof(DerivedTypeA))
       .HasValue<DerivedTypeB>(nameof(DerivedTypeB));
```

### Enum Conversion Pattern

Store enums as strings for readability:

```csharp
builder.Property(e => e.Status)
       .IsRequired()
       .HasConversion<string>()
       .HasMaxLength(32);
```

## DI Registration

- Create a static class `ServiceCollectionRegistrations` (or `ServiceCollectionRegistration`) with extension methods.
- Register the DbContext and optionally the generic repositories from `ploch-data`.

```csharp
public static class ServiceCollectionRegistrations
{
    public static IServiceCollection AddDataServices(
        this IServiceCollection services,
        Action<DbContextOptionsBuilder> configureOptions,
        IConfiguration configuration)
    {
        return services
            .AddDbContext<{Product}DbContext>(configureOptions)
            .AddRepositories<{Product}DbContext>(configuration);
    }
}
```

- The `AddRepositories<TContext>()` method comes from `Ploch.Data.GenericRepository.EFCore` and registers the generic repository and Unit of Work. See `data-access.md` for the full repository and Unit of Work consumption patterns.
- If generic repositories are not needed, register just the DbContext.

## Naming Summary

| Item | Naming Pattern | Example |
|------|---------------|---------|
| Project | `Ploch.{Product}.Data` | `Ploch.Lists.Data` |
| DbContext | `{Product}DbContext` | `ListsDbContext` |
| Configuration | `{Entity}Configuration` | `ListConfiguration` |
| DI class | `ServiceCollectionRegistrations` | — |
| DI method | `Add{Product}DataServices` or `AddDataServices` | `AddDataServices` |
| DbSet property | Plural entity name | `Lists`, `ListItems` |
