---
name: aws-dotnet-integration
description: 'Use when integrating a .NET application with AWS services, SDK clients, IAM-based authentication, configuration, hosting, or operational concerns, while keeping credentials and source code secure.'
---

# AWS Integration for .NET

Use this skill when a .NET application needs to integrate with AWS services such as S3, SQS, SNS, DynamoDB, RDS, Secrets Manager, Systems Manager Parameter Store, CloudWatch, Lambda, ECS, or other AWS-hosted dependencies.

## Security First

- Treat application source, secrets, connection strings, tokens, certificates, and environment-specific settings as private.
- Prefer IAM roles, workload identity, OIDC, instance profiles, task roles, or `DefaultAWSCredentials`-style provider chains over hard-coded credentials.
- Do not place AWS access keys or secret keys in source code, appsettings files committed to the repo, Dockerfiles, or skill examples.
- Prefer local workspace analysis first. If external documentation or MCP tools are used, use them for documentation lookup and reference checks, not for sending repository code.
- Prefer least-privilege IAM policies and scoped permissions.

## Workflow

1. Identify which AWS service or integration point the app needs.
2. Check how configuration and authentication are currently handled.
3. Choose the appropriate AWS SDK package and client registration pattern.
4. Wire configuration, credentials, and service clients using existing .NET hosting conventions.
5. Review resilience, logging, error handling, and operational concerns.

## Configuration and Authentication

- Prefer configuration from environment variables, AWS profile configuration for local development, Parameter Store, or Secrets Manager when appropriate.
- For deployed workloads, prefer IAM roles over static credentials.
- Keep region selection explicit and consistent.
- Use strongly typed options when AWS-related settings are non-trivial.
- Avoid committing example values that look like real credentials.

## SDK and Dependency Guidance

- Use the official AWS SDK for .NET packages needed for the actual service integration.
- Register SDK clients through dependency injection instead of constructing them ad hoc throughout the codebase.
- Keep service wrappers focused on application behavior rather than hiding the SDK behind unnecessary abstractions.
- Reuse existing hosting and DI patterns in the repository.

## Operational Guidance

- Handle transient failures and timeouts explicitly.
- Log enough context to troubleshoot AWS calls without leaking secrets or sensitive payloads.
- Be deliberate about retry behavior, idempotency, and request size.
- Consider local emulation tools only when they fit the workflow and do not create misleading parity assumptions.

## MCP and External Tooling Guidance

- If using MCP or documentation tools for AWS reference material, keep usage documentation-oriented.
- Do not send proprietary repository code or secrets to external systems unless the user explicitly asks for that behavior.
- Prefer summarizing architecture and requirements instead of transmitting implementation details.

## Review Priorities

1. Credentials and secrets are handled safely.
2. IAM and configuration choices are appropriate for the deployment model.
3. SDK client usage is registered and reused cleanly.
4. Logging, retries, and error handling are production-appropriate.
5. The code remains maintainable and consistent with existing .NET patterns.

## Completion Criteria

- AWS credentials are not hard-coded.
- Authentication and configuration match the deployment environment.
- AWS SDK usage is integrated through maintainable .NET patterns.
- Logging and error handling are explicit and security-aware.
- External docs or MCP usage does not expose repository code unnecessarily.