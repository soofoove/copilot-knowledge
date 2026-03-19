---
description: 'Use when working with MCP servers, MCP configuration, external documentation tools, or agent tool choices in this workspace. Apply local-first and security-aware MCP guidance.'
applyTo: '**/.vscode/mcp.json,**/*mcp*.md,**/*mcp*.json,**/*.agent.md'
---

# MCP Security and Usage Guidance

- Treat MCP as an external integration boundary.
- Prefer local workspace context, repo search, and live skills before using MCP.
- Use MCP mainly for documentation lookup, compatibility checks, or tightly scoped external integrations.
- Do not expose repository source, secrets, credentials, or detailed proprietary logic through MCP unless the user explicitly approves it.
- If an MCP tool is not strictly required, do not use it.
- Prefer documentation-oriented MCP servers such as Microsoft Docs MCP for external reference questions.
- When configuring MCP-enabled agents, keep tools minimal and security-conscious.
- Be explicit in docs when a tool or server may access content outside the local workspace.