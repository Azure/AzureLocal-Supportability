# AzStackHci_Network_Test_NetworkIntentRequirement

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_NetworkIntentRequirement</strong></td>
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

This validator checks that Rack Aware clusters have exactly one storage-only intent defined. Rack Aware deployments require a dedicated storage intent to ensure proper storage network configuration across racks.

### How the check works

- **When it runs.** Only during deployment validation. Add node, upgrade, and update readiness checks don't run it.
- **What it reads.** The network intents in your deployment configuration: the intents on the **Networking** tab of a portal deployment, the `intentList` parameter of an ARM template deployment, or `scaleUnits[0].deploymentData.hostNetwork.intents` in a deployment answer file. Each intent has a `name`, a `trafficType` list, and an `adapter` list. During a deployment, the check doesn't read the intents that Network ATC has on the machines (`Get-NetIntent`).
- **What counts as storage-only.** An intent whose `trafficType` list contains `Storage` and contains neither `Management` nor `Compute`. The check compares these names exactly, so `storage` in lowercase doesn't count as `Storage`.

## Requirements

For Rack Aware clusters:
1. Exactly one storage-only intent must be defined (TrafficType contains "Storage" only, without "Management" or "Compute")

For Standard or Stretch clusters:
- This validation is skipped (not applicable)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about storage intent configuration.

