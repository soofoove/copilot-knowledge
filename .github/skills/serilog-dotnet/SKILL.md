---
name: serilog-dotnet
description: 'Use when adding, configuring, reviewing, or troubleshooting Serilog in a .NET application, including sinks, enrichers, appsettings configuration, structured logging, and environment-specific settings.'
---

# Serilog for .NET

Use this skill when a .NET application needs structured logging with Serilog or when existing Serilog configuration needs review, cleanup, or troubleshooting.

## Goals

- Configure structured logging clearly and consistently.
- Keep logging setup maintainable across environments.
- Avoid leaking secrets or sensitive payloads into logs.
- Align Serilog with the app's existing hosting and configuration model.

## Workflow

1. Inspect how logging is currently configured.
2. Determine whether Serilog should be introduced or adjusted.
3. Choose the minimum required sinks and enrichers.
4. Place configuration in the appropriate host startup and settings files.
5. Verify structured logging output, log levels, and environment overrides.

## Setup Guidance

- Prefer integrating Serilog at host startup rather than configuring isolated loggers throughout the codebase.
- Keep the configuration model consistent with the app type: ASP.NET Core, worker service, console app, or library host.
- Prefer appsettings-based configuration when the repository already uses configuration files heavily.
- Keep sink selection intentional rather than adding many sinks by default.

## Configuration Guidance

- Use structured properties instead of string interpolation when logging useful context.
- Configure minimum levels intentionally, with environment overrides where helpful.
- Use enrichers only when they add clear diagnostic value.
- Keep sink-specific settings explicit and environment-aware.
- Avoid noisy logging defaults that create cost or signal-to-noise problems.

## Local Development Guidance

- For local development, prefer human-readable console output over JSON logs.
- Use a readable console template or themed console sink so logs are easy to scan while coding and debugging.
- Reserve JSON formatting for scenarios that benefit from machine parsing, such as centralized log collection, container platforms, or production observability pipelines.
- If the application runs in multiple environments, prefer environment-specific configuration so development uses readable console output while production can use structured sinks.
- Keep the local output format simple and information-dense, for example timestamp, level, source context, message, and exception.

Example readable console output pattern:

```text
[{Timestamp:HH:mm:ss} {Level:u3}] {SourceContext} {Message:lj}{NewLine}{Exception}
```

Representative setup direction:

```csharp
.WriteTo.Console(outputTemplate: "[{Timestamp:HH:mm:ss} {Level:u3}] {SourceContext} {Message:lj}{NewLine}{Exception}")
```

If the console sink supports themes, prefer a readable development-friendly theme rather than plain machine-oriented output.

Examples:

- `AnsiConsoleTheme.Code`
- `AnsiConsoleTheme.Literate`
- `SystemConsoleTheme.Literate`

## Environment-Specific Configuration Example

Prefer separate development and production behavior when the application supports environment-specific configuration.

Example direction:

`appsettings.Development.json`

```json
{
	"Serilog": {
		"Using": ["Serilog.Sinks.Console"],
		"MinimumLevel": {
			"Default": "Information",
			"Override": {
				"Microsoft": "Warning",
				"System": "Warning"
			}
		},
		"WriteTo": [
			{
				"Name": "Console",
				"Args": {
					"outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {SourceContext} {Message:lj}{NewLine}{Exception}"
				}
			}
		],
		"Enrich": ["FromLogContext"]
	}
}
```

`appsettings.Production.json`

```json
{
	"Serilog": {
		"MinimumLevel": {
			"Default": "Information",
			"Override": {
				"Microsoft": "Warning",
				"System": "Warning"
			}
		},
		"WriteTo": [
			{
				"Name": "Console"
			}
		],
		"Enrich": ["FromLogContext", "WithMachineName"]
	}
}
```

Adjust the production sink and formatting to match the real deployment target. If production logs are collected by a platform or aggregator that expects JSON, configure that explicitly there rather than forcing JSON output in local development.

## Log Enrichment with Service Metadata

- Add stable service metadata to the log context so every event can be tied back to the producing service.
- Prefer a single configured service name and version rather than recomputing values per request.
- Use application configuration, assembly informational version, or deployment metadata consistently.

Representative direction:

```csharp
.Enrich.WithProperty("ServiceName", serviceName)
.Enrich.WithProperty("ServiceVersion", serviceVersion)
```

- For request-scoped logging, also capture request-specific values such as trace ID, request path, method, and user or tenant context when safe.
- Do not duplicate large request payloads into the log context.
- For cross-service correlation, trace propagation, and response metadata middleware, see the **aspnetcore-correlation** skill.

## Security and Privacy

- Do not log secrets, tokens, connection strings, credentials, personal data, or sensitive payloads unless explicitly required and protected.
- Be careful with request and response body logging.
- Scrub or omit high-risk fields when logging context objects.
- Treat logging configuration as part of the security posture, not just diagnostics.

## Troubleshooting Guidance

- If logs are missing, verify host registration order and configuration loading.
- If logs are duplicated, inspect multiple logger registrations or mixed providers.
- If logs are unstructured, check message-template usage and sink formatting.
- If logs are too noisy, tune minimum levels and category overrides before adding filtering complexity.

## Review Priorities

1. Logging is initialized at the correct point in startup.
2. Structured logging patterns are used consistently.
3. Sink and level configuration are appropriate for the app and environment.
4. Sensitive data is not being logged.
5. The setup is understandable and maintainable.

## Completion Criteria

- Serilog is wired into the application's hosting model correctly.
- Configuration is explicit and appropriate for each environment.
- Structured properties are used where they add value.
- Local development logging is readable and convenient for humans.
- Sensitive data is not logged accidentally.
- The logging setup is simple enough to maintain and reason about.