---
name: grpc-dotnet
description: 'Use when creating, reviewing, or troubleshooting gRPC services in .NET, including Protobuf definitions, server and client setup, interceptors, streaming, deadlines, and gRPC-Web.'
---

# gRPC for .NET

Use this skill when a .NET application needs gRPC services for high-performance, contract-first, service-to-service communication.

## Workflow

1. Define the service contract in `.proto` files.
2. Configure the gRPC server in the ASP.NET Core host.
3. Implement the generated service base class.
4. Create typed gRPC clients for consumers.
5. Add interceptors, deadlines, and error handling.
6. Verify communication end-to-end.

## Proto File Design

- Keep `.proto` files in a shared project or folder that both server and client can reference.
- Use meaningful package names and service names.
- Version proto files carefully; avoid breaking changes to existing fields.
- Use `google.protobuf` well-known types (Timestamp, Duration, Wrappers) instead of reinventing scalar wrappers.

Representative direction:

```protobuf
syntax = "proto3";

option csharp_namespace = "MyApp.Grpc";

package orders;

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (OrderResponse);
  rpc ListOrders (ListOrdersRequest) returns (stream OrderResponse);
  rpc CreateOrder (CreateOrderRequest) returns (OrderResponse);
}

message GetOrderRequest {
  string order_id = 1;
}

message OrderResponse {
  string order_id = 1;
  string status = 2;
  google.protobuf.Timestamp created_at = 3;
}
```

## Server Setup

- Add `Grpc.AspNetCore` to the server project.
- Map gRPC services with `app.MapGrpcService<T>()`.
- Configure Kestrel to listen on HTTP/2 for gRPC.

```csharp
builder.Services.AddGrpc(options =>
{
    options.MaxReceiveMessageSize = 4 * 1024 * 1024; // 4 MB
    options.EnableDetailedErrors = builder.Environment.IsDevelopment();
});

app.MapGrpcService<OrderServiceImpl>();
```

## Client Setup

- Use `Grpc.Net.Client` and `IHttpClientFactory` integration for managed channel lifecycle.
- Register typed gRPC clients in DI with `AddGrpcClient<T>`.

```csharp
builder.Services.AddGrpcClient<OrderService.OrderServiceClient>(options =>
{
    options.Address = new Uri(builder.Configuration["Services:Orders:GrpcUrl"]!);
});
```

## Interceptors

- Use server interceptors for cross-cutting concerns: logging, validation, error mapping.
- Use client interceptors for deadline propagation, correlation, and retry metadata.
- Register interceptors globally or per-service.

## Streaming

| Pattern | Use when |
|---|---|
| Server streaming | Server sends many responses to one request (event streams, large data) |
| Client streaming | Client sends many requests, server responds once (file upload, batch) |
| Bidirectional streaming | Both sides send and receive independently (chat, real-time sync) |

- Always check the cancellation token in streaming loops.
- Complete streams gracefully and handle `RpcException` with appropriate status codes.

## Deadlines and Cancellation

- Always set deadlines on client calls to prevent indefinite waits.
- Propagate deadlines from incoming requests to outbound gRPC calls.
- Use `CallOptions` with a deadline or `CancellationToken`.

```csharp
var deadline = DateTime.UtcNow.AddSeconds(5);
var response = await client.GetOrderAsync(request, deadline: deadline);
```

## Error Handling

- Use `RpcException` with appropriate `StatusCode` values for domain errors.
- Map exceptions to gRPC status codes in server interceptors.
- Do not expose internal exception details in production; use `Status.DebugException` only in development.

## gRPC-Web

- Use gRPC-Web when browser clients need to call gRPC services.
- Enable with `AddGrpcWeb()` and `UseGrpcWeb()` or per-service with `EnableGrpcWeb()`.
- Aware that gRPC-Web does not support client or bidirectional streaming.

## Review Priorities

1. Proto files are well-structured with clear versioning.
2. Deadlines are set on all client calls.
3. Interceptors handle cross-cutting concerns without duplicating logic.
4. Streaming loops respect cancellation tokens.
5. Error responses use appropriate gRPC status codes.

## Completion Criteria

- gRPC services are defined with clear proto contracts.
- Server and client are configured with proper channel management.
- Deadlines and cancellation flow through the call chain.
- Error handling maps domain errors to gRPC status codes.
- Streaming patterns are correct and cancellation-aware.