```json
{
  "Name": "AzStackHci_Network_Test_NetworkIntentRequirement",
  "DisplayName": "Test host network intent requirements for Rack Aware cluster",
  "Title": "Test host network intent requirements for Rack Aware cluster",
  "Status": 1,
  "Severity": 2,
  "Description": "Test that only one storage-only intent is present for Rack Aware cluster",
  "Remediation": "",
  "TargetResourceID": "NetworkIntentRequirement",
  "TargetResourceName": "NetworkIntentRequirement",
  "TargetResourceType": "NetworkIntentRequirement",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "<ComputerName>",
    "Resource": "NetworkIntentRequirement",
    "Detail": "No storage-only intent is present for Rack Aware cluster.",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Failure: No Storage-Only Intent for Rack Aware Cluster

**Error Message:**
```text
No storage-only intent is present for Rack Aware cluster.
```

**Root Cause:** The Rack Aware cluster deployment is missing a dedicated storage-only intent. Rack Aware clusters require a storage-only intent to ensure proper storage traffic isolation and routing across racks.

#### Remediation Steps

##### Verify Current Intent Configuration

1. Check existing intents in the deployment configuration. For a portal deployment, review the intents on the **Networking** tab. For a file, run this in the folder that holds your ARM template parameters file (`azuredeploy.parameters.json`), or change the first line to point at your parameters file or deployment answer file. It reads the intents the same way the check does and applies the same storage-only rule:

   ```powershell
   $configFile = '.\azuredeploy.parameters.json'
   $config = Get-Content -Path $configFile -Raw | ConvertFrom-Json
   if ($config.parameters) {
       $intents = @($config.parameters.intentList.value)
   } else {
       $intents = @($config.scaleUnits[0].deploymentData.hostNetwork.intents)
   }
   $report = foreach ($intent in $intents) {
       $types = @($intent.trafficType)
       [pscustomobject]@{
           Name        = $intent.name
           TrafficType = $types -join ', '
           Adapter     = @($intent.adapter) -join ', '
           StorageOnly = ($types -ccontains 'Storage') -and ($types -cnotcontains 'Management') -and ($types -cnotcontains 'Compute')
       }
   }
   $report | Format-Table -AutoSize
   "Storage-only intents: $(@($report | Where-Object StorageOnly).Count)"
   ```

   Example output for the configuration above:

   ```text
   Name                       TrafficType                  Adapter              StorageOnly
   ----                       -----------                  -------              -----------
   Compute_Management_Storage Management, Compute, Storage Ethernet, Ethernet 2       False


   Storage-only intents: 0
   ```

   - No table and `Storage-only intents: 0`: the file has no intents where the check looks (`parameters.intentList.value` in a parameters file, `scaleUnits[0].deploymentData.hostNetwork.intents` in an answer file). Check that the first line points at the file you deploy with.
   - `Storage-only intents: 0` under a table: continue with [Add Storage-Only Intent](#add-storage-only-intent).
   - `Storage-only intents: 2` or more: go to [Failure: Multiple Storage-Only Intents for Rack Aware Cluster](#failure-multiple-storage-only-intents-for-rack-aware-cluster).
   - `Storage-only intents: 1`: the configuration meets the requirement. If the check still failed, make sure this file is the configuration the deployment used.

2. If intents are already created on the machines, for example by an earlier deployment attempt, you can list them. `Get-NetIntent` objects don't have `TrafficType` or `Adapter` properties; Network ATC reports the traffic types as `IsManagementIntentSet`, `IsComputeIntentSet`, and `IsStorageIntentSet`, and the adapters as `NetAdapterNamesAsList`:

   ```powershell
   Get-NetIntent | ForEach-Object {
       [pscustomobject]@{
           IntentName  = $_.IntentName
           Management  = $_.IsManagementIntentSet
           Compute     = $_.IsComputeIntentSet
           Storage     = $_.IsStorageIntentSet
           StorageOnly = $_.IsStorageIntentSet -and -not $_.IsManagementIntentSet -and -not $_.IsComputeIntentSet
           Adapters    = @($_.NetAdapterNamesAsList) -join ', '
       }
   } | Format-Table -AutoSize
   ```

   Example output for a cluster that has a converged intent:

   ```text
   IntentName               Management Compute Storage StorageOnly Adapters
   ----------               ---------- ------- ------- ----------- --------
   ManagementComputeStorage       True    True    True       False Ethernet, Ethernet 2
   ```

   The deployment check doesn't read these intents. Fix the deployment configuration (next section); changing the intents on the machines doesn't change the check's result.

##### Add Storage-Only Intent

For Rack Aware deployments, create a dedicated storage-only intent:

1. Identify adapters to use for storage traffic:
   - Use high-speed adapters (10Gbps+, preferably 25Gbps or higher)
   - Use RDMA-capable adapters if possible
   - Ensure adapters are available on all nodes

2. Add the storage-only intent to your deployment configuration:

   **During deployment (before cluster creation):**
   - Update your deployment configuration file or parameters
   - Add a storage-only intent definition

   **Example intent configuration:**
   ```powershell
   # Example: Storage-only intent for Rack Aware cluster
   $storageIntent = @{
       Name = "StorageIntent"
       Adapter = @("Ethernet 2", "Ethernet 3")  # Replace with your storage adapter names
       TrafficType = @("Storage")
   }
   ```

3. If using deployment configuration files (JSON/YAML), add the storage intent:

   **Example JSON configuration:**
   ```json
   {
       "intents": [
           {
               "name": "ManagementComputeIntent",
               "trafficType": ["Management", "Compute"],
               "adapter": ["Ethernet", "Ethernet 2"]
           },
           {
               "name": "StorageIntent",
               "trafficType": ["Storage"],
               "adapter": ["Ethernet 3", "Ethernet 4"]
           }
       ]
   }
   ```

   This is the `hostNetwork.intents` list of a deployment answer file. In an ARM template parameters file, the same list is the `value` of the `intentList` parameter. Write the traffic type names exactly as shown, with a capital first letter.

4. Don't add the storage intent with `Add-NetIntent`. The deployment creates the intents from the deployment configuration, and the check reads the configuration, so an intent added on the machines doesn't change its result.

##### Retry Deployment

After adding the storage-only intent to your deployment configuration, retry the deployment operation.

---

### Failure: Multiple Storage-Only Intents for Rack Aware Cluster

**Error Message:**
```text
More than 1 storage-only intents are present for Rack Aware cluster.
```

**Root Cause:** The deployment configuration includes more than one storage-only intent. Rack Aware clusters should have exactly one storage-only intent.

#### Remediation Steps

1. Review your deployment configuration to identify all storage-only intents.

2. Determine which storage intent should be used and remove the others from your deployment configuration.

3. Update the deployment configuration to include only one storage-only intent.

4. Retry the deployment operation.

---

## Additional Information

### Understanding Rack Aware Clusters

Rack Aware clusters are designed for:
- **Multi-rack deployments** where cluster nodes span multiple physical racks
- **Fault domain awareness** based on rack placement
- **Improved resilience** by distributing resources across racks

### Why Storage-Only Intent is Required for Rack Aware

Rack Aware clusters require a dedicated storage-only intent because:
1. **Cross-rack storage traffic** must be properly routed
2. **Storage network isolation** prevents interference from other traffic
3. **Performance optimization** for storage across rack boundaries
4. **Fault tolerance** ensures storage connectivity even if a rack has issues

### Network Intent Patterns for Rack Aware

**Recommended pattern for Rack Aware:**

| Intent Name | Traffic Types | Adapters | Purpose |
|------------|---------------|----------|---------|
| ManagementComputeIntent | Management, Compute | eth0, eth1 | Management and VM traffic |
| StorageIntent | Storage | eth2, eth3 | Dedicated storage traffic |

**Not recommended (converged):**

| Intent Name | Traffic Types | Adapters | Issue |
|------------|---------------|----------|-------|
| ConvergedIntent | Management, Compute, Storage | eth0, eth1 | Not allowed for Rack Aware |

### Comparing Cluster Patterns

| Cluster Pattern | Storage Intent Requirement |
|----------------|---------------------------|
| **Standard** | Storage can be converged or dedicated (no requirement) |
| **Stretch** | Storage can be converged or dedicated (no requirement) |
| **Rack Aware** | Must have exactly one storage-only intent (not converged) |

### Checking Cluster Pattern

To verify your cluster pattern:

```powershell
# Check cluster configuration
# The cluster pattern is typically defined during deployment configuration
# Check your deployment parameters or configuration file
```

### Storage-Only Intent Validation

In the deployment configuration, a storage-only intent must:
- **Include** "Storage" in TrafficType
- **Exclude** "Management" from TrafficType
- **Exclude** "Compute" from TrafficType

To check the intents that Network ATC has on a machine, for example after deployment, use the Network ATC properties. `Get-NetIntent` has no `TrafficType` property:

```powershell
# Validate which intents are storage-only
foreach ($intent in @(Get-NetIntent)) {
    $isStorageOnly = $intent.IsStorageIntentSet -and
                     (-not $intent.IsManagementIntentSet) -and
                     (-not $intent.IsComputeIntentSet)

    if ($isStorageOnly) {
        Write-Host "✓ Intent '$($intent.IntentName)' is storage-only" -ForegroundColor Green
    } else {
        Write-Host "✗ Intent '$($intent.IntentName)' is NOT storage-only" -ForegroundColor Red
        Write-Host "  Management: $($intent.IsManagementIntentSet)  Compute: $($intent.IsComputeIntentSet)  Storage: $($intent.IsStorageIntentSet)"
    }
}
```

Expected output on a Rack Aware cluster deployed with the recommended pattern:

```text
✗ Intent 'ManagementComputeIntent' is NOT storage-only
  Management: True  Compute: True  Storage: False
✓ Intent 'StorageIntent' is storage-only
```

### Related Documentation

- [Manage Network ATC](https://learn.microsoft.com/azure-stack/hci/manage/manage-network-atc)
