---
description: "Repository layout: src/tests/samples, Directory.Build/Packages.props hierarchy, Data vs Data.Provider projects"
applyTo: "**/*.csproj,**/*.slnx,**/*.sln,**/Directory.*.props,**/Directory.*.targets,**/src/**/README.md,**/src/**/CLAUDE.md,**/tests/**/README.md,**/tests/**/CLAUDE.md"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-core plugin. Re-run the script to update; local edits are overwritten. -->

# Repository & Project Structure Standards

> For application repositories, Ploch libraries come from the published packages and the build
> configuration is self-contained; library-family repositories keep their sibling imports (see Ploch Library Dependencies).

Rules for organising .NET repositories in the MrPloch workspace.

This rule governs **where projects live**. For **what they are called** — the canonical layer names, the mandatory `.Model` suffix for domain model projects, provider casing, and test/sample naming — see [`project-naming.md`](./project-naming.instructions.md).

## Repository Root Layout

Every repository follows this structure:

```text
<repo-root>/
  src/                          # All source projects
  tests/                        # All test projects
  docs/                         # Documentation (design docs, plans, specs)
  scripts/                      # Build, migration, and utility scripts
  .github/
    workflows/                  # GitHub Actions CI/CD
    pull_request_template.md    # PR template
  .claude/                      # Claude Code rules and skills
  Directory.Build.props         # Centralised MSBuild settings
  Directory.Packages.props      # Central Package Management
  NuGet.Config                  # NuGet package sources (optional, workspace-level exists)
  .editorconfig                 # Code style enforcement
  .gitignore                    # Git ignore rules
  .gitattributes                # Git attribute rules
  README.md                     # Repository documentation
  RELEASE_NOTES.md              # Release notes (library repos)
  CLAUDE.md                     # Claude Code project instructions
  *.slnx / *.sln                # Solution file(s) at repository root
  LICENSE                       # MIT licence
```

### Key Directories

| Directory | Purpose | Required |
|-----------|---------|----------|
| `src/` | Source projects — one subdirectory per project | Yes |
| `tests/` | Test projects — one subdirectory per test project | Yes |
| `docs/` | Design documents, plans, specs, API references | Optional |
| `scripts/` | PowerShell/shell scripts for build, migration, repo maintenance | Optional |
| `DocumentationSite/` | DocFx-generated API documentation site | Some repos |
| `change-log/` | Per-issue/per-PR change log markdown files | Some repos |
| `samples/` | Sample/example projects demonstrating usage | Some repos |

## Source Project Layout

Source projects live in `src/` with a directory name that is the short project name: application repositories strip `Ploch.{Product}.`, library-family repositories strip only `Ploch.` (see Source Project Naming below):

```text
src/
  {ShortName}/
    Ploch.{Product}.{ShortName}.csproj
    *.cs
```

This is the application-repository form. In a library-family repository the directory already carries the product (`src/Common.Serialization/`), so the project is `Ploch.{DirectoryName}.csproj` (`Ploch.Common.Serialization.csproj`), never `Ploch.Common.Common.Serialization.csproj`.

In a multi-product repository the `{Area}` segment is its own directory level, not part of the leaf directory name: `src/ConfigTracker/Model/Ploch.AI.ConfigTracker.Model.csproj`, never `src/ConfigTracker.Model/`. See the project-naming rule.

### Source Project Naming

- **Directory name:** Derived from the project name as defined in [`project-naming.md`](./project-naming.instructions.md): application repos strip `Ploch.{Product}.` (`src/Data/` holds `Ploch.Lists.Data.csproj`); library-family repos strip only `Ploch.` (`src/Common.Serialization/` holds `Ploch.Common.Serialization.csproj`) and may group projects under a feature folder (`src/Spectre/CommandLine.Spectre/`).
  - Example: `src/Common.Serialization/` contains `Ploch.Common.Serialization.csproj`
  - Example: `src/Data.EFCore/` contains `Ploch.Data.EFCore.csproj`
  - Example: `src/Data/` contains `Ploch.Lists.Data.csproj`
  - Example: `src/Model/` contains `Ploch.Lists.Model.csproj`
- **Project file:** Always prefixed with `Ploch.` — e.g. `Ploch.Common.Serialization.csproj`.
- **Namespace:** Matches the project name — e.g. `Ploch.Common.Serialization`.

### Common Source Project Types

For application repos (e.g. `ploch-lists`, `ploch-groupmatters`), the `src/` directory typically contains:

