# AzStackHci_Network_Test_Network_StorageVlanFor2NodeSwitchLess

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_Network_StorageVlanFor2NodeSwitchLess</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment</strong></td>
  </tr>
</table>

## Overview

This validator checks that 2-node switchless deployments provide exactly one storage VLAN ID for each storage adapter. Switchless deployments require VLAN configuration to properly isolate storage traffic between the two nodes.

**Impact:** deployment validation fails, and the deployment can't continue until the deployment configuration is fixed. The check runs before the cluster is created, so no workloads run on the nodes yet and none are affected, and no hardware or firmware change is needed. The fix is to give each storage adapter its own VLAN ID: in the Azure portal, one VLAN ID for each storage network on the **Networking** tab; in an Azure Resource Manager template deployment, one `vlanId` for each entry in the `storageNetworkList` parameter. The examples in this article show the same entries as the `storageNetworks` section of the deployment configuration. Whoever prepares the deployment makes the change.

## Requirements

For 2-node switchless deployments:
1. The deployment configuration must include a storageNetworks section with VLAN IDs
2. The number of VLAN IDs provided must equal the number of storage adapters

For other deployment types (switched or non-2-node):
- This validation is skipped (not applicable)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about storage VLAN configuration.

```json
{
  "Name": "AzStackHci_Network_Test_Network_StorageVlanFor2NodeSwitchLess",
  "DisplayName": "Test storage VLANID requirement for 2-node switchless deployment",
  "Title": "Test storage VLANID requirement for 2-node switchless deployment",
  "Status": 1,
  "Severity": 2,
  "Description": "Check user provides one storage VLANID for each storage adapter provided on 2-node switchless deployment",
  "Remediation": "Please provide valid storageNetworks and storage VLANID information in your deployment configuration file: Make sure you provide one storage VLANID for each storage adapter provided on 2-node switchless deployment.",
  "TargetResourceID": "StorageVlanIdFor2NodeSwitchLess",
  "TargetResourceName": "StorageVlanIdFor2NodeSwitchLess",
  "TargetResourceType": "StorageVlanIdFor2NodeSwitchLess",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "<ComputerName>",
    "Resource": "StorageVlanIdFor2NodeSwitchLess",
    "Detail": "No storageNetworks section or valid storage VLANID info provided in the configuration.",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

### Where this failure appears

The validator runs only during deployment validation, before the cluster is created. Its result is saved on the node that ran the validation. To read the most recent result there, run this command. It only reads the event log:

```powershell
$result = $null
$readError = $null
try {
    $result = Get-WinEvent -LogName 'AzStackHciEnvironmentChecker' -FilterXPath '*[System[EventID=17205]]' -ErrorAction Stop |
        Where-Object { $_.Message -match 'AzStackHci_Network_Test_Network_StorageVlanFor2NodeSwitchLess' } |
        Select-Object -First 1
} catch {
    # Get-WinEvent also reports "no events found" and "no such log" as errors; any other error means the log couldn't be read
    if ($_.FullyQualifiedErrorId -notmatch '^NoMatching(Events|Logs)Found') { $readError = $_.Exception.Message }
}
if ($readError) {
    Write-Output "READ_ERROR: $readError"
} elseif ($result) {
    $detail = $result.Message | ConvertFrom-Json
    Write-Output "$($result.TimeCreated.ToUniversalTime().ToString('u')) $($detail.AdditionalData.Status) $($detail.AdditionalData.Detail)"
} else {
    Write-Output 'NO_RESULT_FOUND'
}
```

The output is one line with the time in UTC, the status, and the detail, for example:

```text
<date> <time>Z FAILURE Found [ 1 ] storage VLANID in the configuration: 711
```

If it prints `READ_ERROR:` followed by an error message, the event log couldn't be read, so the command can't tell whether a result exists. This happens, for example, in a session that isn't running as an administrator. Run it again in a PowerShell session opened as an administrator. If it still fails, use the log file in the last row of this table, which also needs an administrator to read it, and don't treat the check as skipped.

If it prints `NO_RESULT_FOUND`, run it on the other node. If neither node has a result, the check was skipped because the deployment isn't a 2-node switchless deployment, or the entry is no longer in the event log. In that case, look in the log file in the last row of this table:

| Surface | Status | Where to look |
| --- | --- | --- |
| PowerShell on a node | shown | The command above prints the result. The command in step 1 of [Failure: VLAN Count Does Not Match Adapter Count](#failure-vlan-count-does-not-match-adapter-count) counts the storage adapters and VLAN IDs in the configuration that was validated. |
| Azure portal | shown | Deployment validation on the **Validation** tab reports errors. For this check's detail text, use the event log or the log file. |
| Windows event logs | shown | On the node that ran the validation: Event Viewer > Applications and Services Logs > **AzStackHciEnvironmentChecker**, source `AzStackHciEnvironmentChecker/Telemetry`, Event ID **17205**. The message is the JSON result shown in [Review Environment Validator Output](#review-environment-validator-output), with `"Name": "AzStackHci_Network_Test_Network_StorageVlanFor2NodeSwitchLess"`. |
| Cluster logs (Get-ClusterLog) | not-evident | Not evident. The check runs before the cluster is created, so it writes nothing to the cluster log. |
| Failover Cluster Manager | not-evident | Not evident, for the same reason. |
| Windows Admin Center (standalone) | shown | Inferred from the Windows event logs row: on a connection to the node that ran the validation, the **Events** tool reads the same **AzStackHciEnvironmentChecker** log, so it shows the same Event ID 17205 entry. The cluster **Alerts** don't list this failure, because it raises no Health Service fault. |
| Windows Admin Center in the Azure portal | not-evident | Not evident. The check runs only before deployment, when there's no Azure Local instance yet to open Windows Admin Center from in the Azure portal. Use the event log or the log file. |
| Component / tool log files | shown | `C:\CloudDeployment\Logs\EnvironmentValidatorFull.<date>.log` on the node that ran the validation. It logs `Run network validator [Test-NwkValidator_StorageVlanFor2NodeSwitchLessDeployment]`, followed by the detail, for example `Found [ 1 ] storage VLANID in the configuration: 711`. When the deployment isn't a 2-node switchless deployment, it logs `Not a 2-node switchless deployment. Skip the VLANID check.` instead. |

---

### Failure: No Storage VLAN IDs Provided

**Error Message:**
```text
No storageNetworks section or valid storage VLANID info provided in the configuration.
```

**Root Cause:** The deployment configuration is missing the storageNetworks section or does not contain valid storage VLAN ID information. For 2-node switchless deployments, VLAN IDs are required to properly tag and isolate storage traffic.

#### Remediation Steps

##### Add Storage VLAN Configuration

1. Identify how many storage adapters are in your storage intent:

   - Check your deployment configuration for the storage intent definition
   - Count the number of adapters defined for storage
   - Or run the read-only command in step 1 of [Failure: VLAN Count Does Not Match Adapter Count](#failure-vlan-count-does-not-match-adapter-count). For this failure it shows `Storage VLAN IDs: 0 ()`, and `Storage adapters` shows how many VLAN IDs to add.

2. Update your deployment configuration file to include storage VLAN IDs:

   **Example configuration (JSON format):**
   ```json
   {
       "storageNetworks": [
           {
               "name": "Storage1",
               "networkAdapterName": "Ethernet 2",
               "vlanId": 711
           },
           {
               "name": "Storage2",
               "networkAdapterName": "Ethernet 3",
               "vlanId": 712
           }
       ],
       "intents": [
           {
               "name": "StorageIntent",
               "trafficType": ["Storage"],
               "adapter": ["Ethernet 2", "Ethernet 3"]
           }
       ]
   }
   ```

3. Ensure the number of VLAN IDs matches the number of storage adapters:
   - 2 storage adapters → 2 VLAN IDs required
   - 4 storage adapters → 4 VLAN IDs required

4. Use unique VLAN IDs for each storage adapter:
   - Do not reuse the same VLAN ID for multiple adapters
   - Use VLANs that are configured on your network infrastructure (if applicable)
   - Recommended range: 700-799 for storage traffic

5. Retry the deployment with the updated configuration.

---

### Failure: VLAN Count Does Not Match Adapter Count

**Error Message:**
```text
Found [ 1 ] storage VLANID in the configuration: 711
```
(When there are 2 storage adapters but only 1 VLAN ID provided)

**Root Cause:** The number of storage VLAN IDs provided in the configuration does not match the number of storage adapters. Each storage adapter in a 2-node switchless deployment requires its own VLAN ID.

#### Remediation Steps

1. Check how many storage adapters are defined in your storage intent. The validator counts them in the deployment configuration, not in the Network ATC intents on the nodes, which the deployment creates only after validation. Each validation run saves this configuration as `C:\Deployment\Unattended.json` on one of the nodes. Run this on either node. It only reads the file:

   ```powershell
   $configFile = 'C:\Deployment\Unattended.json'
   if (Test-Path -Path $configFile -PathType Leaf) {
       $config = Get-Content -Path $configFile -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
       $deploymentData = $config.scaleUnits[0].deploymentData
       $hostNetwork = $deploymentData.hostNetwork
       # The validator matches the Storage traffic type case-sensitively, so -ccontains does too
       $storageAdapters = @($hostNetwork.intents | Where-Object { $_.trafficType -ccontains 'Storage' } | ForEach-Object { $_.adapter })
       $storageVlanIds = @($hostNetwork.storageNetworks.vlanId | Select-Object -Unique)
       Write-Output "Switchless: $($hostNetwork.storageConnectivitySwitchless -eq $true), nodes: $(@($deploymentData.physicalNodes).Count)"
       Write-Output "Storage adapters: $($storageAdapters.Count) ($($storageAdapters -join ', '))"
       Write-Output "Storage VLAN IDs: $($storageVlanIds.Count) ($($storageVlanIds -join ','))"
   } else {
       Write-Output 'DEPLOYMENT_CONFIG_NOT_FOUND'
   }
   ```

   For the error above, with two storage adapters, the output looks like this:

   ```text
   Switchless: True, nodes: 2
   Storage adapters: 2 (Ethernet 2, Ethernet 3)
   Storage VLAN IDs: 1 (711)
   ```

   `Storage VLAN IDs` shows the same count and IDs as the error message. You need one VLAN ID for each adapter that `Storage adapters` lists, so two in this example.

   The first line shows the two values the validator uses to decide whether to run this check: `storageConnectivitySwitchless` in the `hostNetwork` section, and the number of nodes in `physicalNodes`. The validator doesn't read the Network ATC intents for this, so `Get-NetIntent` can show `IsSwitchlessIntentSet` as `False` on a switchless deployment.

   If the output is `DEPLOYMENT_CONFIG_NOT_FOUND`, run the command on the other node. If neither node has the file, if the first line isn't `Switchless: True, nodes: 2`, or if `Storage VLAN IDs` doesn't match the error message, the file is from a different validation run. Stop, and count the adapters in the storage intent of the deployment configuration you submitted instead. If `Storage adapters` is `0`, no intent in the configuration has the traffic type `Storage`, spelled exactly like that, so adding VLAN IDs won't fix this failure. Stop, and define the storage intent in the configuration first.

2. Update the storageNetworks section to provide one VLAN ID per adapter:

   **Example: 2 adapters require 2 VLAN IDs (the `Storage2` entry is the one added)**
   ```json
   {
       "storageNetworks": [
           {
               "name": "Storage1",
               "networkAdapterName": "Ethernet 2",
               "vlanId": 711
           },
           {
               "name": "Storage2",
               "networkAdapterName": "Ethernet 3",
               "vlanId": 712
           }
       ]
   }
   ```

3. Ensure VLAN IDs are unique:
   - Each adapter must have a different VLAN ID. The validator counts each VLAN ID once, so an ID used for two adapters counts as one.
   - Do not use the same VLAN ID for multiple adapters in switchless deployments

4. Retry the deployment with the updated configuration.

### Verify the fix

After you correct the configuration, run the deployment validation again. Then check the result on the node that ran it:

1. Run the command in step 1 of [Failure: VLAN Count Does Not Match Adapter Count](#failure-vlan-count-does-not-match-adapter-count). `Storage adapters` and `Storage VLAN IDs` now show the same count, for example `Storage adapters: 2 (Ethernet 2, Ethernet 3)` and `Storage VLAN IDs: 2 (711,712)`.
2. Run the command in [Where this failure appears](#where-this-failure-appears). Its time is now later than the failed run, and it shows `SUCCESS`, for example:

   ```text
   <date> <time>Z SUCCESS Found [ 2 ] storage VLANID in the configuration: 711,712
   ```

If it still shows `FAILURE` with the new time, compare its detail with the counts from step 1 again. If the counts are equal and the check still fails, collect `C:\CloudDeployment\Logs\EnvironmentValidatorFull.<date>.log` from that node and open a support request.

---

## Additional Information

### Why VLANs are Required for 2-Node Switchless

In 2-node switchless deployments:
- Storage adapters connect directly between the two nodes (no switch)
- VLANs are used to create logical network separation
- Each adapter pair (node1-adapter1 ↔ node2-adapter1) uses a unique VLAN
- This prevents network loops and ensures proper traffic isolation

### VLAN Configuration Example

For a 2-node switchless cluster with 2 storage adapters:

| Node | Adapter | VLAN ID | Connects To |
|------|---------|---------|-------------|
| NODE1 | Ethernet 2 | 711 | NODE2 Ethernet 2 (VLAN 711) |
| NODE1 | Ethernet 3 | 712 | NODE2 Ethernet 3 (VLAN 712) |
| NODE2 | Ethernet 2 | 711 | NODE1 Ethernet 2 (VLAN 711) |
| NODE2 | Ethernet 3 | 712 | NODE1 Ethernet 3 (VLAN 712) |

### Recommended VLAN ID Ranges

| Purpose | Recommended Range | Example |
|---------|------------------|---------|
| Storage (switchless) | 700-799 | 711, 712, 713, 714 |
| Management | 1-99 | 1, 10, 50 |
| Compute/VM | 100-699 | 100, 200, 300 |

### Storage Network Configuration File Example

Complete example for 2-node switchless with 4 storage adapters:

```json
{
    "clusterPattern": "Standard",
    "storageConnectivitySwitchless": true,
    "storageNetworks": [
        {
            "name": "Storage1",
            "networkAdapterName": "Ethernet 2",
            "vlanId": 711
        },
        {
            "name": "Storage2",
            "networkAdapterName": "Ethernet 3",
            "vlanId": 712
        },
        {
            "name": "Storage3",
            "networkAdapterName": "Ethernet 4",
            "vlanId": 713
        },
        {
            "name": "Storage4",
            "networkAdapterName": "Ethernet 5",
            "vlanId": 714
        }
    ],
    "intents": [
        {
            "name": "ManagementIntent",
            "trafficType": ["Management"],
            "adapter": ["Ethernet", "Ethernet 1"]
        },
        {
            "name": "StorageIntent",
            "trafficType": ["Storage"],
            "adapter": ["Ethernet 2", "Ethernet 3", "Ethernet 4", "Ethernet 5"]
        }
    ]
}
```

### When This Validation Applies

This validator only runs when **ALL** of these conditions are met:
1. **Node count** = 2 (exactly 2 nodes in `physicalNodes` in the deployment configuration)
2. **Switchless** = true (`storageConnectivitySwitchless` is `true` in the `hostNetwork` section of the deployment configuration)
3. **Scenario** = Deployment

For other scenarios, this validation is skipped.

### Verifying VLAN Configuration

After deployment, verify VLANs are configured:

```powershell
# Check VLAN IDs on storage adapters
Get-NetAdapter | Where-Object { $_.Status -eq "Up" } | ForEach-Object {
    $vlan = Get-NetAdapterAdvancedProperty -Name $_.Name -RegistryKeyword "VlanID" -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Adapter = $_.Name
        VLANID = if ($vlan) { $vlan.DisplayValue } else { "None" }
        Status = $_.Status
    }
} | Format-Table -AutoSize
```

### Related Documentation

- [Network reference patterns](https://learn.microsoft.com/azure-stack/hci/plan/network-patterns-overview)
