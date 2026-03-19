---
name: aspnet-minimal-api-openapi
description: 'Use when creating, reviewing, or refactoring ASP.NET Core Minimal API endpoints with OpenAPI metadata, typed results, validation, and consistent HTTP behavior.'
---

# ASP.NET Minimal API with OpenAPI

Use this skill when working on ASP.NET Core Minimal APIs and you need endpoint structure, request and response modeling, OpenAPI metadata, or review guidance.

## Workflow

1. Identify the API surface being added or changed.
2. Model request, response, and validation behavior explicitly.
3. Use typed Minimal API patterns for route binding and results.
4. Add OpenAPI metadata that matches actual runtime behavior.
5. Verify the endpoint is understandable both in code and in generated API docs.

## Endpoint Design

- Group related endpoints with `MapGroup()`.
- Prefer feature-focused endpoint registration over a large monolithic `Program.cs`.
- Use endpoint filters only for true cross-cutting concerns.
- Keep handlers thin; move business logic into services.
- Apply authorization, tags, and common conventions at the group level where possible.

## Request and Response Modeling

- Define explicit request and response DTOs instead of relying on anonymous shapes.
- Prefer records or small immutable types for request and response contracts.
- Add validation attributes when model binding and validation should enforce constraints.
- Use `ProblemDetails`-style responses for predictable error behavior.
- Avoid leaking internal entity types directly from endpoints.

## Typed Results and Binding

- Prefer `TypedResults` over untyped `Results`.
- Use `Results<T1, T2>` when an endpoint can return multiple documented shapes.
- Use explicit route constraints and strongly typed parameters.
- Be deliberate about nullable inputs and optional query parameters.
- Return correct status codes rather than always defaulting to `200 OK`.

## OpenAPI Guidance

- Use the built-in OpenAPI support available for the target framework.
- Add summaries, descriptions, tags, and stable operation names.
- Ensure documented request and response types match actual returned payloads.
- Document authentication and authorization requirements when applicable.
- Use schema or document transformers only when standard metadata is not enough.

## Review Priorities

When reviewing Minimal API code, check in this order:

1. HTTP behavior is correct.
2. Request and response contracts are explicit.
3. Validation and error responses are predictable.
4. OpenAPI metadata reflects the real endpoint behavior.
5. Endpoint structure remains small and maintainable.

## Completion Criteria

- Endpoints use explicit request and response models when appropriate.
- Result types and status codes are clear and accurate.
- OpenAPI metadata is present and matches runtime behavior.
- Cross-cutting concerns are applied without overloading handlers.
- The endpoint code remains easy to read and maintain.