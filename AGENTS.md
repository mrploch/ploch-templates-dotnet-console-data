# Agent instructions

Instructions for AI coding agents working in this repository. Human contributors: see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Repository

- .NET command-line application with an EF Core data layer, `Ploch.TemplateApp`, targeting the SDK in `global.json`.
- `src/Model` (entities on Ploch.Data.Model), `src/Data` (DbContext and configurations), `src/Data.SQLite` and
  `src/Data.SqlServer` (migrations and design-time factories), `src/UI.ConsoleApp` (Spectre.Console.Cli host).
- Data access goes through Ploch.Data's generic repositories and `IUnitOfWork`.
- Package versions are pinned centrally in `Directory.Packages.props`; never put a version in a `.csproj`.

## Commands

```bash
dotnet tool restore
dotnet build Ploch.TemplateApp.slnx -c Release
dotnet test --solution Ploch.TemplateApp.slnx -c Release
dotnet run --project src/UI.ConsoleApp -- articles list
```

## Rules

- After changing the model, regenerate the migrations for **both** providers (`recreate-migrations.ps1` in each
  provider folder, or `dotnet ef migrations add`); `MigrationTests` fails when they drift from the model.
- Entities stay in `src/Model` with no EF Core dependency; mapping belongs in `src/Data/Configurations`.
- Register new commands in `ConsoleApplication.Create`; inject `IAnsiConsole` instead of using the static `AnsiConsole`.
- Release builds treat warnings as errors. Fix analyser warnings; do not suppress them without a written reason.
- Test methods are named `<Member>_should_<expected_behaviour>`; pass `TestContext.Current.CancellationToken` to async calls.
- New and changed code needs tests: CI requires 80% coverage of changed lines, and SonarCloud gates new code.
- Commits follow Conventional Commits. Add a `change-log/` entry for every user-visible change.
- Never commit credentials or connection strings with passwords. Secrets reach CI only through GitHub secrets.

<!-- ploch-dotnet:begin (managed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1; edits inside this block are overwritten) -->
## .NET standards (ploch-dotnet)

Before creating or changing a file that matches a rule's globs, read that rule in full and follow it.

| Rule | Applies to | Covers |
|---|---|---|
| [code-quality](.agents/rules/code-quality.md) | `**/*.cs` | Code quality: minimal readable code, error handling, logging format, no PII, IDE0058 discard policy |
| [naming](.agents/rules/naming.md) | `**/*.cs` | C# identifier naming: casing, Async suffix, verbs, booleans, acronyms, no abbreviations |
| [project-naming](.agents/rules/project-naming.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.Build.props` | Project, assembly, namespace and package naming (Ploch.<Domain>, .Model suffix) |
| [project-structure](.agents/rules/project-structure.md) | `**/*.csproj`, `**/*.slnx`, `**/*.sln`, `**/Directory.*.props`, `**/Directory.*.targets`, `**/src/**/README.md`, `**/src/**/CLAUDE.md`, `**/tests/**/README.md`, `**/tests/**/CLAUDE.md` | Repository layout: src/tests/samples, Directory.Build/Packages.props hierarchy, Data vs Data.Provider projects |
| [documentation](.agents/rules/documentation.md) | `**/*.cs`, `**/*.md` | XML documentation on every public API, British English, README and docs upkeep |
| [dependencies](.agents/rules/dependencies.md) | `**/Directory.Packages.props`, `**/*.csproj`, `**/global.json` | Dependency management: centrally pinned versions, no floating versions, upgrade process |
| [writing-dotnet-tests](.agents/rules/writing-dotnet-tests.md) | `**/*Tests/**/*.cs`, `**/*Tests.cs` | Tests: xUnit v3, FluentAssertions, AutoFixture, AAA, Member_should_behaviour_when_condition snake-case naming |
| [domain-model](.agents/rules/domain-model.md) | `**/*.Model/**/*.cs`, `**/Model/**/*.cs` | Domain model POCOs: IHasId<TId>, Ploch.Data.Model interfaces, singular names |
| [data-access](.agents/rules/data-access.md) | `**/*.Data*/**/*.cs`, `**/Data/**/*.cs`, `**/Data.*/**/*.cs`, `**/*Repository*.cs`, `**/*DbContext*.cs`, `**/UseCases*/**/*.cs`, `**/Commands/**/*.cs` | Data access through Ploch.Data generic repositories and IUnitOfWork; DI registration; query patterns |
| [data-project](.agents/rules/data-project.md) | `**/*.Data/**`, `**/Data/**`, `**/*.Data.csproj` | Data project (DbContext, entity configurations) standards |
| [data-provider-project](.agents/rules/data-provider-project.md) | `**/*.Data.*/**`, `**/Data.*/**` | Database provider projects (SQLite/SQL Server): migrations and provider wiring |
| [integration-testing](.agents/rules/integration-testing.md) | `**/*IntegrationTests/**/*.cs`, `**/*IntegrationTest*.cs` | Integration tests: never validate a feature with itself; assert through CreateRootDbContext() |
<!-- ploch-dotnet:end -->
