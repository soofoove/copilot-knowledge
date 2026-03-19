---
name: containerize-aspnet-framework
description: 'Use when containerizing an ASP.NET on .NET Framework application for Windows containers, including base image selection, IIS runtime setup, Dockerfile design, and build verification.'
---

# Containerize ASP.NET on .NET Framework

Use this skill when creating or reviewing Windows container support for a classic ASP.NET or .NET Framework web application.

## Workflow

1. Inspect the solution, project type, and .NET Framework version.
2. Choose compatible Windows SDK and runtime images.
3. Create or review a multi-stage Windows Dockerfile.
4. Add or review `.dockerignore` and any required companion files.
5. Verify IIS, ports, environment settings, and runtime dependencies.
6. Build the image to confirm the configuration works.

## Image and Platform Selection

- Match the Windows container image to the required .NET Framework version.
- Choose a Windows Server Core base image compatible with the target hosting environment.
- Be explicit about whether extra Windows features, MSI installs, COM registration, or GAC registration are actually required.
- Avoid adding server features or custom installers unless the application truly depends on them.

## Dockerfile Guidance

- Use a build stage with the appropriate .NET Framework SDK image when compilation is required.
- Restore packages before copying the full source tree when possible.
- Publish or copy the web application into the IIS runtime image intentionally.
- Keep custom build and runtime steps minimal and well justified.
- Treat Dockerfile examples as templates to adapt, not content to copy blindly.

## Runtime Guidance

- Configure IIS behavior only where the application requires it.
- Expose only the ports the application needs.
- Add environment variables, files, registry changes, or installers only when they are part of the app's real runtime requirements.
- Keep operational behavior observable with logs and health signals where practical.

## Review Priorities

1. The chosen Windows images are compatible with the application.
2. The image builds successfully.
3. The runtime image contains only required customizations.
4. IIS and application startup behavior are understandable.
5. The Dockerfile is maintainable rather than a giant template dump.

## Completion Criteria

- Image and OS choices are compatible with the app.
- The Dockerfile reflects actual requirements rather than all possible options.
- Extra runtime customizations are deliberate and documented in the file.
- The image can be built successfully.
- The resulting containerization approach is practical to maintain.