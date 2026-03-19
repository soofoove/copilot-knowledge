---
description: 'Generate focused unit and integration tests for a C# class or endpoint.'
agent: 'ask'
---

Generate tests for the selected code following these rules:

1. **Detect the test framework** already in the solution (xUnit, NUnit, MSTest, TUnit). Use that framework.
2. **Name tests by behavior**: `WhenCondition_ThenExpectedOutcome` or `MethodName_Condition_ExpectedResult`.
3. **One behavior per test** — follow Arrange-Act-Assert.
4. **Cover**:
   - Happy path
   - Edge cases (null, empty, boundary values)
   - Error/exception paths
   - Parameterized tests for multiple inputs
5. **Mock only external dependencies** (HTTP, DB, file system). Prefer real implementations where possible.
6. **For API endpoints** — use `WebApplicationFactory<T>` for integration tests.

Ask me which class or method to test if not clear from context.
