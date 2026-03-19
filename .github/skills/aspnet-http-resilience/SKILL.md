---
name: aspnet-http-resilience
description: 'Use when configuring IHttpClientFactory, typed HTTP clients, resilience policies (retry, circuit breaker, timeout), or service-to-service HTTP communication in ASP.NET Core.'
---

# ASP.NET Core HTTP Resilience

Use this skill when an ASP.NET Core application makes outbound HTTP calls and needs proper client management, resilience policies, or service-to-service communication patterns.

## Workflow

1. Identify outbound HTTP dependencies and their reliability characteristics.
2. Register HTTP clients using `IHttpClientFactory` with appropriate configuration.
3. Add resilience policies: retry, circuit breaker, timeout, and hedging as needed.
4. Configure delegating handlers for cross-cutting concerns.
5. Verify resilience behavior under failure conditions.

## IHttpClientFactory

- Always use `IHttpClientFactory` instead of creating `HttpClient` instances directly; this prevents socket exhaustion and DNS caching problems.
- Prefer named or typed clients over the base factory when the client has specific configuration.
- Register clients in DI during startup, not at call sites.

### Named Clients

```csharp
builder.Services.AddHttpClient("PaymentService", client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:Payment:BaseUrl"]!);
    client.DefaultRequestHeaders.Add("Accept", "application/json");
});
```

### Typed Clients

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:Payment:BaseUrl"]!);
});
```

## Resilience with Microsoft.Extensions.Http.Resilience

- Prefer `Microsoft.Extensions.Http.Resilience` (.NET 8+) over raw Polly configuration for HTTP-specific resilience.
- Use `AddStandardResilienceHandler()` for a sensible default pipeline that includes retry, circuit breaker, and timeout.
- Customize individual policies when defaults are insufficient.

Representative direction:

```csharp
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>()
    .AddStandardResilienceHandler();
```

### Custom Resilience Pipeline

```csharp
builder.Services.AddHttpClient<ICatalogClient, CatalogClient>()
    .AddResilienceHandler("catalog-pipeline", pipeline =>
    {
        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
                .HandleResult(r => r.StatusCode == System.Net.HttpStatusCode.ServiceUnavailable)
                .Handle<HttpRequestException>()
        });

        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            SamplingDuration = TimeSpan.FromSeconds(30),
            FailureRatio = 0.5,
            MinimumThroughput = 10,
            BreakDuration = TimeSpan.FromSeconds(15)
        });

        pipeline.AddTimeout(TimeSpan.FromSeconds(10));
    });
```

## Polly v8 (Standalone)

- When `Microsoft.Extensions.Http.Resilience` is not available (pre-.NET 8 or non-HTTP scenarios), use Polly v8 directly.
- Define `ResiliencePipeline<HttpResponseMessage>` and register it through the Polly DI extensions.
- Avoid mixing Polly v7 and v8 patterns in the same project.

## Delegating Handlers

- Use delegating handlers for cross-cutting HTTP concerns: correlation headers, logging, authentication token injection.
- Keep handlers focused on a single responsibility.
- Register them with `.AddHttpMessageHandler<T>()`.

Representative direction:

```csharp
public class CorrelationIdHandler : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request,
        CancellationToken cancellationToken)
    {
        if (Activity.Current is { } activity)
        {
            request.Headers.TryAddWithoutValidation(
                "X-Correlation-Id", activity.TraceId.ToString());
        }

        return await base.SendAsync(request, cancellationToken);
    }
}
```

## Timeout and Cancellation

- Always set a timeout on HTTP calls, either through the resilience pipeline or `HttpClient.Timeout`.
- Propagate `CancellationToken` through to `SendAsync` and service methods.
- Use linked cancellation token sources when combining caller cancellation with a timeout.

## Service-to-Service Patterns

- Use service discovery (Aspire, Consul, configuration) for dynamic base addresses rather than hardcoding URLs.
- Pass authentication tokens downstream using a delegating handler or token-management library.
- Stream large responses with `HttpCompletionOption.ResponseHeadersRead` to avoid buffering.
- Deserialize from the response stream, not from a string: `await response.Content.ReadFromJsonAsync<T>(cancellationToken)`.

## Review Priorities

1. `HttpClient` is managed through `IHttpClientFactory`, not instantiated directly.
2. Resilience policies (retry, circuit breaker, timeout) are configured for external dependencies.
3. Retry policies use exponential backoff with jitter and are idempotency-aware.
4. Circuit breakers prevent cascading failures during downstream outages.
5. Timeouts are set and cancellation tokens are propagated.
6. Delegating handlers are focused and do not duplicate platform behavior.

## Completion Criteria

- All outbound HTTP clients are registered through `IHttpClientFactory`.
- Resilience policies match the reliability characteristics of each dependency.
- Timeouts and cancellation are configured end-to-end.
- Cross-cutting concerns use delegating handlers rather than inline code.
- Service-to-service communication streams large payloads and avoids unnecessary buffering.
