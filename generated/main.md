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
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-virtual-network?ref=2.1.1"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.5 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | n/a |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_group_member"></a> [group\_member](#module\_group\_member) | ./modules/rbac_role | n/a |
| <a name="module_nsgs"></a> [nsgs](#module\_nsgs) | miljodir/nsg/azurerm | ~> 1.4 |

## Resources

| Name | Type |
|------|------|
| [azurerm_resource_group.rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_subnet.subnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_subnet_network_security_group_association.nsg_assoc](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet_network_security_group_association) | resource |
| [azurerm_subnet_route_table_association.vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet_route_table_association) | resource |
| [azurerm_virtual_network.vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network) | resource |
| [azurerm_resource_group.vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/resource_group) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the resource group | `string` | n/a | yes |
| <a name="input_address_space"></a> [address\_space](#input\_address\_space) | The address space that is used by the virtual network. This value must be provided | `list(string)` | `[]` | no |
| <a name="input_create_resource_group"></a> [create\_resource\_group](#input\_create\_resource\_group) | Create resource group for network resources automatically? Defaults to false. | `bool` | `false` | no |
| <a name="input_disable_microsegmentation"></a> [disable\_microsegmentation](#input\_disable\_microsegmentation) | Disable microsegmentation between subnets? Should only be used if necessary. Defaults to false. | `bool` | `false` | no |
| <a name="input_dns_servers"></a> [dns\_servers](#input\_dns\_servers) | The DNS servers to be used with vNet. | `list(string)` | <pre>[<br/>  "172.26.1.4"<br/>]</pre> | no |
| <a name="input_ipam_pool_v4_id"></a> [ipam\_pool\_v4\_id](#input\_ipam\_pool\_v4\_id) | The ID of the Azure Network Manager IPv4 IPAM pool to associate with the virtual network. | `string` | `null` | no |
| <a name="input_ipam_pool_v6_id"></a> [ipam\_pool\_v6\_id](#input\_ipam\_pool\_v6\_id) | The ID of the Azure Network Manager IPv6 IPAM pool to associate with the virtual network. | `string` | `null` | no |
| <a name="input_location"></a> [location](#input\_location) | The location for virtual network resource. Defaults to resource group location if existing. If you want to create a resource group you must provide a location. | `string` | `null` | no |
| <a name="input_nsg_use_for_each"></a> [nsg\_use\_for\_each](#input\_nsg\_use\_for\_each) | Obsolete variable, left in place for backwards compatibility. | `bool` | `true` | no |
| <a name="input_number_of_ipv4_addresses"></a> [number\_of\_ipv4\_addresses](#input\_number\_of\_ipv4\_addresses) | The number of IPv4 addresses to use for the address range of the virtual network. | `number` | `256` | no |
| <a name="input_number_of_ipv6_addresses"></a> [number\_of\_ipv6\_addresses](#input\_number\_of\_ipv6\_addresses) | The number of IPv6 addresses to use for the address range of the virtual network. | `number` | `281474976710656` | no |
| <a name="input_route_tables_ids"></a> [route\_tables\_ids](#input\_route\_tables\_ids) | A map of subnet name to Route table ids | `map(string)` | `{}` | no |
| <a name="input_subnets"></a> [subnets](#input\_subnets) | A map of subnets that should be created. Omitted or null allow\_azure\_load\_balancer\_inbound is passed unchanged to the NSG module, which enables the AzureLoadBalancer inbound rule when the effective NSG name starts with lowercase p (case-sensitive); explicit true or false overrides this default. The effective NSG name is network\_security\_group\_name or the lowercased VNet-name-subnet-name-nsg fallback. GatewayManager is never created by the module; Application Gateway infrastructure access, if required, needs custom\_rules. These defaults apply only when create\_nsg is true and disable\_microsegmentation is false. When disable\_microsegmentation is true, neither the module default DenyAllInbound nor the load balancer rule is created; custom rules remain. | <pre>map(object({<br/>    address_prefixes                = optional(list(string))<br/>    number_of_ipv4_addresses        = optional(number, 32) # defaults to a /27<br/>    use_ipv6_pool                   = optional(bool, false)<br/>    number_of_ipv6_addresses        = optional(number, 4294967296) # defaults to a /64<br/>    service_endpoints               = optional(list(string))<br/>    default_outbound_access_enabled = optional(bool, false)<br/>    identity_delegations            = optional(list(string), [""])<br/>    delegation = optional(map(object({<br/>      name    = string<br/>      actions = optional(list(string))<br/>    })))<br/>    create_nsg                        = optional(bool, true)<br/>    network_security_group_name       = optional(string, null)<br/>    allow_azure_load_balancer_inbound = optional(bool)<br/>    custom_rules = optional(list(object({<br/>      name                                       = optional(string, "custom_rule_name")<br/>      description                                = optional(string)<br/>      priority                                   = number<br/>      direction                                  = optional(string, "Any")<br/>      access                                     = optional(string, "Deny")<br/>      protocol                                   = optional(string, "*")<br/>      source_port_range                          = optional(any, "*")<br/>      destination_port_range                     = optional(string, null)<br/>      destination_port_ranges                    = optional(list(string), null)<br/>      source_address_prefix                      = optional(string, null)<br/>      source_address_prefixes                    = optional(list(string), null)<br/>      destination_address_prefix                 = optional(string, null)<br/>      destination_address_prefixes               = optional(list(string), null)<br/>      source_application_security_group_ids      = optional(list(string), null)<br/>      destination_application_security_group_ids = optional(list(string), null)<br/>    })), [])<br/>  }))</pre> | `{}` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | The tags to associate with your network and subnets. | `map(string)` | `null` | no |
| <a name="input_vnet_name"></a> [vnet\_name](#input\_vnet\_name) | Name of the vnet to create | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_nsg_association_ids"></a> [nsg\_association\_ids](#output\_nsg\_association\_ids) | The ids of all NSG associations |
| <a name="output_nsgs"></a> [nsgs](#output\_nsgs) | All nsgs created by this module |
| <a name="output_rg"></a> [rg](#output\_rg) | All available outputs from the resource group resource |
| <a name="output_subnets"></a> [subnets](#output\_subnets) | All outputs from the created subnets |
| <a name="output_vnet"></a> [vnet](#output\_vnet) | All outputs from the virtual network resource |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 2.1.1 (2026-11-07)
* PR [#22](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/22) - Fix omitted and null NSG custom-rule source ports

```
Fixed custom NSG rules failing when source_port_range is omitted or null by defaulting to any source port, while preserving explicit port values.
```

## 2.1.0 (2026-11-07)
* PR [#21](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/21) - feat: expose name-based NSG load balancer defaults with overrides

```
Minor release: Require NSG 1.4 within 1.x, remove the Application Gateway infrastructure option, and expose a nullable AzureLoadBalancer inbound override passed unchanged to the NSG module. Omitted/null infers from the effective NSG name's case-sensitive lowercase p prefix; explicit true/false wins. Generated names inherit the lowercased VNet prefix; custom NSG names control inference when supplied. Migration warning: GatewayManager now requires custom rules and probe defaults change, including older VNet consumers resolving NSG 1.4 without the override. Review custom deny precedence and duplicate rule names before enabling module defaults. Load balancer 4095 and DenyAllInbound 4096 remain; disable_microsegmentation=true suppresses both, while custom rules remain. NSG 1.4 publication is required before validation.
```

## 2.0.0 (2026-07-29)
* PR [#18](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/18) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.4.1 (2026-02-25)
* PR [#17](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/17) - add-tag-1.4.1

```
Forgot to add patch label in previous PR..
```

## 1.4.0 (2026-02-25)
* PR [#15](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/15) - ipam-subnet-nsg-logic

```
Allow specifying subnet name as source/destination prefix for NSG custom rules.
Necessary for supporting IPAM which dynamically allocates subnet IP ranges.
Also fix issue error when ipv4 and ipv6 ipam pool is specified for a subnet.
```

## 1.3.1 (2026-02-20)
* PR [#14](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/14) - change-default-ipv6-addr-count

```
Change default IPv6 number of vnet addresses from /64 to /48
```

## 1.3.0 (2026-02-19)
* PR [#13](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/13) - add-az-ipam-support

```
Add support for using Azure Network Manager to allocated IP address range
```

## 1.2.6 (2025-12-15)
* PR [#12](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/12) - Support overriding location for nsgs

```
NSGs need to be in the same region as the subnets they get attached to.
```

## 1.2.5 (2025-07-03)
* PR [#10](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/10) - Adjust lazy default logic

```
Ensure p- vnets can be overridden.
```

## 1.2.4 (2025-06-27)
* PR [#9](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/9) - deny default outbound access unless p- prefix

```
Disables default outbound access in more environments
```

## 1.2.3 (2025-06-04)
* PR [#8](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/8) - Fix logic yet again..

```
brainfart logic fixes
```

## 1.2.2 (2025-06-04)
* PR [#7](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/7) - Fix logic for default outbound subnet

```
Fix logic for default outbound subnet access
```

## 1.2.1 (2025-06-04)
* PR [#6](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/6) - subnets: fix logic to target dev subnets only

```
var.vnet_name is often null. startswith(null,"d-") seems to be true.
```

## 1.2.0 (2025-06-04)
* PR [#5](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/5) - map-1658-disable-default-outbound-access

```
Default default_outbound_access_enabled to False for subnets
```

## 1.1.1 (2024-09-02)
* PR [#4](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/4) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.1.0 (2024-03-13)
* PR [#3](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/3) - Remove possibility to run something apart from for_each on nsg rules

```
Removes support for non for-each rules as these cause issues when being shuffled around.
```

## 1.0.0 (2023-11-30)
* PR [#2](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/2) - Fix constraint

```
Re-establish 1.0.0 of module.
```

## 1.0.0 (2023-11-30)
* PR [#1](https://github.com/miljodir/terraform-azurerm-virtual-network/pull/1) - Add outline for v1 module

```
Creates v1 tag for existing module
```