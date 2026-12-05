<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzureLocal_Network_Test_StorageAdapterReadiness"
  }
}
-->

# AzStackHci_Network_Test_StorageAdapterReadiness

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_StorageAdapterReadiness</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Name on current releases</th>
    <td><strong>AzureLocal_Network_Test_StorageAdapterReadiness</strong> (same test; current releases report this name)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator</th>
    <td>The Environment Validator network validation, <code>Invoke-AzStackHciNetworkValidation</code>, test <code>Test-NwkValidator_StorageAdapterReadiness</code></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Impact</th>
    <td>Deployment or Add Node stops at validation until every failing Storage Adapter is fixed. The fix changes only the Storage Adapter that each result names, before Network ATC configures it, so running workloads aren't affected. There are two exceptions: a driver update, for an adapter that doesn't support VLANID, can affect every port that uses that driver, and a change to the adapter names in the storage intent of a deployment that hasn't started applies to every machine. The customer's IT team or the partner that deploys the system usually runs it, in a few minutes per adapter.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>
      <ul style="margin:0; padding-left:1.2em;">
        <li><strong>Deployment</strong> with a separate Storage Network Intent</li>
        <li><strong>Add Node</strong> operation with a separate Storage Network Intent</li>
      </ul>
    </td>
  </tr>
</table>

## Overview

This environment validator checks that the Storage Adapters are properly configured for Azure Local Deployment and Add Node scenarios. For this requirement, **Storage Adapter** refers to the network adapters for the Storage Network Intent.

_This validator only applies to Azure Local deployments with a separate Storage Network Intent._

> [!IMPORTANT]
> First confirm whether the storage network uses automatic or customized IP addresses. During **Add Node** with customized addressing, the new node needs its manually configured storage IP addresses. During **initial deployment**, specify the customized IPs in the deployment inputs; they don't have to be configured on the adapters before validation because deployment configures them later. Don't follow the automatic-IP cleanup steps to remove required customized addresses, and don't change the storage adapters on existing cluster members to prepare a new node.

## Table of contents

