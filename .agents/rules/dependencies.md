---
trigger: glob
description: "Dependency management: centrally pinned versions, no floating versions, upgrade process"
globs: "**/Directory.Packages.props, **/*.csproj, **/global.json"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-core plugin. Re-run the script to update; local edits are overwritten. -->

# Dependency Management Standards

## Version Pinning

- **Always use fixed versions** (e.g., `"lodash": "4.17.21"`, not `"^4.17.21"`).
- Applies to all dependency files including overrides and resolutions.

### .NET

- Versions live in `Directory.Packages.props` (Central Package Management, `ManagePackageVersionsCentrally`); a `PackageReference` in a project file carries no `Version`.
- Pin exact versions (`Version="9.0.4"`), never floating ones (`9.*`, `[9.0,)`).
- Pin the SDK in `global.json` with an explicit `rollForward` policy.

## Upgrading Process

### Pre-Upgrade Investigation

- Read changelog/release notes between current and target versions.
- Identify breaking changes and their impact.
- Look for official migration guides and codemods.
- Check for CLI migration tools (e.g. `npx package-name migrate`). Run one only from the package's official publisher, pinned to an exact version (`npx package-name@1.2.3 migrate`), after reading what it changes.
- Note deprecated APIs and their replacements.

### Information Sources

- Official documentation site (highest priority).
- Repository `CHANGELOG.md`, GitHub releases.
- Migration guides at `/docs/migration`, `/MIGRATION.md`.
- Package README; community resources for complex migrations.

### Upgrade Execution

- Run automated tools first (codemods, CLI migrations).
- Update configuration files and type definitions.
- Update imports, API calls, deprecated methods.
- Run tests and fix breakages.
- Address linter/type errors.
- Manual verification of critical paths.

### Post-Upgrade

- Update README, spec, or mdc files that reference the package.
