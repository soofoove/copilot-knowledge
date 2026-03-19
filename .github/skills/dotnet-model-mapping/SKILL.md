---
name: dotnet-model-mapping
description: 'Use when writing or reviewing model mapping code in .NET. Applies the hand-written extension method pattern — no AutoMapper, Mapster, or other third-party mapping libraries. One extension method per mapping, composable for nested models.'
---

# .NET Model Mapping — Extension Method Pattern

Use this skill when mapping between models in a .NET project: from EF Core entities to DTOs, from request DTOs to domain objects, or from domain objects to response DTOs. All mapping is done with plain C# extension methods — no third-party libraries.

---

## Core Rules

- **No third-party mapping libraries.** Do not use AutoMapper, Mapster, Riok.Mapperly, or any NuGet package that generates or configures mappings.
- **One extension method per mapping direction.** A method that maps `Order` → `OrderResponse` is separate from one that maps `CreateOrderRequest` → `Order`.
- **Extension methods live in a dedicated static class** named after the source or target model, or grouped by feature — not buried in service or repository classes.
- **Compose nested mappings.** If a model contains a nested object that also has a mapping extension method, call that method rather than duplicating the property assignments.
- **Return the mapped type** from the extension method. Never mutate a destination object passed as a parameter — return a new instance.
- **Null safety.** Guard against null inputs on public-facing extension methods. Return `null` (when the return type allows) or throw `ArgumentNullException` as appropriate for the call site.
- **Collections.** Map collections with `.Select(x => x.ToXxx()).ToList()` — do not write separate collection-level extension methods unless the collection itself is the primary mapping target.
- **Additional parameters are allowed.** When the target model requires information that is not present on the source (e.g., a resolved entity, a pre-computed value, a lookup result), add it as an explicit parameter. Keep extra parameters minimal and specific — do not pass large context objects or service instances into a mapping method. **Mapping methods must not contain business logic**: any derived or computed values must be calculated by the caller (typically the service layer) and passed in as ready values.

---

## Naming Conventions

| Mapping direction | Method name |
|---|---|
| Entity → Response DTO | `ToResponse()` |
| Entity → domain model | `ToDomain()` or `ToModel()` |
| Request DTO → Entity | `ToEntity()` |
| Request DTO → domain model | `ToDomain()` or `ToModel()` |
| Domain model → DTO | `ToDto()` |

When a project already has a convention, follow it consistently.

---

## File and Class Layout

Place mapping extensions in a `Mapping/` folder, grouped by the owning feature or domain area:

```
MyService.Api/
  Mapping/
    OrderMappingExtensions.cs
    CustomerMappingExtensions.cs

MyService.Core/
  Mapping/
    OrderDomainMappingExtensions.cs
```

Each file contains one `internal static class`. Keep the class name aligned with the file name.

---

## Examples

### Example 1 — Entity to Response DTO (with nested mapping)

```csharp
// Domain / entities
public class Order
{
    public int Id { get; init; }
    public string Reference { get; init; } = string.Empty;
    public OrderStatus Status { get; init; }
    public Customer Customer { get; init; } = null!;
    public List<OrderLine> Lines { get; init; } = [];
}

public class Customer
{
    public int Id { get; init; }
    public string FullName { get; init; } = string.Empty;
    public string Email { get; init; } = string.Empty;
}

public class OrderLine
{
    public int ProductId { get; init; }
    public string ProductName { get; init; } = string.Empty;
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
}

// Response DTOs
public record OrderResponse(
    int Id,
    string Reference,
    string Status,
    CustomerSummaryResponse Customer,
    List<OrderLineResponse> Lines);

public record CustomerSummaryResponse(int Id, string FullName, string Email);

public record OrderLineResponse(int ProductId, string ProductName, int Quantity, decimal UnitPrice);
```

```csharp
// Mapping/OrderMappingExtensions.cs
internal static class OrderMappingExtensions
{
    internal static OrderResponse ToResponse(this Order order)
    {
        ArgumentNullException.ThrowIfNull(order);

        return new OrderResponse(
            order.Id,
            order.Reference,
            order.Status.ToString(),
            order.Customer.ToSummaryResponse(),   // composed nested mapping
            order.Lines.Select(l => l.ToResponse()).ToList());
    }
}
```

```csharp
// Mapping/CustomerMappingExtensions.cs
internal static class CustomerMappingExtensions
{
    internal static CustomerSummaryResponse ToSummaryResponse(this Customer customer)
    {
        ArgumentNullException.ThrowIfNull(customer);

        return new CustomerSummaryResponse(
            customer.Id,
            customer.FullName,
            customer.Email);
    }
}
```

