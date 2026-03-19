---
name: aspnet-security-hardening
description: 'Use when reviewing or hardening ASP.NET Core APIs against OWASP API Security Top 10, including security headers, input sanitization, HTTPS enforcement, and anti-abuse protections.'
---

# ASP.NET Core Security Hardening

Use this skill when reviewing or improving the security posture of an ASP.NET Core API, especially for publicly exposed services.

## Workflow

1. Review the API surface for common vulnerability categories.
2. Configure security headers.
3. Enforce HTTPS and transport security.
4. Validate and sanitize all external input.
5. Apply anti-abuse protections.
6. Verify security controls through testing.

## OWASP API Security Top 10 Alignment

| OWASP Risk | Key Mitigation |
|---|---|
| Broken Object-Level Authorization | Verify the caller owns or has access to the requested resource, not just any valid resource ID |
| Broken Authentication | Use strong token validation, short-lived tokens, and refresh token rotation |
| Broken Object Property-Level Authorization | Return only the fields the caller is allowed to see; use DTOs instead of entities |
| Unrestricted Resource Consumption | Rate limiting, pagination limits, request size limits |
| Broken Function-Level Authorization | Apply authorization policies at every endpoint, not just the controller level |
| Unrestricted Access to Sensitive Business Flows | Business logic rate limiting, CAPTCHA for sensitive operations |
| Server-Side Request Forgery (SSRF) | Validate and allowlist URLs before making server-side HTTP requests |
| Security Misconfiguration | Remove default error pages, disable debug endpoints in production |
| Improper Inventory Management | Document all endpoints; disable or remove unused ones |
| Unsafe Consumption of APIs | Validate responses from third-party APIs; do not trust external input |

## Security Headers

- Add security headers through middleware or a library like `NetEscapades.AspNetCore.SecurityHeaders`.
- Apply headers globally rather than per-endpoint.

Essential headers:

```csharp
app.Use(async (context, next) =>
{
    context.Response.Headers["X-Content-Type-Options"] = "nosniff";
    context.Response.Headers["X-Frame-Options"] = "DENY";
    context.Response.Headers["Referrer-Policy"] = "strict-origin-when-cross-origin";
    context.Response.Headers["Permissions-Policy"] = "camera=(), microphone=(), geolocation=()";

    // For APIs that do not serve HTML, CSP is less critical but does not hurt
    context.Response.Headers["Content-Security-Policy"] = "default-src 'none'; frame-ancestors 'none'";

    await next(context);
});
```

- For apps behind a reverse proxy, configure `Strict-Transport-Security` (HSTS) appropriately.

## HTTPS Enforcement

- Use `UseHttpsRedirection()` for web apps and APIs that accept browser traffic.
- Configure HSTS with `UseHsts()` in production.
- Set `Secure` flag on all cookies.
- Use `RequireHttpsMetadata = true` on authentication options in production.

## Input Validation and Sanitization

- Validate all external input at the API boundary: query parameters, route parameters, headers, and request bodies.
- Use model binding with validation attributes or FluentValidation.
- Reject unexpected content types.
- Limit request body size with `RequestSizeLimit` or Kestrel settings.
- Sanitize user-controlled strings before using them in responses, logs, or downstream queries.
- Use parameterized queries for all database access.

## Request Size and Depth Limits

- Set maximum request body size in Kestrel or the reverse proxy.
- For JSON payloads, configure `JsonSerializerOptions.MaxDepth` to prevent deeply nested payloads from consuming excessive resources.
- Limit file upload sizes explicitly.

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.Limits.MaxRequestBodySize = 10 * 1024 * 1024; // 10 MB
});
```

## Sensitive Data Protection

- Never log tokens, passwords, API keys, personal data, or connection strings.
- Use `[JsonIgnore]` or DTOs to prevent sensitive properties from being serialized in responses.
- Mask or redact sensitive fields in log output.
- Use data protection APIs for encrypting data at rest when needed.

## Anti-CSRF for Stateful APIs

- APIs that use cookie-based authentication must implement anti-CSRF protections.
- Token-based (Bearer) APIs are not vulnerable to CSRF and do not need anti-forgery tokens.
- Use `[ValidateAntiForgeryToken]` or the anti-forgery middleware for cookie-authenticated endpoints.

## Dependency and Configuration Security

- Keep NuGet packages updated; monitor for known vulnerabilities with `dotnet list package --vulnerable`.
- Remove or disable debug endpoints, Swagger UI, and developer exception pages in production.
- Do not expose stack traces or internal exception details in production error responses.
- Review `launchSettings.json` to ensure development-only settings do not leak to production.

## Review Priorities

1. Authorization checks are applied at the resource level, not just the endpoint level.
2. Security headers are present and appropriate for the content type.
3. Input validation rejects malformed or oversized requests.
4. Sensitive data is not logged or exposed in responses.
5. Production configuration removes debug endpoints and detailed error pages.
6. Dependencies are checked for known vulnerabilities.

## Completion Criteria

- Security headers are configured globally.
- HTTPS is enforced with HSTS in production.
- All external input is validated and sanitized.
- Request size limits are configured.
- Sensitive data is protected in logs and responses.
- The API surface has been reviewed against OWASP API Security Top 10.
