---
name: aspnet-integration-testing
description: 'Use when writing or reviewing integration tests for ASP.NET Core APIs using WebApplicationFactory, Testcontainers, authenticated test requests, or API contract verification.'
---

# ASP.NET Core Integration Testing

Use this skill when writing or reviewing integration tests that exercise ASP.NET Core endpoints through the real middleware pipeline.

## Workflow

1. Identify the test scope: endpoint behavior, middleware, authentication, or data access.
2. Configure `WebApplicationFactory<T>` with appropriate service overrides.
3. Write tests that exercise the HTTP pipeline end-to-end.
4. Use Testcontainers for database-dependent tests when the real provider matters.
5. Verify responses, status codes, and payload contracts.

## WebApplicationFactory Setup

- Use `WebApplicationFactory<TEntryPoint>` to host the application in-process for testing.
- Create a custom factory class when shared configuration is needed across tests.
- Override `ConfigureWebHost` to replace real services with test doubles or test configuration.
- Prefer replacing only the services that must differ in tests; keep the rest of the real pipeline.

Representative direction:

```csharp
public class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Replace the real database with a test database
            var descriptor = services.SingleOrDefault(
                d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
            if (descriptor is not null)
                services.Remove(descriptor);

            services.AddDbContext<AppDbContext>(options =>
                options.UseInMemoryDatabase("TestDb"));
        });
    }
}
```

## Writing Integration Tests

- Each test should use the `HttpClient` obtained from the factory.
- Assert on status codes, response headers, and deserialized response bodies.
- Test both success and failure paths, including validation errors and not-found cases.
- Use a fresh client per test or test class to avoid state leakage.

Representative direction:

```csharp
public class OrdersEndpointTests : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client;

    public OrdersEndpointTests(ApiFactory factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetOrder_ReturnsNotFound_WhenOrderDoesNotExist()
    {
        var response = await _client.GetAsync("/api/orders/999");

        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

## Authenticated Test Requests

- For APIs that require authentication, configure a test authentication scheme that bypasses real token validation.
- Use `AddAuthentication("Test").AddScheme<AuthenticationSchemeOptions, TestAuthHandler>(...)` to issue test claims.
- Set specific claims and roles in the test handler to exercise different authorization paths.
- Alternatively, generate real test tokens when the test must validate the full token pipeline.

## Testcontainers for Real Databases

- Use Testcontainers to spin up real database instances (SQL Server, PostgreSQL, etc.) for integration tests that need query fidelity.
- Initialize the container in a shared fixture and pass the connection string to `WebApplicationFactory`.
- Apply migrations in the test setup to ensure the schema is current.
- Prefer Testcontainers over `InMemory` when testing EF Core queries that rely on provider-specific behavior.

Representative direction:

```csharp
public class DatabaseFixture : IAsyncLifetime
{
    private readonly MsSqlContainer _container = new MsSqlBuilder().Build();

    public string ConnectionString => _container.GetConnectionString();

    public async Task InitializeAsync() => await _container.StartAsync();
    public async Task DisposeAsync() => await _container.DisposeAsync();
}
```

## API Contract Verification

- Assert the shape of response payloads, not just status codes.
- Verify ProblemDetails structure for error responses.
- Verify that OpenAPI-documented response types match actual responses.
- Consider snapshot or approval testing for complex response shapes.

## Test Data Management

- Seed test data explicitly per test or per fixture to avoid hidden coupling between tests.
- Clean up or isolate data so tests can run in any order and in parallel.
- Prefer factory methods or builders for creating test entities to reduce duplication.

## Review Priorities

1. Tests exercise the full HTTP pipeline, not just the handler in isolation.
2. Service overrides are minimal and intentional.
3. Authentication is testable without requiring real identity providers.
4. Database tests use an appropriate provider (Testcontainers or InMemory) for the assertions being made.
5. Tests verify both success and failure paths with clear assertions.

## Completion Criteria

- Integration tests use `WebApplicationFactory<T>` to host the application.
- Service replacements are scoped and do not remove more of the pipeline than necessary.
- Authenticated endpoints are testable with a configurable claims identity.
- Database-dependent tests use Testcontainers when query fidelity matters.
- Response assertions cover status codes, payload shape, and error format.
