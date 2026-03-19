---
name: aspnet-controller-api
description: 'Use when creating, reviewing, or refactoring ASP.NET Core controller-based APIs, including ApiController behavior, content negotiation, action results, filters, and model binding.'
---

# ASP.NET Core Controller-Based APIs

Use this skill when working with controller-based ASP.NET Core APIs using `ControllerBase`, `[ApiController]`, and the MVC pipeline.

## Workflow

1. Identify the controller structure and routing conventions.
2. Review action methods for correct return types, status codes, and model binding.
3. Check filters for cross-cutting concerns.
4. Verify content negotiation and error response consistency.
5. Ensure the controller stays thin with logic delegated to services.

## Controller Structure

- Inherit from `ControllerBase` for API controllers, not `Controller` (which adds View support).
- Apply `[ApiController]` for automatic model validation, binding source inference, and ProblemDetails error responses.
- Use attribute routing with `[Route("api/[controller]")]`.
- Keep controllers focused on a single resource or closely related resources.

Representative direction:

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;

    public OrdersController(IOrderService orderService)
    {
        _orderService = orderService;
    }

    [HttpGet("{id}")]
    [ProducesResponseType<OrderResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<OrderResponse>> GetOrder(
        int id, CancellationToken cancellationToken)
    {
        var order = await _orderService.GetByIdAsync(id, cancellationToken);
        if (order is null)
            return NotFound();

        return Ok(order);
    }

    [HttpPost]
    [ProducesResponseType<OrderResponse>(StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<OrderResponse>> CreateOrder(
        CreateOrderRequest request, CancellationToken cancellationToken)
    {
        var order = await _orderService.CreateAsync(request, cancellationToken);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }
}
```

## Action Return Types

| Return Type | Use when |
|---|---|
| `ActionResult<T>` | The action returns a value and may return different status codes |
| `IActionResult` | The action returns different types depending on the outcome |
| `T` directly | The action always returns the same type with 200 OK (less common for APIs) |

- Prefer `ActionResult<T>` for most API actions — it enables OpenAPI metadata inference.
- Use `[ProducesResponseType]` to document all possible response shapes.

## ApiController Behavior

With `[ApiController]` applied:

- **Automatic 400 responses**: invalid model state returns `ValidationProblemDetails` automatically.
- **Binding source inference**: `[FromBody]` for complex types, `[FromRoute]` for route parameters, `[FromQuery]` for others.
- **ProblemDetails for errors**: client errors (4xx) return ProblemDetails format by default.

- Be aware of these defaults; do not duplicate validation logic that the framework handles.

## Model Binding

- Use `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`, and `[FromServices]` when binding source inference is ambiguous.
- Use `[FromForm]` for multipart file uploads.
- Prefer request DTOs over many individual parameters for complex endpoints.
- Apply validation attributes to request models.

## Filters

- Use action filters for cross-cutting concerns: logging, audit, caching headers.
- Use authorization filters or policies instead of manual auth checks in actions.
- Use exception filters only when global exception handling middleware is insufficient for a specific case.
- Use result filters to modify the response shape before serialization.
- Register filters globally, per-controller, or per-action depending on scope.

Representative direction:

```csharp
public class AuditLogFilter : IAsyncActionFilter
{
    private readonly ILogger<AuditLogFilter> _logger;

    public AuditLogFilter(ILogger<AuditLogFilter> logger) => _logger = logger;

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        _logger.LogInformation("Executing {Action} with {Arguments}",
            context.ActionDescriptor.DisplayName,
            context.ActionArguments.Keys);

        await next();
    }
}
```

## Content Negotiation

- ASP.NET Core supports JSON by default; add XML formatters with `AddXmlSerializerFormatters()` only if needed.
- Use `[Produces("application/json")]` to constrain the response content type when the API is JSON-only.
- Use `[Consumes("application/json")]` to restrict accepted request content types.

## Keeping Controllers Thin

- Delegate business logic, validation, and data access to services.
- Controllers should map HTTP concerns (routing, status codes, binding) to domain operations.
- Do not put database queries, business rules, or complex mapping in controllers.
- Prefer injecting services over accessing `HttpContext` directly.

## Review Priorities

1. Controllers inherit from `ControllerBase` and use `[ApiController]`.
2. Actions return correct status codes with `ActionResult<T>`.
3. Model binding and validation are explicit and consistent.
4. Business logic is in services, not controllers.
5. Filters handle cross-cutting concerns without duplicating global middleware.
6. `[ProducesResponseType]` attributes match actual response behavior.

## Completion Criteria

- Controllers are thin and focused on HTTP mapping.
- Action return types and status codes are explicit and documented.
- Model binding uses the correct source attributes.
- Filters are applied at the appropriate scope.
- The API behaves consistently with ProblemDetails error responses.
