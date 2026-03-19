---
name: aspnet-middleware
description: 'Use when creating, reviewing, or troubleshooting custom ASP.NET Core middleware, including pipeline ordering, request and response manipulation, and endpoint routing interaction.'
---

# ASP.NET Core Middleware

Use this skill when an ASP.NET Core application needs custom middleware authored or its middleware pipeline reviewed for correctness and ordering.

## Workflow

1. Identify the cross-cutting concern the middleware addresses.
2. Determine where it belongs in the pipeline relative to other middleware.
3. Implement the middleware as a class or inline delegate.
4. Register it in the correct position in the pipeline.
5. Verify behavior with both terminal and non-terminal requests.

## Middleware Fundamentals

- Middleware is a pipeline of delegates that process HTTP requests and responses.
- Each middleware can process the request, call `next()`, process the response, or short-circuit.
- Order matters: middleware runs in registration order for requests and reverse order for responses.

## Pipeline Ordering

Standard middleware order for ASP.NET Core APIs:

1. Exception handling (`UseExceptionHandler`)
2. HSTS (`UseHsts`)
3. HTTPS redirection (`UseHttpsRedirection`)
4. Response compression (`UseResponseCompression`)
5. Static files (if applicable)
6. Rate limiting (`UseRateLimiter`)
7. CORS (`UseCors`)
8. Authentication (`UseAuthentication`)
9. Authorization (`UseAuthorization`)
10. Output caching (`UseOutputCache`)
11. Custom middleware
12. Endpoint routing (`MapGet`, `MapControllers`, etc.)

- Do not place authentication or authorization middleware after endpoint routing.
- Place exception handling middleware first so it catches all downstream errors.
- Place response compression before any middleware that writes to the response body.

## Class-Based Middleware

- Implement middleware as a class with a constructor that accepts `RequestDelegate next` and any DI services.
- Implement `InvokeAsync(HttpContext context)` as the entry point.
- Call `await next(context)` to pass to the next middleware; omit it to short-circuit.

Representative direction:

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();

        await _next(context);

        stopwatch.Stop();
        _logger.LogInformation(
            "Request {Method} {Path} completed in {ElapsedMs}ms with {StatusCode}",
            context.Request.Method,
            context.Request.Path,
            stopwatch.ElapsedMilliseconds,
            context.Response.StatusCode);
    }
}

// Registration
app.UseMiddleware<RequestTimingMiddleware>();
```

## Inline Middleware

- Use `app.Use(...)` for simple, one-off middleware that does not warrant a class.
- Keep inline middleware small; extract to a class as it grows.

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Request-Id"] = context.TraceIdentifier;
    await next(context);
});
```

## Request and Response Manipulation

- Read the request body by enabling buffering with `context.Request.EnableBuffering()` if the body needs to be read more than once.
- Do not modify the response body after `next()` has started writing — check `context.Response.HasStarted`.
- For response body manipulation, wrap the response stream before calling `next()`.

## Scoped Services in Middleware

- Middleware classes are constructed once (singleton lifetime).
- To use scoped services, accept them as parameters in `InvokeAsync`, not in the constructor.

```csharp
public async Task InvokeAsync(HttpContext context, IMyService service)
{
    // service is resolved per-request
    await _next(context);
}
```

## Short-Circuiting

- Return early without calling `next()` to short-circuit the pipeline.
- Set the response status code and body before returning.
- Common use cases: API key validation, IP allowlisting, maintenance mode.

## Endpoint-Aware Middleware

- After `UseRouting()`, middleware can inspect `context.GetEndpoint()` to see which endpoint was selected.
- Use this to apply behavior conditionally based on endpoint metadata.

## Review Priorities

1. Middleware is registered in the correct pipeline position.
2. Exception handling middleware is first in the pipeline.
3. Authentication and authorization middleware are before endpoint routing.
4. Custom middleware respects `Response.HasStarted` before modifying responses.
5. Scoped services are injected through `InvokeAsync`, not the constructor.

## Completion Criteria

- Custom middleware is positioned correctly in the pipeline.
- Request and response manipulation is safe and does not corrupt the stream.
- Short-circuiting middleware returns appropriate responses.
- Pipeline ordering follows the standard ASP.NET Core convention.
- Middleware behavior is verified for both success and error paths.