- [Requirements](#requirements)
- [Where this failure appears](#where-this-failure-appears)
- [Review Environment Validator output](#review-environment-validator-output)
- [Before you start the remediation steps](#before-you-start-the-remediation-steps)
- [Customized storage IP: Add Node](#customized-storage-ip-add-node)
- [Customized storage IP: missing deployment configuration](#customized-storage-ip-missing-deployment-configuration)
- [Add Node stops with a null IPAddress exception](#add-node-stops-with-a-null-ipaddress-exception)
- [2610 workaround: exclude this check and retry Add-Server](#2610-workaround-exclude-this-check-and-retry-add-server)
- [Automatic storage IP: remove unexpected IP addresses](#automatic-storage-ip)

### Requirements

All Storage Adapters on every node in the cluster must:

- Support VLANID (the adapter must expose the VLANID property)
- Have VLANID 0 or the expected storage VLAN ID when validation supplies one (a blank value fails the test as an adapter that doesn't support VLANID)
- Have a unique name per node (no duplicate adapter names on the same node)
- On current releases, also be Up and have no default route

The IP requirements depend on the storage addressing mode:

| Addressing mode and operation | IP requirement |
| --- | --- |
| Automatic storage IP | Before Network ATC configures the adapter, it must have no Manual or DHCP IPv4 addresses. DHCP must be disabled. |
| Customized storage IP, deployment | The deployment inputs must specify the node, adapter, IPv4 address and subnet mask. The IP does **not** have to be configured on the adapter before validation; the deployment process configures it. An adapter with no preconfigured IP is allowed when the node's customized IP entry is present. |
| Customized storage IP, Add Node, new node not listed in the existing storage IP configuration | Each storage adapter on the new node must have exactly one Manual IPv4 address in `Preferred` state, without duplicating a configured existing-node IP or another new node's IP for the same storage adapter. Zero IPs, DHCP, multiple IPs, a state other than `Preferred`, or a duplicate address fail validation. |

Use the approved storage network plan to identify the addressing mode, adapter names, IP addresses, subnet masks and VLAN IDs. In a switchless layout, the same adapter name can use different subnets on different nodes. This check doesn't compare the new node's subnet or prefix length with existing-node configuration. Configure the IP and prefix for the intended link and VLAN according to the approved plan; passing this check doesn't establish that those settings provide storage connectivity.

## Where this failure appears

The test runs during the validation of a deployment or an Add Node operation, on the machines that the operation validates, and when you run `Invoke-AzStackHciNetworkValidation` yourself. The system health checks and the update readiness checks don't run it, so it doesn't appear on the **Updates** page of the Azure portal.

| Admin surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The failing result, with its `Name`, `TargetResourceID` and `AdditionalData.Detail`. Step 1 of [Before you start the remediation steps](#before-you-start-the-remediation-steps) lists the failing results from the event log. |
| Azure portal | shown | In a deployment from the Azure portal, the **Validation** tab shows the network validation task as failed. Use the event log on the machine to see which adapter failed. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, event ID 17205, level Warning for a failing result. The message is the result as JSON. |
| Cluster logs using Get-ClusterLog | not-evident | Before deployment there's no cluster. On a deployed cluster, `Get-ClusterLog` for the time of a failing run of this test had no entry for it. |
| Windows Failover Cluster Manager | not-evident | Before deployment there's no cluster, and during Add Node the new machine isn't a cluster member yet. On a deployed cluster, a failing run of this test left no failed node, role, resource or network, and no Health Service fault (`Get-HealthFault`). |
| Windows Admin Center (standalone host) | absent | Not characterized yet. |
| Windows Admin Center in the Azure portal | absent | Not characterized yet. |
| Component / tool log files (on disk) | shown | `C:\CloudDeployment\Logs\EnvironmentValidatorFull.<timestamp>.log` on the machine that runs the deployment validation, with the line `Checking storage adapter [<adapter>] readiness on all nodes in parallel` (on older releases, `Checking storage adapter status on <node>`) where the test starts. Use the event log for the result of each adapter. |

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON, here is an example:

```json
{
  "Name": "AzStackHci_Network_Test_StorageAdapterReadiness",
  "DisplayName": "Validate that the Storage Adapters are ready for deployment",
  "Tags": {},
  "Title": "Validate that the Storage Adapters are ready for deployment",
  "Status": 1,
  "Severity": 2,
  "Description": "Validates that the Storage adapters on the node do not have Manual/DHCP IP Addresses or VLANID configured. There should not be multiple Storage adapters with the same name on the same node.",
  "Remediation": "https://aka.ms/azurelocal/envvalidator/storageadapterreadiness",
  "TargetResourceID": "AZLOC-NODE1, ethernet 3",
  "TargetResourceName": "AZLOC-NODE1, ethernet 3",
  "TargetResourceType": "StorageAdapter",
  "Timestamp": "/Date(1747080202442)/",
  "AdditionalData": {
    "Detail": "1) Adapter has the following IP address(es) configured: [ x.x.x.x ]. The Storage adapter should not have any Manual/DHCP IP addresses configured and DHCP should be disabled. 2) Adapter has the following VLANID configured: [ y ]. The Storage adapter should support VLANID, but not have a value configured.",
    "Status": "FAILURE",
    "TimeStamp": "05/12/2025 20:03:22",
    "Resource": "StorageAdapter",
    "Source": "AZLOC-NODE1, ethernet 3"
  },
  "HealthCheckSource": "Manual\\Standard\\Medium\\Network\\041bd958"
}
```

Check the AdditionalData field for summary of which Storage Adapters are not configured properly. Then refer to the remediation steps below. You can identify the resource by the `TargetResourceID` field. The format is `NodeName, AdapterName`. In this example, the node name is `AZLOC-NODE1` and the adapter name is `ethernet 3`.

In this example, the Storage Adapter on node `AZLOC-NODE1` with the name `ethernet 3` has two issues. It has an IP address configured and a VLANID configured.

### Before you start the remediation steps

These steps are for results whose `Name` is `AzureLocal_Network_Test_StorageAdapterReadiness` (`AzStackHci_Network_Test_StorageAdapterReadiness` on older releases) and whose `TargetResourceType` is `StorageAdapter`. If your result's `Name` is `AzureLocal_Network_Test_SanClusterNetworkAdapterReadiness` and its `TargetResourceType` is `SanClusterNetworkAdapter`, stop and don't run these steps. That test checks the cluster network adapters of a storage area network (SAN) deployment. On an Internet Small Computer Systems Interface (iSCSI) SAN deployment, those adapters need their IP address and VLAN ID, and these steps remove both. The result's own `Description` and `AdditionalData.Detail` fields state what that adapter needs.

Each failing result names one Storage Adapter on one node. The remediation steps change only that adapter, so take the node and the adapter name from your own failing result, not from this example.

Use a result from the deployment or add-node validation that you're running now. This test checks the Storage Adapters before Network ATC configures them. After Network ATC configures the storage intent on a node, the Storage Adapters there need the IP addresses and VLAN IDs that Network ATC set, so don't run these steps on that node. Step 3 checks this.

For customized storage IPs, use [Customized storage IP: Add Node](#customized-storage-ip-add-node) or [Customized storage IP: missing deployment configuration](#customized-storage-ip-missing-deployment-configuration), depending on the operation. The IP removal steps below apply only to automatic storage IPs. If the operation stops with an exception instead of a per-adapter result, use [Add Node stops with a null IPAddress exception](#add-node-stops-with-a-null-ipaddress-exception).

1. In your failing result, find the `TargetResourceID` field. Its value has the form `<node>, <adapter>`: the node, a comma and a space, then the adapter name. The node is shown as the name or IP address that the validator used to connect to it. If the node is `localhost`, the result is for the machine where the validator ran.

   The validator also records each result as event ID 17205 in the `AzStackHciEnvironmentChecker` event log of the machine where it ran. On that machine, this command reads the newest result of this test for each node and adapter, and lists the ones that failed, with their `TargetResourceID` and `Detail`. A failure that a later run of the test passed isn't listed. Check that `TimeCreated` is from the validation that you're running now. The command changes nothing.
   ```powershell
   Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath "*[System[EventID=17205]]" |
       ForEach-Object { $_.Message | ConvertFrom-Json | Add-Member -NotePropertyName TimeCreated -NotePropertyValue $_.TimeCreated -PassThru } |
       Where-Object { $_.Name -like "*_Network_Test_StorageAdapterReadiness" } |
       Group-Object TargetResourceID | ForEach-Object { $_.Group[0] } |
       Where-Object { $_.AdditionalData.Status -eq "FAILURE" } |
       Format-Table TimeCreated, TargetResourceID, @{ Label = "Detail"; Expression = { $_.AdditionalData.Detail } } -Wrap
   ```

   If the command lists nothing, no adapter's newest result of this test failed on this machine. If it returns `No events were found that match the specified selection criteria` or `There is not an event log on the localhost computer that matches "AzStackHciEnvironmentChecker"`, the validator didn't run on this machine. It records the results for every node on the one machine where it runs, so run the command on the other machines of the operation, and on Add Node also on the existing machines of the cluster, or take the result from the output of the operation.

2. Sign in to that node and open a PowerShell window. Run all the remediation steps for this result on that node and in that same window, because they use the variables that the next step sets.
3. Set the node and the adapter name from the result, and check them. Replace `<TargetResourceID>` with the value of `TargetResourceID` from your result, exactly as it appears, for example `AZLOC-NODE1, ethernet 3`. If the node is `localhost`, replace `localhost` with the name of this machine. This step changes nothing.
   ```powershell
   $targetResourceId = "<TargetResourceID>"
   $nodeName, $adapterName = ($targetResourceId -split ", ", 2).Trim()
   $atcState = try { "$((Get-WindowsFeature -Name NetworkATC -ErrorAction Stop).InstallState)" } catch { "unknown ($($_.Exception.Message))" }
   $atcIntent = $null
   $atcError = if ($atcState -notin @("Installed", "Available")) { "the NetworkATC feature state is '$atcState'" }
   if ($atcState -eq "Installed") {
       try {
           $atcIntent = Get-NetIntent -ErrorAction Stop | Where-Object { ((@($_.NetAdapterNamesAsList) -join ",") -split "," | ForEach-Object { $_.Trim() }) -contains $adapterName }
       } catch {
           $atcError = $_.Exception.Message
       }
   }
   if ($nodeName -notin @($env:COMPUTERNAME) + @(Get-NetIPAddress).IPAddress) {
       $adapterName = $null
       "This machine isn't $nodeName. Sign in to $nodeName and run this step again."
   } elseif ($atcError) {
       $adapterName = $null
       "Couldn't check the Network ATC intents on this machine: $atcError. Don't run the remediation steps."
   } elseif ($atcIntent) {
       "Network ATC intent $($atcIntent.IntentName) already configures $adapterName on this machine. Don't run the remediation steps."
       $adapterName = $null
   } else {
       $adapter = @(Get-NetAdapter -Physical -Name $adapterName -ErrorAction SilentlyContinue)
       if ($adapter.Count -eq 1 -and $adapter[0].Name -eq $adapterName) {
           $adapter
       } else {
           "This machine doesn't have exactly one physical adapter named $adapterName (found $($adapter.Count)). Don't run the remediation steps."
           $adapterName = $null
       }
   }
   ```

   Expected result: one physical adapter whose `Name` is the adapter name from your result. In four cases the step prints a message, clears `$adapterName` so that the remediation commands change nothing on this machine, and you stop:
   - `This machine isn't <node>`: you're signed in to another node. Sign in to the node that the result names and run this step again.
   - `Couldn't check the Network ATC intents on this machine`: the step couldn't tell whether Network ATC configures the adapter, so it doesn't let the remediation steps change it. Fix the problem that the message names, for example with `Get-NetIntent` and `Get-WindowsFeature -Name NetworkATC`, and then run this step again.
   - `Network ATC intent <intent> already configures <adapter>`: Network ATC already configured this adapter, and it needs the configuration that Network ATC set. Don't remove it. Check that your result is from the validation that you're running now.

   - `This machine doesn't have exactly one physical adapter named <adapter>`: no physical adapter has exactly that name, or more than one does, and the test requires exactly one. A name with a wildcard character such as `*` stops here too. Check that you pasted the whole `TargetResourceID` value exactly as the result shows it. If you did, and your result's `Detail` starts with `1) Expected [ 1 ] adapter with name`, follow the steps for that failure, below.

If a remediation command returns `Cannot validate argument on parameter 'Name'. The argument is null.`, the variables aren't set in this PowerShell window, or step 3 stopped you. Run step 3 again on the node that the result names, and continue only if it shows the adapter.

If more than one result failed, follow these steps and the remediation steps for each failing result.

When you have fixed every failing result, run the validation again from where you started the operation, for example with **Try again** on the **Validation** tab of an Azure portal deployment, or by running `Invoke-AzStackHciNetworkValidation` again if you ran it yourself, and check that this test passes.

---

### Customized storage IP: Add Node

Use this section when validation reports a failure like:

```text
Node [<node>] adapter [<adapter>] has no StorageAdapterIPInfo entry. AddNode with customized storage IPs requires exactly one Manual IPv4 address in Preferred state without duplicating an existing node's IP for this adapter.
```

For conflicting addresses on multiple new nodes, the result can instead report:

```text
Duplicate IPv4 address [<ip>] is configured on nodes [<node-1>, <node-2>] for storage adapter [<adapter>] (expected VLAN [<vlan>]). Assign a unique storage IPv4 address to each node.
```

The existing storage IP configuration doesn't need to list the new node for this check to validate its preconfigured address. Don't add a node entry to internal configuration files just to bypass this message.

#### Diagnose the new node's adapter

Run the identity and adapter checks in [Before you start the remediation steps](#before-you-start-the-remediation-steps) on the **new node** first. Stop if they clear `$adapterName` or show that Network ATC already manages the adapter. Use an elevated PowerShell window; these diagnostic commands change nothing.

```powershell
Get-NetIPAddress -AddressFamily IPv4 -ErrorAction Stop |
    Where-Object { $_.InterfaceAlias -eq $adapterName -and $_.PrefixOrigin -in @("Manual", "Dhcp") } |
    Format-Table InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin, AddressState
Get-NetIPInterface -InterfaceAlias $adapterName -AddressFamily IPv4 -ErrorAction Stop |
    Format-Table InterfaceAlias, Dhcp
```

Expected result: exactly one IPv4 address with `PrefixOrigin` = `Manual` and `AddressState` = `Preferred`, the IP and prefix length from the approved storage network plan, and DHCP disabled. No rows from the first command mean no Manual or DHCP IPv4 address is configured; that doesn't satisfy the customized-IP requirement. A state of `Duplicate`, `Tentative`, `Invalid` or `Deprecated` also doesn't satisfy the readiness check.

Review `AdditionalData.Detail` for the observed IP, prefix and address state, or for the duplicate IP and conflicting node names. Compare address ownership with the approved allocation records. If necessary, inspect the corresponding adapter on **each existing node and each other node being added**, without changing it:

```powershell
Get-NetIPAddress -InterfaceAlias "<storage-adapter>" -AddressFamily IPv4 -ErrorAction Stop |
    Format-Table InterfaceAlias, IPAddress, PrefixLength, PrefixOrigin, AddressState
```

Replace `<storage-adapter>` with the corresponding adapter name in the storage intent. Duplicate comparisons between new nodes are scoped to the same storage adapter name/network definition, not to all adapters across isolated storage networks. For that adapter, the new address must not duplicate a configured existing-node IP or an address on another new node. A missing ping response is not proof that an address is unused. Confirm availability with the network administrator or the authoritative IP allocation records. Don't infer the intended subnet or prefix from an adapter name alone in a switchless layout.

If a command fails, or the addressing mode, subnet or address ownership is uncertain, stop and involve the network administrator or Microsoft Support before changing anything.

#### Correct the new node's IP configuration

| Observation | Action on the new node only |
| --- | --- |
| No Manual IPv4 address | Configure one unused static IPv4 address and its prefix length from the approved storage network plan. |
| A DHCP address | Disable IPv4 DHCP and configure the approved static address. |
| More than one Manual or DHCP IPv4 address | Keep the one approved static address, remove only the extra IPv4 addresses, and disable IPv4 DHCP. |
| `AddressState` is `Duplicate`, or the address conflicts with a configured existing-node IP or another new node's IP for the same storage adapter | Allocate a different unused address to the affected new node. Resolve every conflicting new-node result; don't change an existing node's address. |
| `AddressState` is `Tentative` | Allow address initialization to complete, then repeat the diagnostics. If it doesn't become `Preferred`, stop and involve the network administrator or Microsoft Support. |
| `AddressState` is `Invalid`, `Deprecated`, or unknown | Verify the new node's static IP configuration against the approved plan and correct it through the approved provisioning procedure. Stop if the address doesn't become `Preferred`. |

**Changes:** adjusts IPv4 addressing only on the new node's unprovisioned storage adapter. Don't set a default gateway on it, change a management adapter, or change any existing cluster member.

**Plan for:** have console or out-of-band access, confirm that no active connection or workload depends on this adapter, and record its current addresses, prefix lengths and DHCP setting before making a change. Use your approved network provisioning procedure with administrator privileges.

> [!WARNING]
> Removing or replacing an IP address interrupts connections that use it. If this adapter already carries storage traffic, is in a Network ATC intent, or is your only connection to the node, stop instead of applying these changes.

If connectivity is unexpectedly affected, use console access to restore only the settings changed on the new node, using the recorded values and the same provisioning procedure. Don't retry Add Node until the network administrator has confirmed that the restored or corrected address won't conflict with the running cluster.

Run the diagnostic commands again for every storage adapter on every node being added. Expected result: one approved Manual IPv4 address in `Preferred` state on each adapter, no DHCP address or extra Manual address, and no conflict with configured existing-node IPs or other new-node IPs for that same storage adapter. Resume the failed Add Node operation using the workflow in [Add a node to Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/add-server). Confirm that this test passes in the new validation output. If it still fails, collect the current result and the IP configuration and contact Microsoft Support; don't remove the required static IP as a workaround.

### Customized storage IP: missing deployment configuration

Use this section when a **Deployment** result reports:

```text
No StorageAdapterIPInfo entry for node [<node>] on adapter [<adapter>] during [Deployment].
```

Review the customized storage network inputs in the deployment tool or template you used. Confirm that the reported node is included, its name matches the intended machine, and the inputs specify the planned IPv4 address and subnet mask for its storage adapter. This failure means a deployment configuration entry is missing, not that an IP must already be assigned to the adapter. The deployment process configures the customized IP later; don't manually assign it just to pass this check. Correct missing or mismatched inputs using that supported deployment workflow, then rerun validation.

**Changes:** correcting the deployment inputs changes the intended configuration for the pending deployment. Record the original inputs first; don't change a running cluster's storage configuration or edit internal configuration files to manufacture an entry.

Expected result: validation no longer reports a missing node/adapter entry. If the inputs are already correct, or the deployment workflow doesn't expose a way to correct them, stop and contact Microsoft Support with the failing result and the storage network plan. Restore the original inputs through the same deployment tool if you need to undo an edit; don't continue deployment with an unapproved IP plan.

### Add Node stops with a null IPAddress exception

Some validation failures stop the Add Node operation before it returns a per-adapter result. The visible error can include:

```text
Cannot validate argument on parameter 'IPAddress'. The argument is null.
```

If the cluster uses customized storage IPs, keep the required Manual IP addresses on the new node and run the read-only checks in [Customized storage IP: Add Node](#customized-storage-ip-add-node). If no per-adapter result is available, use the new node's hostname and each storage adapter name from the approved network plan to form the `<node>, <adapter>` value for the identity checks. This exception alone doesn't prove that the adapter is missing an IP address.

For **2610**, if the planned addresses are correct, use the temporary workaround below and retry the Add-Server operation. For other releases, or if the exception persists after applying the workaround, contact Microsoft Support with the error, the operation logs and the new node's adapter/IP configuration. Don't remove static storage IPs, enable automatic addressing, or edit internal configuration files to bypass the exception.

#### 2610 workaround: exclude this check and retry Add-Server

Use this workaround only for **2610 Add Node with customized storage adapter IPs** when the operation fails with the null `IPAddress` exception above. Don't use it for initial deployment, automatic storage IP addressing, or an actionable configuration failure.

> [!WARNING]
> This temporarily skips the entire storage adapter readiness check, not just the missing-IP lookup. Before proceeding, manually confirm the new node's storage adapter names, Up status, exactly one approved Manual IPv4 in `Preferred` state per adapter, IPs and prefixes from the approved plan, no IP conflicts within each storage network (including other nodes being added), expected VLAN IDs and absence of a default gateway. Keep the existing nodes' storage configuration unchanged.

1. On the node running Environment Validator for the failed Add-Server operation, open an elevated PowerShell window. Don't apply the exclusion only on the new node unless validation runs there. Confirm that the operation uses the installed Environment Checker modules on this node. If you can't identify the validation node or module, stop and contact Microsoft Support.

   **Changes:** searches all installed Environment Checker module directories and updates the most recently modified `ExcludeTests.txt`, or creates it under the newest module if no file exists. Before updating an existing file, it creates a uniquely named `.bak` copy. This doesn't change adapter settings or directly interrupt workloads. The exclusion remains effective for subsequent validator runs that use this file until you remove it.

   **Plan for:** keep this PowerShell window open for cleanup and record the printed exclusion and backup paths. If the operation uses a different module location, stop and coordinate with Microsoft Support before proceeding.

   Run the following commands. They preserve the existing exclusion entries, avoid duplicates, and read and rewrite the complete file as UTF-8 rather than mixing UTF-8 bytes with an existing UTF-16 file. Don't add a leading blank line: a blank exclusion pattern can skip every test.

   ```powershell
   $ErrorActionPreference = 'Stop'
   $Modules = @(Get-Module AzStackHci.EnvironmentChecker -ListAvailable | Sort-Object Version -Descending)
   if ($Modules.Count -eq 0) { throw 'AzStackHci.EnvironmentChecker module not found.' }
   $Existing = $Modules.ModuleBase | Sort-Object -Unique |
       ForEach-Object { Get-ChildItem -LiteralPath $_ -Recurse -File -Filter ExcludeTests.txt } |
       Sort-Object LastWriteTime -Descending | Select-Object -First 1
   $Path = if ($Existing) { $Existing.FullName } else { Join-Path $Modules[0].ModuleBase 'ExcludeTests.txt' }
   $testName = "Test-NwkValidator_StorageAdapterReadiness"
   $hadExclusionFile = Test-Path -LiteralPath $Path
   $Backup = $null
   if ($hadExclusionFile) {
       $Backup = "$Path.$([guid]::NewGuid().ToString('N')).bak"
       Copy-Item -LiteralPath $Path -Destination $Backup
       Write-Output "Original file backup: $Backup"
   } else { Write-Output "No original file; remove after recovery: $Path" }
   $existingExclusions = @(if ($hadExclusionFile) {
       Get-Content -LiteralPath $Path
   })
   if (@($existingExclusions | Where-Object { [string]::IsNullOrWhiteSpace($_) }).Count -gt 0) {
       throw 'Existing exclusions contain a blank line. Stop and contact Microsoft Support before retrying.'
   }
   $addedExclusion = $existingExclusions -notcontains $testName
   if ($addedExclusion) {
       @($existingExclusions + $testName) | Out-File -LiteralPath $Path -Encoding utf8
   }
   Write-Output "Exclusion file: $Path"
   Get-Content -LiteralPath $Path
   ```

   Expected result: the output shows the selected file path, a backup path if the file existed, and the test name assigned to `$testName`; all pre-existing exclusions remain. If the script stops because it finds a blank line, it hasn't rewritten the file: don't retry until Microsoft Support has reviewed those existing exclusions. If the file can't be read, backed up or written, stop rather than changing file permissions or proceeding without a confirmed exclusion.

2. Retry the failed **Add-Server** operation using the same workflow and inputs, as described in [Add a node to Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/add-server). Confirm that the validator logs show the file exclusion being applied and that the operation passes the point that previously raised the null `IPAddress` exception. Other validation checks remain enabled unless separately excluded. If the same exception persists or a different check fails, stop and address that failure with Microsoft Support; don't exclude more tests.

3. After the Add-Server operation completes, remove the temporary exclusion in the same PowerShell window. Don't leave this check disabled for future operations. If a fixed validator is installed before retrying, remove the temporary exclusion before using the fix as well.

   **Changes:** removes only the entry added by this workaround, preserving any other exclusions currently in the file. If the workaround created the file and no entries remain, it removes that file. If the test was already excluded before step 1, the commands leave that pre-existing setting unchanged; ask its owner or Microsoft Support before removing it.

   ```powershell
   if ($addedExclusion) {
       $remainingExclusions = @(Get-Content -LiteralPath $Path -ErrorAction Stop |
           Where-Object { $_ -ne $testName })
       if ($hadExclusionFile -or $remainingExclusions.Count -gt 0) {
           $remainingExclusions | Out-File -LiteralPath $Path -Encoding utf8 -ErrorAction Stop
       } else {
           Remove-Item -LiteralPath $Path -ErrorAction Stop
       }
   }
   if (Test-Path -LiteralPath $Path -ErrorAction Stop) {
       Get-Content -LiteralPath $Path -ErrorAction Stop
   }
   ```

   Expected result: an entry added by step 1 is no longer present, and other exclusions remain unchanged; a newly created file with no remaining entries is gone. This is also the rollback procedure if you decide not to retry. Keep the `.bak` file until recovery is complete. If an exact restore is needed, restore that backup only after confirming nobody added other exclusions since step 1; otherwise restoring it would discard those later entries. If the PowerShell window was closed, or the file changed unexpectedly, contact Microsoft Support to remove only this temporary entry rather than deleting an existing exclusion file.

---

<a id="automatic-storage-ip"></a>

### Failure: Adapter has the following IP address(es) configured: [ x.x.x.x ]. The Storage adapter should not have any Manual/DHCP IP addresses configured and DHCP should be disabled.

These steps apply only to **automatic storage IP addressing**. NetworkATC will configure the Storage Adapter IP addresses as part of the deployment process. The Storage Adapters should not have any IP addresses configured and DHCP should be disabled. For customized storage IPs, stop and use the customized-IP sections above instead.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Remove any IP Addresses configured on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetIPAddress -AddressFamily IPv4 -PrefixOrigin @("Manual", "DHCP") | Remove-NetIPAddress
   ```

   PowerShell asks you to confirm the removal of each address, once for the active configuration and once for the saved one. Answer `Y` for each, or `A` for all.

   **Changes:** removes the manual and DHCP IPv4 addresses from the Storage Adapter that your result names. Other adapters aren't affected.

   **Plan for:** removing an address ends any connection that uses it. Before you run this step, make sure you have another way to reach the machine, such as its console, its BMC or the management adapter, and check that the default route doesn't use this adapter: `Get-NetAdapter -Name $adapterName | Get-NetRoute -DestinationPrefix 0.0.0.0/0 -AddressFamily IPv4` should return `No matching MSFT_NetRoute objects found`. If it returns a route, follow the steps for the default route failure, below, first. Before you remove the addresses, run the command in step 3 of this section, which lists them, and note each `IPAddress` with its `PrefixLength` and `PrefixOrigin`. To put back an address whose `PrefixOrigin` was `Manual`, run `Get-NetAdapter -Name $adapterName | New-NetIPAddress -IPAddress <Address> -PrefixLength <PrefixLength>`. For an address whose `PrefixOrigin` was `Dhcp`, turn DHCP back on with `Get-NetAdapter -Name $adapterName | Set-NetIPInterface -Dhcp Enabled` instead, so that the address isn't recreated as a static one.
2. Disable DHCP on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Set-NetIPInterface -Dhcp Disabled
   ```

   **Changes:** turns off DHCP for IPv4 and IPv6 on that Storage Adapter. Other adapters aren't affected.
3. Verify that the Storage Adapter does not have any IP addresses configured.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetIPAddress -AddressFamily IPv4 -PrefixOrigin @("Manual", "DHCP")
   ```

   Expected result: no addresses. On an adapter that has none, PowerShell returns the error `No matching MSFT_NetIPAddress objects found`, which means the same thing. If an address is listed, run steps 1 and 2 again.

### Failure: Adapter has the following VLANID configured: [ y ]. The Storage adapter should support VLANID, but not have a value configured.

The Storage Adapter should support VLANID, but not have a value configured. Network ATC will configure the VLANID as part of the deployment process. To remediate this issue, follow these steps for each node and Storage Adapter that is listed.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Remove any VLANID configured on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Set-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" -RegistryValue 0
   ```

   **Changes:** sets the VLANID of that Storage Adapter to 0. Changing an advanced property can restart the adapter, so its link can go down for a few seconds. Other adapters aren't affected.

   **Plan for:** before you run this step, make sure you have another way to reach the machine, such as its console, its BMC or the management adapter, and note the current `RegistryValue` from `Get-NetAdapter -Name $adapterName | Get-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" | Format-Table Name, DisplayName, RegistryValue`. If the adapter doesn't come back `Up` within a minute (`Get-NetAdapter -Name $adapterName`), put the value back with `Get-NetAdapter -Name $adapterName | Set-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" -RegistryValue <NotedValue>` and check the cable and the switch port. If the noted value was empty (`{}`), this command can't set an empty value, so leave the value at 0, which is what the test needs, and check the cable and the switch port.
2. Verify that the Storage Adapter does not have any VLANID configured.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" | Format-Table Name, DisplayName, RegistryValue
   ```

   Expected result: one row for the adapter whose `RegistryValue` is `{0}`.

### Failure: Adapter does not support VLANID. The Storage adapter should support VLANID.

Storage Adapters must support VLANID. Network ATC sets the storage VLAN ID on these adapters, so an adapter whose driver doesn't expose the `VLANID` property can't be used for the storage intent.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Check whether the adapter's driver exposes the property. This step changes nothing.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" | Format-Table Name, DisplayName, RegistryValue
   ```

   Expected result: one row whose `DisplayName` is `VLAN ID`. If PowerShell returns `No matching MSFT_NetAdapterAdvancedPropertySettingData objects found`, or nothing is listed, the driver doesn't expose the property: continue with step 2.

   If the row is listed but its `RegistryValue` is empty (`{}` or blank), the driver exposes the property but has no value set, and the test reports that the same way. Instead of step 2, follow the remediation steps for the `Adapter has the following VLANID configured` failure, above, which set the value to 0 and check that `RegistryValue` is `{0}`. Then run the validation again. If the value can't be set, continue with step 2.
2. Use another adapter that supports VLAN IDs, or update the adapter's driver to the version that your hardware vendor supports for Azure Local, following the vendor's procedure. Then run step 1 again.
   - To use another adapter, choose a physical adapter that isn't the management adapter and that no Network ATC intent includes. Rename this adapter, and then give the other adapter this adapter's old name, with `Rename-NetAdapter` as in the steps for the `Expected [ 1 ] adapter` failure, below. Then run step 3 of [Before you start the remediation steps](#before-you-start-the-remediation-steps) again, so that it checks the other adapter, before you run any other remediation step. On Add Node, do it this way and don't change the storage intent, which belongs to the running cluster. In a deployment that hasn't started, you can instead change the adapter names in the storage intent of the deployment, which applies to every machine.
   - Use the same driver on every adapter of the intent on every machine. The validator's driver consistency test (`AzureLocal_Network_Test_NetworkAdapter_DriverConsistency`) checks this for each intent, but only among the machines that the validation runs on. Add Node validation runs only on the machines being added, so it doesn't compare them with the existing machines: a different driver on a new machine is reported only by a later check, such as the update readiness check, when fixing it means changing a driver on a cluster member. On Add Node, install on the new machine the driver that the existing machines use. To compare them, run this command on an existing machine of the cluster and on the new machine, with the adapter name from the storage intent. It changes nothing.
     ```powershell
     Get-NetAdapter -Name "<adapter>" | Format-List Name, DriverInformation
     ```

     Expected result: the same `DriverInformation`, for example `Driver Date <date> Version <version> NDIS <version>`, on both machines.

   > [!WARNING]
   > A driver update isn't limited to the adapter that your result names. It can restart every port that uses the same driver, including the management adapters, so this machine can lose its network connection, and it can need a reboot.

   **Changes:** replaces the driver for every adapter on this machine that uses it. Other machines aren't affected.

   **Plan for:** console or out-of-band access to the machine, such as its baseboard management controller (BMC), in case the network connection drops; a time when a restart of the machine is acceptable; and the vendor's rollback procedure, such as keeping the current driver package so that you can reinstall it.

### Failure: Storage adapter has default route configured: [ x.x.x.x ]. The storage adapter should not have a default route configured.

Current releases report this failure. A default route (`0.0.0.0/0`) on a Storage Adapter usually comes from a default gateway that was set together with a manual IP address, or from DHCP.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Check that the machine has another default route, on its management adapter, and record the route that you remove. This step changes nothing.
   ```powershell
   Get-NetRoute -DestinationPrefix 0.0.0.0/0 -AddressFamily IPv4 | Format-Table InterfaceAlias, NextHop, RouteMetric
   ```

   Expected result: the Storage Adapter's route and at least one route on the management adapter. Note the `NextHop` and `RouteMetric` of the Storage Adapter's route. If the Storage Adapter's route is the only one, stop: the machine needs its default gateway on the management adapter, and removing this route can disconnect it. Fix the management adapter first, as described in [Troubleshoot-Network-Test-NetworkDefaultGatewayRequirement](Troubleshoot-Network-Test-NetworkDefaultGatewayRequirement.md).
2. Remove the default route from the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetRoute -DestinationPrefix 0.0.0.0/0 -AddressFamily IPv4 | Remove-NetRoute
   ```

   PowerShell asks you to confirm the removal, once for the active configuration and once for the saved one. Answer `Y` for each, or `A` for all.

   **Changes:** removes the IPv4 default route of the Storage Adapter that your result names. The default routes of other adapters, including the management adapter, aren't affected.

   **Plan for:** if you're connected to the machine through that route, use its console or out-of-band access. To put the route back, run `Get-NetAdapter -Name $adapterName | New-NetRoute -DestinationPrefix 0.0.0.0/0 -AddressFamily IPv4 -NextHop <NextHop> -RouteMetric <RouteMetric>` with the values that you noted in step 1.
3. Verify that the Storage Adapter has no default route.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetRoute -DestinationPrefix 0.0.0.0/0 -AddressFamily IPv4
   ```

   Expected result: no routes. On an adapter that has none, PowerShell returns the error `No matching MSFT_NetRoute objects found`, which means the same thing.

If the result also lists IP addresses, follow the appropriate automatic-IP or customized-IP section above; don't remove required customized storage addresses.

### Failure: Adapter [ x ] exists but is not Up (current status: y). The Storage adapter must be in the Up state.

Current releases report this failure. The adapter is disabled, or its link is down.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Check the adapter's state. This step changes nothing.
   ```powershell
   Get-NetAdapter -Name $adapterName | Format-List Name, Status, MediaConnectionState, LinkSpeed
   ```

   Expected result: `Status` is `Up` and `MediaConnectionState` is `Connected`.
2. If `Status` is `Disabled`, enable the adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Enable-NetAdapter
   ```

   **Changes:** enables that Storage Adapter. Other adapters aren't affected.
3. If `Status` is `Disconnected`, check the cable, the transceiver and the switch port, or for a switchless storage network the cable to the other machine. Then run step 1 again.

### Failure: Expected [ 1 ] adapter with name [ x ]. But found [ n ].

The adapter name in the storage intent of your deployment must match exactly one physical adapter on each machine. With `n` = `0`, the machine has no physical adapter with that name, and step 3 of [Before you start the remediation steps](#before-you-start-the-remediation-steps) prints `This machine doesn't have exactly one physical adapter named <adapter> (found 0). Don't run the remediation steps.`

1. List the physical adapters on the machine. This step changes nothing.
   ```powershell
   Get-NetAdapter -Physical | Format-Table Name, InterfaceDescription, Status
   ```
2. Make the adapter names match, then run the validation again. If you rename an adapter, choose a physical adapter that isn't the management adapter and that no Network ATC intent includes:
   - Add Node: don't change the storage intent, which belongs to the running cluster. Run `Get-NetIntent` on an existing machine of the cluster to see the adapter names in the storage intent, and rename the adapter on the new machine to that name.
   - A deployment that hasn't started: rename the adapter on this machine the same way, or change the adapter names in the storage intent of the deployment to the names in this list. The intent applies to every machine, so the names must then be the same on all of them.
   ```powershell
   Rename-NetAdapter -Name "<CurrentName>" -NewName "<NameInStorageIntent>"
   ```

   **Changes:** renames that adapter on this machine only. Other adapters and machines aren't affected.
