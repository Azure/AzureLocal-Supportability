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

## Where this failure appears

How this failure looks in each administrator tool. A `shown` row names the signal and where to find it, a `not-evident` row states the scoped check that found nothing, and an `absent` row is not characterized yet.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the node that ran the check, the validator result (`Invoke-AzStackHciNetworkValidation -PassThru`, or the newest Event ID 17205 for the check) reports `AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet` with `Status` `FAILURE` and `AdditionalData.Detail` "Management IP <IP address> on subnet <subnet> overlaps with storage subnet(s): <subnet>.". Step 1 on the machine shows which adapters overlap. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Event Viewer > Applications and Services Logs > AzStackHciEnvironmentChecker (provider AzStackHciEnvironmentChecker/Telemetry), Event ID 17205, level Warning. Filter on `Name` = `AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet`: Event ID 17205 is written for every check, at level Warning for a failure and Information for a pass. The JSON message carries `AdditionalData.Status` `FAILURE` and the overlap detail. The event is on the node that ran the check; if you are not sure which node that was, check each one. |
| Cluster logs using Get-ClusterLog | not-evident | Not evident in the cluster logs: Get-ClusterLog for the period the failure was present contains no entry for it. Scope checked: `Get-ClusterLog` from every node for the period the failure is present. The check reads the host network configuration and the management adapter's addresses and writes an Environment Checker result; it doesn't change a cluster resource or write a failover clustering event, so the cluster log has nothing to record. |
| Windows Failover Cluster Manager | not-evident | Not evident in Failover Cluster Manager: no role, resource, or node changed state and no cluster event was raised while the failure was present. Scope checked: cluster roles, resources, and nodes, and FailoverClustering Critical, Error, and Warning events, while the failure is present. The check doesn't take a cluster role, resource, network, or node offline; it only writes an Environment Checker result, so Failover Cluster Manager shows nothing for it. |
| Windows Admin Center (standalone host) | shown | In Windows Admin Center, connect to the node that ran the check and open Events: the AzStackHciEnvironmentChecker log shows the Event ID 17205 warning whose message names `AzureLocal_Network_Test_Node_ManagementIP_Not_Overlap_With_Storage_Subnet` with the overlap detail. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | The Environment Checker log of the account that ran the check, `%USERPROFILE%\.AzStackHci\AzStackHciEnvironmentChecker.log` on that node, has a `[Test-NwkValidator_MgmtIpConfigurationForStaticDeployment]` line "Management IP <IP address> on subnet <subnet> overlaps with storage subnet(s): <subnet>.". The system health check writes the same line to `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker_<timestamp>.log` on the node that ran it. |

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

On the affected machine, run the following check in an elevated PowerShell session. It takes the management adapter from the Network ATC management intent: the intent's `vManagement(<intent name>)` adapter, or else the one adapter of the intent that has an IPv4 address. On a machine that has no management intent yet (before deployment), put the management adapter's name between the quotes of `$mgmtAdapterName` at the top of the block. The check then confirms that the default route is on that adapter and on no other, and compares the address range of each of its IPv4 subnets with the subnet of every other adapter, so a larger management subnet that contains a storage subnet (for example a /16 management subnet that contains one of the 10.71.x.0/24 storage subnets) is reported too, as the validator does. Two storage adapters that share a subnet are not reported. The first line of the output is the result:

