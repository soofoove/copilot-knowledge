---
name: nuget-manager
description: 'Use when adding, removing, updating, or reviewing NuGet packages in a .NET solution, including central package management, version verification, restore, and compatibility checks.'
---

# NuGet Package Management

Use this skill when changing package references in a .NET solution. The goal is to keep package management safe, consistent, and easy to verify.

## Core Rules

1. Use the `dotnet` CLI to add or remove packages whenever possible.
2. Treat direct file edits as a version-management step, not the default package-management workflow.
3. Check whether the repository uses central package management before editing versions.
4. Run restore after version changes to catch compatibility issues early.

## Add or Remove Packages

- Prefer `dotnet add package` and `dotnet remove package` over manual edits.
- Target the specific project when the package is not solution-wide.
- Avoid adding packages to projects that should reference shared abstractions instead.

## Updating Versions

When updating a package version:

1. Verify the target version exists.
2. Determine whether the repo uses `Directory.Packages.props`.
3. Update the version in the central file or the project file, whichever owns it.
4. Run `dotnet restore`.
5. Investigate restore or compatibility failures before continuing.

## Central Package Management

- If `Directory.Packages.props` exists, prefer updating versions there.
- Keep package ownership clear so the same dependency is not managed in multiple places without reason.
- Avoid mixing central and local version declarations unless the repository intentionally does so.

## Review Priorities

1. The requested package change is applied in the correct location.
2. Version selection is valid and available.
3. Restore succeeds after the change.
4. The change fits the repository's package-management conventions.

## Completion Criteria

- Package additions and removals use the CLI where appropriate.
- Version changes are applied in the correct ownership file.
- Restore has been run after the update.
- The package-management approach stays consistent with the repository.