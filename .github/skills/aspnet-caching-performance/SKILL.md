---
name: aspnet-caching-performance
description: 'Use when adding or reviewing caching strategies, output caching, HybridCache, distributed cache, response compression, pagination, filtering, or sorting in ASP.NET Core APIs.'
---

# ASP.NET Core Caching and Performance

Use this skill when an ASP.NET Core application needs caching, pagination, or response optimization for better throughput and latency.

## Workflow

1. Identify which responses or data benefit from caching.
2. Choose the appropriate caching layer: output cache, distributed cache, or HybridCache.
3. Configure cache policies, expiration, and invalidation.
4. Add pagination, filtering, and sorting for large data sets.
5. Configure response compression when payload size is a concern.
6. Measure before and after to confirm improvements.

## Output Caching (.NET 7+)

- Use output caching middleware to cache entire HTTP responses for idempotent endpoints.
- Define named policies with vary-by rules (query string, header, route values).
- Tag cached entries for targeted invalidation.

Representative direction:

```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(builder => builder.Expire(TimeSpan.FromMinutes(5)));
    options.AddPolicy("ByCatalog", builder =>
        builder.SetVaryByQuery("category", "page")
               .Tag("catalog")
               .Expire(TimeSpan.FromMinutes(10)));
});

app.UseOutputCache();

app.MapGet("/api/products", GetProducts)
    .CacheOutput("ByCatalog");
```

- Invalidate cached entries when underlying data changes:

```csharp
app.MapPost("/api/products", async (IOutputCacheStore cache, ...) =>
{
    // ... create product
    await cache.EvictByTagAsync("catalog", default);
});
```

## HybridCache (.NET 9+)

- Use `HybridCache` for a unified L1 (in-process) + L2 (distributed) cache with stampede protection built in.
- Prefer `HybridCache` over raw `IMemoryCache` + `IDistributedCache` combinations in new code.
- Use the `GetOrCreateAsync` pattern to avoid cache stampedes.

Representative direction:

```csharp
builder.Services.AddHybridCache(options =>
{
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(10),
        LocalCacheExpiration = TimeSpan.FromMinutes(2)
    };
});
```

```csharp
public class ProductService
{
    private readonly HybridCache _cache;

    public ProductService(HybridCache cache) => _cache = cache;

    public async Task<Product?> GetProductAsync(int id, CancellationToken ct)
    {
        return await _cache.GetOrCreateAsync(
            $"product:{id}",
            async token => await _repository.FindByIdAsync(id, token),
            cancellationToken: ct);
    }
}
```

## Distributed Cache (IDistributedCache)

- Use `IDistributedCache` when the application runs on multiple instances and needs shared cache.
- Common providers: Redis (`AddStackExchangeRedisCache`), SQL Server (`AddDistributedSqlServerCache`).
- Serialize cached values intentionally; prefer `System.Text.Json` for JSON payloads.
- Set both absolute and sliding expiration to prevent stale data and unbounded growth.

## In-Memory Cache (IMemoryCache)

- Use `IMemoryCache` for fast, single-instance caching of small, frequently accessed data.
- Set size limits and eviction policies to prevent unbounded memory growth.
- Be aware that in-memory cache is per-process and not shared across instances.

## Pagination, Filtering, and Sorting

- Always paginate large collections; never return unbounded result sets.
- Accept pagination parameters (`page`, `pageSize`) and enforce a maximum page size.
- Support filtering via query string parameters matched to indexed columns.
- Support sorting with a `sortBy` and `sortDirection` pattern.
- Return total count or a continuation token depending on the use case.

Representative direction:

```csharp
app.MapGet("/api/products", async (
    [AsParameters] PaginationParams paging,
    AppDbContext db,
    CancellationToken ct) =>
{
    var query = db.Products.AsNoTracking();

    if (!string.IsNullOrWhiteSpace(paging.Category))
        query = query.Where(p => p.Category == paging.Category);

    var total = await query.CountAsync(ct);
    var items = await query
        .OrderBy(p => p.Name)
        .Skip((paging.Page - 1) * paging.PageSize)
        .Take(paging.PageSize)
        .ToListAsync(ct);

    return TypedResults.Ok(new PagedResult<Product>(items, total, paging.Page, paging.PageSize));
});
```

## Response Compression

- Enable response compression middleware for text-based content types (JSON, HTML).
- Use Brotli as the primary compression algorithm with gzip as fallback.
- Do not compress already-compressed content (images, pre-compressed files).
- Be aware that compression over HTTPS can be a vector for BREACH-style attacks on sensitive data; disable for responses containing secrets or CSRF tokens.

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
});
```

## Review Priorities

1. Caching is applied to the correct endpoints with intentional expiration and invalidation.
2. Large collections are paginated and never returned unbounded.
3. Cache keys are deterministic and include all varying parameters.
4. Distributed cache is used when the app runs multi-instance.
5. Response compression is configured for appropriate content types.

## Completion Criteria

- Caching strategy matches the read/write patterns and deployment topology.
- Output cache or HybridCache is configured with expiration and invalidation.
- Pagination is enforced for all list endpoints with a maximum page size.
- Filtering and sorting are supported where they reduce payload size.
- Response compression is enabled with appropriate algorithms.
- Performance improvements are measurable.
