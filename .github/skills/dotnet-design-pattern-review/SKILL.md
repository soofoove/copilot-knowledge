---
name: dotnet-design-pattern-review
description: 'Use when reviewing C# or .NET code for pragmatic use of design patterns, SOLID principles, dependency injection, layering, and maintainable abstractions.'
---

# .NET Design Pattern Review

Use this skill when reviewing existing C# or .NET code for design quality. The goal is not to force patterns into every codebase. The goal is to identify where patterns are helping, where they are being misused, and where simpler or clearer structure would be better.

## Review Order

1. Check whether the code solves the problem clearly without unnecessary abstraction.
2. Look for obvious SOLID violations or dependency direction problems.
3. Review whether patterns are appropriate for the actual complexity of the code.
4. Identify maintainability, testability, and extensibility risks.
5. Suggest pragmatic changes rather than pattern-driven rewrites.

## Patterns Worth Evaluating

- Dependency Injection
- Strategy
- Factory
- Decorator
- Adapter
- Command
- Repository
- Specification
- CQRS, when the domain complexity justifies it

## What Good Looks Like

- Dependencies are explicit and flow in sensible directions.
- Abstractions exist for real variability, boundaries, or test seams.
- Public APIs are small and coherent.
- Business logic is not buried in controllers, endpoints, or infrastructure glue.
- The code is easier to extend because responsibilities are separated, not because there are more layers.

## What to Flag

- Interfaces that only mirror one implementation with no clear need.
- Repositories or factories that only wrap trivial framework behavior.
- Service classes that act as god objects.
- Overly generic base classes that obscure intent.
- Excessive layering that increases indirection without improving boundaries.
- Missing abstractions around volatile external dependencies.

## Review Guidance

- Prefer evidence-based findings over style opinions.
- Explain why a pattern helps or hurts in this codebase.
- Distinguish architecture problems from naming or formatting issues.
- If no pattern is needed, say so explicitly.
- Prefer small design improvements over speculative redesigns.

## Completion Criteria

- The review identifies meaningful structural strengths and weaknesses.
- Findings explain why the current design helps or hurts maintainability.
- Suggested changes are pragmatic and proportional to the problem.
- The review does not prescribe patterns dogmatically.