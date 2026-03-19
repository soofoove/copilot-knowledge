---
description: 'Use when editing Terraform files for Azure infrastructure in this workspace. Apply reviewed IaC structure, security, and operational best practices.'
applyTo: '**/*.tf,**/*.tfvars'
---

# Reviewed Terraform Azure Guidance

- Organize files consistently: `main.tf`, `variables.tf`, `outputs.tf`, `terraform.tf`, `locals.tf`.
- Use separate `*.tfvars` files per environment (dev, test, prod).
- Never hardcode secrets, passwords, or keys; use Azure Key Vault references or pipeline variables.
- Pin provider versions in `terraform.tf` with `required_providers`.
- Use `terraform plan` before every `apply`; review the plan output.
- Avoid `local-exec` provisioners unless absolutely necessary.
- Use `data` sources to reference existing resources rather than hardcoding IDs.
- Tag all resources with at least `environment`, `owner`, and `project`.
- Apply least-privilege IAM roles; avoid wildcard (`*`) permissions.
- Store state remotely in an Azure Storage Account backend with locking enabled.
