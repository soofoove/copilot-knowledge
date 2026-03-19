---
name: csharp-nunit
description: 'Use when writing or reviewing NUnit tests, including fixtures, setup and teardown, data-driven tests, assertions, and test organization.'
---

# NUnit Best Practices

Use this skill when writing or reviewing NUnit-based tests in a .NET project.

## Workflow

1. Identify the target class or behavior to test.
2. Create or locate the matching test class in the test project.
3. Write focused tests following Arrange-Act-Assert.
4. Use data-driven patterns for multiple input scenarios.
5. Verify assertions and test isolation.

## Project Setup

- Use a separate test project with naming convention `[ProjectName].Tests`.
- Reference `Microsoft.NET.Test.Sdk`, `NUnit`, and `NUnit3TestAdapter` packages. For NUnit 4.x, use `NUnit.Analyzers` as well.
- Create test classes that mirror source classes (e.g., `CalculatorTests` for `Calculator`).
- Run tests with `dotnet test`.

## Test Structure

- Apply `[TestFixture]` attribute to test classes.
- Use `[Test]` attribute for test methods.
- Follow Arrange-Act-Assert (AAA) pattern.
- Name tests by behavior: `MethodName_Scenario_ExpectedBehavior`.
- Use `[SetUp]` and `[TearDown]` for per-test setup and teardown.
- Use `[OneTimeSetUp]` and `[OneTimeTearDown]` for per-fixture setup and teardown.
- Use `[SetUpFixture]` for assembly-level setup and teardown.

## Data-Driven Tests

- Use `[TestCase]` for inline test data.
- Use `[TestCaseSource]` for programmatically generated or complex test data.
- Use `[Values]` for simple parameter combinations.
- Use `[ValueSource]` for property- or method-based parameter sources.
- Use `[Range]` for sequential numeric ranges.
- Use `[Combinatorial]` or `[Pairwise]` for combining multiple parameters.

## Assertions

- Prefer the constraint model: `Assert.That(actual, Is.EqualTo(expected))`.
- Use constraints: `Is.EqualTo`, `Is.SameAs`, `Is.Null`, `Is.Not.Null`, `Is.True`, `Is.False`.
- Use collection constraints: `Has.Count.EqualTo(n)`, `Contains.Item(value)`, `Is.Ordered`.
- Use string constraints: `Does.Contain("text")`, `Does.StartWith(...)`, `Does.Match(pattern)`.
- Use `Assert.Throws<T>` or `Assert.ThrowsAsync<T>` to test exceptions.
- Use `Assert.Multiple` to group related assertions that should all be evaluated even if one fails.
- Use descriptive failure messages when the assertion intent is not obvious from context.
- Use FluentAssertions or AwesomeAssertions if already present in the project.

## Mocking and Isolation

- Use Moq or NSubstitute alongside NUnit when mocking is needed.
- Mock only external dependencies (HTTP, database, file system).
- Never mock code that is part of the solution under test.
- Use interfaces or abstract classes to facilitate mocking.

## Test Organization

- Group tests by feature or component.
- Use `[Category("CategoryName")]` for filtering and categorization.
- Use `[Explicit]` for tests that should not run automatically (e.g., slow integration tests).
- Use `[Ignore("Reason")]` to temporarily skip tests with a documented reason.
- Use `TestContext.Out` for test diagnostics output.

## Review Priorities

1. Each test verifies a single behavior.
2. Tests are independent and can run in any order.
3. Data-driven tests cover happy path, edge cases, and error conditions.
4. Assertions use the constraint model consistently.
5. Mocks are used only for external boundaries.

## Completion Criteria

- Tests follow AAA pattern with clear assertions.
- Parameterized tests use the appropriate data attribute.
- Fixture setup and teardown are at the correct scope.
- The constraint model is used consistently for assertions.
- Test naming communicates the expected behavior.
