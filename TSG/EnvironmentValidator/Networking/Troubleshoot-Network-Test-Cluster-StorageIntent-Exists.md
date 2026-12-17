# AzStackHci_Network_Test_Network_Cluster_StorageIntentExistence

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_Network_Cluster_StorageIntentExistence</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Add-Server</strong></td>
  </tr>
</table>

## Overview

This validator checks that a storage intent exists on the cluster before adding a new server. Storage intents are required for 2+ node Azure Local clusters to ensure proper storage network configuration. Without a storage intent, the new server cannot be added successfully.

## Requirements

The cluster must meet the following requirement:
1. At least one network intent must have `IsStorageIntentSet` equal to `True`

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about whether a storage intent was found. The `Source` field identifies the cluster name.

```json
{
  "Name": "AzStackHci_Network_Test_Network_Cluster_StorageIntentExistence",
  "DisplayName": "Test Storage intent should exists on current cluster",
  "Title": "Test Storage intent existence",
  "Status": 1,
  "Severity": 2,
  "Description": "Check if the storage intent is configured on the existing cluster",
  "Remediation": "Storage intent is required for 2+ nodes Azure Local cluster.\nPlease run below PowerShell cmdlet to add storage intent into the cluster:\n    Add-NetIntent\nCheck https://learn.microsoft.com/en-us/azure/azure-local/ for more information!",
  "TargetResourceID": "StorageIntent",
  "TargetResourceName": "StorageIntent",
  "TargetResourceType": "StorageIntent",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "MyCluster",
    "Resource": "AddNodeStorageIntentCheck",
    "Detail": "Storage Intent is not configured on the cluster MyCluster.",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Failure: Storage Intent Not Configured

**Error Message:**
```text
Storage Intent is not configured on the cluster MyCluster.
```

**Root Cause:** The cluster does not have a storage intent configured. Storage intents are required for 2+ node clusters to define which network adapters are used for storage traffic (SMB, iSCSI, or RDMA traffic for Storage Spaces Direct).

#### Remediation Steps

##### Step 1: Verify Current Intent Configuration

1. Check all existing intents on the cluster:

   ```powershell
   # List all intents
   Get-NetIntent | Select-Object IntentName, IsStorageIntentSet, IsManagementIntentSet, IsComputeIntentSet, NetAdapterNamesAsList
   ```

2. Check if any intent has storage traffic type:

   ```powershell
   # Check for storage traffic in any intent
   Get-NetIntent | Where-Object { $_.IsStorageIntentSet } |
       Select-Object IntentName, IsStorageIntentSet, NetAdapterNamesAsList
   ```

3. Verify intent status across nodes:

   ```powershell
   # Check intent status on all cluster nodes
   Get-NetIntentStatus | Select-Object Host, IntentName, IsStorageIntentSet |
       Format-Table -AutoSize
   ```

4. Run this read-only check. It prints one result on the first line, then the name of each storage intent it found:

   ```powershell
   & {
       try {
           $storageIntents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet -eq $true })
       }
       catch {
           Write-Output ('STORAGE_INTENT_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
           return
       }
       if ($storageIntents.Count -gt 0) {
           Write-Output 'STORAGE_INTENT_OK'
           foreach ($intent in $storageIntents) { Write-Output ('Storage intent: {0}' -f $intent.IntentName) }
       }
       else {
           Write-Output 'STORAGE_INTENT_MISSING'
       }
   }
   ```

   | Result | What it means | What to do |
   | --- | --- | --- |
   | `STORAGE_INTENT_OK` | `Get-NetIntent` lists at least one intent with `IsStorageIntentSet` equal to `True`. The validator doesn't read `Get-NetIntent`: it reads the `Get-NetIntentStatus` rows of the machines that are up, so when it failed, those rows are the likely reason. | Run the status check in [Step 4](#step-4-verify-storage-intent-creation), item 2. It checks what the validator reads. Go on to [Step 5](#step-5-retry-add-server-operation) only after it prints `STORAGE_INTENT_PROVISIONED`. |
   | `STORAGE_INTENT_MISSING` | No intent has `IsStorageIntentSet` equal to `True`. | Go to [Step 2](#step-2-determine-storage-network-design). |
   | `STORAGE_INTENT_CHECK_UNAVAILABLE` | `Get-NetIntent` failed, so the check couldn't read the intents. | Confirm that the Cluster service is running on this machine and run the check once more. If it prints this result again, contact Microsoft Support. |

##### Step 2: Determine Storage Network Design

Before adding a storage intent, determine your storage network design:

**Option A: Dedicated Storage Network**
- Separate physical adapters dedicated to storage traffic
- Recommended for high-performance workloads
- Example: eth2, eth3 for storage only

**Option B: Converged Network**
- Storage traffic shares adapters with other traffic types
- Recommended for most deployments
- Example: eth0, eth1 for management, compute, and storage

##### Step 3: Add Storage Intent

**Stop here and confirm.** The administrator who manages the cluster's network decides which design applies, Option A or Option B below, and adds the storage intent. Option B removes and re-creates an existing intent. On a cluster that intent belongs to the whole cluster, so removing and re-creating it changes it on every machine in the cluster at once. When the intent also carries management (and compute) traffic, every machine and its virtual machine traffic can lose its connection, so plan a maintenance window for the whole cluster. Option A adds a storage intent on dedicated adapters and doesn't change the existing intent. Done when the check in [Step 4](#step-4-verify-storage-intent-creation) prints `STORAGE_INTENT_OK`.

Choose the appropriate option based on your network design:

###### Option A: Add Dedicated Storage Intent

If you have dedicated storage adapters:

1. Identify the storage adapters on each node:

   ```powershell
   # Check adapters on all cluster nodes
   Get-NetAdapter | Where-Object { $_.Status -eq "Up" }
   ```

2. Make sure you have a dedicated storage intent:

   If you accidentally removed the storage intent that was provisioned during the Azure Local deployment time, or your current Azure Local cluster is a single node cluster, you could add it back using **Set-StorageNetworkIntent** cmdlet. [Add a node on Azure Local](https://learn.microsoft.com/azure/azure-local/manage/add-server#add-a-node) shows an example.

###### Option B: Add Storage to Existing Intent (Converged)

If storage should share adapters with other traffic, you will need to remove current intent and re-create the intent with adding an additional "-Storage" option. On a cluster, removing and re-creating the intent changes it on every machine at once, so every machine can lose its connection if the intent carries management traffic. Plan a maintenance window for the whole cluster. Before you remove the intent, save its settings so you can re-create it as it was: on the machine itself, run `powershell.exe -NoProfile -Command "Get-NetIntent | ConvertTo-Json -Depth 5"` and keep a copy of the output on another machine. This runs the save in Windows PowerShell 5.1, also when you start it from PowerShell 7. Only there does the JSON include the intent's override settings (adapter, QoS, switch and IP overrides) and every storage VLAN; PowerShell 7 writes each override as a type name that starts with `FabricManager.`, and a list view shows them only as type names or cuts them short. Before you go on, check that the copy shows override values, not `FabricManager.` type names. Also confirm that you can reach every machine without its network, at its console or through its baseboard management controller (BMC). If re-creating the intent fails, re-create it with the saved settings from the console. If that fails too, contact Microsoft Support. If you can't save the settings or reach every machine without the network, don't remove the intent: contact Microsoft Support.

##### Step 4: Verify Storage Intent Creation

1. Confirm the storage intent exists. This is the same read-only check as in Step 1:

   ```powershell
   & {
       try {
           $storageIntents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet -eq $true })
       }
       catch {
           Write-Output ('STORAGE_INTENT_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
           return
       }
       if ($storageIntents.Count -gt 0) {
           Write-Output 'STORAGE_INTENT_OK'
           foreach ($intent in $storageIntents) { Write-Output ('Storage intent: {0}' -f $intent.IntentName) }
       }
       else {
           Write-Output 'STORAGE_INTENT_MISSING'
       }
   }
   ```

   | Result | What to do |
   | --- | --- |
   | `STORAGE_INTENT_OK` | Continue with item 2 below. |
   | `STORAGE_INTENT_MISSING` | Go back to [Step 3](#step-3-add-storage-intent) once. If it still prints `STORAGE_INTENT_MISSING` after that, contact Microsoft Support. |
   | `STORAGE_INTENT_CHECK_UNAVAILABLE` | Contact Microsoft Support. |

2. Check that every storage intent is provisioned on every machine in the cluster. This check is read-only. It prints one result on the first line, then each machine that isn't ready:

   ```powershell
   & {
       try {
           $intentNames = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet -eq $true } | ForEach-Object { "$($_.IntentName)" })
           $machines = @(Get-ClusterNode -ErrorAction Stop | ForEach-Object { "$($_.Name)" })
           $status = @(Get-NetIntentStatus -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet -eq $true })
       }
       catch {
           Write-Output ('STORAGE_INTENT_STATUS_UNAVAILABLE: {0}' -f $_.Exception.Message)
           return
       }
       if ($intentNames.Count -eq 0 -or $machines.Count -eq 0) {
           Write-Output ('STORAGE_INTENT_STATUS_UNAVAILABLE: found {0} storage intent(s) and {1} cluster machine(s).' -f $intentNames.Count, $machines.Count)
           return
       }
       $problems = @()
       foreach ($machine in $machines) {
           foreach ($intentName in $intentNames) {
               $rows = @($status | Where-Object { "$($_.Host)" -eq $machine -and "$($_.IntentName)" -eq $intentName })
               $bad = @($rows | Where-Object { "$($_.ConfigurationStatus)" -ne 'Success' -or "$($_.ProvisioningStatus)" -ne 'Completed' })
               if ($rows.Count -eq 0) {
                   $problems += ('Intent {0} on {1}: no status reported' -f $intentName, $machine)
               }
               elseif ($bad.Count -gt 0) {
                   $problems += ('Intent {0} on {1}: ConfigurationStatus {2}, ProvisioningStatus {3}' -f $intentName, $machine, $bad[0].ConfigurationStatus, $bad[0].ProvisioningStatus)
               }
           }
       }
       if ($problems.Count -eq 0) {
           Write-Output ('STORAGE_INTENT_PROVISIONED: {0} storage intent(s) report ConfigurationStatus Success and ProvisioningStatus Completed on all {1} cluster machine(s).' -f $intentNames.Count, $machines.Count)
       }
       else {
           Write-Output 'STORAGE_INTENT_NOT_READY'
           $problems | ForEach-Object { Write-Output $_ }
       }
   }
   ```

   | Result | What to do |
   | --- | --- |
   | `STORAGE_INTENT_PROVISIONED` | Continue with item 3 below. |
   | `STORAGE_INTENT_NOT_READY` | Provisioning can take several minutes. Run the check again after 5 minutes, up to 3 times. If it still prints this result, follow [Troubleshoot-Network-Test-Cluster-Intent-Status](./Troubleshoot-Network-Test-Cluster-Intent-Status.md) for the machines it lists. |
   | `STORAGE_INTENT_STATUS_UNAVAILABLE` | Run the check once more. If it prints this result again, contact Microsoft Support. |

3. Verify storage network connectivity. This step checks only the address pairs you ping, so ping every pair: from each storage IP address on this machine, ping the storage IP address on the same subnet of every other machine in the cluster. To list the addresses of every machine on every cluster network, run `Get-ClusterNetworkInterface | Sort-Object Network, Node | Format-Table Node, Network, Address -AutoSize`.

   ```powershell
   # Check storage adapter IP
   ipconfig /all
   # ping the storage IP to each other
   ping "<storage IP on the other node>" -S "<storage IP on current node>"

   ```

   | Result | What to do |
   | --- | --- |
   | Every ping prints `Reply from <storage IP on the other node>` | Go to [Step 5](#step-5-retry-add-server-operation). |
   | A ping prints `Request timed out`, `Destination host unreachable`, or `General failure` | Storage traffic doesn't reach that machine. Check the storage adapters, VLANs, and cabling, and follow [Troubleshoot-Network-Test-Cluster-Intent-Status](./Troubleshoot-Network-Test-Cluster-Intent-Status.md). Don't retry the Add-Server operation until every ping gets replies. If a ping still fails, contact Microsoft Support. |

##### Step 5: Retry Add-Server Operation

**Operator action.** After the checks in Step 4 print `STORAGE_INTENT_OK` and `STORAGE_INTENT_PROVISIONED`, and every storage ping in Step 4 gets replies, the administrator retries the Add-Server operation in the Azure portal, or with the PowerShell command that started it. Done when the Add-Server operation passes this validator.

---

## Additional Information

### Why Storage Intent is Required

For 2+ node Azure Local clusters, storage intents are required to:
1. **Define storage network paths** - Specifies which adapters handle storage traffic
2. **Enable Storage Spaces Direct** - Required for distributed storage
3. **Optimize storage performance** - Ensures proper QoS and traffic isolation
4. **Enable RDMA** - Configures RDMA for high-performance storage

### Common Storage Network Designs

| Design | Description | Traffic Types | Adapters |
|--------|-------------|---------------|----------|
| **Dedicated Storage** | Separate adapters for storage | Storage only | eth2, eth3 |
| **Fully Converged** | All traffic on same adapters | Management, Compute, Storage | eth0, eth1 |

### Checking Storage Intent Configuration

```powershell
# View all storage-related configuration
Get-NetIntent

