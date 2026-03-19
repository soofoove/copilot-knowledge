---
name: dotnet-best-practices
description: 'Use when reviewing, refactoring, or modernizing general C# and .NET code for maintainability, async correctness, error handling, logging, testing, and safe modernization.'
---

# .NET and C# General Best Practices

Use this skill for broad code-quality review or modernization work in a .NET codebase. This skill is intentionally general. It should respect project conventions and avoid forcing a specific framework, architecture, or test stack unless the repository already uses it.

## Review Priorities

Check code in this order:

1. Correctness and safety
2. API clarity and maintainability
3. Async and resource management
4. Diagnostics, configuration, and security
5. Testing quality and modernization opportunities

## Correctness and Safety

- Validate public inputs clearly.
- Throw precise exception types.
- Avoid hidden side effects and surprising behavior.
- Keep nullability annotations and null handling consistent.
- Prefer small, cohesive methods and types over large multipurpose ones.

## API and Design Quality

- Follow the repository's naming and structural conventions first.
- Keep public surface area as small as practical.
- Avoid abstractions that add indirection without value.
- Reuse existing patterns already established in the codebase.
- Keep classes focused on a single responsibility when practical.

## Async and Resource Management

- Avoid sync-over-async (`.Result`, `.Wait()`, `.GetAwaiter().GetResult()`).
- Propagate `CancellationToken` where long-running or cancelable work exists.
- Use `await using` or `using` for disposable resources.
- Use `ConfigureAwait(false)` in reusable library code when appropriate.
- Prefer streaming and projection for large payloads instead of loading unnecessary data.

## Logging, Configuration, and Security

- Prefer structured logging over concatenated strings.
- Keep secrets out of source control and code.
- Use strongly typed configuration when configuration is non-trivial.
- Validate external input and use parameterized queries or safe APIs.
- Avoid logging sensitive data unless explicitly required and protected.

## Testing Guidance

- Use the test framework already present in the solution.
- Prefer focused tests that verify one behavior.
- Follow Arrange, Act, Assert.
- Test observable behavior instead of internal implementation details.
- Add tests where changes introduce meaningful behavior risk.

## Modernization Guidance

- Use modern C# features only when supported by the target framework and repository conventions.
- Do not change TFM, SDK version, or language version unless asked.
- Remove dead code, unused usings, and outdated patterns when safe.
- Prefer clarity over novelty when choosing newer syntax.

## Avoid Over-Prescription

- Do not assume a specific namespace layout.
- Do not assume a specific test framework.
- Do not assume Semantic Kernel, AI libraries, or any specific cloud stack is relevant.
- Do not recommend architectural patterns unless the problem justifies them.

## Completion Criteria

- Recommendations are grounded in the codebase, not in a template project.
- Findings prioritize correctness and maintainability first.
- Guidance is specific enough to act on and avoids dogmatic rules.
- Modernization advice respects the current TFM and project conventions.