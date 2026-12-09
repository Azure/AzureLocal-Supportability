# AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Informational</strong>: This validator provides diagnostic information.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment (Static IP only), Pre-Update (Static IP only)</strong></td>
  </tr>
</table>

## Overview

This validator checks that the management IP subnet does not overlap with any storage network subnet. Overlapping subnets can cause routing issues and prevent storage traffic from functioning correctly.

## Requirements

For static IP deployments:
1. The management IP subnet must be on a different subnet than all storage adapter subnets
2. Each storage adapter subnet must be unique and isolated from management traffic

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about subnet overlap.

```json
{
  "Name": "AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet",
  "DisplayName": "Test machine management IP is not in the same subnet as any storage network",
  "Title": "Test machine management IP is not in the same subnet as any storage network",
  "Status": 1,
  "Severity": 0,
  "Description": "Test machine management IP is not in the same subnet as any storage network",
  "Remediation": "https://learn.microsoft.com/azure-stack/hci/deploy/deployment-tool-checklist",
  "TargetResourceID": "NODE1, MgmtIPNotOverlapStorageSubnet",
  "TargetResourceName": "NODE1, MgmtIPNotOverlapStorageSubnet",
  "TargetResourceType": "MgmtIPNotOverlapStorageSubnet",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "NODE1, MgmtIPNotOverlapStorageSubnet",
    "Resource": "NODE1, MgmtIPNotOverlapStorageSubnet",
    "Detail": "Management IP 10.71.1.10 on subnet 10.71.1.0/24 overlaps with storage subnet(s): 10.71.1.0/24, 10.71.2.0/24.",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Failure: Management IP Overlaps with Storage Subnet

**Error Message:**
```text
Management IP 10.71.1.10 on subnet 10.71.1.0/24 overlaps with storage subnet(s): 10.71.1.0/24, 10.71.2.0/24.
```

**Root Cause:** The management IP is configured in the same subnet as one or more storage adapters. This creates a routing conflict where the system cannot determine whether traffic should go through the management adapter or storage adapters.

#### Why This is a Problem

1. **Routing conflicts**: OS cannot determine which adapter to use for traffic in the overlapping subnet
2. **Storage performance**: Management traffic may interfere with storage performance
3. **Network isolation**: Best practice is to separate management and storage traffic on different subnets
4. **Troubleshooting complexity**: Overlap makes network issues harder to diagnose

#### Remediation Steps

##### Step 1: Identify Current Network Configuration

On the affected machine, run the following check in an elevated PowerShell session. It finds the management adapter (the adapter that holds the default route) and compares the address range of each of its IPv4 subnets with the subnet of every other adapter, so a larger management subnet that contains a storage subnet (for example a /16 management subnet that contains one of the 10.71.x.0/24 storage subnets) is reported too, as the validator does. Two storage adapters that share a subnet are not reported. The first line of the output is the result:

```powershell
& {
    # Compares the management adapter's IPv4 networks with every other adapter's networks.
    # The management adapter is the one that holds the default route (0.0.0.0/0).
    $readError = $null
    try {
        $addresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.IPAddress -notlike '169.254.*' -and $_.IPAddress -ne '127.0.0.1' })
        $mgmtAliases = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
            ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
    } catch {
        $readError = $_.Exception.Message
    }
    if ($readError) {
        "ADDRESS_READ_ERROR: $readError"
        return
    }
    $networks = @($addresses | ForEach-Object {
        $b = ([IPAddress]$_.IPAddress).GetAddressBytes()
        $address = [uint32]([double]$b[0] * 16777216 + $b[1] * 65536 + $b[2] * 256 + $b[3])
        $mask = [uint32]([math]::Pow(2, 32) - [math]::Pow(2, 32 - $_.PrefixLength))
        $network = [uint32]($address -band $mask)
        [PSCustomObject]@{
            Adapter    = $_.InterfaceAlias
            Management = ($mgmtAliases -contains $_.InterfaceAlias)
            Subnet     = ('{0}.{1}.{2}.{3}/{4}' -f (($network -shr 24) -band 255), (($network -shr 16) -band 255), (($network -shr 8) -band 255), ($network -band 255), $_.PrefixLength)
            Network    = $network
            Mask       = $mask
        }
    } | Sort-Object Adapter, Subnet -Unique)
    $mgmt = @($networks | Where-Object { $_.Management })
    $others = @($networks | Where-Object { -not $_.Management })
    if ($mgmt.Count -eq 0) {
        'MGMT_ADAPTER_UNKNOWN: no adapter with an IPv4 address holds a default route, so the management adapter is unknown'
    } elseif ($others.Count -eq 0) {
        'NOTHING_TO_COMPARE: only the management adapter has an IPv4 address; storage addresses are not assigned yet'
    } else {
        $overlaps = @(foreach ($m in $mgmt) {
            foreach ($o in $others) {
                $common = [uint32]($m.Mask -band $o.Mask)
                if (($m.Network -band $common) -eq ($o.Network -band $common)) {
                    "OVERLAP: management $($m.Adapter) $($m.Subnet) and $($o.Adapter) $($o.Subnet)"
                }
            }
        })
        if ($overlaps.Count -gt 0) { $overlaps } else { 'NO_OVERLAP: the management subnet does not overlap any other adapter subnet' }
    }
    $networks | Format-Table Adapter, Management, Subnet -AutoSize | Out-String
}
```

| First line | Meaning | Next step |
|---|---|---|
| `OVERLAP` | The management subnet overlaps the subnet of the adapter named on that line. There is one line per overlapping pair. | Fix it with Option A (Step 3) or Option B (Step 4). |
| `NO_OVERLAP` | The management subnet doesn't overlap any other adapter's subnet on this machine. | Nothing to fix on this machine. Run the check on every machine of the instance. |
| `NOTHING_TO_COMPARE` | Only the management adapter has an IPv4 address, so there is nothing to compare. This is normal before deployment assigns the storage addresses. | Compare the management subnet with the storage subnets in your deployment configuration (Step 2), then run the deployment validation again. |
| `MGMT_ADAPTER_UNKNOWN` | No adapter holds a default route, so the check can't tell which adapter is the management adapter. The table lists every adapter it found. | Find the adapter that carries the management IP address in the table and compare its subnet with the others by hand. |
| `ADDRESS_READ_ERROR` | The check couldn't read the addresses or routes, so it checked nothing. The line gives the reason. | Run it again once in an elevated PowerShell session on the machine. If it fails again, contact Microsoft Support with the message. |

Example output showing the problem:
```
OVERLAP: management vManagement(ManagementIntent) 10.71.1.0/24 and vSMB(StorageIntent#Ethernet 2) 10.71.1.0/24

Adapter                           Management Subnet
-------                           ---------- ------
vManagement(ManagementIntent)           True 10.71.1.0/24
vSMB(StorageIntent#Ethernet 2)         False 10.71.1.0/24
vSMB(StorageIntent#Ethernet 3)         False 10.71.2.0/24
```

##### Step 2: Review Your Network Design

Check your deployment configuration and network plan:

**Storage Auto-IP (default):**
- Storage subnets are automatically assigned as: 10.71.1.0/24, 10.71.2.0/24, 10.71.3.0/24, etc.
- One subnet per VLAN or per adapter (depending on configuration)

**Static Storage IP:**
- Storage subnets are defined in the `storageNetworks` section of your deployment configuration

##### Step 3: Option A, Change Management IP Subnet (Recommended)

Move the management network to a different subnet.

**Changes:** Removes the current management IP address and default route from the management adapter, adds the new address and default gateway, and sets the DNS servers on that adapter. It doesn't change the storage adapters.

**Plan for:** The machine loses management connectivity from the moment the old address is removed until the new one is set, and every remote session to the old address ends. On a deployed instance, also plan the follow-up changes in the **Important** list below.

**Operator action.** Make this change from the machine's local console or its BMC remote console, not from a Remote Desktop or remote PowerShell session to the management address, because removing the address ends that session.
Do it on every machine where Step 1 found an overlap, in an elevated PowerShell window, with your values in place of each `<...>`; the management adapter is the one marked `True` in the `Management` column of the Step 1 table.
First remove the default route from the management adapter with `Remove-NetRoute -InterfaceAlias '<management adapter name>' -DestinationPrefix '0.0.0.0/0' -Confirm:$false`,
then remove the current address with `Remove-NetIPAddress -InterfaceAlias '<management adapter name>' -IPAddress '<current management IP address>' -Confirm:$false`,
add the new address and default gateway with `New-NetIPAddress -InterfaceAlias '<management adapter name>' -IPAddress '<new management IP address>' -PrefixLength '<prefix length>' -DefaultGateway '<new default gateway>'`,
and set the DNS servers with `Set-DnsClientServerAddress -InterfaceAlias '<management adapter name>' -ServerAddresses '<DNS server 1>', '<DNS server 2>'`.
Done when the check in Step 5 prints `NO_OVERLAP` on each of those machines. Step 5 checks this.

> [!WARNING]
> Removing the management address disconnects the machine from the management network until the new address is in place. If a value is wrong, you need the local or BMC console to correct it.

**Important:** If changing management subnet:
- Update the change on ALL nodes in the cluster
- Update your deployment configuration file
- Update DNS records
- Update any firewall rules or network policies
- Ensure the new subnet is routable in your network infrastructure

##### Step 4: Option B, Change Storage IP Subnets

Alternatively, change the storage network subnets (less common):

**For Auto-IP Storage:**
- Storage subnets are hardcoded to 10.71.x.0/24
- Cannot easily change without modifying deployment configuration
- Usually easier to change management subnet instead

**For Static Storage IP:**
- Update the `storageNetworks` section in your deployment configuration
- Choose different subnets that don't conflict with management

**Operator action.** Edit the `storageNetworks` section in the deployment configuration on the machine or in the Azure portal deployment where you maintain it (the example below shows the shape), then run the deployment validation again. Done when the validator no longer reports this failure and, once the storage addresses are assigned, the check in Step 5 prints `NO_OVERLAP` on every machine. Step 5 checks this.

```json
{
    "storageNetworks": [
        {
            "name": "Storage1_Network",
            "networkAdapterName": "Ethernet 2",
            "vlanId": 711,
            "storageAdapterIPInfo": [
                {
                    "physicalNode": "NODE1",
                    "ipv4Address": "172.16.1.10",      // Changed from 10.71.1.x
                    "subnetMask": "255.255.255.0"
                }
            ]
        }
    ]
}
```

##### Step 5: Verify the Fix

After making changes, run the same check as in Step 1 on every machine you changed, in an elevated PowerShell session. The first line of the output is the result; the table in Step 1 says what each result means:

```powershell
& {
    # Compares the management adapter's IPv4 networks with every other adapter's networks.
    # The management adapter is the one that holds the default route (0.0.0.0/0).
    $readError = $null
    try {
        $addresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.IPAddress -notlike '169.254.*' -and $_.IPAddress -ne '127.0.0.1' })
        $mgmtAliases = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' } |
            ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
    } catch {
        $readError = $_.Exception.Message
    }
    if ($readError) {
        "ADDRESS_READ_ERROR: $readError"
        return
    }
    $networks = @($addresses | ForEach-Object {
        $b = ([IPAddress]$_.IPAddress).GetAddressBytes()
        $address = [uint32]([double]$b[0] * 16777216 + $b[1] * 65536 + $b[2] * 256 + $b[3])
        $mask = [uint32]([math]::Pow(2, 32) - [math]::Pow(2, 32 - $_.PrefixLength))
        $network = [uint32]($address -band $mask)
        [PSCustomObject]@{
            Adapter    = $_.InterfaceAlias
            Management = ($mgmtAliases -contains $_.InterfaceAlias)
            Subnet     = ('{0}.{1}.{2}.{3}/{4}' -f (($network -shr 24) -band 255), (($network -shr 16) -band 255), (($network -shr 8) -band 255), ($network -band 255), $_.PrefixLength)
            Network    = $network
            Mask       = $mask
        }
    } | Sort-Object Adapter, Subnet -Unique)
    $mgmt = @($networks | Where-Object { $_.Management })
    $others = @($networks | Where-Object { -not $_.Management })
    if ($mgmt.Count -eq 0) {
        'MGMT_ADAPTER_UNKNOWN: no adapter with an IPv4 address holds a default route, so the management adapter is unknown'
    } elseif ($others.Count -eq 0) {
        'NOTHING_TO_COMPARE: only the management adapter has an IPv4 address; storage addresses are not assigned yet'
    } else {
        $overlaps = @(foreach ($m in $mgmt) {
            foreach ($o in $others) {
                $common = [uint32]($m.Mask -band $o.Mask)
                if (($m.Network -band $common) -eq ($o.Network -band $common)) {
                    "OVERLAP: management $($m.Adapter) $($m.Subnet) and $($o.Adapter) $($o.Subnet)"
                }
            }
        })
        if ($overlaps.Count -gt 0) { $overlaps } else { 'NO_OVERLAP: the management subnet does not overlap any other adapter subnet' }
    }
    $networks | Format-Table Adapter, Management, Subnet -AutoSize | Out-String
}
```

| First line | Next step |
|---|---|
| `NO_OVERLAP` | The fix worked on this machine. When every machine prints it, run the readiness check or the deployment validation again. |
| `OVERLAP` | The management subnet still overlaps the adapter on that line. Go back to Step 3 or Step 4 for that adapter. |
| `NOTHING_TO_COMPARE` | Storage addresses aren't assigned yet. Run the deployment validation again; it compares the configuration itself. |
| `MGMT_ADAPTER_UNKNOWN` | Compare the management adapter's subnet with the others in the table by hand. |
| `ADDRESS_READ_ERROR` | Run the check again once in an elevated session. If it fails again, contact Microsoft Support with the message. |

---

## Additional Information

### Recommended Network Subnet Design

Best practice is to use separate subnet ranges for different traffic types:

| Traffic Type | Recommended Subnet Range | Example | Notes |
|-------------|------------------------|---------|-------|
| **Management** | 192.168.x.0/24 or 10.0.x.0/24 | 192.168.1.0/24 | Routable corporate network |
| **Storage (Auto-IP)** | 10.71.x.0/24 (fixed) | 10.71.1.0/24, 10.71.2.0/24 | Automatically assigned |
| **Storage (Static)** | 172.16.x.0/24 or 10.72-99.x.0/24 | 172.16.1.0/24, 172.16.2.0/24 | User-defined |
| **VM/Compute** | As per datacenter design | 10.10.0.0/16 | Depends on workload |

### Example: Good Network Design (No Overlap)

```
NODE1:
  vManagement(ManagementIntent)      192.168.1.10/24  ← Management subnet
  vSMB(StorageIntent#Ethernet 2)     10.71.1.10/24    ← Storage subnet 1
  vSMB(StorageIntent#Ethernet 3)     10.71.2.10/24    ← Storage subnet 2

NODE2:
  vManagement(ManagementIntent)      192.168.1.11/24  ← Management subnet
  vSMB(StorageIntent#Ethernet 2)     10.71.1.11/24    ← Storage subnet 1
  vSMB(StorageIntent#Ethernet 3)     10.71.2.11/24    ← Storage subnet 2
```

All subnets are unique - no overlap!

### Example: Bad Network Design (Overlap)

```
NODE1:
  vManagement(ManagementIntent)      10.71.1.10/24    ← Management
  vSMB(StorageIntent#Ethernet 2)     10.71.1.20/24    ← Storage (SAME SUBNET!)
  vSMB(StorageIntent#Ethernet 3)     10.71.2.20/24    ← Storage
```

Management and Storage1 are in the same 10.71.1.0/24 subnet - this will cause problems!

### Storage Auto-IP Subnet Assignment

When using storage auto-IP (EnableStorageAutoIP = true):
- The system automatically assigns storage subnets as 10.71.1.0/24, 10.71.2.0/24, etc.
- Number of subnets = minimum of (number of storage VLANs, number of storage adapters)
- IPs assigned within each subnet based on node position

**Therefore:** When using auto-IP, ensure your management subnet is NOT in the 10.71.x.0/24 range.

### Checking Deployment Configuration
Below example are for reference only. Please double check [latest example](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.azurestackhci/create-cluster-2-node-switched-custom-storageip/azuredeploy.parameters.json) to see if schema is changed.

**For Auto-IP Storage:**
```json
{
    "hostNetwork": {
        "enableStorageAutoIP": true,  // Auto-IP enabled
        "intents": [
            {
                "name": "ManagementIntent",
                "adapter": ["Ethernet", "Ethernet 1"]
            },
            {
                "name": "StorageIntent",
                "adapter": ["Ethernet 2", "Ethernet 3"]
            }
        ],
        "storageNetworks": [
            { "name": "Storage1", "vlanId": 711 },  // Will get 10.71.1.0/24
            { "name": "Storage2", "vlanId": 712 }   // Will get 10.71.2.0/24
        ]
    }
}
```

**For Static Storage:**
```json
{
    "hostNetwork": {
        "enableStorageAutoIP": false,  // Static IP
        "storageNetworks": [
            {
                "name": "Storage1_Network",
                "vlanId": 711,
                "storageAdapterIPInfo": [
                    {
                        "physicalNode": "NODE1",
                        "ipv4Address": "172.16.1.10",  // Explicitly defined
                        "subnetMask": "255.255.255.0"
                    }
                ]
            }
        ]
    }
}
```

### Routing and Network Behavior with Overlap

When subnets overlap, Windows networking behavior can be unpredictable:

1. **Metric-based routing**: Windows uses route metrics to decide which adapter to use
2. **Load balancing**: May attempt to balance traffic across adapters (not desired for storage)
3. **Failover**: May switch adapters if one becomes unavailable
4. **Performance impact**: Storage traffic may go through wrong adapter, reducing performance

### Related Validators

This validator is part of a set of management IP configuration checks:
- **AzureLocal_Network_Test_NodeManagementIPConnection** - Tests connectivity to management IP
- **AzureLocal_Network_Test_Node_ManagementIP_On_Correct_Adapter** - Verifies IP on correct adapter
- **AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet** (this validator) - Verifies no subnet overlap

### Related Documentation
- [Network reference patterns](https://learn.microsoft.com/azure-stack/hci/plan/network-patterns-overview)
- [Custom IPs for storage in Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/plan/cloud-deployment-network-considerations#custom-ips-for-storage)
