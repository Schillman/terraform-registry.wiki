# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_docker_container_tests_example" {
  source = "git::https://github.com/Schillman/terraform-registry.git?ref=modules/docker/container/tests/example/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_docker"></a> [docker](#requirement\_docker) | 3.0.2 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_ubuntu"></a> [ubuntu](#module\_ubuntu) | ../../ | n/a |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-02-28)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/Schillman/terraform-registry/pull/11)** - feat: add consumer source URL and module description to docker container README