```powershell
& {
    # Only on a machine without a Network ATC management intent (before deployment): put the management adapter's name between the quotes
    $mgmtAdapterName = ''
    # Compares the management adapter's IPv4 networks with every other adapter's networks
    $readError = $null
    try {
        $addresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.IPAddress -notlike '169.254.*' -and $_.IPAddress -ne '127.0.0.1' })
        # A default route through a link-local next hop (for example, a BMC exposed as a USB network adapter) is left out
        $routes = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' -and $_.NextHop -notlike '169.254.*' })
        $adapterNames = @(Get-NetAdapter -ErrorAction Stop | ForEach-Object { $_.Name })
    } catch {
        $readError = $_.Exception.Message
    }
    if ($readError) {
        "ADDRESS_READ_ERROR: $readError"
        return
    }
    $addressAliases = @($addresses | ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
    # Find the management adapter: from the Network ATC management intent, else from the name at the top of this block
    $intentNote = ''
    $intents = @()
    if (Get-Command -Name Get-NetIntent -ErrorAction SilentlyContinue) {
        try {
            $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsManagementIntentSet })
        } catch {
            $intentNote = " (Get-NetIntent failed: $($_.Exception.Message))"
        }
    }
    $alias = $null
    if ($intents.Count -gt 0) {
        $intentName = [string]$intents[0].IntentName
        $source = "management intent $intentName"
        $vnic = "vManagement($intentName)"
        # NetAdapterNamesAsList can be an array or one comma-joined string; split it into one name per entry
        $intentAdapters = @(@($intents[0].NetAdapterNamesAsList) | ForEach-Object { "$_" -split '\s*,\s*' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        if ($adapterNames -contains $vnic) {
            $alias = $vnic
        } else {
            $withAddress = @($intentAdapters | Where-Object { $addressAliases -contains $_ })
            if ($withAddress.Count -eq 1) { $alias = $withAddress[0] }
        }
        if (-not $alias) {
            "MGMT_ADAPTER_UNKNOWN: management intent $intentName has no adapter $vnic, and not exactly one of its adapters ($($intentAdapters -join ', ')) has an IPv4 address"
            return
        }
    } elseif ($mgmtAdapterName) {
        $source = 'the name at the top of this block'
        if ($adapterNames -notcontains $mgmtAdapterName) {
            "MGMT_ADAPTER_UNKNOWN: there is no adapter named $mgmtAdapterName"
            return
        }
        $alias = $mgmtAdapterName
    } else {
        "MGMT_ADAPTER_NOT_GIVEN: no Network ATC management intent was found$intentNote; put the management adapter's name in `$mgmtAdapterName at the top of this block"
        return
    }
    # Cross-check: the default route belongs on the management adapter and on no other adapter
    $elsewhere = @($routes | ForEach-Object { $_.InterfaceAlias } | Where-Object { $_ -ne $alias } | Sort-Object -Unique)
    if ($elsewhere.Count -gt 0) {
        "MGMT_ADAPTER_MISMATCH: the management adapter is $alias (from $source), but a default route is on $($elsewhere -join ', ')"
        return
    }
    $networks = @($addresses | ForEach-Object {
        $b = ([IPAddress]$_.IPAddress).GetAddressBytes()
        $address = [uint32]([double]$b[0] * 16777216 + $b[1] * 65536 + $b[2] * 256 + $b[3])
        $mask = [uint32]([math]::Pow(2, 32) - [math]::Pow(2, 32 - $_.PrefixLength))
        $network = [uint32]($address -band $mask)
        [PSCustomObject]@{
            Adapter    = $_.InterfaceAlias
            Management = ($_.InterfaceAlias -eq $alias)
            Subnet     = ('{0}.{1}.{2}.{3}/{4}' -f (($network -shr 24) -band 255), (($network -shr 16) -band 255), (($network -shr 8) -band 255), ($network -band 255), $_.PrefixLength)
            Network    = $network
            Mask       = $mask
        }
    } | Sort-Object Adapter, Subnet -Unique)
    $mgmt = @($networks | Where-Object { $_.Management })
    $others = @($networks | Where-Object { -not $_.Management })
    if ($mgmt.Count -eq 0) {
        "MGMT_ADAPTER_UNKNOWN: the management adapter $alias (from $source) has no IPv4 address"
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
| `OVERLAP` | The management subnet overlaps the subnet of the adapter named on that line. There is one line per overlapping pair. | Run the check at the end of Step 2, then fix it with Option A (Step 3) or Option B (Step 4) if it allows. |
| `NO_OVERLAP` | The management subnet doesn't overlap any other adapter's subnet on this machine. The check compares only adapters that have an address, and the validator compares the storage subnets in the deployment configuration. | Decide with the check at the end of Step 2 (run it now if you haven't yet), not with the table. If it prints `MGMT_CHANGE_DEPLOYED_INSTANCE`, with the storage adapters in the table, there is nothing to fix on this machine; run the check on every machine of the instance. If it prints `MGMT_CHANGE_NOT_DEPLOYED`, compare the management subnet with the storage subnets in your deployment configuration (Step 2) whatever the table shows: before deployment a storage adapter's address isn't the one deployment assigns, and the validator compares only the configured storage subnets. |
| `NOTHING_TO_COMPARE` | Only the management adapter has an IPv4 address, so there is nothing to compare. This is normal before deployment assigns the storage addresses. | Compare the management subnet with the storage subnets in your deployment configuration (Step 2), then run the deployment validation again. |
| `MGMT_ADAPTER_MISMATCH` | A default route that doesn't go through a link-local (169.254.x.x) next hop is on an adapter other than the management adapter (the line names both), so the check compares nothing. A storage adapter shouldn't have a default route. | If the check at the end of Step 2 prints `MGMT_CHANGE_DEPLOYED_INSTANCE`, don't remove any route; contact Microsoft Support with the line. If it prints `MGMT_CHANGE_NOT_DEPLOYED` and the adapter named on the line is a storage adapter, follow [Storage adapter has default route configured](Troubleshoot-Network-Test-StorageAdapterReadiness.md) for it. If it's another adapter, first check that the management adapter has its own default route: `Get-NetRoute -InterfaceAlias '<management adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4`. If that returns nothing, the other adapter holds the machine's only default route: don't remove it, because that can end your remote session; contact Microsoft Support with the line. If it returns a route, note the other adapter's default route (`Get-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4 \| Format-List InterfaceAlias, NextHop, RouteMetric`), then, preferably from the machine's console, remove it: `Get-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4 \| Remove-NetRoute -Confirm:$false`. **Changes:** this removes only that adapter's IPv4 default route; the management adapter's default route stays. To put it back, run `New-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -NextHop <NextHop you noted> -RouteMetric <RouteMetric you noted>`. Then run this check again once. If this line repeats, don't remove any other route; contact Microsoft Support with the line. |
| `MGMT_ADAPTER_NOT_GIVEN` | The machine has no Network ATC management intent, so the check doesn't know which adapter is the management adapter. | Put the management adapter's name between the quotes of `$mgmtAdapterName` at the top of the block, then run it again. `Get-NetAdapter` lists the adapter names. |
| `MGMT_ADAPTER_UNKNOWN` | The management intent or the name you gave doesn't lead to one adapter with an IPv4 address; the line says why. | Check the intent (`Get-NetIntent`) or the name you gave, then run the check again once. If it still prints this, contact Microsoft Support with the line. |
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

Both fixes below are for a machine that isn't part of a deployed instance yet. On a deployed instance, the cluster IP address and the infrastructure IP range have to stay on the same subnet as the machines' management addresses and can't be changed after deployment, the DNS servers can't be changed after deployment, and the validator expects each machine's management address to stay the one it was deployed with ([Network considerations for cloud deployments of Azure Local](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations)). Custom storage addresses are also set only at deployment. So before you choose a fix, run this read-only check on the machine:

```powershell
& {
    # Read-only: tells a machine that already belongs to a deployed instance apart from one that isn't deployed yet
    try {
        $clusterService = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='ClusSvc'" -ErrorAction Stop)
        $member = $false
        if ($clusterService.Count -gt 0 -and $clusterService[0].State -eq 'Running') {
            $member = @(Get-ClusterNode -ErrorAction Stop | Where-Object { $_.Name -eq $env:COMPUTERNAME }).Count -gt 0
        }
        # Only a missing file counts as no cluster database; any other read error goes to the catch below
        $clusterDatabase = $true
        try { $null = Get-Item -LiteralPath (Join-Path $env:SystemRoot 'Cluster\CLUSDB') -Force -ErrorAction Stop }
        catch [System.Management.Automation.ItemNotFoundException] { $clusterDatabase = $false }
    } catch {
        "MGMT_CHANGE_STATE_UNKNOWN: $($_.Exception.Message)"
        return
    }
    if ($member) {
        "MGMT_CHANGE_DEPLOYED_INSTANCE: $env:COMPUTERNAME is a member of a running cluster"
    } elseif ($clusterDatabase) {
        "MGMT_CHANGE_DEPLOYED_INSTANCE: a cluster has been configured on $env:COMPUTERNAME (its cluster database exists), although the cluster service isn't running"
    } else {
        "MGMT_CHANGE_NOT_DEPLOYED: $env:COMPUTERNAME isn't part of a cluster yet"
    }
}
```

| First line | Next step |
|---|---|
| `MGMT_CHANGE_NOT_DEPLOYED` | The machine isn't part of a deployed instance. Continue with Option A (Step 3) or Option B (Step 4). |
| `MGMT_CHANGE_DEPLOYED_INSTANCE` | The machine belongs to a deployed instance (for example, the failure came from a pre-update health check). Don't use Option A or Option B, and don't change the management or storage addresses by hand. Contact Microsoft Support with this result and the validator's `Detail` text. |
| `MGMT_CHANGE_STATE_UNKNOWN` | The cluster state couldn't be read, so nothing was decided. Run the check again once in an elevated session. If it prints this again, contact Microsoft Support with the line before you change anything. |

##### Step 3: Option A, Change Management IP Subnet (Recommended)

Use this option only when the check at the end of Step 2 printed `MGMT_CHANGE_NOT_DEPLOYED`. It moves the management network to a different subnet.

Before you change anything, save the management adapter's current settings so you can put them back. The block first repeats the Step 2 check and saves nothing on a machine that belongs to a deployed instance. It finds the management adapter the same way as Step 1 (set `$mgmtAdapterName` at its top too if the machine has no management intent), and the checks and the rollback below use the adapter it saved. It saves only this machine's own static address(es) on the adapter: it skips any address that a cluster `IP Address` resource owns (it asks the cluster when the cluster service is running) and any address marked `SkipAsSource`, so cluster and service addresses that move between machines are never saved or put back. Run this block on the machine, in an elevated PowerShell session, as the same user who will run the rollback.

**Changes:** Writes one file, `MgmtIpOriginalSettings.json`, to your local application data folder. It changes no network setting.

```powershell
& {
    # Only on a machine without a Network ATC management intent (before deployment): put the management adapter's name between the quotes
    $mgmtAdapterName = ''
    # Saves this machine's own static management address(es), default routes and DNS servers before Option A
    $savePath = Join-Path $env:LOCALAPPDATA 'MgmtIpOriginalSettings.json'
    try {
        # Option A is only for a machine that isn't part of a deployed instance yet
        $clusterService = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='ClusSvc'" -ErrorAction Stop)
        $member = $false
        if ($clusterService.Count -gt 0 -and $clusterService[0].State -eq 'Running') {
            $member = @(Get-ClusterNode -ErrorAction Stop | Where-Object { $_.Name -eq $env:COMPUTERNAME }).Count -gt 0
        }
        # Only a missing file counts as no cluster database; any other read error goes to the catch below
        $clusterDatabase = $true
        try { $null = Get-Item -LiteralPath (Join-Path $env:SystemRoot 'Cluster\CLUSDB') -Force -ErrorAction Stop }
        catch [System.Management.Automation.ItemNotFoundException] { $clusterDatabase = $false }
        if ($member -or $clusterDatabase) {
            "MGMT_CHANGE_DEPLOYED_INSTANCE: $env:COMPUTERNAME belongs to a deployed instance, so nothing was saved"
            return
        }
        # A default route through a link-local next hop (for example, a BMC exposed as a USB network adapter) is left out
        $routes = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' -and $_.NextHop -notlike '169.254.*' })
        $allAddresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop)
        $addressAliases = @($allAddresses | Where-Object { $_.IPAddress -notlike '169.254.*' } | ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
        $adapterNames = @(Get-NetAdapter -ErrorAction Stop | ForEach-Object { $_.Name })
        # Find the management adapter: from the Network ATC management intent, else from the name at the top of this block
        $intentNote = ''
        $intents = @()
        if (Get-Command -Name Get-NetIntent -ErrorAction SilentlyContinue) {
            try {
                $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsManagementIntentSet })
            } catch {
                $intentNote = " (Get-NetIntent failed: $($_.Exception.Message))"
            }
        }
        $alias = $null
        if ($intents.Count -gt 0) {
            $intentName = [string]$intents[0].IntentName
            $source = "management intent $intentName"
            $vnic = "vManagement($intentName)"
            # NetAdapterNamesAsList can be an array or one comma-joined string; split it into one name per entry
            $intentAdapters = @(@($intents[0].NetAdapterNamesAsList) | ForEach-Object { "$_" -split '\s*,\s*' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
            if ($adapterNames -contains $vnic) {
                $alias = $vnic
            } else {
                $withAddress = @($intentAdapters | Where-Object { $addressAliases -contains $_ })
                if ($withAddress.Count -eq 1) { $alias = $withAddress[0] }
            }
            if (-not $alias) {
                "MGMT_ADAPTER_UNKNOWN: management intent $intentName has no adapter $vnic, and not exactly one of its adapters ($($intentAdapters -join ', ')) has an IPv4 address"
                return
            }
        } elseif ($mgmtAdapterName) {
            $source = 'the name at the top of this block'
            if ($adapterNames -notcontains $mgmtAdapterName) {
                "MGMT_ADAPTER_UNKNOWN: there is no adapter named $mgmtAdapterName"
                return
            }
            $alias = $mgmtAdapterName
        } else {
            "MGMT_ADAPTER_NOT_GIVEN: no Network ATC management intent was found$intentNote; put the management adapter's name in `$mgmtAdapterName at the top of this block"
            return
        }
        # Cross-check: the default route belongs on the management adapter and on no other adapter
        $elsewhere = @($routes | ForEach-Object { $_.InterfaceAlias } | Where-Object { $_ -ne $alias } | Sort-Object -Unique)
        if ($elsewhere.Count -gt 0) {
            "MGMT_ADAPTER_MISMATCH: the management adapter is $alias (from $source), but a default route is on $($elsewhere -join ', ')"
            return
        }
        # Addresses owned by cluster IP Address resources belong to the cluster, not to this machine
        $clusterIPs = @()
        $clusterService = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='ClusSvc'" -ErrorAction Stop)
        if ($clusterService.Count -gt 0 -and $clusterService[0].State -eq 'Running') {
            $clusterIPs = @(Get-ClusterResource -ErrorAction Stop | Where-Object { "$($_.ResourceType)" -eq 'IP Address' } |
                Get-ClusterParameter -Name Address -ErrorAction Stop | ForEach-Object { [string]$_.Value })
        }
        # Only static addresses that this machine uses as a source address and that no cluster resource owns
        $addresses = @($allAddresses |
            Where-Object { $_.InterfaceAlias -eq $alias -and "$($_.PrefixOrigin)" -eq 'Manual' -and -not $_.SkipAsSource -and $clusterIPs -notcontains $_.IPAddress } |
            ForEach-Object { [PSCustomObject]@{ IPAddress = $_.IPAddress; PrefixLength = [int]$_.PrefixLength } })
        if ($addresses.Count -eq 0) {
            "NODE_ADDRESS_NOT_FOUND: $alias has no static address that belongs to this machine rather than to a cluster resource"
            return
        }
        $gateways = @($routes | Where-Object { $_.InterfaceAlias -eq $alias } |
            ForEach-Object { [PSCustomObject]@{ NextHop = $_.NextHop; RouteMetric = [int]$_.RouteMetric } })
        $dns = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias } | ForEach-Object { $_.ServerAddresses })
        $settings = [PSCustomObject]@{
            Adapter       = $alias
            Addresses     = $addresses
            DefaultRoutes = $gateways
            DnsServers    = @($dns)
        }
        $settings | ConvertTo-Json -Depth 4 | Set-Content -LiteralPath $savePath -ErrorAction Stop
    } catch {
        "SETTINGS_SAVE_FAILED: $($_.Exception.Message)"
        return
    }
    "SETTINGS_SAVED: $savePath (management adapter $alias, from $source)"
    $settings | Format-List Adapter,
        @{ n = 'Addresses'; e = { ($_.Addresses | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" }) -join ', ' } },
        @{ n = 'DefaultGateways'; e = { ($_.DefaultRoutes | ForEach-Object { $_.NextHop }) -join ', ' } },
        @{ n = 'DnsServers'; e = { $_.DnsServers -join ', ' } } | Out-String
}
```

| First line | Next step |
|---|---|
| `MGMT_CHANGE_DEPLOYED_INSTANCE` | The machine belongs to a deployed instance, so nothing was saved. Don't make this change; see the `MGMT_CHANGE_DEPLOYED_INSTANCE` row of the Step 2 table. |
| `SETTINGS_SAVED` | The machine's own addresses on the adapter, its default gateways and DNS servers are listed below the line. Check that the listed address is the one you're changing, then continue with the change. |
| `NODE_ADDRESS_NOT_FOUND` | The adapter has no static address of its own (for example, it gets its address from DHCP). This procedure changes a static address only; don't continue with it. |
| `MGMT_ADAPTER_MISMATCH`, `MGMT_ADAPTER_NOT_GIVEN` or `MGMT_ADAPTER_UNKNOWN` | The management adapter isn't confirmed, so nothing was saved. Don't change anything yet; do what the row for that result in the Step 1 table says, then run this block again. |
| `SETTINGS_SAVE_FAILED` | Nothing was saved, for example because the cluster service is running but its resources couldn't be read. Fix the reason on that line (for example, open an elevated session) and run the block again once. Don't make the change without saved settings. |

**Changes:** Removes the current management IP address and default route from the management adapter, adds the new address and default gateway, and sets the DNS servers on that adapter. It doesn't change the storage adapters.

**Plan for:** The machine loses management connectivity from the moment the old address is removed until the new one is set, and every remote session to the old address ends.

**Operator action.** Only after the block above printed `SETTINGS_SAVED`, make this change from the machine's local console or its BMC remote console, not from a Remote Desktop or remote PowerShell session to the management address, because removing the address ends that session.
Change one machine at a time, in an elevated PowerShell window, with your values in place of each `<...>`; the management adapter is the one the save block printed.
First remove the default route from the management adapter with `Remove-NetRoute -InterfaceAlias '<management adapter name>' -DestinationPrefix '0.0.0.0/0' -Confirm:$false`,
then remove the current address with `Remove-NetIPAddress -InterfaceAlias '<management adapter name>' -IPAddress '<current management IP address>' -Confirm:$false`,
add the new address and default gateway with `New-NetIPAddress -InterfaceAlias '<management adapter name>' -IPAddress '<new management IP address>' -PrefixLength '<prefix length>' -DefaultGateway '<new default gateway>'`,
and set the DNS servers with `Set-DnsClientServerAddress -InterfaceAlias '<management adapter name>' -ServerAddresses '<DNS server 1>', '<DNS server 2>'`.
Done when the check below prints `MGMT_CONNECTIVITY_OK`, the DNS check after it prints `MGMT_DNS_OK` (or `MGMT_DNS_NOT_CHECKED` on a machine that isn't domain joined yet, with the manual check from its row), and the DNS check's result table confirms remote access. Only then move on to the next machine. When every machine is done, run Step 5: it prints `NO_OVERLAP` once storage addresses are assigned, and before deployment it prints `NOTHING_TO_COMPARE`, in which case the deployment validation confirms the fix.

```powershell
& {
    # Checks the management adapter after the change: one default route, DNS servers set, and a gateway that answers
    $savePath = Join-Path $env:LOCALAPPDATA 'MgmtIpOriginalSettings.json'
    try {
        # The management adapter is the one the save block confirmed
        $alias = [string](Get-Content -LiteralPath $savePath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop).Adapter
        # A default route through a link-local next hop (for example, a BMC exposed as a USB network adapter) is left out
        $routes = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' -and $_.NextHop -notlike '169.254.*' })
        $dnsEntries = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop)
    } catch {
        "MGMT_CHECK_READ_ERROR: $($_.Exception.Message)"
        return
    }
    $aliases = @($routes | ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
    if ($aliases.Count -ne 1 -or $aliases[0] -ne $alias) {
        "MGMT_CONNECTIVITY_FAILED: the default route should be only on $alias, but it is on: $($aliases -join ', ')"
        return
    }
    $gateways = @($routes | ForEach-Object { $_.NextHop } | Sort-Object -Unique)
    $servers = @($dnsEntries | Where-Object { $_.InterfaceAlias -eq $alias } | ForEach-Object { $_.ServerAddresses })
    if ($servers.Count -eq 0) {
        "MGMT_CONNECTIVITY_FAILED: $alias has no DNS servers"
        return
    }
    $answering = @($gateways | Where-Object { Test-Connection -ComputerName $_ -Count 2 -Quiet })
    if ($answering.Count -eq 0) {
        "MGMT_GATEWAY_NO_REPLY: gateway $($gateways -join ', ') did not answer ping"
    } else {
        "MGMT_CONNECTIVITY_OK: $alias, gateway $($gateways -join ', ') answered, DNS servers $($servers -join ', ')"
    }
}
```

| First line | Next step |
|---|---|
| `MGMT_CONNECTIVITY_OK` | The new address has one default route, DNS servers are set, and the gateway answers. Run the DNS check below. |
| `MGMT_GATEWAY_NO_REPLY` | The gateway didn't answer ping. Deployment validation pings the management gateway, so the gateway has to answer ping (ICMP) from the management subnet. Check the gateway and prefix you entered, or have the network team allow ICMP from the management subnet on the gateway, then run this check again; otherwise roll back. |
| `MGMT_CONNECTIVITY_FAILED` | The default route isn't only on the management adapter, or the adapter has no DNS servers. Check the values you entered, or roll back. |
| `MGMT_CHECK_READ_ERROR` | The settings, or the file the save block wrote, couldn't be read, so nothing was checked. Run the check again once in an elevated session. If it fails again, roll back. |

Then ask each of the management adapter's DNS servers directly for the machine's domain. This doesn't use the DNS cache, the hosts file, or another adapter's DNS servers, so a server that can't answer is reported even when the machine could still resolve the name some other way:

```powershell
& {
    # Asks each DNS server of the management adapter directly for the machine's domain, bypassing the cache and the hosts file
    $savePath = Join-Path $env:LOCALAPPDATA 'MgmtIpOriginalSettings.json'
    try {
        # The management adapter is the one the save block confirmed
        $alias = [string](Get-Content -LiteralPath $savePath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop).Adapter
        $dnsEntries = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop)
        $computer = Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop
    } catch {
        "MGMT_DNS_CHECK_READ_ERROR: $($_.Exception.Message)"
        return
    }
    $servers = @($dnsEntries | Where-Object { $_.InterfaceAlias -eq $alias } | ForEach-Object { $_.ServerAddresses })
    if ($servers.Count -eq 0) {
        "MGMT_DNS_FAILED: $alias has no DNS servers"
        return
    }
    if (-not $computer.PartOfDomain) {
        "MGMT_DNS_NOT_CHECKED: this machine isn't domain joined, so there is no domain name to ask DNS servers $($servers -join ', ') for"
        return
    }
    $failed = @(foreach ($server in $servers) {
        try {
            $answer = @(Resolve-DnsName -Name $computer.Domain -Server $server -DnsOnly -NoHostsFile -QuickTimeout -ErrorAction Stop |
                Where-Object { $_.IPAddress })
            if ($answer.Count -eq 0) { "$server returned no address" }
        } catch {
            "$server failed: $($_.Exception.Message)"
        }
    })
    if ($failed.Count -gt 0) {
        "MGMT_DNS_FAILED: $($computer.Domain) didn't resolve on $($failed.Count) of $($servers.Count) DNS server(s): $($failed -join '; ')"
    } else {
        "MGMT_DNS_OK: every DNS server ($($servers -join ', ')) resolved $($computer.Domain)"
    }
}
```

| First line | Next step |
|---|---|
| `MGMT_DNS_OK` | Every DNS server answered for the domain. Open a remote session to the new address from your management machine; if that works, move on to the next machine. If it doesn't, roll back as described below. |
| `MGMT_DNS_FAILED` | At least one DNS server didn't answer for the domain; the line names each one. Check the DNS servers you entered and that they're reachable from the new subnet, or roll back. Don't change the next machine until every server answers. |
| `MGMT_DNS_NOT_CHECKED` | The machine isn't domain joined, so there is no domain name to ask for. Check by hand that each listed DNS server answers for a name your network uses, then confirm the remote session as for `MGMT_DNS_OK`. |
| `MGMT_DNS_CHECK_READ_ERROR` | The settings couldn't be read, so nothing was checked. Run the check again once in an elevated session. If it fails again, roll back. |

> [!WARNING]
> Removing the management address disconnects the machine from the management network until the new address is in place. If a value is wrong, you need the local or BMC console to correct it or to roll back.

###### Roll back Option A

Use this when the new settings don't work. Like the change, run it from the machine's local console or its BMC remote console, as the user who saved the settings, in an elevated PowerShell session.

**Changes:** On the management adapter, removes this machine's own static addresses and the default routes that were added after the settings were saved, adds back the saved addresses and default routes, puts back the saved prefix length of an address that was kept with a different one and the saved metric of a default route that was kept with a different one, and sets the saved DNS servers. It doesn't touch addresses owned by cluster `IP Address` resources or marked `SkipAsSource`, so cluster and service addresses that came online on this machine stay where they are, and it doesn't change other adapters. Running it again changes nothing more.

```powershell
& {
    # Puts back this machine's own management address(es), default routes and DNS servers saved before Option A
    $savePath = Join-Path $env:LOCALAPPDATA 'MgmtIpOriginalSettings.json'
    if (-not (Test-Path -LiteralPath $savePath)) {
        "SAVED_SETTINGS_MISSING: $savePath doesn't exist for this user"
        return
    }
    try {
        $saved = Get-Content -LiteralPath $savePath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
        $alias = [string]$saved.Adapter
        $savedIPs = @($saved.Addresses | Where-Object { $_ } | ForEach-Object { $_.IPAddress })
        $savedHops = @($saved.DefaultRoutes | Where-Object { $_ } | ForEach-Object { $_.NextHop })
        # Addresses owned by cluster IP Address resources belong to the cluster, not to this machine
        $clusterIPs = @()
        $clusterService = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='ClusSvc'" -ErrorAction Stop)
        if ($clusterService.Count -gt 0 -and $clusterService[0].State -eq 'Running') {
            $clusterIPs = @(Get-ClusterResource -ErrorAction Stop | Where-Object { "$($_.ResourceType)" -eq 'IP Address' } |
                Get-ClusterParameter -Name Address -ErrorAction Stop | ForEach-Object { [string]$_.Value })
        }
        # Remove the default routes, and this machine's own static addresses, that were added after the settings were saved.
        # Addresses owned by cluster resources, or not used as a source address, are left alone.
        Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias -and $_.DestinationPrefix -eq '0.0.0.0/0' -and $savedHops -notcontains $_.NextHop } |
            Remove-NetRoute -Confirm:$false -ErrorAction Stop
        Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias -and "$($_.PrefixOrigin)" -eq 'Manual' -and -not $_.SkipAsSource -and $clusterIPs -notcontains $_.IPAddress -and $savedIPs -notcontains $_.IPAddress } |
            Remove-NetIPAddress -Confirm:$false -ErrorAction Stop
        # Add back the saved addresses and default routes that are missing, and put back a changed prefix length
        $currentIPs = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias })
        foreach ($a in @($saved.Addresses | Where-Object { $_ })) {
            $current = @($currentIPs | Where-Object { $_.IPAddress -eq $a.IPAddress })
            if ($current.Count -eq 0) {
                New-NetIPAddress -InterfaceAlias $alias -IPAddress $a.IPAddress -PrefixLength $a.PrefixLength -ErrorAction Stop | Out-Null
            } elseif ([int]$current[0].PrefixLength -ne [int]$a.PrefixLength) {
                Set-NetIPAddress -InterfaceAlias $alias -IPAddress $a.IPAddress -PrefixLength $a.PrefixLength -ErrorAction Stop
            }
        }
        $currentRoutes = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias -and $_.DestinationPrefix -eq '0.0.0.0/0' })
        foreach ($r in @($saved.DefaultRoutes | Where-Object { $_ })) {
            $current = @($currentRoutes | Where-Object { $_.NextHop -eq $r.NextHop })
            if ($current.Count -eq 0) {
                New-NetRoute -InterfaceAlias $alias -DestinationPrefix '0.0.0.0/0' -NextHop $r.NextHop -RouteMetric $r.RouteMetric -ErrorAction Stop | Out-Null
            } elseif ([int]$current[0].RouteMetric -ne [int]$r.RouteMetric) {
                Set-NetRoute -InterfaceAlias $alias -DestinationPrefix '0.0.0.0/0' -NextHop $r.NextHop -RouteMetric $r.RouteMetric -ErrorAction Stop
            }
        }
        $servers = @($saved.DnsServers | Where-Object { $_ })
        if ($servers.Count -gt 0) {
            Set-DnsClientServerAddress -InterfaceAlias $alias -ServerAddresses $servers -ErrorAction Stop
        } else {
            Set-DnsClientServerAddress -InterfaceAlias $alias -ResetServerAddresses -ErrorAction Stop
        }
    } catch {
        "ROLLBACK_FAILED: $($_.Exception.Message)"
        return
    }
    "ROLLBACK_APPLIED: $alias"
}
```

If it prints `SAVED_SETTINGS_MISSING`, there is nothing to restore from for this user: restore the values from your network plan by hand. If it prints `ROLLBACK_FAILED`, fix the reason on that line and run it again once. Then check the result:

```powershell
& {
    # Compares this machine's own management address(es), default routes and DNS servers with the ones saved before Option A
    $savePath = Join-Path $env:LOCALAPPDATA 'MgmtIpOriginalSettings.json'
    if (-not (Test-Path -LiteralPath $savePath)) {
        "SAVED_SETTINGS_MISSING: $savePath doesn't exist for this user"
        return
    }
    try {
        $saved = Get-Content -LiteralPath $savePath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
        $alias = [string]$saved.Adapter
        # Addresses owned by cluster IP Address resources belong to the cluster, not to this machine
        $clusterIPs = @()
        $clusterService = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='ClusSvc'" -ErrorAction Stop)
        if ($clusterService.Count -gt 0 -and $clusterService[0].State -eq 'Running') {
            $clusterIPs = @(Get-ClusterResource -ErrorAction Stop | Where-Object { "$($_.ResourceType)" -eq 'IP Address' } |
                Get-ClusterParameter -Name Address -ErrorAction Stop | ForEach-Object { [string]$_.Value })
        }
        $nodeAddresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias -and "$($_.PrefixOrigin)" -eq 'Manual' -and -not $_.SkipAsSource -and $clusterIPs -notcontains $_.IPAddress })
        $ips = @($nodeAddresses | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" })
        $hops = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias -and $_.DestinationPrefix -eq '0.0.0.0/0' } | ForEach-Object { "$($_.NextHop) metric $([int]$_.RouteMetric)" })
        $dns = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceAlias -eq $alias } | ForEach-Object { $_.ServerAddresses })
    } catch {
        "SETTINGS_READ_ERROR: $($_.Exception.Message)"
        return
    }
    $missing = @(@($saved.Addresses | Where-Object { $_ } | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" }) | Where-Object { $ips -notcontains $_ })
    $missing += @(@($saved.DefaultRoutes | Where-Object { $_ } | ForEach-Object { "$($_.NextHop) metric $([int]$_.RouteMetric)" }) | Where-Object { $hops -notcontains $_ } | ForEach-Object { "gateway $_" })
    $savedDns = @($saved.DnsServers | Where-Object { $_ }) -join ','
    if ($savedDns -ne (@($dns) -join ',')) { $missing += "DNS servers $savedDns (now $(@($dns) -join ','))" }
    $savedIPs = @($saved.Addresses | Where-Object { $_ } | ForEach-Object { $_.IPAddress })
    $extra = @($nodeAddresses | Where-Object { $savedIPs -notcontains $_.IPAddress } | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" })
    if ($missing.Count -eq 0 -and $extra.Count -eq 0) {
        "SETTINGS_RESTORED: $alias matches the saved settings"
    } else {
        $detail = @()
        if ($missing.Count -gt 0) { $detail += "missing $($missing -join '; ')" }
        if ($extra.Count -gt 0) { $detail += "still has the address(es) $($extra -join ', ') that were added after the settings were saved" }
        "SETTINGS_DIFFER: $alias $($detail -join '; ')"
    }
}
```

| First line | Next step |
|---|---|
| `SETTINGS_RESTORED` | The management adapter has its saved addresses and prefix lengths, default gateways and route metrics, and DNS servers again. Confirm that a remote session to the original address works. |
| `SETTINGS_DIFFER` | A saved value is still missing or different (an address with another prefix length, a gateway with another route metric), or an address of this machine that was added after the settings were saved is still there; the line names it. Run the rollback block again once. If it still differs, set the value by hand from the saved list. |
| `SAVED_SETTINGS_MISSING` | No saved settings for this user. Restore the values from your network plan by hand. |
| `SETTINGS_READ_ERROR` | The settings couldn't be read. Run the check again once in an elevated session. |

**Important:** If changing management subnet:
- Update the change on ALL nodes in the cluster
- Update your deployment configuration file
- Update DNS records
- Update any firewall rules or network policies
- Ensure the new subnet is routable in your network infrastructure

##### Step 4: Option B, Change Storage IP Subnets

Use this option only when the check at the end of Step 2 printed `MGMT_CHANGE_NOT_DEPLOYED`. Alternatively, change the storage network subnets (less common):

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
    # Only on a machine without a Network ATC management intent (before deployment): put the management adapter's name between the quotes
    $mgmtAdapterName = ''
    # Compares the management adapter's IPv4 networks with every other adapter's networks
    $readError = $null
    try {
        $addresses = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.IPAddress -notlike '169.254.*' -and $_.IPAddress -ne '127.0.0.1' })
        # A default route through a link-local next hop (for example, a BMC exposed as a USB network adapter) is left out
        $routes = @(Get-NetRoute -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.DestinationPrefix -eq '0.0.0.0/0' -and $_.NextHop -notlike '169.254.*' })
        $adapterNames = @(Get-NetAdapter -ErrorAction Stop | ForEach-Object { $_.Name })
    } catch {
        $readError = $_.Exception.Message
    }
    if ($readError) {
        "ADDRESS_READ_ERROR: $readError"
        return
    }
    $addressAliases = @($addresses | ForEach-Object { $_.InterfaceAlias } | Sort-Object -Unique)
    # Find the management adapter: from the Network ATC management intent, else from the name at the top of this block
    $intentNote = ''
    $intents = @()
    if (Get-Command -Name Get-NetIntent -ErrorAction SilentlyContinue) {
        try {
            $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsManagementIntentSet })
        } catch {
            $intentNote = " (Get-NetIntent failed: $($_.Exception.Message))"
        }
    }
    $alias = $null
    if ($intents.Count -gt 0) {
        $intentName = [string]$intents[0].IntentName
        $source = "management intent $intentName"
        $vnic = "vManagement($intentName)"
        # NetAdapterNamesAsList can be an array or one comma-joined string; split it into one name per entry
        $intentAdapters = @(@($intents[0].NetAdapterNamesAsList) | ForEach-Object { "$_" -split '\s*,\s*' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        if ($adapterNames -contains $vnic) {
            $alias = $vnic
        } else {
            $withAddress = @($intentAdapters | Where-Object { $addressAliases -contains $_ })
            if ($withAddress.Count -eq 1) { $alias = $withAddress[0] }
        }
        if (-not $alias) {
            "MGMT_ADAPTER_UNKNOWN: management intent $intentName has no adapter $vnic, and not exactly one of its adapters ($($intentAdapters -join ', ')) has an IPv4 address"
            return
        }
    } elseif ($mgmtAdapterName) {
        $source = 'the name at the top of this block'
        if ($adapterNames -notcontains $mgmtAdapterName) {
            "MGMT_ADAPTER_UNKNOWN: there is no adapter named $mgmtAdapterName"
            return
        }
        $alias = $mgmtAdapterName
    } else {
        "MGMT_ADAPTER_NOT_GIVEN: no Network ATC management intent was found$intentNote; put the management adapter's name in `$mgmtAdapterName at the top of this block"
        return
    }
    # Cross-check: the default route belongs on the management adapter and on no other adapter
    $elsewhere = @($routes | ForEach-Object { $_.InterfaceAlias } | Where-Object { $_ -ne $alias } | Sort-Object -Unique)
    if ($elsewhere.Count -gt 0) {
        "MGMT_ADAPTER_MISMATCH: the management adapter is $alias (from $source), but a default route is on $($elsewhere -join ', ')"
        return
    }
    $networks = @($addresses | ForEach-Object {
        $b = ([IPAddress]$_.IPAddress).GetAddressBytes()
        $address = [uint32]([double]$b[0] * 16777216 + $b[1] * 65536 + $b[2] * 256 + $b[3])
        $mask = [uint32]([math]::Pow(2, 32) - [math]::Pow(2, 32 - $_.PrefixLength))
        $network = [uint32]($address -band $mask)
        [PSCustomObject]@{
            Adapter    = $_.InterfaceAlias
            Management = ($_.InterfaceAlias -eq $alias)
            Subnet     = ('{0}.{1}.{2}.{3}/{4}' -f (($network -shr 24) -band 255), (($network -shr 16) -band 255), (($network -shr 8) -band 255), ($network -band 255), $_.PrefixLength)
            Network    = $network
            Mask       = $mask
        }
    } | Sort-Object Adapter, Subnet -Unique)
    $mgmt = @($networks | Where-Object { $_.Management })
    $others = @($networks | Where-Object { -not $_.Management })
    if ($mgmt.Count -eq 0) {
        "MGMT_ADAPTER_UNKNOWN: the management adapter $alias (from $source) has no IPv4 address"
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
| `NO_OVERLAP` | Decide with the check at the end of Step 2, not with the table. If it prints `MGMT_CHANGE_DEPLOYED_INSTANCE`, with the storage adapters in the table, the fix worked on this machine. If it prints `MGMT_CHANGE_NOT_DEPLOYED`, compare the management subnet with the storage subnets in your deployment configuration (Step 2) whatever the table shows, before you conclude the fix worked. When every machine is done, run the readiness check or the deployment validation again. |
| `OVERLAP` | The management subnet still overlaps the adapter on that line. Go back to Step 3 or Step 4 for that adapter. |
| `NOTHING_TO_COMPARE` | Storage addresses aren't assigned yet. Run the deployment validation again; it compares the configuration itself. |
| `MGMT_ADAPTER_MISMATCH` | A default route is on an adapter other than the management adapter. If the check at the end of Step 2 prints `MGMT_CHANGE_DEPLOYED_INSTANCE`, don't remove any route; contact Microsoft Support with the line. If it prints `MGMT_CHANGE_NOT_DEPLOYED` and the adapter named on the line is a storage adapter, follow [Storage adapter has default route configured](Troubleshoot-Network-Test-StorageAdapterReadiness.md) for it. If it's another adapter, first check that the management adapter has its own default route: `Get-NetRoute -InterfaceAlias '<management adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4`. If that returns nothing, the other adapter holds the machine's only default route: don't remove it, because that can end your remote session; contact Microsoft Support with the line. If it returns a route, note the other adapter's default route (`Get-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4 \| Format-List InterfaceAlias, NextHop, RouteMetric`), then, preferably from the machine's console, remove it: `Get-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -AddressFamily IPv4 \| Remove-NetRoute -Confirm:$false`. **Changes:** this removes only that adapter's IPv4 default route; the management adapter's default route stays. To put it back, run `New-NetRoute -InterfaceAlias '<adapter named on the line>' -DestinationPrefix '0.0.0.0/0' -NextHop <NextHop you noted> -RouteMetric <RouteMetric you noted>`. Then run this check again once. If this line repeats, don't remove any other route; contact Microsoft Support with the line. |
| `MGMT_ADAPTER_NOT_GIVEN` | Put the management adapter's name between the quotes of `$mgmtAdapterName` at the top of the block, then run it again. |
| `MGMT_ADAPTER_UNKNOWN` | Check the intent or the name you gave, then run the check again once; if it still prints this, contact Microsoft Support with the line. |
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
