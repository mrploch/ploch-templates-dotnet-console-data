---
trigger: glob
description: "XML documentation on every public API, British English, README and docs upkeep"
globs: "**/*.cs, **/*.md"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-core plugin. Re-run the script to update; local edits are overwritten. -->

# Documentation Standards

## XML Code Documentation

For all **publicly available code** (open-source packages, public GitHub repositories):

- Provide XML documentation comments (`///`) on all public types, methods, properties, and constructors.
- Include `<summary>`, `<param>`, `<returns>`, `<exception>`, and `<example>` tags as appropriate.
- Follow Microsoft's XML documentation style — review comments in Microsoft's own libraries (e.g. `System.Text.Json`, `Microsoft.Extensions.DependencyInjection`) for reference.
- Include `<example>` blocks when usage is not 100% obvious or when there are multiple valid usage patterns.
- Use British English in documentation text.

### What to Document

| Member | Required Tags |
|--------|--------------|
| Public class/struct/interface | `<summary>`, optionally `<remarks>` with usage guidance |
| Public method | `<summary>`, `<param>` for each parameter, `<returns>`, `<exception>` for thrown exceptions |
| Public property | `<summary>` |
| Public constructor | `<summary>`, `<param>` for each parameter |
| Public enum | `<summary>` on the enum and each member |

### Example

```csharp
/// <summary>
/// Checks whether the specified string contains any of the provided substrings.
/// </summary>
/// <param name="source">The string to search within.</param>
/// <param name="values">The substrings to search for.</param>
/// <returns>
/// <see langword="true"/> if <paramref name="source"/> contains at least one
/// of the specified substrings; otherwise, <see langword="false"/>.
/// </returns>
/// <exception cref="ArgumentNullException">
/// Thrown when <paramref name="source"/> or <paramref name="values"/> is <see langword="null"/>.
/// </exception>
/// <example>
/// <code>
/// var result = "Hello World".ContainsAny("Hello", "Goodbye");
/// // result == true
/// </code>
/// </example>
public static bool ContainsAny(this string source, params string[] values)
```

## Markdown Documentation Pages

- Documentation pages (README.md, docs/*.md, RELEASE_NOTES.md) **must** be kept in sync with the current code.
- When adding or modifying public APIs, update the relevant documentation pages.
- When adding new features, ensure the README or relevant doc page documents them.
- When changing behaviour, update any documentation that describes the old behaviour.
- Do not leave documentation describing removed or renamed APIs.
- Update `RELEASE_NOTES.md` or change log files for user-visible changes (new features, breaking changes, significant bug fixes).
