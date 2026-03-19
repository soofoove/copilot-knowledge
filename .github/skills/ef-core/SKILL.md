---
name: ef-core
description: 'Use when designing, querying, tuning, or reviewing Entity Framework Core models, DbContext code, LINQ queries, migrations, and data access performance.'
---

# Entity Framework Core

Use this skill when working with Entity Framework Core for data access design, query optimization, migration management, or code review.

## Workflow

1. Inspect how the application configures and registers its DbContext.
2. Review entity models, relationships, and configuration approach.
3. Evaluate query patterns for correctness and performance.
4. Check migration practices and deployment readiness.
5. Verify concurrency, resilience, and security considerations.

## DbContext Design

- Keep DbContext classes focused and cohesive; avoid a single context for the entire database when bounded contexts exist.
- Use constructor injection for `DbContextOptions`.
- Use `IDbContextFactory<T>` in background services, console apps, and Blazor where scoped lifetime does not fit.
- Register DbContext with the appropriate lifetime: scoped for web apps, transient via factory for workers.
- Separate entity configurations into `IEntityTypeConfiguration<T>` classes rather than a monolithic `OnModelCreating`.

## Entity and Model Design

- Choose surrogate keys (auto-increment, GUID) or natural keys intentionally based on domain requirements.
- Define relationships explicitly through fluent API when conventions are insufficient.
- Use owned entity types for value objects that do not have independent identity.
- Map JSON columns (EF Core 7+) for semi-structured data that does not need relational querying.
- Prefer shadow properties for audit fields like `CreatedAt` or `ModifiedAt` when entities should not expose them.

## Querying

- Use `AsNoTracking()` or `AsNoTrackingWithIdentityResolution()` for read-only queries.
- Prefer projection with `Select()` to retrieve only required fields and avoid over-fetching.
- Use `Include()` and `ThenInclude()` to eager-load related data and prevent N+1 problems.
- Use `AsSplitQuery()` when a single query with multiple includes creates a cartesian explosion.
- Understand when `IQueryable` materializes; avoid accidental client-side evaluation.
- Use compiled queries for frequently executed, parameterized queries in hot paths.
- Use database functions and `EF.Functions` for provider-specific operations instead of client-side workarounds.

## Bulk and Set Operations

- Use `ExecuteUpdateAsync()` and `ExecuteDeleteAsync()` (EF Core 7+) for set-based updates and deletes that bypass change tracking.
- Prefer these over loading entities, modifying, and calling `SaveChangesAsync()` when performance matters and change-tracking side effects are not needed.
- For true bulk inserts at high volume, consider `EFCore.BulkExtensions` or direct `SqlBulkCopy` when EF Core alone is insufficient.

## Change Tracking and Saving

- Batch related changes into a single `SaveChangesAsync()` call to reduce round trips.
- Use concurrency tokens (`[ConcurrencyCheck]`, `[Timestamp]`, or `IsRowVersion()`) for optimistic concurrency control.
- Use explicit transactions when multiple `SaveChangesAsync()` calls must be atomic.
- Avoid detached entity graphs when possible; prefer loading and modifying within the same context scope.

## Connection Resilience

- Enable retry on transient failures with `EnableRetryOnFailure()` for SQL Server and equivalent options for other providers.
- When using execution strategies with retries, wrap manual transactions in `context.Database.CreateExecutionStrategy().ExecuteAsync(...)`.
- Keep connection strings out of source code; use configuration or secret management.

## Interceptors and Diagnostics

- Use `SaveChangesInterceptor` or `DbCommandInterceptor` for cross-cutting concerns like audit logging, soft-delete enforcement, or query tagging.
- Use `.TagWith()` to annotate LINQ queries with context that appears in SQL logs and query plans.
- Enable sensitive data logging only in development; never in production.

## Migrations

- Create small, focused migrations with descriptive names.
- Review generated SQL with `dotnet ef migrations script` before applying to production.
- Use migration bundles (`dotnet ef migrations bundle`) for deployment pipelines.
- Seed reference data through migrations or `HasData()` when it is stable and small.
- Keep migrations idempotent when possible; avoid assumptions about existing data.

## Security

- Always use parameterized queries; avoid string concatenation in `FromSqlRaw` or `ExecuteSqlRaw`.
- Use `FromSqlInterpolated` or `FromSql` (EF Core 7+) for safe interpolated SQL.
- Do not expose `DbContext` or `IQueryable` directly from API endpoints.
- Validate and sanitize any user input that influences query construction.

## Testing

- Prefer SQLite in-memory or Testcontainers with the real provider for integration tests over the EF in-memory provider, which does not enforce relational constraints.
- Use `DbContextFactory` to create isolated contexts per test.
- Test query behavior and migration correctness, not EF internals.
- Seed test data explicitly in each test to avoid shared-state coupling.

## Review Priorities

1. Queries are correct, efficient, and do not cause N+1 or cartesian explosion problems.
2. DbContext lifetime and registration match the hosting model.
3. Relationships and configurations are explicit and intentional.
4. Concurrency control and transactions are applied where data integrity requires them.
5. Migrations are reviewable and safe for production.
6. Connection resilience is configured for cloud and containerized deployments.

## Completion Criteria

- Entity models and configurations are clear and maintainable.
- Queries use projection, tracking, and splitting appropriately.
- Bulk operations use set-based APIs when they improve performance.
- Migrations are small, named descriptively, and their SQL has been reviewed.
- Connection resilience and security practices are in place.
- Tests validate real query behavior, not in-memory approximations.
