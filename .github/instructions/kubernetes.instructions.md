---
description: 'Use when editing Kubernetes manifests, Helm charts, or Kustomize files in this workspace. Apply reviewed deployment, security, and operational best practices.'
applyTo: '**/k8s/**/*.yml,**/k8s/**/*.yaml,**/kubernetes/**/*.yml,**/kubernetes/**/*.yaml,**/charts/**/*.yaml,**/charts/**/*.tpl,**/templates/**/*.yaml,**/templates/**/*.tpl,**/kustomization.yaml,**/base/**/*.yaml,**/overlays/**/*.yaml,**/deploy/**/*.yaml,**/deployment/**/*.yaml,**/helm/**/*.yaml'
---

# Reviewed Kubernetes Guidance

## Resource Management
- Always define resource `requests` and `limits` for CPU and memory.
- Set requests based on observed usage; set limits to prevent runaway consumption.
- Use `LimitRange` and `ResourceQuota` at the namespace level to enforce defaults and caps.

## Probes and Health
- Add `livenessProbe` and `readinessProbe`; map them to the application's health check endpoints.
- Use `startupProbe` for containers with slow initialization to avoid premature liveness failures.
- Keep liveness probes lightweight — do not check external dependencies in liveness checks.
- Tune `initialDelaySeconds`, `periodSeconds`, and `failureThreshold` based on actual startup and response times.

## Deployment Strategy
- Use `RollingUpdate` strategy with `maxSurge` and `maxUnavailable` configured intentionally.
- Prefer `Deployment` for stateless services and `StatefulSet` only when persistent identity or ordered startup is required.
- Apply `PodDisruptionBudget` for services that need availability during node maintenance.
- Set `terminationGracePeriodSeconds` to match the application's actual shutdown time.

## Image and Container Security
- Never use `:latest` image tags in production; pin to a specific version or SHA digest.
- Run containers as non-root with `securityContext.runAsNonRoot: true`.
- Use `readOnlyRootFilesystem: true` where the container supports it.
- Drop all Linux capabilities and add back only what is needed: `capabilities: { drop: ["ALL"] }`.
- Set `allowPrivilegeEscalation: false` on all containers.
- Use `seccompProfile: { type: RuntimeDefault }` for syscall filtering.

## Networking and Access Control
- Use `NetworkPolicy` to restrict pod-to-pod traffic to only what is needed; default-deny ingress where practical.
- Use `Ingress` or `Gateway` API resources for external HTTP/HTTPS access; do not expose services with `NodePort` or `LoadBalancer` without reason.
- Terminate TLS at the ingress controller or gateway; do not rely on unencrypted in-cluster traffic for sensitive data.
- Use internal `ClusterIP` services for pod-to-pod communication.

## Configuration and Secrets
- Store configuration in ConfigMaps and secrets in Kubernetes Secrets or external secret managers.
- Do not embed secrets in manifests committed to source control; use sealed secrets, external-secrets-operator, or similar.
- Mount secrets as files rather than environment variables when the runtime supports it.

## Service Accounts and RBAC
- Create dedicated `ServiceAccount` resources per workload instead of using the default.
- Set `automountServiceAccountToken: false` on pods that do not need Kubernetes API access.
- Use `Role` and `RoleBinding` (namespace-scoped) over `ClusterRole` and `ClusterRoleBinding` unless cluster-wide access is required.
- Follow least-privilege: grant only the verbs and resources the workload actually needs.

## Autoscaling
- Use `HorizontalPodAutoscaler` (HPA) for workloads with variable traffic; target CPU, memory, or custom metrics.
- Set `minReplicas` to at least 2 for production workloads that need availability.
- Set sensible `maxReplicas` to prevent runaway scaling costs.

## Namespace and Organization
- Use namespaces to isolate workloads by team, environment, or service boundary.
- Apply consistent labels: `app.kubernetes.io/name`, `app.kubernetes.io/version`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of`.
- Use annotations for operational metadata (owner, team, documentation links).

## Helm Charts
- Pin chart dependency versions in `Chart.yaml`.
- Use `values.yaml` for defaults and environment-specific override files for dev, staging, and production.
- Template only what varies; do not over-parameterize stable configuration.
- Include NOTES.txt for post-install guidance.
- Validate charts with `helm template` and `helm lint` before applying.

## Kustomize
- Use a `base/` and `overlays/` structure for environment promotion.
- Keep the base minimal and environment-agnostic.
- Use patches and strategic merge for environment differences rather than duplicating entire manifests.
- Validate output with `kubectl kustomize` before applying.
