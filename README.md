# Azure Network Security with Bicep

I built a Bicep template for an Azure virtual network, a subnet, and a subnet-level network security group (NSG). A parameter lets me include a custom SSH deny rule at deployment time.

## Network design

| Component | Configuration |
| --- | --- |
| Virtual network | `vnet-demo`, address range `10.10.0.0/16` |
| Subnet | `snet-demo`, address range `10.10.1.0/24` |
| Network security group | `nsg-demo`, associated with `snet-demo` |
| Optional inbound rule | `deny-ssh-from-vnet`, priority 100, denies TCP port 22 from the `VirtualNetwork` service tag |

The `blockSsh` parameter defaults to `false`. Passing `blockSsh=true` includes the custom rule. The subnet uses `nsg.id` to reference the security group.

## Validate and preview

From the folder containing `main.bicep`, run these in PowerShell with Azure CLI signed in to the intended subscription.

```powershell
az bicep build --file .\main.bicep --stdout | Out-Null
$LASTEXITCODE
```

The corrected template compiled with exit code `0`. I then created a dedicated resource group in East US and ran Azure What-If with the rule enabled.

```powershell
az group create --name rg-az104-bicep-net-lab --location eastus --output table
az deployment group what-if --resource-group rg-az104-bicep-net-lab --template-file .\main.bicep --parameters blockSsh=true
```

The preview showed the planned resource changes and the inbound deny rule. Lab verification covered local compilation and the Azure preview. The network resources were left undeployed, so no live SSH traffic was tested.

## Troubleshooting

Bicep reported `BCP007` during the first build. The NSG attachment had been pasted as a standalone block. I moved it inside the subnet's `properties` block, saved the file, and rebuilt. The next build returned `0`.

## Portfolio evidence

- **Resource changes** screenshot showing the What-If summary.
- **SSH deny rule** screenshot showing `Deny`, `Inbound`, TCP port `22`, and source `VirtualNetwork`.

## Cleanup

I deleted the Azure resource group after capturing the preview. The existence check returned `false`.

```powershell
az group delete --name rg-az104-bicep-net-lab
az group exists --name rg-az104-bicep-net-lab
```
