# copilot-knowledge

A curated collection of GitHub Copilot customizations — agents, skills, instructions, and reusable prompts — for developing .NET services in VS Code.

## Goal

Provide a ready-to-use Copilot workspace that guides AI-assisted development of C# / .NET services: correct patterns, consistent conventions, security awareness, and practical domain knowledge, all without reaching out to external tools unnecessarily.

## Structure

```
.github/
├── copilot-instructions.md        # Workspace-level operating policy for Copilot
├── agents/
│   └── csharp-dotnet-helper.agent.md   # General-purpose .NET agent mode
├── instructions/                  # Coding instructions applied automatically by file glob
│   ├── csharp.instructions.md
│   ├── azure-devops-pipelines.instructions.md
│   ├── docker.instructions.md
│   ├── github-actions.instructions.md
│   ├── kubernetes.instructions.md
│   ├── mcp-security.instructions.md
│   └── terraform-azure.instructions.md
├── prompts/                       # Reusable slash-command prompts
│   ├── generate-tests.prompt.md
│   ├── review-dotnet-code.prompt.md
│   ├── scaffold-api-endpoint.prompt.md
│   └── tech-debt-scan.prompt.md
└── skills/                        # Domain-specific knowledge files loaded on demand
    ├── aspnet-minimal-api-openapi/
    ├── aspnet-controller-api/
    ├── aspnet-auth-security/
    ├── aspnet-security-hardening/
    ├── aspnet-validation-error-handling/
    ├── aspnet-api-versioning/
    ├── aspnet-middleware/
    ├── aspnet-background-services/
    ├── aspnet-caching-performance/
    ├── aspnet-configuration-options/
    ├── aspnet-health-checks/
    ├── aspnet-http-resilience/
    ├── aspnet-integration-testing/
    ├── aspnetcore-correlation/
    ├── ef-core/
    ├── serilog-dotnet/
    ├── opentelemetry-dotnet/
    ├── appinsights-instrumentation/
    ├── csharp-async/
    ├── csharp-docs/
    ├── csharp-xunit/
    ├── csharp-nunit/
    ├── csharp-mstest/
    ├── csharp-tunit/
    ├── dotnet-best-practices/
    ├── dotnet-design-pattern-review/
    ├── dotnet-layered-architecture/
    ├── dotnet-model-mapping/
    ├── dotnet-upgrade/
    ├── nuget-manager/
    ├── containerize-aspnetcore/
    ├── containerize-aspnet-framework/
    ├── aspire/
    ├── grpc-dotnet/
    ├── signalr-dotnet/
    ├── semantic-kernel/
    ├── fluentui-blazor/
    ├── aws-dotnet-integration/
    └── csharp-mcp-server-generator/
```

### Agents

| Agent | Description |
|---|---|
| `csharp-dotnet-helper` | General .NET implementation, code review, testing, modernization, and 3-layer architecture guidance |

### Instructions

Instruction files are applied automatically by VS Code Copilot when editing files matching their `applyTo` glob. They cover C#, Docker, GitHub Actions, Azure DevOps pipelines, Kubernetes, Terraform, and MCP security.

### Prompts

Reusable prompts available as slash commands:

| Prompt | Purpose |
|---|---|
| `generate-tests` | Generate unit and integration tests for a class or endpoint |
| `review-dotnet-code` | Code quality, security, performance, and maintainability review |
| `scaffold-api-endpoint` | Scaffold a new API endpoint with validation, error handling, and OpenAPI |
| `tech-debt-scan` | Analyze a solution for tech debt and modernization opportunities |

### Skills

Skills are Markdown knowledge files loaded by Copilot on demand when the topic matches. They cover the full .NET service development lifecycle: API design, auth, data access, observability, resilience, testing, containerization, cloud integration, and more. Each skill lives in its own subfolder under `.github/skills/` as a `SKILL.md` file.
