---
name: aspnet-api-versioning
description: 'Use when adding, reviewing, or configuring API versioning in ASP.NET Core, including URL, query string, and header versioning, sunset policies, and version-aware OpenAPI documentation.'
---

# ASP.NET Core API Versioning

Use this skill when an ASP.NET Core API needs versioning support for managing breaking changes, multiple API generations, or client migration.

## Workflow

1. Choose a versioning strategy: URL segment, query string, or header.
2. Install and configure `Asp.Versioning.Http` or `Asp.Versioning.Mvc`.
3. Apply version metadata to endpoints or controllers.
4. Configure default version behavior and sunset policies.
5. Generate version-aware OpenAPI documents.
6. Verify that versioned endpoints resolve correctly.

## Versioning Strategy

| Strategy | Example | When to use |
|---|---|---|
| URL segment | `/api/v2/orders` | Most common and explicit; easy to discover and cache |
| Query string | `/api/orders?api-version=2.0` | Useful when URL segments are impractical |
| Header | `X-Api-Version: 2.0` | When URLs must remain stable across versions |
| Media type | `Accept: application/json;v=2.0` | Content negotiation based; less common |

- URL segment versioning is the default recommendation for most REST APIs.
- Do not mix strategies in the same API unless there is a specific migration reason.

## Minimal API Configuration

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
})
.AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

### Versioned Route Groups

```csharp
var v1 = app.NewVersionedApi("Orders")
    .MapGroup("/api/v{version:apiVersion}/orders")
    .HasApiVersion(1, 0);

var v2 = app.NewVersionedApi("Orders")
    .MapGroup("/api/v{version:apiVersion}/orders")
    .HasApiVersion(2, 0);

v1.MapGet("/", GetOrdersV1);
v2.MapGet("/", GetOrdersV2);
```

## Controller-Based Configuration

```csharp
[ApiController]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")]
    public IActionResult GetV1() => Ok(/* v1 shape */);

    [HttpGet]
    [MapToApiVersion("2.0")]
    public IActionResult GetV2() => Ok(/* v2 shape */);
}
```

## Sunset Policies

- Advertise deprecated versions using `options.Policies` and the `Sunset` response header.
- Communicate deprecation timelines to API consumers before removing a version.
- When a version is sunset, return `410 Gone` or redirect to the latest version.

Representative direction:

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.Policies.Sunset(1, 0)
        .Effective(new DateTimeOffset(2026, 6, 1, 0, 0, 0, TimeSpan.Zero))
        .Link("https://docs.example.com/api/migration")
            .Title("v1 to v2 Migration Guide")
            .Type("text/html");
});
```

## OpenAPI Integration

- Use `AddApiExplorer` with `SubstituteApiVersionInUrl = true` for proper API docs.
- Generate separate OpenAPI documents per major version when the API surface diverges significantly.
- Ensure that version-specific schemas and examples appear in the correct document.

## Review Priorities

1. Versioning strategy is consistent across the API surface.
2. Default version behavior is explicit and intentional.
3. Deprecated versions have sunset policies and migration documentation.
4. OpenAPI documents reflect the version boundaries accurately.
5. Versioned routes do not collide or shadow each other.

## Completion Criteria

- API versioning is configured with a clear, consistent strategy.
- Endpoints are mapped to specific versions with correct metadata.
- Sunset policies are in place for deprecated versions.
- OpenAPI documentation is version-aware and accurate.
- Version resolution is verified for both explicit and default version requests.
