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
    <td><strong>AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration</strong><br>Before release 2509, it's reported as <strong>AzStackHci_Network_Test_StorageConnections_VMSwitch_Configuration</strong>.</td>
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
    <td><code>Invoke-AzStackHciNetworkStorageConnectionValidation</code> in the AzStackHci.EnvironmentChecker module (releases 2601 to 2603: <code>Invoke-AzureLocalNetworkStorageConnectionValidation</code>; earlier releases run this check in the network validator, <code>Invoke-AzStackHciNetworkValidation</code>). From release 2601, deployment validation runs it as the <strong>Azure Local Network Storage Connection</strong> step.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Impact</th>
    <td>Deployment can't continue until the check passes. The check runs before the cluster is deployed, so no cluster workloads are affected. Each fix below is one command on each affected node, followed by a new validation run, which takes about 15 minutes for one or two machines and longer for more (<a href="https://learn.microsoft.com/azure/azure-local/deploy/deploy-via-portal">Deploy Azure Local using the Azure portal</a>). It changes host networking on the node, and its <strong>Changes</strong> and <strong>Plan for</strong> lines say what to arrange first.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Who acts</th>
    <td>The deployment engineer or administrator, with local administrator rights on every node.</td>
  </tr>
</table>

## Overview

This environment validator failure occurs when the Storage Adapters are associated with different VMSwitches across nodes. Creating a VMSwitch pre-deployment is optional; if it is misconfigured, this validator will fail.

The check runs during deployment validation when the system has more than one node and its storage intent also carries management or compute traffic (a converged intent). On each node, it looks for an external switch embedded teaming (SET) VMSwitch whose team members are exactly the Storage Adapters. It fails when some nodes have such a switch and others don't, or when the switch names differ between nodes. This is a host switch configuration issue. Adapter hardware, drivers, and firmware don't cause it.

**Fastest fix:** unless your design needs a virtual switch before deployment, remove the pre-created VMSwitch from every node that has one ([Option 1](#option-1-remove-the-vmswitches-recommended)) and run the validation again.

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
| Azure portal | shown | In a deployment from the Azure portal, the **Validation** tab lists **Azure Local Network Storage Connection** as failed. Before release 2601, the check is part of the **Azure Stack HCI Network** step. |
| Windows event logs | shown | On the node that ran the validation: **Applications and Services Logs** > **AzStackHciEnvironmentChecker**, source `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, level Warning. The event message is the result JSON, with the check name and `Detail`. |
| Component / tool log files (on disk) | shown | On the node that ran the validation: `AzStackHciEnvironmentChecker.log` and `AzStackHciEnvironmentReport.json`. During deployment they're in the `MASLogs` folder under `$env:LocalRootFolderPath`, for example `C:\CloudContent\MASLogs`. When you run the Environment Checker yourself, they're in `$HOME\.AzStackHci`. The log has a warning line with the text `Storage Adapter VMSwitch configurations differ between nodes`. |
| Cluster logs (Get-ClusterLog) | not-evident | Scope checked: the check runs only during deployment validation, before the failover cluster exists, so no cluster log records it. |
| Windows Failover Cluster Manager | not-evident | Scope checked: during deployment validation there's no failover cluster to show in Failover Cluster Manager. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |

To find the event and the log line, run this on the node that ran the validation. This step changes nothing.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'AzStackHciEnvironmentChecker'; Id = 17205 } -MaxEvents 500 -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -like '*StorageConnections_VMSwitch_Configuration*' } |
    Select-Object -First 1 -Property TimeCreated, LevelDisplayName, Message | Format-List
Get-Item -Path "$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker.log", "$HOME\.AzStackHci\AzStackHciEnvironmentChecker.log" -ErrorAction SilentlyContinue |
    Select-String -SimpleMatch -Pattern 'Storage Adapter VMSwitch configurations differ' | Select-Object -Last 1
```

Expected result: the newest matching event and log line. No output means that this node didn't run the validation, or that the check didn't fail on it.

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

This sample is from a release before 2509, which reports `Name` as `AzStackHci_Network_Test_StorageConnections_VMSwitch_Configuration`. Release 2509 and later report `AzureLocal_Network_Test_StorageConnections_VMSwitch_Configuration`, with the same `Detail` format.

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

The check passes when every node gives the same answer: every node shows a switch with `CheckAccepts` set to `True` and the same name, or no node does. Don't leave a switch that the check doesn't accept on the Storage Adapters: Network ATC reports [AdapterBindingConflict](https://learn.microsoft.com/windows-server/networking/network-atc/network-atc#error-adapterbindingconflict) when an adapter is bound to an existing switch that conflicts with the switch it deploys. Remove such a switch with Option 1.

Stop and check the adapter names if `Get-NetAdapter` reports that an adapter isn't found.

If the validator output reports every node as `has no VMSwitch assigned`, the check couldn't read the switches on at least one node, for example because the Hyper-V PowerShell module wasn't ready there. Run `Get-VMSwitch` on each node and fix any error that it reports before you change a switch.

#### Remediation Steps

The commands use the names from the sample output. Replace `testSwitch` and `ethernet 2` with the switch and adapter names from your validator output.

You have two options to resolve this failure:

##### Option 1: Remove the VMSwitches (Recommended)

The deployment process will automatically create the VMSwitch. It is not required to be created pre-deployment.

**Benefits:**

- Simplifies configuration
- Reduces potential conflicts
- Allows deployment to handle VMSwitch creation optimally

1. Remove the VMSwitch from all nodes with a failure.

   **Changes:** Removes the VMSwitch and its host virtual network adapters from this node. The physical adapters, other switches, and the other nodes don't change.

   **Plan for:** a connection to the node that doesn't go through this switch, such as the node's console. If management traffic uses the switch, it stops when the switch is removed.

   Run the three steps one at a time. Stop before Step 2 if Step 1 doesn't show the switch that the validator output names, and check the switch name with `Get-VMSwitch`.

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

   Expected result: Step 1 shows the switch that the validator output names, and Step 3 returns nothing.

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

   Stop if `New-VMSwitch` fails. If `Get-VMSwitchTeam` returns an error or lists different adapters, remove the switch that you created on this node with `Remove-VMSwitch -Name "testSwitch" -Force`, and use Option B instead.

4. Option B, Remove Existing VMSwitch

   **Changes:** Removes the VMSwitch and its host virtual network adapters from this node. The physical adapters, other switches, and the other nodes don't change.

   **Plan for:** a connection to the node that doesn't go through this switch, such as the node's console. If management traffic uses the switch, it stops when the switch is removed.

   ```powershell
   # Remove VMSwitch from nodes that have it
   # Run this on nodes with the VMSwitch
   Remove-VMSwitch -Name "testSwitch" -Force

   # Verify removal
   Get-VMSwitch | Where-Object { $_.Name -eq "testSwitch" }
   ```

   Expected result: the verification returns nothing. Stop if `Remove-VMSwitch` reports that it can't find the switch: check the name with `Get-VMSwitch` before you try again.

### Verify the fix

1. Run [Check each node](#check-each-node) on every node. Every node gives the same answer, as described there.
2. Run the deployment validation again. In a deployment from the Azure portal, run it from the **Validation** tab.

   Expected result: the results no longer list this check. It reports only failures, so it has no success entry. Validation then continues with the storage connectivity check. If that check fails, see [the storage connectivity check article](Troubleshoot-Network-Test-StorageConnections-ConnectivityCheck.md).

If the check still fails after every node gives the same answer, collect the validator output JSON, the output of [Check each node](#check-each-node) from every node, and the event and log line from [Where this failure appears](#where-this-failure-appears). Then open a support case.