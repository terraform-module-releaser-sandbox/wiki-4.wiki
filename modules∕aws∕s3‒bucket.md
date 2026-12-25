# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_aws_s3_bucket" {
  source = "git::ssh://git@github.com/terraform-module-releaser-sandbox/wiki-4.git?ref=3d86a71c3bc006938cbaa809763071d862656dc7" # v1.0.0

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
| terraform | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [terraform_data.bucket](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| bucket | Name of the bucket | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-12-25)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/terraform-module-releaser-sandbox/wiki-4/pull/15)** - fix: name the key input

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-4#15 -->