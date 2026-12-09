# DevOps Winter Arc - Day 55: Terraform Workspaces & Environments

## Overview

This repository demonstrates how **Terraform Workspaces** manage isolated state instances (`dev` and `test`) from a single reusable Infrastructure-as-Code (IaC) configuration. Using the `hashicorp/local` provider, this lab dynamically provisions environment-specific artifacts without incurring cloud costs.

## Architecture Diagram

![Terraform Workspaces Architecture](screenshots/architecture-diagram.png)

## Architecture Flow

1. **Single Configuration (`day55-terraform-workspaces/`)**: Defines shared Terraform logic using `terraform.workspace` interpolation and `.tfvars` input files (`dev.tfvars`, `test.tfvars`).
2. **Isolated Workspace States (`terraform.tfstate.d/`)**: Terraform maintains completely separate state files for `dev` and `test` environments under `terraform.tfstate.d/<workspace>/terraform.tfstate`.
3. **Generated Local Artifacts**: Applying each workspace provisions isolated files (`dev.txt` and `test.txt`) with environment-specific content.

## Project Structure

```text
day55-terraform-workspaces/
├── main.tf
├── outputs.tf
├── dev.tfvars
├── test.tfvars
├── screenshots/
│   └── architeture-diagram.png
├── terraform.tfstate.d/
│   ├── dev/
│   │   └── terraform.tfstate
│   └── test/
│       └── terraform.tfstate
├── dev.txt
├── test.txt
└── README.md
```

## Quick Start & Execution

### 1. Initialize & Validate
```bash
terraform init
terraform fmt -recursive
terraform validate
```

### 2. Provision `dev` Workspace
```bash
terraform workspace new dev
terraform workspace show
terraform apply -var-file="dev.tfvars" -auto-approve
```

### 3. Provision `test` Workspace
```bash
terraform workspace new test
terraform workspace show
terraform apply -var-file="test.tfvars" -auto-approve
```

### 4. Verify Isolation
```bash
terraform workspace list
terraform workspace select dev
terraform state list
```

## Key Concepts & Production Considerations

* **State Separation**: The `default` workspace uses the root `terraform.tfstate`, while named workspaces store isolated states inside `terraform.tfstate.d/<workspace_name>/terraform.tfstate`.
* **Workspaces vs. Separate Directories**: Workspaces work best when environments share identical resource structures with minor parameter differences. Separate directories are recommended when environments diverge in architecture, provider versions, or lifecycle schedules.
* **Security Boundaries**: Workspaces share the same backend configuration and IAM credentials. For production workloads, separate state buckets, IAM roles, and cloud accounts are required to enforce strict blast-radius isolation.

## Cleanup

```bash
# Destroy dev resources
terraform workspace select dev
terraform destroy -var-file="dev.tfvars" -auto-approve

# Destroy test resources
terraform workspace select test
terraform destroy -var-file="test.tfvars" -auto-approve

# Delete empty workspaces
terraform workspace select default
terraform workspace delete dev
terraform workspace delete test
```