| Directory | Project Name | Purpose |
|-----------|-------------|---------|
| `Model/` | `Ploch.{Product}.Model` | Domain entity POCOs |
| `Data/` | `Ploch.{Product}.Data` | DbContext, entity configurations |
| `Data.SQLite/` | `Ploch.{Product}.Data.SQLite` | SQLite provider, migrations, design-time factory |
| `Data.SqlServer/` | `Ploch.{Product}.Data.SqlServer` | SQL Server provider, migrations, design-time factory |
| `Api.WebApi/` | `Ploch.{Product}.Api.WebApi` | Web API host / endpoints |
| `Api.Contracts/` | `Ploch.{Product}.Api.Contracts` | Request/response DTOs shared with consumers |
| `UI.Web/`, `UI.Maui/`, `UI.WinUI/`, … | `Ploch.{Product}.UI.{Technology}` | UI application host — see [`project-naming.md`](./project-naming.instructions.md) |

## Test Project Layout

Test projects live in `tests/` mirroring the source project they test, with a `.Tests` suffix:

```text
tests/
  {ShortName}.Tests/
    Ploch.{Product}.{ShortName}.Tests.csproj
    *Tests.cs
```

This is the application-repository form too. In a library-family repository the test directory carries the product (`tests/Common.Serialization.Tests/`), so the project is `Ploch.{DirectoryName}.csproj` (`Ploch.Common.Serialization.Tests.csproj`), never `Ploch.Common.Common.Serialization.Tests.csproj`.

### Test Project Naming

- **Directory name:** Source project short name + `.Tests` suffix.
  - Example: `tests/Common.Serialization.Tests/` for `src/Common.Serialization/`
  - Example: `tests/Data.EFCore.Tests/` for `src/Data.EFCore/`
- **Project file:** Source project name + `.Tests` — e.g. `Ploch.Common.Serialization.Tests.csproj`.
- **Integration tests** use `.IntegrationTests` suffix instead of `.Tests`.
  - Example: `Ploch.Data.EFCore.IntegrationTests.csproj` (in `tests/Data.EFCore.IntegrationTests/`). Do not confuse it with `Ploch.Data.EFCore.IntegrationTesting`, which is a published test-support library under `src/`, not a test project.

### Test Class Naming

- Unit tests: `{TestedTypeName}Tests` — e.g. `StringExtensionsTests`.
- Integration tests: `{TestedFeature}Tests` — e.g. `AuthenticationTests`.

## Solution Files

- Solution files (`.slnx` or `.sln`) are placed at the **repository root**.
- Prefer `.slnx` (XML-based) format for new or updated solutions. Many repos maintain both `.sln` and `.slnx`.
- Name: `Ploch.{Product}.slnx` — e.g. `Ploch.Common.slnx`, `Ploch.Data.slnx`.
- Some repos have multiple solutions for different subsets (e.g. `Ploch.Common.Endpoints.slnx`, `Ploch.Common.LocalDev.slnx`).

## Build Configuration Files

All of these live at the **repository root**:

| File | Purpose |
|------|---------|
| `Directory.Build.props` | Centralised MSBuild properties (nullable, lang version, analysers, test project detection, packaging) |
| `Directory.Packages.props` | Central Package Management (`ManagePackageVersionsCentrally=true`); every package version, including the `Ploch.*` ones, is pinned here |
| `NuGet.Config` | Package sources (nuget.org, where the `Ploch.*` packages are published) |
| `.editorconfig` | Code style and analyser severity rules |
| `stylecop.json` | StyleCop analyser configuration (some repos) |

## Ploch Library Dependencies

An application consumes the MrPloch libraries as **NuGet packages** from nuget.org, never as
`ProjectReference`s to other repositories, so the repository builds on its own:

```xml
<!-- Directory.Packages.props -->
<PackageVersion Include="Ploch.Common" Version="4.0.47" />
<PackageVersion Include="Ploch.Data.EFCore" Version="4.0.1" />

<!-- the project file -->
<PackageReference Include="Ploch.Data.EFCore" />
```

Keep the build configuration (`Directory.Build.props`, `Directory.Packages.props`, test package
versions) inside the repository rather than importing it from another checkout. The exception is a
library-family repository (`ploch-common`, `ploch-data`, `ploch-commandline`) that already imports
shared props from the sibling `mrploch-development` checkout: keep those imports and the overrides it
keeps locally; do not inline, move or remove them.

## GitHub Configuration

- `.github/workflows/` — CI/CD workflows (typically `build-dotnet.yml`).
- `.github/pull_request_template.md` — PR template with description, issue link, and review checklist.
- `.github/dependabot.yml` — Dependabot configuration (some repos).

## Files That Do NOT Belong

- No module-level `README.md` files inside `src/` subdirectories (library projects may have package READMEs for NuGet, but no standalone module docs).
- No `CLAUDE.md` inside `src/` or `tests/` — only at the repository root.
- No test projects inside `src/` — all tests go in `tests/`.
