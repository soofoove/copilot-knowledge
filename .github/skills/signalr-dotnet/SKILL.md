---
name: signalr-dotnet
description: 'Use when creating, reviewing, or troubleshooting ASP.NET Core SignalR hubs, typed hubs, client connections, authentication, groups, and scale-out with Redis or Azure SignalR.'
---

# ASP.NET Core SignalR

Use this skill when an ASP.NET Core application needs real-time communication using SignalR hubs for push notifications, live updates, or bidirectional messaging.

## Workflow

1. Identify the real-time communication pattern (broadcast, group, user-targeted).
2. Define a hub and optionally a strongly typed hub interface.
3. Configure SignalR in the ASP.NET Core pipeline.
4. Implement client connection and message handling.
5. Configure authentication, groups, and scale-out as needed.
6. Verify connectivity and message delivery.

## Hub Design

- Keep hubs thin; delegate business logic to services.
- Use typed hubs with an `IClient` interface for compile-time safety.
- Group related functionality into a single hub rather than creating many small hubs.

Representative direction:

```csharp
public interface IOrderClient
{
    Task OrderStatusChanged(string orderId, string status);
    Task OrderCreated(OrderSummary order);
}

public class OrderHub : Hub<IOrderClient>
{
    public async Task JoinOrderGroup(string orderId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, $"order:{orderId}");
    }

    public async Task LeaveOrderGroup(string orderId)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, $"order:{orderId}");
    }
}
```

## Server Configuration

```csharp
builder.Services.AddSignalR(options =>
{
    options.EnableDetailedErrors = builder.Environment.IsDevelopment();
    options.KeepAliveInterval = TimeSpan.FromSeconds(15);
});

app.MapHub<OrderHub>("/hubs/orders");
```

## Sending Messages from Outside Hubs

- Inject `IHubContext<THub, TClient>` into services or background workers to send messages.
- Use this for server-initiated notifications triggered by domain events.

```csharp
public class OrderService
{
    private readonly IHubContext<OrderHub, IOrderClient> _hubContext;

    public OrderService(IHubContext<OrderHub, IOrderClient> hubContext)
    {
        _hubContext = hubContext;
    }

    public async Task NotifyOrderStatusChanged(string orderId, string status)
    {
        await _hubContext.Clients.Group($"order:{orderId}")
            .OrderStatusChanged(orderId, status);
    }
}
```

## Authentication

- SignalR uses the same authentication pipeline as the rest of ASP.NET Core.
- For WebSocket connections, the access token is sent via a query string parameter because WebSocket does not support custom headers.
- Configure token extraction from the query string for JWT Bearer authentication.

```csharp
builder.Services.AddAuthentication().AddJwtBearer(options =>
{
    options.Events = new JwtBearerEvents
    {
        OnMessageReceived = context =>
        {
            var accessToken = context.Request.Query["access_token"];
            var path = context.HttpContext.Request.Path;
            if (!string.IsNullOrEmpty(accessToken) && path.StartsWithSegments("/hubs"))
            {
                context.Token = accessToken;
            }
            return Task.CompletedTask;
        }
    };
});
```

- Apply `[Authorize]` to the hub class or individual methods.

## Groups and User Targeting

- Use groups to target subsets of clients (e.g., order watchers, chat rooms).
- Use `Clients.User(userId)` to send to a specific authenticated user across all their connections.
- Manage group membership in `OnConnectedAsync` and `OnDisconnectedAsync` or through explicit join/leave methods.

## Scale-Out

- For multi-instance deployments, use a backplane so messages reach clients connected to any instance.
- **Redis backplane**: `AddStackExchangeRedis` from `Microsoft.AspNetCore.SignalR.StackExchangeRedis`.
- **Azure SignalR Service**: `AddAzureSignalR` for fully managed scale-out.

```csharp
builder.Services.AddSignalR()
    .AddStackExchangeRedis(builder.Configuration.GetConnectionString("Redis")!);
```

## Client Considerations

- Use the `@microsoft/signalr` npm package for JavaScript/TypeScript clients.
- Use `Microsoft.AspNetCore.SignalR.Client` for .NET clients.
- Implement automatic reconnection on the client side.
- Handle connection lifecycle events (connected, disconnected, reconnecting).

## Review Priorities

1. Hubs are thin and delegate to services.
2. Typed hub interfaces provide compile-time safety.
3. Authentication is configured correctly for WebSocket transport.
4. Groups are used instead of broadcasting to all clients when possible.
5. Scale-out backplane is configured for multi-instance deployments.

## Completion Criteria

- Hub is defined with a typed client interface.
- SignalR is configured with appropriate keep-alive and error settings.
- Authentication works correctly for WebSocket connections.
- Messages can be sent from outside the hub via `IHubContext`.
- Scale-out is configured when running on multiple instances.
