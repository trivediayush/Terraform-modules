# Reusable Terraform Modules

A collection of reusable Terraform modules for provisioning and managing cloud infrastructure using Infrastructure as Code (IaC).

## Purpose

This repository is intended to demonstrate modular infrastructure design: organizing Terraform configuration into reusable building blocks rather than repeating resource definitions across projects.

## Technology

- **Terraform** — declarative infrastructure provisioning
- **HCL** — infrastructure configuration language
- **Cloud infrastructure** — module scope depends on the modules present in this repository

## Getting started

1. Review the module directories and their input variables and outputs.
2. Check each module's README or variable definitions for required inputs.
3. Configure the appropriate provider and credentials for your target environment.
4. Reference a module from a root Terraform configuration.
5. Run `terraform init` and `terraform plan` to inspect the proposed changes before applying anything.

Example module reference:

```hcl
module "example" {
  source = "./modules/example"

  # Set the inputs documented by the selected module.
}
```

## Safe usage

- Review the resources and defaults before applying a module.
- Keep credentials and sensitive values out of source control.
- Inspect the Terraform plan before running `terraform apply`.
- Use remote state and locking where appropriate for shared environments.

## Repository scope

This repository is a reusable-module collection. It should be evaluated by inspecting the modules and their documented inputs, outputs, and supported providers. No claim is made here that every module is production-ready or has been validated against every environment.
