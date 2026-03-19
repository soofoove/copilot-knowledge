---
description: 'Use when editing GitHub Actions workflow files in this workspace. Apply reviewed CI/CD pipeline structure, security, caching, and .NET build guidance.'
applyTo: '**/.github/workflows/*.yml,**/.github/workflows/*.yaml'
---

# Reviewed GitHub Actions Guidance

- Use descriptive workflow file names and job names.
- Define `permissions` at the workflow level; default to `contents: read`.
- Use `concurrency` to prevent simultaneous runs on the same branch.
- Pin action versions to full SHA or major version tag.
- Cache NuGet packages and build outputs with `actions/cache` or `setup-dotnet` built-in caching.
- Use reusable workflows (`workflow_call`) for shared CI/CD patterns.
- Do not store secrets in workflow files; use GitHub Secrets and environment variables.
- Prefer `ubuntu-latest` for .NET builds unless Windows-specific dependencies exist.
- Run `dotnet restore`, `dotnet build`, and `dotnet test` as separate steps for clear failure diagnostics.
- Use matrix builds for multi-TFM or multi-OS validation when needed.
