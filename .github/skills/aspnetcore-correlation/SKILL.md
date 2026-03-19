---
name: aspnetcore-correlation
description: 'Use when adding cross-service correlation, W3C trace propagation, request tracing middleware, or service identity response headers in an ASP.NET Core application.'
---

# ASP.NET Core Correlation and Service Metadata

Use this skill when an ASP.NET Core application needs cross-service correlation, distributed trace propagation, service identity in HTTP responses, or request-scoped context that flows across service boundaries.

## Goals

- Propagate correlation and trace context across service boundaries using W3C standards.
- Keep service identity consistent in logs, responses, and outbound calls.
- Avoid inventing a custom correlation mechanism when the platform already provides one.
- Keep middleware minimal and predictable.

## Workflow

1. Inspect how the application currently handles distributed tracing and correlation.
2. Determine whether W3C trace context is already flowing or needs to be enabled.
3. Add or adjust middleware for response headers and service identity.
4. Verify correlation across inbound requests, logs, outbound calls, and responses.

## Trace Propagation

### Recommended approach

- Treat `Activity.Current.TraceId` as the primary correlation identifier.
- Preserve an incoming trace if one already exists through `traceparent`.
- Let outgoing HTTP requests propagate the current trace context automatically through `HttpClient` and `IHttpClientFactory`.
- Only add a custom correlation header if you must interoperate with systems that do not understand W3C trace context.
- If a custom header is required, mirror the current trace identifier instead of generating a second unrelated ID.

### Incoming requests

- Prefer ASP.NET Core's default request tracing and distributed tracing behavior.
- Do not generate a new correlation ID when the request already carries a valid distributed trace.
- If no incoming trace exists, let the platform create a new trace and use that throughout the request.

### Outgoing HTTP requests

- Prefer `IHttpClientFactory` and the default diagnostics pipeline so `traceparent` and related context flow automatically.
- Avoid custom delegating handlers that overwrite correlation headers unless there is a clear compatibility reason.
- If a downstream service requires an explicit `X-Correlation-Id` or similar header, set it from `Activity.Current?.TraceId.ToString()` while still preserving standard trace headers.

Representative direction:

```csharp
if (Activity.Current is { } activity)
{
    request.Headers.TryAddWithoutValidation("X-Correlation-Id", activity.TraceId.ToString());
}
```

## Service Identity

### Service name and version

- Define a stable service name and version at startup rather than recomputing them per request.
- Source the values from application configuration, assembly informational version, or deployment metadata.
- Use these values consistently across logs, response headers, and health endpoints.

### Response metadata

- If callers need service metadata in HTTP responses, prefer explicit response headers rather than mutating every response body.
- Keep response metadata minimal and stable.
- If required, return headers such as `X-Service-Name`, `X-Service-Version`, and, when useful, `X-Trace-Id` populated from the current trace.

Representative middleware direction:

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Service-Name"] = serviceName;
    context.Response.Headers["X-Service-Version"] = serviceVersion;

    if (Activity.Current is { } activity)
    {
        context.Response.Headers["X-Trace-Id"] = activity.TraceId.ToString();
    }

    await next();
});
```

## Request-Scoped Context

- For request-scoped logging or telemetry, capture values such as trace ID, request path, method, and user or tenant context when safe.
- Do not duplicate large request payloads into the log or telemetry context.
- Keep the enriched scope consistent with whatever logging framework is in use (Serilog, NLog, or raw `ILogger`).

## Best-Practice Summary

- Use W3C trace propagation as the default.
- Reuse the current trace ID for custom correlation needs.
- Put service metadata in response headers if callers need it.
- Keep correlation and service identity consistent across inbound requests, logs, outbound calls, and responses.
- Avoid inventing parallel correlation mechanisms alongside the platform's distributed tracing.

## Review Priorities

1. W3C trace context flows correctly through the request pipeline.
2. Outbound HTTP calls propagate trace context automatically.
3. Service identity is consistent and not hard-coded in multiple places.
4. Response headers are minimal and do not leak internal details.
5. Custom correlation headers only exist when required for interoperability.

## Completion Criteria

- Incoming requests preserve or create a trace context.
- Outgoing HTTP requests propagate the current trace automatically.
- Service name and version are configured once and used consistently.
- Response metadata middleware is minimal and predictable.
- No parallel or conflicting correlation mechanisms exist.