```csharp
// Mapping/OrderLineMappingExtensions.cs
internal static class OrderLineMappingExtensions
{
    internal static OrderLineResponse ToResponse(this OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);

        return new OrderLineResponse(
            line.ProductId,
            line.ProductName,
            line.Quantity,
            line.UnitPrice);
    }
}
```

---

### Example 2 — Request DTO to Entity

```csharp
// Request DTO
public record CreateOrderRequest(
    string Reference,
    int CustomerId,
    List<CreateOrderLineRequest> Lines);

public record CreateOrderLineRequest(int ProductId, int Quantity, decimal UnitPrice);
```

```csharp
// Mapping/OrderMappingExtensions.cs  (same class, additional method)
internal static class OrderMappingExtensions
{
    // ...ToResponse above...

    internal static Order ToEntity(this CreateOrderRequest request, Customer customer)
    {
        ArgumentNullException.ThrowIfNull(request);
        ArgumentNullException.ThrowIfNull(customer);

        return new Order
        {
            Reference = request.Reference,
            Status = OrderStatus.Pending,
            Customer = customer,
            Lines = request.Lines.Select(l => l.ToEntity()).ToList()
        };
    }
}
```

```csharp
// Mapping/OrderLineMappingExtensions.cs  (same class, additional method)
internal static class OrderLineMappingExtensions
{
    // ...ToResponse above...

    internal static OrderLine ToEntity(this CreateOrderLineRequest request)
    {
        ArgumentNullException.ThrowIfNull(request);

        return new OrderLine
        {
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            UnitPrice = request.UnitPrice
        };
    }
}
```

---

### Example 3 — Extra parameters for information not on the source

When the target model requires data that does not exist on the source object, declare it as an additional parameter. The **caller is responsible for computing or resolving any derived values** before invoking the mapper; the mapper only assigns them.

```csharp
// Scenario: the response includes a discounted price.
// The service layer computes it using pricing rules; the mapper receives
// the final value and assigns it directly — no calculation inside the mapper.

public record ProductResponse(
    int Id,
    string Name,
    decimal BasePrice,
    decimal DiscountedPrice);
```

```csharp
// Mapping/ProductMappingExtensions.cs
internal static class ProductMappingExtensions
{
    internal static ProductResponse ToResponse(this Product product, decimal discountedPrice)
    {
        ArgumentNullException.ThrowIfNull(product);

        return new ProductResponse(
            product.Id,
            product.Name,
            product.BasePrice,
            discountedPrice);   // pre-computed by the service, assigned directly
    }
}
```

```csharp
// Call site in a service method — business logic stays here, not in the mapper
var discountedPrice = _pricingService.GetDiscountedPrice(product, userId);
var response = product.ToResponse(discountedPrice);
```

The same applies when a nested call also needs the extra value — pass it through:

```csharp
internal static OrderResponse ToResponse(this Order order, string currencyCode)
{
    ArgumentNullException.ThrowIfNull(order);

    return new OrderResponse(
        order.Id,
        order.Reference,
        currencyCode,
        order.Lines.Select(l => l.ToResponse(currencyCode)).ToList());
}

internal static OrderLineResponse ToResponse(this OrderLine line, string currencyCode)
{
    ArgumentNullException.ThrowIfNull(line);

    return new OrderLineResponse(
        line.ProductId,
        line.ProductName,
        line.Quantity,
        line.UnitPrice,
        currencyCode);
}
```

---

### Example 4 — Nullable source (optional / projection context)

When an entity relationship is optional and the navigation property may be null, guard the nested mapping call:

```csharp
internal static OrderResponse ToResponse(this Order order)
{
    ArgumentNullException.ThrowIfNull(order);

    return new OrderResponse(
        order.Id,
        order.Reference,
        order.Status.ToString(),
        order.Customer?.ToSummaryResponse(),   // nullable navigation: propagate null
        order.Lines.Select(l => l.ToResponse()).ToList());
}
```

---

## Review Checklist

- [ ] No third-party mapping library references in `*.csproj`.
- [ ] Each mapping is a dedicated extension method in a static class.
- [ ] Nested objects are mapped by calling their own extension method, not re-mapped inline.
- [ ] Collections use `.Select(x => x.ToXxx()).ToList()` — no manual loops.
- [ ] `ArgumentNullException.ThrowIfNull` guards on public/internal extension methods.
- [ ] Methods return a new instance; they do not mutate a passed destination.
- [ ] Mapping classes are in a `Mapping/` folder and are `internal`.
- [ ] No business logic or conditional branching inside mapping methods (transformation only).
