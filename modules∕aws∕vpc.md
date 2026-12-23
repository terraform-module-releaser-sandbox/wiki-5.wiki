# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_aws_vpc" {
  source = "git::https://github.com/terraform-module-releaser-sandbox/wiki-5.git?ref=modules/aws/vpc/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [terraform_data.vpc](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_name"></a> [name](#input\_name) | Name of the VPC | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-23)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/terraform-module-releaser-sandbox/wiki-5/pull/21)** - feat: add a name to the VPC

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-5#21 -->