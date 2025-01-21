<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "newrelic_example_one" {
  source = "git::https://github.com/jsbnr/nr-terraform-modules-test.git?ref=newrelic_example_one/v1.1.1"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.9.5 |
| <a name="requirement_newrelic"></a> [newrelic](#requirement\_newrelic) | ~> 3.54.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_newrelic"></a> [newrelic](#provider\_newrelic) | ~> 3.54.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [newrelic_alert_policy.policy](https://registry.terraform.io/providers/newrelic/newrelic/latest/docs/resources/alert_policy) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | The name of environment. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | A name | `string` | n/a | yes |
| <a name="input_common_tags"></a> [common\_tags](#input\_common\_tags) | Defines additional, custom values used during tagging resources. | `map(string)` | `{}` | no |

## Outputs

No outputs.
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.1.1 (2025-01-21)
* PR [#8](https://github.com/jsbnr/nr-terraform-modules-test/pull/8) - patch4
```
Demo change
```

## v1.1.0 (2025-01-20)
* PR [#7](https://github.com/jsbnr/nr-terraform-modules-test/pull/7) - patch3 test
```
changes the name as a test
```

## v1.0.2 (2025-01-13)
* PR [#6](https://github.com/jsbnr/nr-terraform-modules-test/pull/6) - patch2
```
Imm ade a change to patch2
```

## v1.0.1 (2025-01-13)
* PR [#5](https://github.com/jsbnr/nr-terraform-modules-test/pull/5) - example patch
```
This is a simple patch example
```

## v1.0.0 (2025-01-10)
* PR [#2](https://github.com/jsbnr/nr-terraform-modules-test/pull/2) - name change test
```
Testing workflow 1
```