# Check storage adapter IPs
Get-NetIPAddress
# or
ipconfig /all
```

### Single-Node Clusters

**Note**: Single-node clusters do not require a storage intent. This validator only applies when adding a server to an existing cluster (making it 2+ nodes).

### Storage Network Requirements

When creating a storage intent, ensure:
1. **Adapters support RDMA** (if using RDMA)
2. **Sufficient bandwidth** (10Gbps+ recommended)
3. **Dedicated VLAN**
4. **Consistent configuration** across all nodes
5. **IP addressing planned** for storage network

### Troubleshooting Intent Provisioning

If the intent fails to provision:
1. Check adapter status (see Cluster Intent Status TSG)
2. Verify driver compatibility
3. Check for VMSwitch conflicts
4. Review Network ATC logs

### Best Practices

1. **Plan storage network design** before creating intents
2. **Use RDMA-capable adapters** for best performance
3. **Separate storage traffic** from other traffic when possible
4. **Document network configuration** for future reference
5. **Test storage connectivity** after creating intent
6. **Monitor intent status** regularly

### Related Documentation

- [Network ATC overview](https://learn.microsoft.com/en-us/azure/azure-local/concepts/network-atc-overview)
- [Host network requirements](https://learn.microsoft.com/azure-stack/hci/concepts/host-network-requirements)
- [Add servers to an Azure Local cluster](https://learn.microsoft.com/azure-stack/hci/manage/add-server)
