<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration"
  }
}
-->

# AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration</strong><br>Environment Checker versions earlier than 10.2509 can report it as <strong>AzStackHci_Network_Test_StorageConnections_VMSwitch_Configuration</strong>.</td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator</th>
    <td><code>Invoke-AzStackHciNetworkStorageConnectionValidation</code> in the AzStackHci.EnvironmentChecker module, versions 10.2605 to 10.2610. In version 10.2601 it's <code>Invoke-AzureLocalNetworkStorageConnectionValidation</code>. In version 10.2510 and earlier, the network validator, <code>Invoke-AzStackHciNetworkValidation</code>, runs this check. From version 10.2601, deployment validation runs it as the <strong>Azure Local Network Storage Connection</strong> step.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Impact</th>
    <td>Deployment can't continue until the check passes. The check runs before the cluster is deployed, so no cluster workloads are affected. Each fix below is a few commands on each affected node, followed by a new validation run, which takes about 15 minutes for one or two machines and longer for more (<a href="https://learn.microsoft.com/azure/azure-local/deploy/deploy-via-portal">Deploy Azure Local using the Azure portal</a>). It changes host networking on the node, and its <strong>Changes</strong> and <strong>Plan for</strong> lines say what to arrange first.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Who acts</th>
    <td>The deployment engineer or administrator, with local administrator rights on every node.</td>
  </tr>
</table>

## Overview

This environment validator failure occurs when the Storage Adapters are associated with different VMSwitches across nodes. Creating a VMSwitch pre-deployment is optional; if it is misconfigured, this validator will fail.

The check runs during deployment validation when the system has more than one node and its storage intent also carries management or compute traffic (a converged intent). On each node, it looks for an external switch embedded teaming (SET) VMSwitch whose team members are exactly the Storage Adapters. It fails when some nodes have such a switch and others don't, or when the switch names differ between nodes. This is a host switch configuration issue. Adapter hardware, drivers, and firmware don't cause it.

