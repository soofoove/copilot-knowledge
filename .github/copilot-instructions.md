# Copilot Workspace Policy

This repository is a reviewed Copilot workspace. Prefer the live customizations under `.github/` over source-library files in top-level folders.

## Default Operating Model

- Prefer local workspace context first: read files, search the repo, and use workspace skills before using external tools.
- Prefer the reviewed agent in `.github/agents/csharp-dotnet-helper.agent.md` for general .NET implementation work.
- Prefer live skills in `.github/skills/` for domain-specific guidance.
- Treat top-level `agents/`, `instructions/`, and other source folders as source material unless the same customization has been promoted into `.github/`.

## C# and .NET Expectations

- Follow existing repository conventions before imposing new patterns.
- Keep code changes focused and minimal.
- Prefer modern .NET and C# practices when compatible with the target framework and repository style.
- Avoid unnecessary abstractions, boilerplate comments, or speculative refactors.

## Security and Privacy

- Treat repository code as private by default.
- Do not send proprietary code, secrets, connection strings, tokens, certificates, or large source excerpts to external services unless the user explicitly asks for that behavior.
- Prefer local analysis, workspace search, and local tools over external tools whenever possible.
- Redact or summarize sensitive code instead of transmitting it when external context is not strictly required.

## MCP Usage Policy

- MCP servers are optional and should be used conservatively.
- Use MCP primarily for documentation lookup, package or framework reference checks, or controlled integrations that do not require exposing repository source.
- Prefer Microsoft Docs MCP or similar documentation-oriented tools when the need is external reference, not code execution.
- Before using an MCP server in a way that could expose repository code or detailed implementation, stop and ask for confirmation.
- If the same answer can be produced from local repo context, do not use MCP.

## Documentation Lookup Strategy

When answering .NET questions that go beyond local repo context, resolve in this order:

1. **Local skills first** — Check `.github/skills/` for a matching skill before reaching out externally.
2. **Microsoft Docs MCP** — Use `microsoftdocs/mcp` for .NET API reference, best practices, and migration guides.
3. **NuGet MCP** — Use `com.microsoft/nuget` for package discovery, version lookup, and compatibility checks.
4. **Aspire MCP** — Use `aspire mcp start` tools for Aspire-specific integration lookup and docs search (CLI 13.2+).
5. **AWS Docs MCP** — Use `aws-docs` for AWS service documentation, SDK reference, and integration guides.
6. **GitHub repo search** — Search official repos (`dotnet/aspnetcore`, `dotnet/runtime`, `dotnet/efcore`, `dotnet/aspire`) as a last resort.

Prefer the earliest source that has the answer. Do not use multiple sources for the same question.

## Review and Validation

- After meaningful code changes, prefer verifying with the appropriate local build, test, or lint command when practical.
- When reviewing, prioritize bugs, regressions, maintainability risks, and missing validation over cosmetic issues.

## Documentation and Customizations

- Keep customization files consistent with the reviewed live workspace layout under `.github/`.
- Use clear, trigger-rich descriptions for skills and agents so discovery works reliably.

## Available Agents

| Agent | Location | Purpose |
|---|---|---|
| **C#/.NET Helper** | `.github/agents/` (reviewed) | General .NET implementation, code review, testing, modernization, and 3-layer architecture guidance |
| **C#/.NET Janitor** | `agents/` (source) | Code cleanup, dead code removal, analyzer fixes, tech debt remediation |
| **.NET Upgrade** | `agents/` (source) | Framework migration planning and execution |

Agents in `.github/agents/` are reviewed and preferred. Agents in the top-level `agents/` folder are source material that can be promoted into `.github/agents/` after review.

## Reusable Prompts

| Prompt | Purpose |
|---|---|
| **review-dotnet-code** | Code quality, security, performance, and maintainability review |
| **scaffold-api-endpoint** | Scaffold a new API endpoint with validation, error handling, and OpenAPI |
| **generate-tests** | Generate unit and integration tests for a class or endpoint |
| **tech-debt-scan** | Analyze a solution for tech debt, modernization opportunities, and quick wins |

## Skill Coverage Map

Skills are organized by domain so Copilot can find the right skill when you ask about a topic:

### API Development
`aspnet-minimal-api-openapi` · `aspnet-controller-api` · `aspnet-api-versioning` · `aspnet-validation-error-handling` · `aspnet-middleware`

### Security and Auth
`aspnet-auth-security` · `aspnet-security-hardening`

### Data Access
`ef-core`

### Observability
`serilog-dotnet` · `opentelemetry-dotnet` · `appinsights-instrumentation` · `aspnetcore-correlation`

### Resilience and HTTP
`aspnet-http-resilience` · `aspnet-health-checks` · `aspnet-caching-performance`

### Background Processing
`aspnet-background-services` (includes Hangfire)

### Configuration
`aspnet-configuration-options`

### Testing
`csharp-xunit` · `csharp-nunit` · `csharp-mstest` · `csharp-tunit` · `aspnet-integration-testing`

### Real-Time and RPC
`signalr-dotnet` · `grpc-dotnet`

### Containerization and Orchestration
`containerize-aspnetcore` · `containerize-aspnet-framework` · `aspire`

### Architecture
`dotnet-layered-architecture` · `dotnet-model-mapping`

### Code Quality and Modernization
`dotnet-best-practices` · `dotnet-design-pattern-review` · `csharp-async` · `csharp-docs` · `dotnet-upgrade` · `nuget-manager`

### AI and Extensibility
`semantic-kernel` · `csharp-mcp-server-generator`

### Cloud Integration
`aws-dotnet-integration`

### UI
`fluentui-blazor`