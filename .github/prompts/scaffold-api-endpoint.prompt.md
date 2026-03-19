---
description: 'Scaffold a new ASP.NET Core API endpoint with validation, error handling, and OpenAPI metadata.'
agent: 'ask'
---

Create an ASP.NET Core API endpoint with the following checklist:

1. **Request model** — Define a request DTO with validation attributes.
2. **Response model** — Define a response DTO. Use records for immutability.
3. **Endpoint** — Register the endpoint (Minimal API or controller based on the existing project style).
4. **Validation** — Validate input and return `ValidationProblem` on failure.
5. **Error handling** — Return `ProblemDetails` for errors with appropriate status codes.
6. **OpenAPI** — Add summary, description, tags, and `ProducesResponseType` metadata.
7. **Service layer** — Delegate business logic to an injected service.

Ask me what resource/action the endpoint handles before generating code.
