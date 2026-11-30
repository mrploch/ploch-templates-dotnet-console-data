---
description: "C# identifier naming: casing, Async suffix, verbs, booleans, acronyms, no abbreviations"
applyTo: "**/*.cs"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-core plugin. Re-run the script to update; local edits are overwritten. -->

# Identifier Naming Standards

Naming rules for **identifiers inside code** — types, members, parameters, locals. For **project, assembly, namespace, and package** names, see [`project-naming.md`](./project-naming.instructions.md); the two rules do not overlap.

This rule covers C# only: it is installed into .NET repositories and loads for `*.cs` files. Naming in other languages (PowerShell, TypeScript, SQL) follows that language's own conventions and the repository's linters.

---

## C# — Casing

C# casing is **not a matter of taste**; it is fixed by the [.NET Framework Design Guidelines](https://learn.microsoft.com/dotnet/standard/design-guidelines/naming-guidelines) and enforced through each repo's `.editorconfig` naming rules plus whichever analysers it enables — `Microsoft.CodeAnalysis.NetAnalyzers` everywhere, StyleCop and Roslynator only where the repo actually references them (check `Directory.Build.props` / `Directory.Build.targets`; they are sometimes commented out). Violations are warnings, and a repo that sets `TreatWarningsAsErrors` turns them into build failures.

| Identifier | Casing | Example |
|---|---|---|
| Class, struct, record, enum, delegate | PascalCase | `ProfileRepository` |
| Interface | PascalCase, `I` prefix | `IUnitOfWork` |
| Method | PascalCase | `RemoveUserFromList` |
| Property, event | PascalCase | `CreatedTime` |
| Public / protected field (rare — prefer a property) | PascalCase | `Empty` |
| Private field | `_camelCase` | `_profileRepository` |
| `const` (any accessibility), public / protected `static readonly` | PascalCase — **never** `SCREAMING_CASE` | `DefaultTimeout` |
| Private `static` field (mutable) | `_camelCase`, like other private fields | `_instanceCount` |
| Private `static readonly` field | PascalCase, like a constant | `DefaultTimeout` |
| Parameter, local variable | camelCase | `cancellationToken` |
| Generic type parameter | PascalCase, `T` prefix | `TEntity`, `TId` |
| Enum member | PascalCase | `DeleteBehavior.Cascade` |
| Local function | PascalCase | `static bool IsMatch(...)` |

**The repository's `.editorconfig` wins.** The table matches the `.editorconfig` naming rules shipped by the MrPloch templates. Where a repository's `.editorconfig` says otherwise, follow the `.editorconfig`: it is what the build enforces.

**Never use camelCase for a method or property in C#.** `shouldLogUserOutAfterTransfer` is a JavaScript identifier; the C# form is `ShouldLogUserOutAfterTransfer`.

**Async methods end with `Async`** when they return `Task`, `Task<T>`, `ValueTask` or `ValueTask<T>` — `GetByIdAsync`, `CommitAsync` — matching the repository interfaces in `Ploch.Data.GenericRepository`. The suffix is omitted only where an existing contract fixes the name — overriding or implementing a member whose base or interface name has no suffix. An override of `ExecuteAsync` keeps the suffix, because the base member already has it. ASP.NET Core controller actions may keep the suffix too: MVC strips `Async` from action names by default. Two further exceptions: an entry point keeps the name `Main` whatever it returns (`Task`, `Task<int>`, async or not), because the compiler only recognises that name, and test methods follow the test naming below, not the `Async` suffix.

---

## C# — Word Choice

These rules apply regardless of casing, and they are where most real naming defects live.

- **Methods start with a verb.** `RemoveUserFromList`, `CalculateTotal`, `ParseConnectionString` — not `UserRemoval` or `TotalCalculation`. A method *does* something; a name without a verb hides what.
- **Booleans read as an assertion.** Prefix with `Is`, `Are`, `Has`, `Can`, `Should`, or `Was`: `IsActive`, `HasChildren`, `CanExecute`, `ShouldLogUserOutAfterTransfer`. A boolean named `Status` or `Flag` forces the reader to open the definition.
- **No abbreviations or contractions.** The guidelines are explicit — `GetWindow`, not `GetWin`. Use `configuration` not `cfg`, `repository` not `repo`, `authentication` not `auth`, `count` not `cnt`. Widely accepted acronyms and abbreviations (`Id`, `Db`, `Api`, `Http`, `Xml`, `Json`, `UI`) are the exception.
- **Acronym casing follows the .NET guidelines:** two-letter acronyms are fully capitalised (`IO`, `UI`), three-or-more are PascalCased (`Xml`, `Html`, `Json`, `Http`). `Id`, `Ok` and `Db` are abbreviations rather than acronyms, so they are PascalCased like words: `UserId`, `DbContext`. So `HttpClient` and `XmlReader`, but `IOException` and `UIElement`. In camelCase positions the first acronym is lowercased whole: `ioStream`, `htmlParser`.
- **Say the domain, not the mechanism.** `profileRepository` beats `repo2`; `retryDelay` beats `ts`.
- **Avoid `Manager`, `Helper`, `Util`, `Processor`, `Handler`, `Info`, and `Data` as type-name suffixes.** They describe nothing — a `ProfileManager` could do anything. Name the responsibility: `ProfileValidator`, `ProfileImporter`, `ProfileCache`.
- **Do not encode the type in the name.** `strName`, `intCount`, and `lstProfiles` are Hungarian notation; C# has a type system.
- **Match the codebase's existing vocabulary.** If the domain already says "Entry", a new type is not an "Item".

### Names that collide

The same shadowing trap that governs namespace segments applies to type names: do not name a type after a BCL type it will sit alongside. The namespace-segment list is in [`project-naming.md`](./project-naming.instructions.md#names-that-collide).

**Entity type names.** A `.Model` project is where BCL collisions bite hardest, because domain nouns and framework type names overlap. An entity must not be named `Task`, `File`, `Path`, `Type`, `Action`, `Event`, `Attribute`, `Delegate`, `Object`, `Stream`, `Timer`, `Comparer`, `Index`, `Range`, `Environment`, or `Version`.

Qualify with the domain instead — the guidelines' own advice ("qualify the generic type names") applied to entities:

| Ambiguous | Qualified |
|---|---|
| `Task` | `WorkItem`, `ScheduledTask` |
| `File` | `TrackedFile`, `SourceFile` |
| `Event` | `AuditEvent`, `CalendarEvent` |
| `Type` | `ProfileType`, `DocumentKind` |
| `Version` | `ConfigVersion`, `ReleaseVersion` |

Also avoid the guidelines' named-and-shamed generics — `Element`, `Node`, `Log`, `Message`, `Item`, `Entry`, `Record`, `Value` — unqualified. `ConfigEntry` beats `Entry`.

---

## Test Naming

Test class and method naming is governed by [`writing-dotnet-tests.md`](./writing-dotnet-tests.instructions.md) and deliberately **breaks** the PascalCase method rule above: test methods use `<Member>_should_<expected_behaviour>[_when_<condition>]` in snake case, because the method name is a sentence read in a test report, not an API surface. Real names (types, members, enum values, parameters) keep their declared casing, and every other word is lower case: `Now_should_throw_ArgumentNullException_when_timeProvider_is_null`. That exception is confined to test projects.
