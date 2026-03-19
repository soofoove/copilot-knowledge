---
name: containerize-aspnetcore
description: 'Use when containerizing an ASP.NET Core application for Linux, including Dockerfile design, base image selection, non-root execution, environment configuration, and build verification.'
---

# Containerize ASP.NET Core for Linux

Use this skill when creating or reviewing Docker support for an ASP.NET Core application that will run in a Linux container.

## Workflow

1. Inspect the project type, target framework, and solution layout.
2. Choose appropriate build and runtime images.
3. Create or review a multi-stage Dockerfile.
4. Add or review `.dockerignore`.
5. Verify runtime configuration such as ports, URLs, environment variables, and health checks.
6. Build the image to validate the containerization changes.

## Base Image Selection

- Match SDK and runtime images to the target framework.
- Prefer official Microsoft .NET container images unless the task requires something else.
- Choose Alpine, Debian, Ubuntu, chiseled, or Azure Linux intentionally based on compatibility and operational needs.
- Be careful with native dependencies when selecting slim or Alpine-based images.

## Dockerfile Guidance

- Use a multi-stage build.
- Copy project files first, then restore, then copy the remaining source.
- Publish the app in the build stage and copy only published output into the runtime stage.
- Keep layers stable to improve build caching.
- Keep the runtime image minimal and focused on execution.

## Runtime Guidance

- Prefer non-root execution unless a real requirement prevents it.
- Set `ASPNETCORE_URLS` or equivalent runtime configuration deliberately.
- Expose only necessary ports.
- Add environment variables and copied assets only when needed.
- Add health checks when the app exposes a reliable health endpoint.

## .dockerignore Guidance

- Exclude `bin`, `obj`, `.git`, `.github`, IDE folders, and other build artifacts.
- Exclude files that are not required for the container build context.
- Keep the build context small to improve performance and reduce accidental leakage.

## Review Priorities

1. The image builds successfully.
2. The container runs the published app correctly.
3. The image uses appropriate base images and stages.
4. The runtime does not run as root without a reason.
5. The build context and copied files are minimal and intentional.

## Completion Criteria

- The Dockerfile is multi-stage and matches the target framework.
- Runtime configuration is explicit and minimal.
- `.dockerignore` excludes unnecessary files.
- The image can be built successfully.
- The resulting containerization approach is maintainable and production-oriented.