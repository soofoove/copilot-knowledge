---
name: aspnet-configuration-options
description: 'Use when configuring, reviewing, or troubleshooting IOptions, IOptionsSnapshot, IOptionsMonitor, ValidateOnStart, named options, configuration sources, or feature flags in ASP.NET Core.'
---

# ASP.NET Core Configuration and Options

Use this skill when an ASP.NET Core application needs typed configuration, options validation, or feature management configured or reviewed.

## Workflow

1. Identify configuration values and their sources (appsettings, env vars, secrets, etc.).
2. Bind configuration sections to strongly typed options classes.
3. Add validation to catch misconfiguration early.
4. Choose the correct options interface for the consumption pattern.
5. Verify configuration loads correctly in all environments.

## Options Pattern

### Binding

- Use `builder.Services.Configure<T>(builder.Configuration.GetSection("SectionName"))` to bind a configuration section.
- Prefer `AddOptions<T>().Bind(...).ValidateDataAnnotations().ValidateOnStart()` for validated options.
- Keep options classes simple with properties and validation attributes.

Representative direction:

```csharp
builder.Services.AddOptions<SmtpOptions>()
    .Bind(builder.Configuration.GetSection("Smtp"))
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

```csharp
public class SmtpOptions
{
    [Required]
    public string Host { get; set; } = string.Empty;

    [Range(1, 65535)]
    public int Port { get; set; } = 587;

    [Required]
    public string FromAddress { get; set; } = string.Empty;
}
```

### Options Interfaces

| Interface | Lifetime | Reloads | Use when |
|---|---|---|---|
| `IOptions<T>` | Singleton | No | Configuration is static for the app lifetime |
| `IOptionsSnapshot<T>` | Scoped | Yes, per request | Configuration may change and you need per-request values |
| `IOptionsMonitor<T>` | Singleton | Yes, on change | Configuration may change and you need immediate notification |

- Default to `IOptions<T>` unless the application needs configuration reloading.
- Use `IOptionsMonitor<T>` in singleton services that need to react to configuration changes.

### Named Options

- Use named options when multiple configurations of the same type exist (e.g., multiple HTTP client configurations, multiple storage accounts).
- Register with `.Configure<T>("name", ...)` and resolve with `IOptionsSnapshot<T>.Get("name")`.

## Validation

### DataAnnotations

- Add `[Required]`, `[Range]`, `[Url]`, etc. to options properties.
- Call `.ValidateDataAnnotations()` during registration.
- Call `.ValidateOnStart()` to fail fast at startup rather than at first use.

### Custom Validation

- Implement `IValidateOptions<T>` for validation rules that go beyond attributes.
- Use `.Validate(options => ..., "Error message")` for simple inline validation.

Representative direction:

```csharp
builder.Services.AddOptions<DatabaseOptions>()
    .Bind(builder.Configuration.GetSection("Database"))
    .Validate(options =>
        !string.IsNullOrWhiteSpace(options.ConnectionString),
        "Database connection string is required")
    .ValidateOnStart();
```

## Configuration Sources

- ASP.NET Core loads configuration in order: `appsettings.json` → `appsettings.{Environment}.json` → environment variables → user secrets (Development) → command-line args.
- Later sources override earlier ones.
- Use environment variables for deployment-specific settings.
- Use user secrets (`dotnet user-secrets`) for local development secrets; never commit secrets to source control.
- Use Azure Key Vault, AWS Secrets Manager, or similar for production secrets.

## Feature Management

- Use `Microsoft.FeatureManagement` for feature flags.
- Define features in configuration and evaluate them with `IFeatureManager`.
- Use feature gates on endpoints or controllers with `[FeatureGate("FeatureName")]`.
- Prefer configuration-driven feature flags over compile-time flags.

Representative direction:

```csharp
builder.Services.AddFeatureManagement();
```

```json
{
  "FeatureManagement": {
    "NewCheckout": true,
    "BetaSearch": {
      "EnabledFor": [
        { "Name": "Percentage", "Parameters": { "Value": 50 } }
      ]
    }
  }
}
```

## Review Priorities

1. Configuration is bound to typed options classes, not accessed as raw strings.
2. Options are validated at startup with `ValidateOnStart()`.
3. Secrets are not in `appsettings.json` or source control.
4. The correct `IOptions` interface is used for the consumption pattern.
5. Feature flags are configuration-driven and toggleable without redeployment.

## Completion Criteria

- All non-trivial configuration sections have typed options classes.
- Validation catches misconfiguration at startup.
- Secrets use secure sources appropriate for each environment.
- Options interfaces match the service lifetime and reload requirements.
- Feature flags are configured and evaluatable through `IFeatureManager`.
