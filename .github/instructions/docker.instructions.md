---
description: 'Use when editing Dockerfiles or container compose files in this workspace. Apply reviewed containerization, security, and image hygiene guidance.'
applyTo: '**/Dockerfile,**/Dockerfile.*,**/*.dockerfile,**/docker-compose*.yml,**/docker-compose*.yaml,**/compose*.yml,**/compose*.yaml,**/docker/**'
---

# Reviewed Docker Guidance

## Dockerfile Best Practices
- Prefer multi-stage builds for compiled applications; separate build and runtime stages.
- Use official base images and pin versions intentionally (e.g., `mcr.microsoft.com/dotnet/aspnet:9.0` not `:latest`).
- Keep runtime images minimal and focused on execution; do not include SDKs, source code, or test artifacts.
- Order layers from least to most frequently changing: base image, package restore, source copy, build, publish.
- Copy only project files and restore first, then copy remaining source — this maximizes layer cache reuse.
- Prefer non-root execution unless there is a real compatibility reason not to.
- Use `COPY --chown` or a dedicated `USER` instruction to avoid running as root.
- Set `ENTRYPOINT` for the application binary; use `CMD` only for default arguments.
- Use `HEALTHCHECK` when the application exposes a reliable endpoint.
- Avoid embedding secrets, tokens, keys, or environment-specific data in images.
- Use build arguments (`ARG`) for build-time configuration; never pass secrets through `ARG` — use `--mount=type=secret` instead.
- Keep Dockerfile changes aligned with actual runtime needs instead of adding broad template boilerplate.

## .dockerignore
- Always include a `.dockerignore` file to reduce build context size.
- Exclude `bin/`, `obj/`, `.git/`, `.github/`, `.vs/`, `.vscode/`, `*.user`, `*.suo`, `node_modules/`, and test results.
- Exclude files that are not required for the container build context to avoid accidental data leakage.

## Compose Best Practices
- Use `depends_on` with `condition: service_healthy` for startup ordering when health checks are available.
- Define named networks explicitly; avoid relying on the default bridge network for multi-service apps.
- Use named volumes for persistent data; do not use bind mounts for production database storage.
- Use environment variable files (`.env`) or `env_file` for configuration; do not hardcode secrets in compose files.
- Use `profiles` to separate development-only services (e.g., debug tools, seed containers) from production.
- Pin image versions in compose files the same way as in Dockerfiles.
- Use `restart: unless-stopped` or `restart: on-failure` for production services.

## Security
- Scan images for vulnerabilities before deployment with tools like Trivy, Snyk, or Docker Scout.
- Do not run containers as root in production without justification.
- Minimize the attack surface: install only required packages, remove package manager caches.
- Do not expose unnecessary ports.
- Use read-only file systems where the application supports it: `--read-only` or `read_only: true` in compose.