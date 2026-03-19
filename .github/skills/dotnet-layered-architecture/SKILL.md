---
name: dotnet-layered-architecture
description: 'Use when developing, reviewing, or asking questions about .NET services structured with the 3-layer (Presentation, Business Logic / Application Service, Data Access) architecture pattern.'
---

# .NET 3-Layer Architecture

Use this skill when building or reviewing .NET service code that follows a classic 3-layer (Presentation → Business Logic / Application Service → Data Access) architecture. The goal is to help keep responsibilities cleanly separated, dependencies flowing in the right direction, and code easy to test and extend.

---

## The Three Layers

### 1. Presentation Layer

**Responsibility:** Accept input, route to the right service, return output. No business logic.

Typical .NET artifacts:
- ASP.NET Core controllers (`[ApiController]`)
- Minimal API endpoint definitions
- Blazor components/code-behind that call application services
- SignalR hub methods that delegate to a service

Rules:
- Map incoming requests to **request DTOs**; map service results to **response DTOs**.
- Do not call repositories, DbContext, or infrastructure services directly.
- Do not make business decisions. If-conditions that check business state belong in the service layer.
- Validate input format/shape here (model binding, FluentValidation, data annotations). Domain validity belongs in the service layer.

### 2. Business Logic / Application Service Layer

**Responsibility:** Contain all domain rules, orchestration, and use-case logic.

Typical .NET artifacts:
- `IOrderService` / `OrderService`
- Domain model classes and value objects
- Command/query handlers (CQRS style)
- Input validators for business rules

Rules:
- Accept and return **application-level DTOs or domain objects**, never EF Core entities directly.
- Depend on **interfaces** for data access (e.g., `IOrderRepository`), not concrete implementations.
- Do not reference `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`, or other infrastructure packages.
- Throw domain exceptions (`OrderNotFoundException`, `InvalidOrderStateException`) not `HttpResponseException` or HTTP status codes.
- Should be fully unit-testable without a database or HTTP stack.

### 3. Data Access Layer

**Responsibility:** Implement persistence — read and write data.

Typical .NET artifacts:
- `OrderRepository : IOrderRepository`
- `AppDbContext` (EF Core)
- Migration files
- External API clients (thin wrappers that implement interfaces defined in the service layer)

Rules:
- Implement interfaces defined in the **service layer** — dependency direction flows upward, implementations live downward.
- Map EF Core entities to domain/DTO objects before returning them upward; do not leak EF entities past this layer unless the project has explicitly adopted a thin-repository approach and that trade-off is understood.
- Do not contain business logic. Filtering by business rules belongs in the service layer; filtering by persistence query belongs here.
- Register concrete implementations via DI in `Program.cs` / `Startup.cs`, not inside the service layer.

---

## Canonical Project Structure

```
MyService.Api/              ← Presentation layer
  Controllers/
  Endpoints/
  Dto/                      ← Request/response DTOs
  Program.cs

MyService.Core/             ← Business Logic / Application Service layer
  Services/
    IOrderService.cs
    OrderService.cs
  Interfaces/               ← Repository/client contracts owned by this layer
    IOrderRepository.cs
  Domain/                   ← Domain models, value objects, enums
  Exceptions/               ← Domain exceptions

MyService.Infrastructure/   ← Data Access layer
  Repositories/
    OrderRepository.cs
  Persistence/
    AppDbContext.cs
    Migrations/
  ExternalClients/
```

Project reference rules:
- `Api` → references `Core` and `Infrastructure` (only for DI registration in `Program.cs`)
- `Core` → references nothing in the solution (no project references)
- `Infrastructure` → references `Core` (to implement its interfaces)

---

## Dependency Direction

```
Presentation  ──depends on──►  Core  ◄──depends on──  Infrastructure
```

- `Core` never depends on `Infrastructure` or `Api`.
- `Infrastructure` never depends on `Api`.
- `Api` wires them together in `Program.cs` via DI.

If you find yourself importing `Infrastructure` or EF types inside `Core`, that is a dependency-direction violation.

---

## Common Violations and What to Suggest

| Observation | Risk | Suggestion |
|---|---|---|
| Controller calls `DbContext` or repository directly | Business logic bypasses the service layer; controller becomes untestable in isolation | Consider introducing a service class that owns this data access and call it from the controller |
| Service class references `HttpContext` or `IActionResult` | Service is coupled to the HTTP stack; it cannot be reused in workers or tests easily | Return a domain result or domain exception; let the controller map it to an HTTP response |
| EF entity returned directly from a repository and used in the presentation layer | Accidental lazy-loading, serialization issues, and leaking persistence detail to the UI | Map the entity to a DTO or domain object in the data access layer before returning it upward |
| Business validation logic in a controller action | Validation is not reusable; adding a CLI or background worker means duplicating it | Move the validation into the service or a dedicated validator the service calls |
| `IOrderRepository` defined in the `Infrastructure` project | Core depends on Infrastructure to use the interface (inverted, wrong direction) | Move the interface to `Core`; Infrastructure implements it |
| Service registers its own repository via `new` or service-locator | Hard couple to implementation; bypasses DI and makes unit testing hard | Inject the repository interface through the constructor; register the concrete class in `Program.cs` |
| Domain exceptions return HTTP status codes (`HttpResponseException`) | Ties domain logic to transport protocol | Throw domain-specific exceptions; handle them in an exception middleware or controller filter that maps to HTTP responses |

---

## Review Guidance

When reviewing code for architectural alignment:

- **Describe what you observe**, not a verdict. Say "this method is currently in the controller" not "this is wrong."
- **Explain the trade-off** in concrete terms applicable to this codebase. What breaks, becomes harder to test, or creates coupling?
- **Propose the minimal change** that improves alignment. Don't require a full restructure when a small move solves it.
- **Acknowledge valid deviations.** Some shortcuts are intentional for small or early-stage services. Note them as trade-offs to revisit if the service grows.
- **Ask before assuming intent.** If it's unclear whether a deviation is deliberate, ask first.

### Language to use

| Instead of | Prefer |
|---|---|
| "This is wrong / violates the architecture" | "This currently places X in the Y layer; it could be moved to Z to keep the layers aligned" |
| "You should not do this" | "One thing to consider: …" or "This works, though it creates a coupling between … and …" |
| "The approach is incorrect" | "This would be difficult to unit test as-is because …; extracting it to a service would make it testable without a database" |

---

## DI Registration Pattern

All concrete bindings belong in `Program.cs` (or a dedicated `ServiceCollectionExtensions` class).

```csharp
// Program.cs
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IOrderService, OrderService>();
```

The `Core` project must not contain any references to `Infrastructure` types — including in DI registration.

---

## Testability Expectations

Because the service layer has no framework or database dependencies, it should be fully unit-testable:

```csharp
// Example: unit-testing a service in isolation
var mockRepo = Substitute.For<IOrderRepository>();
mockRepo.GetByIdAsync(1, default).Returns(new Order { Id = 1, Status = OrderStatus.Pending });

var sut = new OrderService(mockRepo);
var result = await sut.CancelOrderAsync(1, CancellationToken.None);

result.Should().NotBeNull();
result.Status.Should().Be(OrderStatus.Cancelled);
```

If a service test requires spinning up a real database or HTTP server, that is a sign the service layer has absorbed infrastructure concerns.
