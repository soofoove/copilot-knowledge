---
name: dotnet-upgrade
description: 'Use when planning, executing, or reviewing a .NET upgrade, including framework inventory, package compatibility, project-file changes, code migration, CI updates, and validation.'
---

# .NET Upgrade Guidance

Use this skill when upgrading a solution between .NET versions or moving from .NET Framework to modern .NET. This skill is for planning and execution guidance, not just brainstorming prompts.

## Upgrade Workflow

1. Inventory the solution.
2. Choose the target framework and upgrade order.
3. Update project system and package dependencies.
4. Modernize code where the target runtime requires it.
5. Update CI, deployment, and environment assumptions.
6. Validate builds, tests, and runtime behavior.

## 1. Inventory the Solution

- Identify all projects and their target frameworks.
- Check for SDK-style versus legacy project formats.
- Look for `packages.config`, custom MSBuild targets, and pinned SDKs.
- Identify test projects, web apps, libraries, desktop apps, and worker services.
- Record external dependencies that may block the upgrade.

## 2. Choose the Upgrade Order

- Start with leaf libraries before top-level applications when possible.
- Prefer upgrading shared libraries before services that depend on them.
- Separate project-system migration from behavioral refactors when that reduces risk.
- Use an incremental path if a direct jump would create too much breakage.

## 3. Dependency and Project Updates

- Replace `packages.config` with `PackageReference` when required.
- Check package compatibility before changing versions blindly.
- Review centrally managed packages if `Directory.Packages.props` is present.
- Remove obsolete or unsupported packages when a supported replacement exists.
- Keep the SDK and TFM choices explicit and intentional.

## 4. Code Migration Hotspots

- Hosting model changes, especially older ASP.NET Core startup patterns.
- Obsolete APIs and namespace moves.
- Serialization behavior changes.
- Configuration and dependency injection setup.
- Async, logging, and HTTP stack changes.
- Platform-specific code paths that may behave differently on the target runtime.

## 5. CI, Deployment, and Operations

- Update build agents and SDK installation steps.
- Review container base images if the solution is containerized.
- Verify runtime environment assumptions, certificates, and hosting configuration.
- Update deployment documentation and rollout notes.
- Plan rollback or fallback steps before production rollout.

## 6. Validation

- Run restore, build, and tests after each meaningful upgrade step.
- Add targeted regression checks for high-risk areas.
- Validate startup, configuration loading, logging, telemetry, and critical integration points.
- Compare behavior before and after the upgrade when breaking changes are suspected.

## Output Expectations

When using this skill, prefer outputs such as:

- an upgrade plan with sequencing
- compatibility risks and blockers
- concrete file or package changes
- validation checklist and rollout notes

## Completion Criteria

- The current and target frameworks are clearly identified.
- Dependency and project-format risks are understood.
- Code migration hotspots are called out explicitly.
- CI and deployment impacts are covered.
- Validation steps are concrete enough to run.