---
name: aspnet-health-checks
description: 'Use when adding, reviewing, or configuring health checks in ASP.NET Core, including liveness, readiness, dependency checks, and container probe integration.'
---

# ASP.NET Core Health Checks

Use this skill when an ASP.NET Core application needs health check endpoints for monitoring, container orchestration, or load balancer integration.

## Workflow

1. Identify which dependencies need health checks (database, cache, message broker, external APIs).
2. Register health checks with appropriate tags for liveness vs readiness.
3. Map health check endpoints with filtering by tag.
4. Configure response format and caching.
5. Verify health check behavior in both healthy and degraded scenarios.

## Liveness vs Readiness

- **Liveness** checks confirm the process is running and not deadlocked. They should be lightweight and avoid checking external dependencies.
- **Readiness** checks confirm the application can serve traffic, including that dependencies are reachable.
- Use tags to separate liveness and readiness checks and map them to different endpoints.

Representative direction:

```csharp
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddSqlServer(
        connectionString: builder.Configuration.GetConnectionString("Default")!,
        name: "sqlserver",
        tags: ["ready"])
    .AddRedis(
        redisConnectionString: builder.Configuration.GetConnectionString("Redis")!,
        name: "redis",
        tags: ["ready"]);
```

## Mapping Endpoints

- Map separate endpoints for liveness and readiness using tag filtering.
- Use `/healthz/live` and `/healthz/ready` or similar clear paths.
- Consider a `/healthz` aggregate endpoint for general monitoring.

Representative direction:

```csharp
app.MapHealthChecks("/healthz/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live")
});

app.MapHealthChecks("/healthz/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});
```

## Community Health Check Packages

- Use `AspNetCore.HealthChecks.*` packages for common dependencies: SQL Server, PostgreSQL, Redis, RabbitMQ, Azure services, etc.
- Prefer these over writing custom checks for standard infrastructure.
- Pin package versions and review them like any other dependency.

## Custom Health Checks

- Implement `IHealthCheck` for application-specific checks (e.g., verifying a required configuration value, checking disk space, or validating a downstream API contract).
- Keep checks fast; set a timeout to prevent slow checks from blocking the endpoint.
- Return `HealthCheckResult.Healthy()`, `.Degraded()`, or `.Unhealthy()` with a descriptive message.

Representative direction:

```csharp
public class DownstreamApiHealthCheck : IHealthCheck
{
    private readonly IHttpClientFactory _httpClientFactory;

    public DownstreamApiHealthCheck(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        var client = _httpClientFactory.CreateClient("downstream");
        try
        {
            var response = await client.GetAsync("/healthz", cancellationToken);
            return response.IsSuccessStatusCode
                ? HealthCheckResult.Healthy()
                : HealthCheckResult.Degraded("Downstream returned non-success status");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Downstream unreachable", ex);
        }
    }
}
```

## Container and Kubernetes Integration

- Map liveness probes to the liveness endpoint and readiness probes to the readiness endpoint.
- Set probe intervals and thresholds in the container/pod configuration, not in the health check itself.
- Ensure liveness checks do not depend on external services — a database outage should not cause the container to be killed and restarted.
- For startup probes, consider a separate endpoint or a longer initial delay on the readiness probe.

## Response Formatting

- Use a JSON response writer when monitoring tools need structured output.
- Include check name, status, duration, and description in the response.
- Do not include sensitive details like connection strings or credentials in health check output.

## Review Priorities

1. Health checks exist for all critical dependencies.
2. Liveness and readiness checks are separated with appropriate tags.
3. Liveness checks are lightweight and do not depend on external services.
4. Health check endpoints do not leak sensitive configuration.
5. Container probes are mapped to the correct endpoints.

## Completion Criteria

- Health check endpoints are mapped and return structured responses.
- Dependencies have appropriate readiness checks registered.
- Liveness checks confirm the process is alive without external dependencies.
- Response format is compatible with the monitoring and orchestration tools in use.
- Health check behavior has been verified under both healthy and degraded conditions.