**Fastest fix:** unless your design needs a virtual switch before deployment, remove the pre-created VMSwitch from every node that has one ([Option 1](#option-1-remove-the-vmswitches-recommended)), after you capture its settings, and run the validation again.

> **Note:** Storage Adapters refer to the network adapters that are used in the Storage Network Intent.

Terms used in this article:

- **VMSwitch:** a Hyper-V virtual switch on a node.
- **SET (switch embedded teaming):** a VMSwitch that teams one to eight physical network adapters. `Get-VMSwitch` shows it with `EmbeddedTeamingEnabled` set to `True`.
- **Storage intent:** the Network ATC intent, defined in the deployment settings, that carries storage traffic. Its adapters are the Storage Adapters.
- **Network ATC:** the Azure Local feature that creates the switches and virtual network adapters for each intent during deployment.

## Requirements

All Storage Adapters on every node in the cluster must meet one of these criteria:

- **No VMSwitch (recommended):** Not be connected to any VMSwitches, OR
- **The same VMSwitch on every node:** Be members of a SET VMSwitch that has the same name on every node, with team members that are exactly that node's Storage Adapters

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The validator output JSON in [Review Environment Validator Output](#review-environment-validator-output) names each node, its Storage Adapters, and its VMSwitch. [Check each node](#check-each-node) shows the switch state that the check reads on a node. |
| Azure portal | shown | In a deployment from the Azure portal, the **Validation** tab lists **Azure Local Network Storage Connection** as failed. With Environment Checker 10.2510 and earlier, the check is part of the **Azure Stack HCI Network** step. |
| Windows event logs | shown | On the node that ran the validation: **Applications and Services Logs** > **AzStackHciEnvironmentChecker**, source `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, level Warning. The event message is the result JSON, with the check name and `Detail`. |
| Component / tool log files (on disk) | shown | On the node that ran the validation: `AzStackHciEnvironmentChecker.log` and `AzStackHciEnvironmentReport.json`. During deployment they're in the `MASLogs` folder under `$env:LocalRootFolderPath`, for example `C:\CloudContent\MASLogs`, and a later validation run renames them with a date and time, for example `AzStackHciEnvironmentChecker_20261130-235716.log`. When you run the Environment Checker yourself, they're in `$HOME\.AzStackHci`. The log has a warning line with the text `Storage Adapter VMSwitch configurations differ between nodes`. |
| Cluster logs (Get-ClusterLog) | not-evident | Scope checked: the check runs only during deployment validation, before the failover cluster exists, so no cluster log records it. |
| Windows Failover Cluster Manager | not-evident | Scope checked: during deployment validation there's no failover cluster to show in Failover Cluster Manager. |
| Windows Admin Center (standalone host) | not-evident | Scope checked: deployment runs from the Azure portal or an Azure Resource Manager template ([Azure Local deployment methods](https://learn.microsoft.com/azure/azure-local/deploy/deployment-introduction#about-deployment-methods)), not from Windows Admin Center, so Windows Admin Center has no deployment validation result for this check. Read the event in **Windows event logs** above instead. |
| Windows Admin Center in the Azure portal | not-evident | Scope checked: Windows Admin Center in the Azure portal opens from a deployed Azure Local cluster resource and needs its agent on every node of the cluster ([Manage Azure Local clusters using Windows Admin Center in Azure](https://learn.microsoft.com/windows-server/manage/windows-admin-center/azure/manage-hci-clusters)). The check runs before deployment, when there's no cluster resource, so it can't show this failure. |

To find the event and the log or report entry, run this on the node that ran the validation. Set `$since` to a time before the validation run that you're checking, then paste and run the whole block at once. This step changes nothing.

```powershell
& {
    $since = (Get-Date).AddDays(-1)   # a time before the validation run to check
    $check = 'StorageConnections_VMSwitch_Configuration'
    $detail = 'Storage Adapter VMSwitch configurations differ between nodes'
    $sinceUtc = $since.ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.fff'Z'", [Globalization.CultureInfo]::InvariantCulture)
    try {
        $events = @(Get-WinEvent -LogName 'AzStackHciEnvironmentChecker' -FilterXPath "*[System[EventID=17205 and TimeCreated[@SystemTime>='$sinceUtc']]]" -ErrorAction Stop)
    } catch {
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') { throw "EVENT_LOG_READ_ERROR: $($_.Exception.Message)" }
        $events = @()
    }
    $found = @($events | Where-Object { $_.Message -like "*$check*" })
    "Event ID 17205 since ${since}: $($events.Count) for all checks, $($found.Count) for this check."
    $found | Select-Object -First 1 -Property TimeCreated, LevelDisplayName, Message | Format-List
    $folders = @("$HOME\.AzStackHci")
    if ($env:LocalRootFolderPath) { $folders += "$env:LocalRootFolderPath\MASLogs" }
    foreach ($folder in $folders) {
        if (-not (Test-Path -LiteralPath $folder)) { "Not found: $folder"; continue }
        $files = @(Get-ChildItem -LiteralPath $folder -File -ErrorAction Stop | Where-Object { $_.Name -match '^AzStackHciEnvironment(Checker|Report)(_\d{8}-\d{6})?\.(log|json)$' } | Sort-Object LastWriteTime -Descending)
        if ($files.Count -eq 0) { "No log or report file in $folder"; continue }
        foreach ($file in $files) {
            $match = Select-String -LiteralPath $file.FullName -SimpleMatch -Pattern $check, $detail -ErrorAction Stop | Select-Object -Last 1
            "$($file.FullName) (last written $($file.LastWriteTime)): $(if ($match) { 'match' } else { 'no match' })"
            if ($match) { $match.Line.Trim() }
        }
    }
}
```

Expected result: the number of Event ID 17205 events since `$since`, for all checks and for this check, the newest event for this check, and for each log and report file, newest first in each folder, whether it contains the check. The files include the copies that a later validation run renamed with a date and time, such as `AzStackHciEnvironmentChecker_20261130-235716.log`. The block reads every event in that time window. If it can't read the event log, for example because access is denied or the log doesn't exist, it stops with an error that starts with `EVENT_LOG_READ_ERROR`. If it can't read a folder or a file, it stops with that error. It never reports an unreadable log or file as empty.

An empty result, `0 for this check` with `Not found`, `No log or report file`, or `no match` for every folder and file, means only that this node recorded no failure of this check after `$since`. It doesn't show that the check passed. Before you rule out a failure, confirm all of these:

- You ran the block on the node that ran the validation.
- `$since` is earlier than the validation run. The event log overwrites its oldest events when it's full, so the events of an older run can be gone.
- The block printed no error.
- A log or report file was last written at the time of the validation run. A later run replaces or renames these files, so check the time of each one.

If any of these isn't true, run the block on the node that ran the validation, set `$since` earlier, or run the validation again.

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for summary of which Host and Storage Adapters are not configured properly. You can identify the host(s) by the `TargetResourceID` field. The format is `NodeName (AdapterName)`. When the storage intent has more than one adapter, the parentheses list all of them, separated by commas, for example `azloc-node2 (ethernet, ethernet 2)`.

```json
{
  "Name": "AzStackHci_Network_Test_StorageConnections_VMSwitch_Configuration",
  "DisplayName": "Validate that Storage Adapters have consistent VMSwitch configuration across all nodes.",
  "Tags": {},
  "Title": "Validate that Storage Adapters have consistent VMSwitch configuration across all nodes.",
  "Status": 1,
  "Severity": 2,
  "Description": "All Storage Adapters must have the same VMSwitch configuration across nodes. This check only applies if the VMSwitch was created before deployment, which is optional.",
  "Remediation": "https://aka.ms/azurelocal/envvalidator/storageconnections",
  "TargetResourceID": "azloc-node1 (ethernet 2), azloc-node2 (ethernet 2)",
  "TargetResourceName": "azloc-node1 (ethernet 2), azloc-node2 (ethernet 2)",
  "TargetResourceType": "StorageAdapter",
  "Timestamp": "/Date(1750352645605)/",
  "AdditionalData": {
    "Detail": "Storage Adapter VMSwitch configurations differ between nodes: azloc-node1 (ethernet 2) has VMSwitch [testSwitch], azloc-node2 (ethernet 2) has no VMSwitch assigned.",
    "Status": "FAILURE",
    "TimeStamp": "06/19/2025 17:04:05",
    "Resource": "StorageAdapter",
    "Source": "azloc-node1 (ethernet 2), azloc-node2 (ethernet 2)"
  }
}
```

This sample comes from an Environment Checker version earlier than 10.2509, which reports `Name` as `AzStackHci_Network_Test_StorageConnections_VMSwitch_Configuration`. Versions 10.2509 and later report `AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration`, with the same `Detail` format.

### Failure: `VMSwitch Configuration Mismatch Between Nodes`

#### Example

```text
Storage Adapter VMSwitch configurations differ between nodes: azloc-node1 (ethernet 2) has VMSwitch [testSwitch], azloc-node2 (ethernet 2) has no VMSwitch assigned.
```

**Root Cause:** Storage Adapters have inconsistent VMSwitch associations across cluster nodes. Some nodes have a SET VMSwitch whose members are their Storage Adapters and others don't, or the nodes' switches have different names.

#### Check each node

Run this on every node to see what the check sees there. Set `$storageAdapters` to the adapters listed for that node in `TargetResourceID`. This step changes nothing.

```powershell
$storageAdapters = "ethernet 2"   # for two adapters: "ethernet", "ethernet 2"
$expected = @(Get-NetAdapter -Physical -Name $storageAdapters | ForEach-Object { ([guid]$_.InterfaceGuid).Guid })
Get-VMSwitch -SwitchType External | ForEach-Object {
    $team = Get-VMSwitchTeam -Name $_.Name -ErrorAction SilentlyContinue
    $members = @($team | ForEach-Object { $_.NetAdapterInterfaceGuid } | ForEach-Object { $_.Guid })
    [pscustomobject]@{
        Switch          = $_.Name
        EmbeddedTeaming = $_.EmbeddedTeamingEnabled
        Members         = @($team | ForEach-Object { $_.NetAdapterInterfaceDescription }) -join ', '
        CheckAccepts    = ($members.Count -gt 0) -and ($expected.Count -gt 0) -and -not (Compare-Object -ReferenceObject $members -DifferenceObject $expected)
    }
} | Format-Table -AutoSize
```

Example output on a node where the check accepts the switch:

```text
Switch     EmbeddedTeaming Members                    CheckAccepts
------     --------------- -------                    ------------
testSwitch            True Contoso Network Adapter #2         True
```

Expected result:

- A node that the validator output reports as `has VMSwitch [testSwitch]` shows `testSwitch` with `CheckAccepts` set to `True`.
- A node that the validator output reports as `has no VMSwitch assigned` shows no switch with `CheckAccepts` set to `True`. A switch with `EmbeddedTeaming` set to `False`, or with other members, is a switch that the check doesn't accept.

The check passes when every node gives the same answer: every node shows a switch with `CheckAccepts` set to `True` and the same name, or no node does. Don't leave a switch that the check doesn't accept on the Storage Adapters: Network ATC reports [AdapterBindingConflict](https://learn.microsoft.com/windows-server/networking/network-atc/network-atc#error-adapterbindingconflict) when an adapter is bound to an existing switch that conflicts with the switch it deploys. Remove such a switch with [Remove a switch that the check doesn't accept](#remove-a-switch-that-the-check-doesnt-accept).

Stop and check the adapter names if `Get-NetAdapter` reports that an adapter isn't found.

If the validator output reports every node as `has no VMSwitch assigned`, the check couldn't read the switches on at least one node, for example because the Hyper-V PowerShell module wasn't ready there. Run `Get-VMSwitch` on each node and fix any error that it reports before you change a switch.

#### Remediation Steps

The commands use the names from the sample output. Replace `testSwitch` and `ethernet 2` with the switch and adapter names from your validator output.

You have two options to resolve this failure. Both can remove a VMSwitch. Before every removal, capture the switch's settings with [Before you remove a VMSwitch](#before-you-remove-a-vmswitch), so that [Roll back a switch removal](#roll-back-a-switch-removal) can restore them.

##### Before you remove a VMSwitch

> [!WARNING]
> Removing a VMSwitch also removes its host virtual network adapters, with their VLAN and IP settings. If one of them carries management traffic, the node can lose that connectivity at once. Capture the settings first, and run the removal from the node's console. If you can't capture them, don't remove the switch: open a support case first.

Run this on the node before each removal in this article. Set `$switchName` to the switch that you're about to remove, then paste and run the whole block at once.

**Changes:** Writes the file `vmswitch-capture-<switch name>.xml` to your home folder on this node. Network settings don't change, on this node or on the other nodes.

```powershell
& {
    $switchName = "testSwitch"   # the switch to remove
    $captureFile = "$HOME\vmswitch-capture-$switchName.xml"
    $ErrorActionPreference = 'Stop'
    $switch = Get-VMSwitch -Name $switchName
    if ("$($switch.SwitchType)" -ne 'External') { throw "'$switchName' isn't an external switch. Don't remove it with this article." }
    if ($switch.EmbeddedTeamingEnabled) {
        $team = Get-VMSwitchTeam -Name $switchName
        $descriptions = @($team.NetAdapterInterfaceDescription | Where-Object { $_ })
        $algorithm = "$($team.LoadBalancingAlgorithm)"
    } else {
        $descriptions = @($switch.NetAdapterInterfaceDescriptions | Where-Object { $_ })
        $algorithm = ''
    }
    $members = @(Get-NetAdapter -Physical | Where-Object { $descriptions -contains $_.InterfaceDescription } | ForEach-Object { $_.Name })
    if ($members.Count -eq 0 -or $members.Count -ne $descriptions.Count) { throw "Couldn't match every member adapter of '$switchName'. Don't remove the switch." }
    $onSwitch = @(Get-VMNetworkAdapter -All | Where-Object { $_.SwitchName -eq $switchName })
    $hostAdapters = @(foreach ($vnic in @($onSwitch | Where-Object { $_.IsManagementOs })) {
        $netAdapter = @(Get-NetAdapter | Where-Object { $_.DeviceID -eq $vnic.DeviceId })
        if ($netAdapter.Count -ne 1) { throw "Couldn't find the network adapter of host adapter '$($vnic.Name)'. Don't remove the switch." }
        $alias = $netAdapter[0].Name
        $tcpip = Get-ItemProperty -LiteralPath "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$($netAdapter[0].InterfaceGuid)"
        $vlan = Get-VMNetworkAdapterVlan -ManagementOS -VMNetworkAdapterName $vnic.Name
        $isolation = Get-VMNetworkAdapterIsolation -ManagementOS -VMNetworkAdapterName $vnic.Name
        if ("$($vlan.OperationMode)" -notin 'Untagged', 'Access' -or "$($isolation.IsolationMode)" -notin 'None', 'Vlan') {
            throw "Host adapter '$($vnic.Name)' uses a VLAN mode that the rollback doesn't restore. Don't remove the switch."
        }
        $ipInterface = @(Get-NetIPInterface -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $alias })
        if ($ipInterface.Count -ne 1) { throw "Couldn't read the IPv4 settings of host adapter '$($vnic.Name)'. Don't remove the switch." }
        [pscustomobject]@{
            Name                 = $vnic.Name
            InterfaceAlias       = $alias
            MacAddress           = $vnic.MacAddress
            VlanMode             = "$($vlan.OperationMode)"
            AccessVlanId         = $vlan.AccessVlanId
            IsolationMode        = "$($isolation.IsolationMode)"
            DefaultIsolationID   = $isolation.DefaultIsolationID
            AllowUntaggedTraffic = $isolation.AllowUntaggedTraffic
            Dhcp                 = "$($ipInterface[0].Dhcp)"
            IPv4                 = @(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $alias -and "$($_.PrefixOrigin)" -in 'Manual', 'Dhcp' } | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" } | Sort-Object)
            Gateway              = @(Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $alias -and $_.DestinationPrefix -eq '0.0.0.0/0' } | ForEach-Object { $_.NextHop } | Sort-Object -Unique)
            DnsServers           = @(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $alias } | ForEach-Object { $_.ServerAddresses })
            StaticDnsServers     = @("$($tcpip.NameServer)" -split '[,\s]+' | Where-Object { $_ })
        }
    })
    $capture = [pscustomobject]@{
        Computer     = $env:COMPUTERNAME
        Switch       = [pscustomobject]@{ Name = $switch.Name; EmbeddedTeaming = [bool]$switch.EmbeddedTeamingEnabled; MemberAdapters = $members; LoadBalancingAlgorithm = $algorithm; BandwidthMode = "$($switch.BandwidthReservationMode)"; IovEnabled = [bool]$switch.IovEnabled }
        HostAdapters = $hostAdapters
        VMAdapters   = @($onSwitch | Where-Object { -not $_.IsManagementOs } | ForEach-Object { "$($_.VMName): $($_.Name)" })
    }
    $capture | Export-Clixml -Path $captureFile -Depth 5
    $capture.Switch | Format-List
    $capture.HostAdapters | Format-List Name, InterfaceAlias, MacAddress, VlanMode, AccessVlanId, IsolationMode, DefaultIsolationID, Dhcp, IPv4, Gateway, DnsServers, StaticDnsServers
    "Virtual machine network adapters on the switch: $($capture.VMAdapters.Count) $($capture.VMAdapters -join ', ')"
    "Saved: $captureFile"
}
```

Expected result: the switch's name, member adapters and settings; each host adapter with its name, MAC address, VLAN, IPv4 addresses, gateway, the DNS servers that it uses, and the DNS servers that are set on it statically (`StaticDnsServers`, empty when DHCP provides them); the number of virtual machine network adapters on the switch; and the path of the saved file.

Stop, and don't remove the switch, if either of these happens:

- The block reports an error. It refuses a switch whose settings it can't capture completely, such as an internal switch, a switch without a member adapter, or a host adapter in trunk mode or without IPv4.
- It lists virtual machine network adapters. Removing the switch disconnects those virtual machines.

Keep the file until deployment completes. The capture doesn't record other host adapter settings, such as RDMA, team mapping, or bandwidth weights. If the switch has settings like these that you need, open a support case before you remove it.

##### Option 1: Remove the VMSwitches (Recommended)

The deployment process will automatically create the VMSwitch. It is not required to be created pre-deployment.

**Benefits:**

- Simplifies configuration
- Reduces potential conflicts
- Allows deployment to handle VMSwitch creation optimally

1. Remove the VMSwitch from all nodes with a failure.

   **Changes:** Removes the VMSwitch and its host virtual network adapters from this node. The physical adapters, other switches, and the other nodes don't change.

   **Plan for:** a connection to the node that doesn't go through this switch, such as the node's console. If management traffic uses the switch, it stops when the switch is removed. Capture the switch's settings first with [Before you remove a VMSwitch](#before-you-remove-a-vmswitch).

   Run the three steps one at a time. Stop before Step 2 if Step 1 doesn't show the switch that the validator output names, and check the switch name with `Get-VMSwitch`. For a switch that the validator output doesn't name, use [Remove a switch that the check doesn't accept](#remove-a-switch-that-the-check-doesnt-accept) instead.

   ```powershell
   # Step 1: Identify VMSwitches on affected adapters
   $adapterDescription = (Get-NetAdapter -Name "ethernet 2").InterfaceDescription
   Get-VMSwitch | Where-Object { $_.NetAdapterInterfaceDescriptions -contains $adapterDescription }

   # Step 2: Remove the VMSwitch from each node (run on each affected node)
   Remove-VMSwitch -Name "testSwitch" -Force

   # Step 3: Verify VMSwitch removal
   Get-VMSwitch | Where-Object { $_.Name -eq "testSwitch" }
   # Should return no results
   ```

   Expected result: Step 1 shows the switch that the validator output names, and Step 3 returns nothing. If the node loses connectivity that it needs, see [Roll back a switch removal](#roll-back-a-switch-removal).

##### Option 2: Modify the Existing VMSwitch Configuration

Compare the VMSwitch configuration across all nodes and ensure they are consistent.

1. Compare Current Configuration

   Run on each node to understand current state:

   ```powershell
   # Check all VMSwitches
   Get-VMSwitch | Select-Object Name, SwitchType, NetAdapterInterfaceDescription

   # Check specific adapter VMSwitch association
   $adapterDescription = (Get-NetAdapter -Name "ethernet 2").InterfaceDescription
   Get-VMSwitch | Where-Object { $_.NetAdapterInterfaceDescriptions -contains $adapterDescription }

   # Check adapter details
   Get-NetAdapter -Name "ethernet 2" | Select-Object Name, Status, LinkSpeed
   ```

   For a SET switch, `NetAdapterInterfaceDescription` shows `Teamed-Interface`. [Check each node](#check-each-node) lists its members.

2. Choose Target Configuration

   Decide whether to:

   - **Option A:** Create VMSwitch on nodes that don't have it
   - **Option B:** Remove VMSwitch from nodes that have it

3. Option A, Create Missing VMSwitch

   Use Option B or Option 1 when you can. Deployment then creates the switch through Network ATC, and Microsoft Learn recommends Network ATC intents rather than creating a switch embedded teaming (SET) switch manually with `New-VMSwitch`. See [Host network requirements for Azure Local](https://learn.microsoft.com/azure/azure-local/concepts/host-network-requirements#overview-of-key-network-adapter-capabilities).

   The check accepts a switch on a node only when all of these are true:

   - It's a SET switch.
   - Its members are exactly the adapters that the validator output lists for that node.
   - It has the same name as the switch on the other nodes.

   A switch created over one adapter without `-EnableEmbeddedTeaming $true` isn't a SET switch, so the check keeps reporting that node as "has no VMSwitch assigned".

   Read two values from the validator output before you start:

   - **Adapters:** every name in the parentheses after the node name in `TargetResourceID`. For example, `azloc-node2 (ethernet 2)` lists `ethernet 2`, and `azloc-node2 (ethernet, ethernet 2)` lists `ethernet` and `ethernet 2`.
   - **Switch name:** the name in square brackets in `AdditionalData.Detail`. For example, `has VMSwitch [testSwitch]` gives `testSwitch`.

   If the other nodes' switch was created with the Microsoft Learn procedure for a [virtual switch before deployment](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#management-vlan-id-with-a-virtual-switch), which names the switch `ConvergedSwitch(<intent name>)` and renames its management virtual network adapter, follow that whole procedure on this node instead.

   **Changes:** Creates a SET virtual switch over the listed adapters on this node. With `-AllowManagementOS $true`, it also adds a host virtual network adapter, and the host's traffic on the listed adapters then goes through the switch. Other adapters and the other nodes don't change.

   **Plan for:** a maintenance window. Network connectivity on the listed adapters, including management traffic that uses them, can drop while the switch is created, so run the step from the node's console or over an adapter that isn't listed.

   ```powershell
   # Run this on each node that the output reports as "has no VMSwitch assigned".
   # Use the switch name from the other nodes and every adapter listed for this node,
   # for example -NetAdapterName "ethernet", "ethernet 2" when the output lists two adapters.
   New-VMSwitch -Name "testSwitch" -NetAdapterName "ethernet 2" -EnableEmbeddedTeaming $true -AllowManagementOS $true

   # Verify: lists the switch and its member adapters. For a switch without
   # embedded teaming, it returns "Teaming is not enabled on the specified switch".
   Get-VMSwitchTeam -Name "testSwitch" | Format-List Name, NetAdapterInterfaceDescription
   (Get-NetAdapter -Name "ethernet 2").InterfaceDescription
   ```

   Expected result: `NetAdapterInterfaceDescription` lists the interface description of each listed adapter, the same values that the last command prints, and no other adapter.

   Stop if `New-VMSwitch` fails. If `Get-VMSwitchTeam` returns an error or lists different adapters, capture the switch's settings with [Before you remove a VMSwitch](#before-you-remove-a-vmswitch), remove it with `Remove-VMSwitch -Name "testSwitch" -Force`, and use Option B instead.

4. Option B, Remove Existing VMSwitch

   **Changes:** Removes the VMSwitch and its host virtual network adapters from this node. The physical adapters, other switches, and the other nodes don't change.

   **Plan for:** a connection to the node that doesn't go through this switch, such as the node's console. If management traffic uses the switch, it stops when the switch is removed. Capture the switch's settings first with [Before you remove a VMSwitch](#before-you-remove-a-vmswitch).

   ```powershell
   # Remove VMSwitch from nodes that have it
   # Run this on nodes with the VMSwitch
   Remove-VMSwitch -Name "testSwitch" -Force

   # Verify removal
   Get-VMSwitch | Where-Object { $_.Name -eq "testSwitch" }
   ```

   Expected result: the verification returns nothing. Stop if `Remove-VMSwitch` reports that it can't find the switch: check the name with `Get-VMSwitch` before you try again. If the node loses connectivity that it needs, see [Roll back a switch removal](#roll-back-a-switch-removal).

##### Remove a switch that the check doesn't accept

Use these steps for a switch that [Check each node](#check-each-node) lists on a node with `CheckAccepts` set to `False`. The validator output doesn't name such a switch, so Option 1 and Option B, which start from the name in the validator output, don't apply. Confirm the switch first.

1. Confirm the switch's name and adapters. Set `$switchName` to the `Switch` value from Check each node, and `$storageAdapters` to the adapters listed for this node in `TargetResourceID`. This step changes nothing.

   ```powershell
   $switchName = "oldSwitch"          # the Switch value that Check each node shows with CheckAccepts False
   $storageAdapters = "ethernet 2"    # for two adapters: "ethernet", "ethernet 2"
   Get-VMSwitch -Name $switchName | Format-List Name, SwitchType, EmbeddedTeamingEnabled, NetAdapterInterfaceDescriptions
   Get-NetAdapter -Physical -Name $storageAdapters | Format-Table Name, InterfaceDescription
   ```

   Expected result: `NetAdapterInterfaceDescriptions` includes the `InterfaceDescription` of at least one adapter in the second output. Stop if `Get-VMSwitch` can't find the switch, or if the switch has none of those adapters: then it doesn't cause this failure, so don't remove it.

2. Capture the switch's settings with [Before you remove a VMSwitch](#before-you-remove-a-vmswitch), with `$switchName` set to the confirmed name. Its output shows what the removal affects: the host adapters that it removes, and any virtual machine adapters that it disconnects.

3. Remove the switch and check that it's gone.

   **Changes:** Removes the confirmed VMSwitch and its host virtual network adapters from this node. The physical adapters, other switches, and the other nodes don't change.

   **Plan for:** a connection to the node that doesn't go through this switch, such as the node's console. If management traffic uses the switch, it stops when the switch is removed.

   ```powershell
   $switchName = "oldSwitch"   # the name that step 1 confirmed
   Remove-VMSwitch -Name $switchName -Force
   Get-VMSwitch | Where-Object { $_.Name -eq $switchName }
   ```

   Expected result: the last command returns nothing, and [Check each node](#check-each-node) no longer lists the switch. If the node loses connectivity that it needs, see [Roll back a switch removal](#roll-back-a-switch-removal).

   Then use [Option 1](#option-1-remove-the-vmswitches-recommended) or [Option 2](#option-2-modify-the-existing-vmswitch-configuration) so that every node gives the same answer.

##### Roll back a switch removal

Run this only when a removal in this article cut connectivity that the node needs, for example when you can no longer reach it over its management network, or when you removed the wrong switch. Don't run it after a removal that worked: it puts the switch back, and the check can fail again. Run it from the node's console, with the capture file from [Before you remove a VMSwitch](#before-you-remove-a-vmswitch). Set `$switchName` to the switch that you removed, then paste and run the whole block at once.

**Changes:** Creates the switch again on this node over the captured member adapters, and each captured host adapter with its name, MAC address, VLAN, IPv4 settings, and static DNS servers. Other adapters and the other nodes don't change.

**Plan for:** the node's console. Network connectivity on the member adapters can drop while the switch is created.

```powershell
& {
    $switchName = "testSwitch"   # the switch that you removed
    $captureFile = "$HOME\vmswitch-capture-$switchName.xml"
    $ErrorActionPreference = 'Stop'
    $capture = Import-Clixml -Path $captureFile
    $s = $capture.Switch
    if ($capture.Computer -ne $env:COMPUTERNAME) { throw "The capture is from $($capture.Computer). Run the rollback on that node." }
    if (Get-VMSwitch | Where-Object { $_.Name -eq $s.Name }) { throw "A switch named '$($s.Name)' exists. The rollback only recreates a removed switch." }
    $null = Get-NetAdapter -Physical -Name ([string[]]$s.MemberAdapters)
    $params = @{ Name = $s.Name; NetAdapterName = [string[]]$s.MemberAdapters; EnableEmbeddedTeaming = $s.EmbeddedTeaming; AllowManagementOS = $false; MinimumBandwidthMode = $s.BandwidthMode }
    if ($s.IovEnabled) { $params.EnableIov = $true }
    $null = New-VMSwitch @params
    if ($s.LoadBalancingAlgorithm) { Set-VMSwitchTeam -Name $s.Name -LoadBalancingAlgorithm $s.LoadBalancingAlgorithm }
    foreach ($a in @($capture.HostAdapters)) {
        Add-VMNetworkAdapter -ManagementOS -Name $a.Name -SwitchName $s.Name -StaticMacAddress $a.MacAddress
        $vEthernet = "vEthernet ($($a.Name))"
        $deadline = (Get-Date).AddSeconds(30)
        while (-not (Get-NetAdapter | Where-Object { $_.Name -eq $vEthernet })) {
            if ((Get-Date) -gt $deadline) { throw "No network adapter named '$vEthernet' appeared in 30 seconds." }
            Start-Sleep -Seconds 1
        }
        if ($a.InterfaceAlias -ne $vEthernet) { Rename-NetAdapter -Name $vEthernet -NewName $a.InterfaceAlias }
        if ($a.IsolationMode -eq 'Vlan') {
            Set-VMNetworkAdapterIsolation -ManagementOS -VMNetworkAdapterName $a.Name -IsolationMode Vlan -DefaultIsolationID $a.DefaultIsolationID -AllowUntaggedTraffic $a.AllowUntaggedTraffic
        } elseif ($a.VlanMode -eq 'Access') {
            Set-VMNetworkAdapterVlan -ManagementOS -VMNetworkAdapterName $a.Name -Access -VlanId $a.AccessVlanId
        }
        if ($a.Dhcp -eq 'Disabled') {
            Set-NetIPInterface -InterfaceAlias $a.InterfaceAlias -AddressFamily IPv4 -Dhcp Disabled
            foreach ($ip in @($a.IPv4)) {
                $parts = $ip -split '/'
                $null = New-NetIPAddress -InterfaceAlias $a.InterfaceAlias -IPAddress $parts[0] -PrefixLength $parts[1]
            }
            foreach ($gateway in @($a.Gateway)) { $null = New-NetRoute -InterfaceAlias $a.InterfaceAlias -DestinationPrefix '0.0.0.0/0' -NextHop $gateway }
        }
        $staticDns = @($a.StaticDnsServers | Where-Object { $_ })
        if ($staticDns.Count -gt 0) { Set-DnsClientServerAddress -InterfaceAlias $a.InterfaceAlias -ServerAddresses ([string[]]$staticDns) }
        "Restored host adapter $($a.InterfaceAlias)"
    }
    "Recreated $($s.Name) over $(@($s.MemberAdapters) -join ', ')"
}
```

Expected result: `Restored host adapter` with the network adapter name of each host adapter, then `Recreated` with the switch name and its adapters. Stop if the block reports an error, and don't run it again, because part of the switch might exist already. Open a support case instead.

Then check the restored settings and connectivity. This step changes nothing.

```powershell
& {
    $switchName = "testSwitch"   # the switch that you restored
    $capture = Import-Clixml -Path "$HOME\vmswitch-capture-$switchName.xml"
    Get-VMSwitch -Name $capture.Switch.Name | Format-List Name, EmbeddedTeamingEnabled, NetAdapterInterfaceDescriptions
    $rows = @(foreach ($a in @($capture.HostAdapters)) {
        $ipv4 = @(Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $a.InterfaceAlias -and "$($_.PrefixOrigin)" -in 'Manual', 'Dhcp' } | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength)" } | Sort-Object)
        $gateway = @(Get-NetRoute -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $a.InterfaceAlias -and $_.DestinationPrefix -eq '0.0.0.0/0' } | ForEach-Object { $_.NextHop } | Sort-Object -Unique)
        $dns = @(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceAlias -eq $a.InterfaceAlias } | ForEach-Object { $_.ServerAddresses })
        [pscustomobject]@{
            Adapter        = $a.InterfaceAlias
            IPv4           = $ipv4 -join ', '
            Gateway        = $gateway -join ', '
            DnsServers     = $dns -join ', '
            MatchesCapture = ($ipv4 -join ',') -eq (@($a.IPv4) -join ',') -and ($gateway -join ',') -eq (@($a.Gateway) -join ',') -and ($dns -join ',') -eq (@($a.DnsServers) -join ',')
        }
    })
    $rows | Format-Table -AutoSize
    $dnsServer = @($capture.HostAdapters | ForEach-Object { $_.DnsServers }) | Select-Object -First 1
    if ($dnsServer) { Test-NetConnection -ComputerName $dnsServer -Port 53 | Format-List ComputerName, RemotePort, TcpTestSucceeded }
}
```

Expected result: `MatchesCapture` is `True` for every host adapter, `TcpTestSucceeded` is `True` for TCP port 53 on the first captured DNS server, and you can reach the node over its management network again. If no captured host adapter has a DNS server, the block doesn't run the connection test. A host adapter that uses DHCP gets its address from the DHCP server, so it matches only if the server gives it the same address. The rollback sets the DNS servers that were set statically, also on a host adapter that uses DHCP, and leaves the others to DHCP.

If `MatchesCapture` or `TcpTestSucceeded` is `False`, or you still can't reach the node, open a support case. Include the capture file, the output of the rollback and of this check, and the validator output.

### Verify the fix

1. Run [Check each node](#check-each-node) on every node. Every node gives the same answer, as described there.
2. Run the deployment validation again. In a deployment from the Azure portal, run it from the **Validation** tab.

   Expected result: the results no longer list this check. It reports only failures, so it has no success entry. Validation then continues with the storage connectivity check. If that check fails, see [the storage connectivity check article](Troubleshoot-Network-Test-StorageConnections-ConnectivityCheck.md).

If the check still fails after every node gives the same answer, collect the validator output JSON, the output of [Check each node](#check-each-node) from every node, the event and log or report entry from [Where this failure appears](#where-this-failure-appears), and any capture file that you made. Then open a support case.