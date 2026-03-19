---
name: csharp-mcp-server-generator
description: 'Use when creating, extending, or reviewing a C# Model Context Protocol server that exposes tools over stdio with hosted DI, safe logging, and clear tool contracts.'
---

# C# MCP Server Generator

Use this skill when building or reviewing a C# MCP server. It is appropriate for new server scaffolding, adding tools, or modernizing an existing MCP server implementation.

## Scope

- Create or extend a C# MCP server project.
- Use modern hosting and dependency injection patterns.
- Ensure logging does not interfere with stdio transport.
- Design tools with clear descriptions, validation, and error handling.

## Workflow

1. Confirm whether you are creating a new server or modifying an existing one.
2. Verify the current MCP package and API surface before committing to exact code patterns.
3. Set up hosting, dependency injection, and transport configuration.
4. Add tool classes with strong descriptions and validation.
5. Verify how the server is run and tested by an MCP client.

## Project Structure

- Use a .NET console application unless the repository already uses another host shape.
- Prefer SDK-style projects with nullable reference types enabled.
- Keep transport and server registration near startup.
- Keep tool classes separate from infrastructure and business services.

## Hosting and Logging

- Prefer `Host.CreateApplicationBuilder` or the current recommended host builder for the MCP library in use.
- Register services through DI rather than creating them manually inside tools.
- Send logs to stderr so stdout remains reserved for MCP transport.
- Avoid console output that can corrupt the protocol stream.

## Tool Design

- Give each tool a narrow, clear purpose.
- Add descriptions to tool classes, tool methods, and important parameters.
- Validate input early and return actionable errors.
- Prefer async methods for I/O-bound work.
- Keep tool outputs stable and easy for clients to consume.

## Error Handling

- Use precise exception types and protocol-friendly error messages.
- Do not swallow exceptions silently.
- Avoid exposing stack traces or secrets in tool responses.
- Log enough context for troubleshooting without leaking sensitive data.

## Review Priorities

When reviewing an MCP server, check in this order:

1. Transport safety: stdout is not polluted.
2. Tool contracts are clear and well described.
3. Validation and error handling are predictable.
4. Dependency injection and configuration are maintainable.
5. The run and test workflow is documented.

## Completion Criteria

- The server starts through a clear hosted entry point.
- Tools are discoverable and narrowly scoped.
- Logging is safe for stdio transport.
- Validation and error handling are explicit.
- The server can be run and tested by an MCP client with minimal friction.