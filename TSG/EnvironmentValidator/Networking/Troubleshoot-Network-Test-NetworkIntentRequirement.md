<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzStackHci_Network_Test_NetworkIntentRequirement"
  }
}
-->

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
  <tr>
    <th style="text-align:left;">Validator</th>
    <td><code>Invoke-AzStackHciNetworkValidation</code>, test <code>Test-NwkValidator_NetworkIntentRequirement</code></td>
  </tr>
</table>

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Where this failure appears](#where-this-failure-appears)
- [Troubleshooting Steps](#troubleshooting-steps)
  - [Review Environment Validator Output](#review-environment-validator-output)
  - [Failure: No Storage-Only Intent for Rack Aware Cluster](#failure-no-storage-only-intent-for-rack-aware-cluster)
  - [Failure: Multiple Storage-Only Intents for Rack Aware Cluster](#failure-multiple-storage-only-intents-for-rack-aware-cluster)
- [Additional Information](#additional-information)

## Overview

This validator checks that Rack Aware clusters have exactly one storage-only intent defined. Rack Aware deployments require a dedicated storage intent to ensure proper storage network configuration across racks.

A network intent tells Network ATC how to use a set of physical adapters: which traffic types they carry (`Management`, `Compute`, `Storage`).

**Quick answer:** In the deployment configuration of a Rack Aware cluster, define one intent for `Management` and `Compute` and one intent for `Storage` only (see [Add Storage-Only Intent](#add-storage-only-intent)), then run the deployment validation again.

- **Impact:** Deployment validation fails, so the deployment can't start until you fix the configuration. The cluster isn't deployed yet, so no workloads are affected.
- **Who fixes it:** Whoever owns the deployment configuration (the portal settings or the ARM template parameters). One change to the configuration fixes it for every machine; there's nothing to change on each machine.
- **Not a hardware issue:** The check reads only the configuration, so no hardware vendor action is needed.
- **Time to fix:** A configuration edit and a new validation run. Validation typically takes about 15 minutes for one or two machines and longer for bigger deployments (see [Deploy a rack aware cluster from the Azure portal](https://learn.microsoft.com/azure/azure-local/deploy/rack-aware-cluster-deploy-portal)).

### How the check works

- **When it runs.** Only during deployment validation. Add node, upgrade, and update readiness checks don't run it.
- **What it reads.** The network intents in your deployment configuration: the intents on the **Networking** tab of a portal deployment, the `intentList` parameter of an ARM template deployment, or `scaleUnits[0].deploymentData.hostNetwork.intents` in a deployment answer file. Each intent has a `name`, a `trafficType` list, and an `adapter` list. When you deploy from the Azure portal or an ARM template, or run the check with an answer file, it doesn't read the intents that Network ATC has on the machines (`Get-NetIntent`).
- **What counts as storage-only.** An intent whose `trafficType` list contains `Storage` and contains neither `Management` nor `Compute`. The check compares these names exactly, so `storage` in lowercase doesn't count as `Storage`.
- **When it fails.** Only when the cluster pattern, the cluster type chosen for the deployment, is `RackAware`: it fails when no intent is storage-only, or when more than one is. For any other pattern (`Standard`, `Stretch`), it reports success with the detail `This is not a RackAware cluster, so skip the storage intent requirement check.`
- **What it doesn't check.** Adapter names, adapter speeds, and the storage networks (VLANs).

## Requirements

For Rack Aware clusters:
1. Exactly one storage-only intent must be defined (TrafficType contains "Storage" only, without "Management" or "Compute")

For Standard or Stretch clusters:
- This validation is skipped (not applicable)

## Where this failure appears

During a deployment, the check runs on the first machine (the seed machine, where the deployment runs), so look for its result there.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on a node | shown | The log search in [Verify Current Intent Configuration](#verify-current-intent-configuration) prints the intents and the cluster pattern the check read, then the result line, for example `No storage-only intent is present for Rack Aware cluster. Test is failed.` Running `Invoke-AzStackHciNetworkValidation` with `-ClusterPattern RackAware` against a deployment answer file returns the result with `Status` `FAILURE` and the same detail (see [Retry Deployment](#retry-deployment)). |
| Azure portal | absent | Not characterized. A portal deployment lists failed validation tasks on its **Validation** tab; how this check's detail appears there was not characterized. |
| Windows event logs | shown | Applications and Services Logs > **AzStackHciEnvironmentChecker**: Event ID **17205** (Warning, source `AzStackHciEnvironmentChecker/Telemetry`) carries the result as JSON, with the check name `AzStackHci_Network_Test_NetworkIntentRequirement`, `Status` 1, and the detail. Event ID **17203** (Warning, source `AzStackHciEnvironmentChecker/Operational`) carries the text `No storage-only intent is present for Rack Aware cluster. Test is failed.` or `More than 1 storage-only intents are present for Rack Aware cluster. Test is failed.` |
| Cluster logs (`Get-ClusterLog`) | not evident | The check reads only the deployment configuration and makes no failover cluster call. `Get-ClusterLog` doesn't collect the **AzStackHciEnvironmentChecker** log, where the check writes its events. |
| Windows Failover Cluster Manager | not evident | The check reads only the deployment configuration, so no cluster node, role, resource, or network changes state because of it. |
| Windows Admin Center (standalone) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files | shown | `AzStackHciEnvironmentChecker.log` has a `[WARNING]` line from `Test-NwkValidator_NetworkIntentRequirement` with the detail, after lines that show what the check read: `Parameter: AtcHostIntents = ...` and `Parameter: ClusterPattern = "RackAware"`. `AzStackHciEnvironmentReport.json` lists the result under `Network`. On the first machine, look in `C:\CloudDeployment\Logs` and in the `MASLogs` folder under `$env:LocalRootFolderPath`; the commands in this article search both. A run you start yourself writes them to `$HOME\.AzStackHci`. |

`absent` marks a surface that was not characterized; it is not proof that the failure does not appear there.

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON: the message of Event ID 17205, or the `Network` section of `AzStackHciEnvironmentReport.json`. Check the `AdditionalData.Detail` field for information about storage intent configuration. `"Status": 1` means `FAILURE`, and `"Severity": 2` means `Critical`.

To read the latest events the check wrote, run this in an elevated Windows PowerShell session on the first machine:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'AzStackHciEnvironmentChecker'; Id = 17203, 17205 } -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -match 'NetworkIntentRequirement|storage-only intent' } |
    Select-Object -First 2 -Property TimeCreated, Id, LevelDisplayName, Message |
    Format-List
```

It prints nothing if the check didn't write events on this machine; then use the log search in [Verify Current Intent Configuration](#verify-current-intent-configuration). The Event ID 17205 message and the report hold the result as JSON (some fields omitted here):

```json
{
  "Name": "AzStackHci_Network_Test_NetworkIntentRequirement",
  "DisplayName": "Test host network intent requirements for Rack Aware cluster",
  "Title": "Test host network intent requirements for Rack Aware cluster",
  "Status": 1,
  "Severity": 2,
  "Description": "Test that only one storage-only intent is present for Rack Aware cluster",
  "Remediation": null,
  "TargetResourceID": "NetworkIntentRequirement",
  "TargetResourceName": "NetworkIntentRequirement",
  "TargetResourceType": "NetworkIntentRequirement",
  "Timestamp": "\/Date(1764580502000)\/",
  "AdditionalData": {
    "Source": "NODE01",
    "Resource": "NetworkIntentRequirement",
    "Detail": "No storage-only intent is present for Rack Aware cluster.",
    "Status": "FAILURE",
    "TimeStamp": "12/01/2025 09:15:02"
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

Common ways to get here:
- The configuration has one intent that carries `Management`, `Compute`, and `Storage` together, for example a parameters file copied from a sample that defines a single intent.
- The storage intent also carries `Management` or `Compute`.
- The storage traffic type is written in a different case, such as `storage`.

#### Remediation Steps

##### Verify Current Intent Configuration

1. See what the check read. On the first machine, run this in an elevated Windows PowerShell session. It finds the most recent run of the check in the Environment Checker logs, by the time logged at the start of each run, and prints that part of the log:

   ```powershell
   $logFolders = @('C:\CloudDeployment\Logs', (Join-Path $HOME '.AzStackHci'))
   if ($env:LocalRootFolderPath) { $logFolders += Join-Path $env:LocalRootFolderPath 'MASLogs' }
   $marker = 'Parameters used for current validator: [ Test-NwkValidator_NetworkIntentRequirement ]'
   $hits = @(Get-ChildItem -Path $logFolders -Filter 'AzStackHciEnvironmentChecker*.log' -ErrorAction SilentlyContinue |
       Select-String -SimpleMatch -Pattern $marker)
   $runs = @(foreach ($hit in $hits) {
       $time = [datetime]::MinValue
       if ($hit.Line -match '^\[(.+?)\]' -and
           [datetime]::TryParseExact($Matches[1], 'G', [Globalization.CultureInfo]::CurrentCulture, [Globalization.DateTimeStyles]::None, [ref]$time)) {
           [pscustomobject]@{ Time = $time; Path = $hit.Path; LineNumber = $hit.LineNumber }
       }
   })
   if ($hits.Count -eq 0) {
       'No run of this check was found in the Environment Checker logs.'
   } elseif ($runs.Count -eq 0) {
       'Runs of this check were found, but this session can''t read their times.'
   } else {
       $run = @($runs | Sort-Object Time)[-1]
       $lines = @(Get-Content -LiteralPath $run.Path)
       for ($i = $run.LineNumber - 1; $i -lt $lines.Count; $i++) {
           $lines[$i]
           if ($lines[$i].Contains('End of network validator [Test-NwkValidator_NetworkIntentRequirement]')) { break }
       }
   }
   ```

   Example output, for a configuration with one intent that carries all three traffic types (your output lists every property of your intents):

   ```text
   [12/1/2025 9:15:02 AM] [INFORMATIONAL] [Invoke-AzStackHciNetworkValidation] Parameters used for current validator: [ Test-NwkValidator_NetworkIntentRequirement ]
   [12/1/2025 9:15:02 AM] [INFORMATIONAL] [Invoke-AzStackHciNetworkValidation] Parameter: AtcHostIntents = {
       "name":  "Compute_Management_Storage",
       "trafficType":  [
                           "Management",
                           "Compute",
                           "Storage"
                       ],
       "adapter":  [
                       "Ethernet",
                       "Ethernet 2"
                   ]
   }
   [12/1/2025 9:15:02 AM] [INFORMATIONAL] [Invoke-AzStackHciNetworkValidation] Parameter: ClusterPattern = "RackAware"
   [12/1/2025 9:15:02 AM] [WARNING] [Test-NwkValidator_NetworkIntentRequirement] No storage-only intent is present for Rack Aware cluster. Test is failed.
   [12/1/2025 9:15:03 AM] [INFORMATIONAL] [Invoke-AzStackHciNetworkValidation] End of network validator [Test-NwkValidator_NetworkIntentRequirement] run on NODE01
   ```

   - If `ClusterPattern` isn't `"RackAware"`, that run skipped the requirement and passed, so this check isn't what blocked it. Make sure you're reading the log of the failed validation.
   - If the output says `No run of this check was found in the Environment Checker logs.`, run the command on the other machines, or go to step 2 and check the configuration itself.
   - If the output says `Runs of this check were found, but this session can't read their times.`, the check wrote the log in a different date and time format than this session uses (it writes times in the format of the account that runs it). Go to step 2 and check the configuration itself.

2. Check the intents in your deployment configuration. For a portal deployment, review the intents on the **Networking** tab; step 1 shows what the portal submitted. For a file, run this in the folder that holds your ARM template parameters file (`azuredeploy.parameters.json`), or change the first line to point at your parameters file or deployment answer file. It reads the intents the same way the check does and applies the same storage-only rule:

   ```powershell
   $configFile = '.\azuredeploy.parameters.json'
   $config = $null
   $config = Get-Content -Path $configFile -Raw | ConvertFrom-Json
   $intents = @()
   if ($config.parameters) {
       $intents = @($config.parameters.intentList.value | Where-Object { $_ })
   } else {
       $intents = @($config.scaleUnits | Select-Object -First 1 | ForEach-Object { $_.deploymentData.hostNetwork.intents } | Where-Object { $_ })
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

   - No table and `Storage-only intents: 0`: the file has no intents where the check looks (`parameters.intentList.value` in a parameters file, `scaleUnits[0].deploymentData.hostNetwork.intents` in an answer file). If an error is printed above it, the file wasn't found or couldn't be read as JSON. Check that the first line points at the file you deploy with.
   - A row with an empty `Name` and `TrafficType`: that entry isn't an intent, for example an `{"intents": [...]}` object put where the list goes. Put the intents themselves in the list, as in the example under [Add Storage-Only Intent](#add-storage-only-intent).
   - `Storage-only intents: 0` under a table: continue with [Add Storage-Only Intent](#add-storage-only-intent).
   - `Storage-only intents: 2` or more: go to [Failure: Multiple Storage-Only Intents for Rack Aware Cluster](#failure-multiple-storage-only-intents-for-rack-aware-cluster).
   - `Storage-only intents: 1`: the configuration meets the requirement. If the check still failed, compare this file with the intents in the step 1 output, which are the ones the deployment used. If they match and the check still fails, contact Microsoft Support with the step 1 output and the configuration file.

3. If intents are already created on the machines, for example by an earlier deployment attempt, you can list them. `Get-NetIntent` objects don't have `TrafficType` or `Adapter` properties; Network ATC reports the traffic types as `IsManagementIntentSet`, `IsComputeIntentSet`, and `IsStorageIntentSet`, and the adapters as `NetAdapterNamesAsList`:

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
   - In a portal deployment, choose **Group management and compute traffic** on the **Networking** tab. It's the only networking pattern a Rack Aware cluster offers, and it creates a management and compute intent and a separate storage intent (see [Deploy a rack aware cluster from the Azure portal](https://learn.microsoft.com/azure/azure-local/deploy/rack-aware-cluster-deploy-portal)).

3. If using deployment configuration files (JSON/YAML), add the storage intent:

   **Example JSON configuration:** in an ARM template parameters file, the intents are the `value` of the `intentList` parameter:

   ```json
   {
       "parameters": {
           "intentList": {
               "value": [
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
       }
   }
   ```

   In a deployment answer file, the same list is the value of `intents` under `scaleUnits[0].deploymentData.hostNetwork`. In both files, the value is the list in square brackets itself, not an object that contains it. Keep any other properties your intents already have, and write the traffic type names exactly as shown, with a capital first letter.

   **Changes:** Edits your deployment configuration only. Nothing on the machines changes until the deployment runs again. Keep a copy of the original file so you can go back to it.

4. Don't add the storage intent with `Add-NetIntent`. The deployment creates the intents from the deployment configuration, and the check reads the configuration, so an intent added on the machines doesn't change its result.

##### Retry Deployment

After adding the storage-only intent to your deployment configuration, retry the deployment operation.

1. Before you retry, run step 2 of [Verify Current Intent Configuration](#verify-current-intent-configuration) against the corrected file. Continue when it prints `Storage-only intents: 1`.

   If you have a deployment answer file, you can also run the check itself against it. Run this in an elevated Windows PowerShell session, in the folder that holds `answer.json`, on a machine that has the `AzStackHci.EnvironmentChecker` module (see [Evaluate the deployment readiness of your environment](https://learn.microsoft.com/azure/azure-local/manage/use-environment-checker)):

   ```powershell
   $session = New-PSSession -ComputerName localhost
   try {
       Invoke-AzStackHciNetworkValidation -DeployAnswerFile '.\answer.json' -PSSession $session -ProxyEnabled $false -ClusterPattern RackAware -Include Test-NwkValidator_NetworkIntentRequirement -PassThru |
           Where-Object { $_.Name -eq 'AzStackHci_Network_Test_NetworkIntentRequirement' } |
           Select-Object Name, Status, Severity, @{ Name = 'Detail'; Expression = { $_.AdditionalData.Detail } } |
           Format-List
   }
   finally {
       Remove-PSSession -Session $session
   }
   ```

   Keep `-ClusterPattern RackAware`: without it the check uses the `Standard` pattern and skips the requirement. The check doesn't use the session, but the command requires one. Like any Environment Checker run, it writes its log and report to `$HOME\.AzStackHci` and events to the **AzStackHciEnvironmentChecker** log. Expected output after the fix:

   ```text
   Name     : AzStackHci_Network_Test_NetworkIntentRequirement
   Status   : SUCCESS
   Severity : CRITICAL
   Detail   : Only one storage-only intent is present for Rack Aware cluster as expected.
   ```

   `Status : FAILURE` shows the same detail as the deployment; fix the configuration again before you retry.

2. Just before the validation starts again in step 3, record the time on the first machine, in an elevated Windows PowerShell session:

   ```powershell
   $retryStart = Get-Date
   Set-Content -LiteralPath (Join-Path $env:TEMP 'NetworkIntentRetryStart.txt') -Value $retryStart.ToString('o')
   "Retry start: $($retryStart.ToString())"
   ```

   It prints the time, for example `Retry start: 12/1/2025 9:58:10 AM`. Step 3 counts only results the check logs after this time.

   **Changes:** Writes the time to `NetworkIntentRetryStart.txt` in your `TEMP` folder. Nothing else changes; delete the file when you're done.

3. **Operator action.** In the Azure portal, the person who runs the deployment starts the deployment validation again with the corrected configuration: on the deployment's **Validation** tab, or by deploying the ARM template again with **Deployment Mode** set to **Validate**. Done looks like a validation that passes; on the first machine, the check below then prints `STORAGE_INTENT_OK`.

   **Changes:** Starts a new deployment validation with the corrected configuration. It doesn't change the intents on the machines.

   To confirm, run this on the first machine as the same user who recorded the start time. It reads only the deployment's Environment Checker logs, not the `$HOME\.AzStackHci` folder where a run you start yourself writes, and prints the latest result the check logged after the retry start:

   ```powershell
   $retryStart = [datetime]::MinValue
   $startFile = Join-Path $env:TEMP 'NetworkIntentRetryStart.txt'
   $recorded = (Test-Path -LiteralPath $startFile) -and
       [datetime]::TryParseExact([string](Get-Content -LiteralPath $startFile -TotalCount 1), 'o', [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind, [ref]$retryStart)
   if (-not $recorded) {
       'RETRY_START_NOT_RECORDED'
   } else {
       $logFolders = @('C:\CloudDeployment\Logs')
       if ($env:LocalRootFolderPath) { $logFolders += Join-Path $env:LocalRootFolderPath 'MASLogs' }
       $hits = @(Get-ChildItem -Path $logFolders -Filter 'AzStackHciEnvironmentChecker*.log' -ErrorAction SilentlyContinue |
           Select-String -SimpleMatch -Pattern '] [Test-NwkValidator_NetworkIntentRequirement] ')
       $results = @(foreach ($hit in $hits) {
           $time = [datetime]::MinValue
           if ($hit.Line -match '^\[(.+?)\]' -and
               [datetime]::TryParseExact($Matches[1], 'G', [Globalization.CultureInfo]::CurrentCulture, [Globalization.DateTimeStyles]::None, [ref]$time) -and
               $time -gt $retryStart) {
               [pscustomobject]@{ Time = $time; Line = $hit.Line }
           }
       })
       if ($results.Count -eq 0) {
           'RETRY_RESULT_NOT_AVAILABLE'
       } else {
           $result = @($results | Sort-Object Time)[-1]
           $result.Line
           if ($result.Line -like '*Test is passed.*') { 'STORAGE_INTENT_OK' }
           elseif ($result.Line -like '*skip the storage intent requirement check*') { 'CHECK_SKIPPED_NOT_RACKAWARE' }
           else { 'STORAGE_INTENT_STILL_FAILING' }
       }
   }
   ```

   Expected output after the fix:

   ```text
   [12/1/2025 10:02:41 AM] [INFORMATIONAL] [Test-NwkValidator_NetworkIntentRequirement] Only one storage-only intent is present for Rack Aware cluster as expected. Test is passed.
   STORAGE_INTENT_OK
   ```

   - `STORAGE_INTENT_STILL_FAILING`: run [Verify Current Intent Configuration](#verify-current-intent-configuration) again; step 1 shows the intents the new validation read.
   - `CHECK_SKIPPED_NOT_RACKAWARE`: the validation ran with a cluster pattern other than `RackAware`, so the check didn't apply. Confirm the pattern with [Checking Cluster Pattern](#checking-cluster-pattern).
   - `RETRY_RESULT_NOT_AVAILABLE`: the deployment logs on this machine have no result of this check from after the retry start. The validation may not have reached the check yet, or it stopped at an earlier step. Wait until the validation finishes and confirm again. If it still prints this, use the results on the **Validation** tab.
   - `RETRY_START_NOT_RECORDED`: no start time was recorded for this user. If the validation hasn't started yet, run step 2. If it has, record the time it started instead: in step 2, replace `Get-Date` with `(Get-Date).AddMinutes(-30)` for a validation that started 30 minutes ago, run it, and confirm again.

---

### Failure: Multiple Storage-Only Intents for Rack Aware Cluster

**Error Message:**
```text
More than 1 storage-only intents are present for Rack Aware cluster.
```

**Root Cause:** The deployment configuration includes more than one storage-only intent. Rack Aware clusters should have exactly one storage-only intent.

This happens, for example, when the configuration defines one intent per storage adapter or per storage VLAN. One storage-only intent covers all the storage adapters. Each storage adapter's VLAN goes in the storage network list (`storageNetworkList` in an ARM template, `hostNetwork.storageNetworks` in an answer file); the check doesn't count those entries.

#### Remediation Steps

1. Review your deployment configuration to identify all storage-only intents. Run steps 1 and 2 of [Verify Current Intent Configuration](#verify-current-intent-configuration). Example output from step 2:

   ```text
   Name                    TrafficType         Adapter              StorageOnly
   ----                    -----------         -------              -----------
   ManagementComputeIntent Management, Compute Ethernet, Ethernet 2       False
   Storage1                Storage             Ethernet 3                  True
   Storage2                Storage             Ethernet 4                  True


   Storage-only intents: 2
   ```

2. Determine which storage intent should be used and remove the others from your deployment configuration. Keep one storage-only intent and list every storage adapter in its `adapter` list, as in the example JSON configuration under [Add Storage-Only Intent](#add-storage-only-intent).

3. Update the deployment configuration to include only one storage-only intent. Run step 2 of [Verify Current Intent Configuration](#verify-current-intent-configuration) again; continue when it prints `Storage-only intents: 1`.

4. Then follow [Retry Deployment](#retry-deployment) to validate the deployment again and confirm the result.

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
# ARM template deployment: the clusterPattern parameter in your parameters file
(Get-Content -Path '.\azuredeploy.parameters.json' -Raw | ConvertFrom-Json).parameters.clusterPattern.value
```

Expected output for a Rack Aware cluster is `RackAware`. An empty result means the parameters file doesn't set it, so the template's default value applies. The pattern the check used is also in the log output from step 1 of [Verify Current Intent Configuration](#verify-current-intent-configuration), as `Parameter: ClusterPattern = "RackAware"`.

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
        Write-Host "Intent '$($intent.IntentName)' is storage-only" -ForegroundColor Green
    } else {
        Write-Host "Intent '$($intent.IntentName)' is NOT storage-only" -ForegroundColor Red
        Write-Host "  Management: $($intent.IsManagementIntentSet)  Compute: $($intent.IsComputeIntentSet)  Storage: $($intent.IsStorageIntentSet)"
    }
}
```

Expected output on a Rack Aware cluster deployed with the recommended pattern:

```text
Intent 'ManagementComputeIntent' is NOT storage-only
  Management: True  Compute: True  Storage: False
Intent 'StorageIntent' is storage-only
```

### Related Documentation

- [Manage Network ATC](https://learn.microsoft.com/azure-stack/hci/manage/manage-network-atc)
- [Deploy a rack aware cluster from the Azure portal](https://learn.microsoft.com/azure/azure-local/deploy/rack-aware-cluster-deploy-portal)
- [Deploy a rack aware cluster with an ARM template](https://learn.microsoft.com/azure/azure-local/deploy/rack-aware-cluster-deployment-via-template)
- [Rack aware cluster reference architecture](https://learn.microsoft.com/azure/azure-local/concepts/rack-aware-cluster-reference-architecture)
- [Evaluate the deployment readiness of your environment (Environment Checker)](https://learn.microsoft.com/azure/azure-local/manage/use-environment-checker)
