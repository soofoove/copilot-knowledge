---
name: aspnet-validation-error-handling
description: 'Use when adding, reviewing, or standardizing input validation, error handling, ProblemDetails responses, or global exception middleware in ASP.NET Core APIs.'
---

# ASP.NET Core Validation and Error Handling

Use this skill when an ASP.NET Core application needs consistent input validation, error responses, or exception handling middleware.

## Workflow

1. Determine the validation approach: DataAnnotations, FluentValidation, or manual.
2. Configure model validation behavior for the API style (Minimal API vs controllers).
3. Implement ProblemDetails-based error responses for consistency.
4. Add global exception handling middleware.
5. Verify error responses are predictable, safe, and informative.

## Input Validation

### DataAnnotations

- Use `[Required]`, `[StringLength]`, `[Range]`, `[RegularExpression]`, and other built-in attributes for simple constraints.
- For controllers with `[ApiController]`, model validation is automatic — invalid models return `400` with `ValidationProblemDetails`.
- For Minimal APIs, model validation is not automatic; use endpoint filters or manual validation.

### FluentValidation

- Prefer FluentValidation when validation rules are complex, conditional, or depend on multiple properties.
- Register validators in DI and invoke them explicitly or through an endpoint filter.
- Keep validators focused on one request type.
- Do not mix FluentValidation and DataAnnotations on the same model unless intentional.

### Minimal API Validation

- Use an endpoint filter to validate request objects before the handler runs.
- Return `TypedResults.ValidationProblem(errors)` for validation failures.

Representative direction:

```csharp
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var model = context.Arguments.OfType<T>().FirstOrDefault();
        if (model is null)
            return TypedResults.ValidationProblem(
                new Dictionary<string, string[]>
                {
                    ["body"] = ["Request body is required."]
                });

        // Validate using your preferred approach
        // Return TypedResults.ValidationProblem(errors) on failure

        return await next(context);
    }
}
```

## ProblemDetails (RFC 9457)

- Use `ProblemDetails` and `ValidationProblemDetails` as the standard error response shape for all API errors.
- Configure the built-in ProblemDetails service (.NET 7+) for consistent formatting.
- Include `type`, `title`, `status`, and `detail` fields. Add `instance` when the error is tied to a specific request.
- Do not include stack traces, internal exception messages, or sensitive data in production error responses.

Representative direction:

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        context.ProblemDetails.Extensions["traceId"] =
            Activity.Current?.Id ?? context.HttpContext.TraceIdentifier;
    };
});
```

## Global Exception Handling

- Use `IExceptionHandler` (.NET 8+) or exception-handling middleware for unhandled exceptions.
- Map known exception types to appropriate HTTP status codes.
- Log the full exception server-side; return only a safe ProblemDetails response to the client.
- Do not catch and swallow exceptions silently.

Representative direction:

```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "Unhandled exception occurred");

        httpContext.Response.StatusCode = exception switch
        {
            ArgumentException => StatusCodes.Status400BadRequest,
            KeyNotFoundException => StatusCodes.Status404NotFound,
            UnauthorizedAccessException => StatusCodes.Status403Forbidden,
            _ => StatusCodes.Status500InternalServerError
        };

        await httpContext.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = httpContext.Response.StatusCode,
            Title = "An error occurred",
            Type = $"https://httpstatuses.io/{httpContext.Response.StatusCode}"
        }, cancellationToken);

        return true;
    }
}
```

## Result and Error Patterns

- For domain-level errors that are not exceptions, consider a result pattern (`Result<T>`) to distinguish success from expected failures without throwing.
- Map result failures to appropriate ProblemDetails responses at the endpoint level.
- Reserve exceptions for truly unexpected conditions.

## Status Code Guidance

| Scenario | Status Code |
|---|---|
| Validation failure | `400 Bad Request` |
| Authentication missing or invalid | `401 Unauthorized` |
| Insufficient permissions | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| Business rule conflict | `409 Conflict` or `422 Unprocessable Entity` |
| Unhandled server error | `500 Internal Server Error` |

## Review Priorities

1. All endpoints validate input before processing.
2. Error responses use ProblemDetails consistently.
3. Global exception handling catches unhandled errors and responds safely.
4. Production responses do not leak stack traces, connection strings, or internal details.
5. Validation approach is consistent across the API surface.

## Completion Criteria

- Input validation is applied to all endpoints that accept external data.
- Error responses follow ProblemDetails format with appropriate status codes.
- Global exception handling is registered and logs errors server-side.
- No sensitive information is exposed in error responses.
- Validation and error patterns are consistent between Minimal API and controller endpoints.
