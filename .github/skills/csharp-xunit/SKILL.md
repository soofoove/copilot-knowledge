---
name: csharp-xunit
description: 'Use when writing or reviewing xUnit tests, including Facts, Theories, fixtures, assertions, mocking, and test organization.'
---

# xUnit Best Practices

Use this skill when writing or reviewing xUnit-based tests in a .NET project.

## Workflow

1. Identify the target class or behavior to test.
2. Create or locate the matching test class in the test project.
3. Write focused tests following Arrange-Act-Assert.
4. Use data-driven patterns for multiple input scenarios.
5. Verify assertions and test isolation.

## Project Setup

- Use a separate test project with naming convention `[ProjectName].Tests`.
- Reference `Microsoft.NET.Test.Sdk`, `xunit`, and `xunit.runner.visualstudio` packages.
- Create test classes that mirror source classes (e.g., `CalculatorTests` for `Calculator`).
- Run tests with `dotnet test`.

## Test Structure

- No test class attributes required (unlike MSTest/NUnit).
- Use `[Fact]` for single-case tests.
- Use `[Theory]` with data attributes for parameterized tests.
- Follow Arrange-Act-Assert (AAA) pattern.
- Name tests by behavior: `MethodName_Scenario_ExpectedBehavior`.
- Use constructor for setup and `IDisposable.Dispose()` for teardown.
- Use `IAsyncLifetime` for async setup (`InitializeAsync`) and teardown (`DisposeAsync`).
- Use `IClassFixture<T>` for shared context within one test class.
- Use `ICollectionFixture<T>` for shared context across multiple test classes.

## Data-Driven Tests

- Use `[Theory]` combined with data source attributes.
- Use `[InlineData]` for inline test data.
- Use `[MemberData]` for method- or property-based test data.
- Use `[ClassData]` for class-based test data.
- Create custom data attributes by extending `DataAttribute` for complex scenarios.
- Use meaningful parameter names in data-driven test signatures.

## Assertions

- Use `Assert.Equal` for value equality.
- Use `Assert.Same` / `Assert.NotSame` for reference equality.
- Use `Assert.True` / `Assert.False` for boolean conditions.
- Use `Assert.Contains` / `Assert.DoesNotContain` for collections and strings.
- Use `Assert.Matches` / `Assert.DoesNotMatch` for regex patterns.
- Use `Assert.Throws<T>` or `await Assert.ThrowsAsync<T>` to test exceptions.
- Use `Assert.Equivalent` for structural comparison of objects.
- Use FluentAssertions or AwesomeAssertions if already present in the project; otherwise use built-in asserts.

## Mocking and Isolation

- Use Moq or NSubstitute alongside xUnit when mocking is needed.
- Mock only external dependencies (HTTP, database, file system).
- Never mock code that is part of the solution under test.
- Use interfaces or abstract classes to facilitate mocking.

## Test Organization

- Group tests by feature or component.
- Use `[Trait("Category", "CategoryName")]` for categorization and filtering.
- Use `[Collection("name")]` and collection fixtures to group tests with shared dependencies.
- Use `ITestOutputHelper` for test diagnostics output.
- Skip tests with `Skip = "reason"` on `[Fact]` or `[Theory]` attributes.

## Review Priorities

1. Each test verifies a single behavior.
2. Tests are independent and can run in any order or in parallel.
3. Data-driven tests cover happy path, edge cases, and error conditions.
4. Mocks are used only for external boundaries.
5. Assertions are clear and match the test name's stated expectation.

## Completion Criteria

- Tests follow AAA pattern with clear assertions.
- Parameterized tests use the appropriate data attribute.
- Shared context uses fixtures correctly.
- Async setup and teardown use `IAsyncLifetime`.
- Test naming communicates the expected behavior.
