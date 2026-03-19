---
name: opentelemetry-dotnet
description: 'Use when adding, configuring, or reviewing OpenTelemetry instrumentation in .NET applications, including traces, metrics, logs, OTLP export, custom spans, and Aspire dashboard integration.'
---

# OpenTelemetry for .NET

Use this skill when a .NET application needs observability instrumentation with OpenTelemetry, including distributed tracing, metrics, and log export.

## Workflow

1. Identify the observability requirements: traces, metrics, logs, or all three.
2. Add OpenTelemetry SDK packages and instrumentation libraries.
3. Configure the exporter: OTLP, console, or provider-specific (Zipkin, Jaeger, Prometheus).
4. Add custom instrumentation where automatic instrumentation is insufficient.
5. Verify telemetry flows through the pipeline to the collector or dashboard.

## Package Selection

| Signal | Core Package | Common Instrumentation |
|---|---|---|
| Traces | `OpenTelemetry.Extensions.Hosting` | `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.HttpClient`, `OpenTelemetry.Instrumentation.SqlClient`, `OpenTelemetry.Instrumentation.EntityFrameworkCore` |
| Metrics | `OpenTelemetry.Extensions.Hosting` | `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.Runtime` |
| Logs | `OpenTelemetry.Extensions.Hosting` | Built-in via `ILogger` integration |
| Export | `OpenTelemetry.Exporter.OpenTelemetryProtocol` | OTLP (gRPC or HTTP) |

## ASP.NET Core Setup

Representative direction:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService(
            serviceName: builder.Configuration["ServiceName"] ?? "my-api",
            serviceVersion: typeof(Program).Assembly
                .GetCustomAttribute<AssemblyInformationalVersionAttribute>()?.InformationalVersion))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter());

builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeScopes = true;
    logging.IncludeFormattedMessage = true;
    logging.AddOtlpExporter();
});
```

## OTLP Exporter Configuration

- Configure the OTLP endpoint through environment variables or `appsettings.json`.
- Standard environment variables: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`.
- For Aspire, the dashboard endpoint is configured automatically by the AppHost.
- For standalone collectors, set the endpoint explicitly.

## Custom Traces

- Create an `ActivitySource` for custom spans in business logic.
- Name the source after the application or domain area.
- Add meaningful tags (attributes) to spans for filtering and analysis.

Representative direction:

```csharp
public static class Telemetry
{
    public static readonly ActivitySource Source = new("MyApp.Orders");
}

// Usage in service code:
using var activity = Telemetry.Source.StartActivity("ProcessOrder");
activity?.SetTag("order.id", orderId);
activity?.SetTag("order.items.count", items.Count);
```

- Register the custom source in the tracing builder: `.AddSource("MyApp.Orders")`.

## Custom Metrics

- Use `Meter` to define counters, histograms, and gauges for business metrics.
- Follow OpenTelemetry semantic conventions for naming.

Representative direction:

```csharp
public static class Telemetry
{
    private static readonly Meter Meter = new("MyApp.Orders");
    public static readonly Counter<long> OrdersCreated = Meter.CreateCounter<long>("orders.created");
    public static readonly Histogram<double> OrderProcessingDuration =
        Meter.CreateHistogram<double>("orders.processing.duration", "ms");
}
```

- Register the custom meter: `.AddMeter("MyApp.Orders")`.

## Aspire Dashboard Integration

- When running under Aspire, OTLP export is configured automatically through environment variables injected by the AppHost.
- The Aspire dashboard provides real-time traces, metrics, and structured logs.
- For standalone use, run the dashboard container: `mcr.microsoft.com/dotnet/aspire-dashboard`.

## Log Correlation

- OpenTelemetry automatically correlates `ILogger` log entries with the active trace when the logging exporter is configured.
- Use structured logging properties; avoid string concatenation.
- For Serilog integration, use `Serilog.Sinks.OpenTelemetry` or export through the `ILogger` bridge.

## Review Priorities

1. All three signals (traces, metrics, logs) are configured when full observability is required.
2. Instrumentation libraries match the application's dependencies (HTTP, EF Core, SQL).
3. Custom instrumentation uses `ActivitySource` and `Meter` with clear naming.
4. OTLP endpoint is configured through environment variables or settings, not hardcoded.
5. Service name and version are set in the resource configuration.

## Completion Criteria

- OpenTelemetry SDK is configured with appropriate instrumentation libraries.
- Traces, metrics, and logs flow to the configured exporter.
- Custom spans and metrics cover key business operations.
- Service identity (name, version) is consistent across all telemetry signals.
- The telemetry pipeline has been verified end-to-end.
