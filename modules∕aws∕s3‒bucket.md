# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "modules_aws_s3_bucket" {
  source = "git::ssh://git@github.com/terraform-module-releaser-sandbox/wiki-4.git?ref=a53819eb15e84f411b71035997cbd6d92ef66460" # v1.1.0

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
| [terraform_data.tags](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| bucket | Name of the bucket | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-12-25)

- :twisted_rightwards_arrows:**[PR #16](https://github.com/terraform-module-releaser-sandbox/wiki-4/pull/16)** - feat: add tags to the bucket

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-4#16 -->

## `v1.0.0` (2026-12-25)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/terraform-module-releaser-sandbox/wiki-4/pull/15)** - fix: name the key input

<!-- techpivot/terraform-module-releaser:release-pr:1:terraform-module-releaser-sandbox/wiki-4#15 -->