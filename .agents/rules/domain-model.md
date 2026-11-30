---
trigger: glob
description: "Domain model POCOs: IHasId<TId>, Ploch.Data.Model interfaces, singular names"
globs: "**/*.Model/**/*.cs, **/Model/**/*.cs"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-data plugin. Re-run the script to update; local edits are overwritten. -->

# Domain Model Standards

Domain entities in MrPloch projects are **simple POCO types** that implement interfaces from the `Ploch.Data.Model` package to standardise common property names. This enables reusable UI components, generic repository operations, and consistent API shapes across projects.

## Core Principle

- Entities **must** implement `Ploch.Data.Model` interfaces for any common property (`Id`, `Name`, `Title`, `Description`, `Contents`, etc.) rather than defining these properties ad-hoc.
- Entities are plain data carriers — no business logic in entity classes.

## Required Interface Usage

| Property | Interface | Notes |
|----------|-----------|-------|
| `Id` | `IHasId<TId>` | Every entity must implement this. Default `TId` is `int`; use `Guid` or `string` where appropriate. |
| `Name` | `INamed` | For entities with a name. Use `INamedReadOnly` if the name should not be settable. |
| `Title` | `IHasTitle` | For entities with a title. Use `IHasTitleReadOnly` for read-only. |
| `Description` | `IHasDescription` | Nullable `string?`. |
| `Contents` | `IHasContents` | Nullable `string?` for textual content. |
| `Notes` | `IHasNotes` | Nullable `string?`. |
| `Value` | `IHasValue<TValue>` | For entities that hold a typed value. |

## Audit Properties

- Use `IHasAuditProperties` for entities that need full audit tracking (`CreatedTime`, `ModifiedTime`, `AccessedTime`, `CreatedBy`, `LastModifiedBy`, `LastAccessedBy`).
- Use `IHasAuditTimeProperties` if only timestamps are needed (no user tracking).
- Use individual interfaces (`IHasCreatedTime`, `IHasModifiedBy`, etc.) if only specific audit fields are needed.

## Common Base Types

- **Category entities** must inherit from `Category<TCategory, TId>` (or `Category<TCategory>` for `int` IDs) from `Ploch.Data.Model.CommonTypes`. Do not create custom category classes from scratch — the base type provides `Id`, `Name`, `Parent`, and `Children` with the correct hierarchical structure.
- **Tag entities** must inherit from `Tag<TId>` (or `Tag` for `int` IDs) from `Ploch.Data.Model.CommonTypes`. The base type provides `Id`, `Name`, and `Description`.

## Hierarchical Entities

- For tree structures (parent/children of the same type), implement `IHierarchicalParentChildrenComposite<TEntity>`.
- For entities that only need a parent reference, use `IHierarchicalWithParent<TParent>` or `IHierarchicalWithParentComposite<TParent>` (self-referential).
- For entities that only need children, use `IHierarchicalWithChildren<TChildren>` or `IHierarchicalWithChildrenComposite<TChildren>` (self-referential).
- Mark `Parent` and `Children` navigation properties as `virtual` for EF Core lazy loading support.

## Categorisation and Tagging

- Entities with categories must implement `IHasCategories<TCategory>` (or `IHasCategories<TCategory, TCategoryId>` for non-`int` IDs). The `TCategory` type must inherit from `Category<TCategory, TCategoryId>`.
- Entities with tags must implement `IHasTags<TTag>` (or `IHasTags<TTag, TTagId>` for non-`int` IDs). The `TTag` type must inherit from `Tag<TTagId>`.

## Entity Style Rules

- Entities are **classes** (not records), unless there is a specific reason for value semantics.
- Use auto-properties with `{ get; set; }`.
- Use `= null!` for required reference-type properties (EF Core will populate them).
- Initialise collection properties, never with `= null!`: EF Core does not populate a collection on an entity your code creates, so `entity.Children.Add(child)` would throw. Use `= []` for `ICollection<T>`, `IList<T>` and `List<T>`. A set navigation must compare by reference, as EF Core requires: `= new HashSet<T>(ReferenceEqualityComparer.Instance)` (and an `ISet<T>` property cannot take `[]` at all).
- Nullable types for optional scalar and reference properties (`string?`, `Category?`); collection navigations are never nullable, except where a `Ploch.Data.Model` interface declares one nullable (`IHasCategories<TCategory>.Categories` is `ICollection<TCategory>?`): match the interface and still initialise it with `= []`.
- Mark navigation properties as `virtual` when lazy loading may be used.
- Use `[Key]`, `[Required]`, `[MaxLength]` from `System.ComponentModel.DataAnnotations` where appropriate — do not rely solely on Fluent API for basic constraints.
- Keep entities in a dedicated `Ploch.{Product}.Model` project and namespace — singular `Model`, never `Models` or `DomainModel`. See [`project-naming.md`](./project-naming.md) for the full naming rule and the migration list for existing projects.
