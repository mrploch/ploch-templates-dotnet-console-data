---
trigger: glob
description: "Tests: xUnit v3, FluentAssertions, AutoFixture, AAA, Member_should_behaviour_when_condition snake-case naming"
globs: "**/*Tests/**/*.cs, **/*Tests.cs"
---

<!-- Installed by ploch-ai-configuration scripts/Install-DotnetAgentPlugins.ps1 from the ploch-dotnet-core plugin. Re-run the script to update; local edits are overwritten. -->

# .NET Testing Standards

Contains rules that should be used, when testing a .NET code.

## Frameworks and Libraries

- The tests for the `.NET` code should be written using the `xUnit` framework
- Use the `xunit.v3` packages ([xUnit v3 docs](https://xunit.net/docs/getting-started/v3/getting-started)), at the version the repository pins centrally (a 4.x version of `xunit.v3` is still this package line); never the legacy `xunit` v2 package
- Use [FluentAssertions library](https://fluentassertions.com/)
- Use the [AutoFixture library](https://github.com/AutoFixture/AutoFixture)

## Writing Tests

- Try to test observable behaviour, not implementation details.
- Try structure tests using the **Arrange, Act, Assert** pattern, where appropriate, unless it negatively affects readability and flow
- For unit tests, mock external dependencies.
- Test both positive and negative cases.
- For unit tests, test method names are snake case and follow the convention `<Member>_should_<expected_behaviour>[_when_<condition>]`, for example: `IsNullOrEmpty_should_return_false_when_string_has_content`
- For integration tests, test method names follow the same convention with a scenario name in place of `<Member>`: `<Scenario>_should_<expected_behaviour>[_when_<condition>]`, for example: `BasicAuthenticationFlow_should_authenticate_the_user_with_basic_credentials`
- **Real names keep their casing.** A word that is a real name in the code (a type, member, enum value or parameter) is written exactly as it is declared. Every other word is lower case. For example: `Now_should_throw_ArgumentNullException_when_timeProvider_is_null`.
- **A statement is plain words, not a name.** A condition or outcome described in words stays lower case, even when a member with a similar name exists: `_when_store_is_known`, not `_when_store_IsKnown`.
- A class name for the unit tests should be `<TestedTypeName>Tests` - for example `StringExtensionsTests` if the tested method is in the `StringExtensions.cs` class.
- A class name for integration tests should be `<TestedFeature>Tests`, for example `AuthenticationTests.cs`
