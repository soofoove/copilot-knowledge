---
name: aspnet-auth-security
description: 'Use when adding, reviewing, or troubleshooting authentication and authorization in ASP.NET Core APIs, including JWT Bearer, OAuth 2.0, OpenID Connect, Entra ID, API keys, policy-based auth, CORS, and rate limiting.'
---

# ASP.NET Core Authentication and Authorization

Use this skill when an ASP.NET Core application needs authentication, authorization, CORS, or rate limiting configured or reviewed.

## Workflow

1. Identify the authentication scheme required (JWT Bearer, cookie, API key, Entra ID, etc.).
2. Configure authentication middleware and token validation.
3. Define authorization policies and apply them to endpoints or controllers.
4. Configure CORS policies for the expected client origins.
5. Add rate limiting when the API is publicly exposed or needs throttling.
6. Verify the security configuration end-to-end with test requests.

## Authentication Schemes

### JWT Bearer

- Register JWT Bearer authentication with explicit `TokenValidationParameters`.
- Validate issuer, audience, lifetime, and signing key.
- Load signing keys and authority from configuration, not hardcoded values.
- Use `AddJwtBearer` with a named scheme when multiple token issuers exist.

Representative direction:

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Auth:Authority"];
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Auth:Audience"]
        };
    });
```

### Microsoft Entra ID (Azure AD)

- Use `Microsoft.Identity.Web` for Entra ID integration.
- Configure `AddMicrosoftIdentityWebApi` for API protection.
- Use app roles or scopes for fine-grained access control.
- Do not hardcode tenant IDs or client secrets in source code.

### API Key Authentication

- Implement API key validation as a custom authentication handler or an endpoint filter, not inline in every endpoint.
- Store API keys securely; never commit them to source control.
- Compare keys using a constant-time comparison to prevent timing attacks.

## Authorization

### Policy-Based Authorization

- Define named policies with `AddAuthorizationBuilder()` or `AddAuthorization(options => ...)`.
- Prefer policies over role checks for fine-grained access control.
- Apply policies at the endpoint, group, or controller level.
- Use `IAuthorizationRequirement` and `IAuthorizationHandler` for custom business rules.

Representative direction:

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"))
    .AddPolicy("CanManageOrders", policy =>
        policy.RequireClaim("permission", "orders:manage"));
```

### Minimal API

- Apply `.RequireAuthorization("PolicyName")` to route groups or individual endpoints.
- Use `.AllowAnonymous()` only for explicitly public endpoints.

### Controller-Based

- Use `[Authorize(Policy = "PolicyName")]` at the controller or action level.
- Use `[AllowAnonymous]` sparingly and intentionally.

## CORS

- Define named CORS policies with explicit allowed origins, methods, and headers.
- Do not use `AllowAnyOrigin()` with `AllowCredentials()` — this is insecure.
- Prefer listing specific origins over wildcards in production.
- Apply CORS policies at the endpoint or global level depending on the API shape.

Representative direction:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
        policy.WithOrigins("https://app.example.com")
              .AllowAnyMethod()
              .AllowAnyHeader());
});
```

## Rate Limiting

- Use the built-in rate limiter middleware (.NET 7+) instead of third-party solutions when possible.
- Choose a rate limiting algorithm appropriate for the scenario: fixed window, sliding window, token bucket, or concurrency limiter.
- Apply rate limiting globally or per endpoint group.
- Return `429 Too Many Requests` with a `Retry-After` header.

Representative direction:

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api", limiter =>
    {
        limiter.PermitLimit = 100;
        limiter.Window = TimeSpan.FromMinutes(1);
        limiter.QueueLimit = 0;
    });
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
});
```

## Security Best Practices

- Store secrets (signing keys, client secrets, connection strings) in secure configuration — Azure Key Vault, user secrets, or environment variables.
- Use HTTPS enforcement in production.
- Do not expose detailed error information in authentication failure responses.
- Log authentication and authorization failures for monitoring without logging tokens or credentials.
- Apply the principle of least privilege: default to deny and explicitly grant access.

## Review Priorities

1. Authentication is configured with proper token validation and signing key management.
2. Authorization policies are explicit and applied at the correct scope.
3. CORS does not allow unrestricted credentials with wildcard origins.
4. Rate limiting is in place for publicly exposed endpoints.
5. Secrets are not hardcoded or committed to source control.
6. Failure responses do not leak internal details.

## Completion Criteria

- Authentication middleware is registered and validates tokens correctly.
- Authorization policies cover the required access control rules.
- CORS is configured with intentional origins and methods.
- Rate limiting protects against abuse on public endpoints.
- Security configuration is verifiable through test requests.
