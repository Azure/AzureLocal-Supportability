# AzStackHci_Hardware_Test_NetAdapter

## Overview

Environment Validator runs NetAdapter checks during Deployment and ScaleOut (add node) actions in AzureLocal. The tool detects issues with NetAdapter requirements for Azure Local. The pre-update health check that runs before an update doesn't run this check: from the hardware validator it runs only the system drive free space test.

## Symptoms

During validation, the Environment Validator for Hardware has a failed critical result and deployment is unable to continue. The result for this check looks like this (`NODE01` stands for the machine's name):

```text
HealthCheckSource  : Manual\Standard\Medium\Hardware\1a2b3c4d
Name               : AzStackHci_Hardware_Test_NetAdapter
DisplayName        : Test NetAdapter API NODE01
Tags               : {}
Title              : Test NetAdapter API
Status             : FAILURE
Severity           : CRITICAL
Description        : Checking NetAdapter has CIM data
Remediation        : https://aka.ms/hci-envch
TargetResourceID   : Machine: NODE01, Class: NetAdapter
TargetResourceName : Machine: NODE01, Class: NetAdapter
TargetResourceType : NetAdapter
Timestamp          : 12/3/2026 6:03:17 PM

 AdditionalData:

Key   : Detail
Value : NICs must be up and of type physical ethernet. They cannot be virtual or USB.
        NetAdapters must be consistent across all nodes use the following command to check NetAdapters meet these requirements:
        Get-NetAdapter -Physical | Format-Table NdisMedium, Status, NdisPhysicalMedium, PnPDeviceID
        To diagnose, run on NODE01:
          Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*' }

Key   : Status
Value : FAILURE

Key   : TimeStamp
Value : 12/03/2026 18:03:17

Key   : Resource
Value : Null

Key   : Source
Value : NODE01
```

This result means the validation did not find any NetAdapters suitable to use for Azure Local. When the check passes, the validator reports the combined result `AzStackHci_Hardware_NetAdapter` instead, so `AzStackHci_Hardware_Test_NetAdapter` appears only when this check fails.

## Issue Validation

If impacted, when the following PowerShell is run on a node, it returns no result.

```
Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*'}
```

### Where this failure appears

The event and the report files below are written only on the machine that ran the validator. During deployment, that's the machine running the deployment. During add node, it's the cluster machine that owned the `Azure Stack HCI Orchestrator Service Cluster Group` (`ECE Windows Service Cluster Group` on older clusters) when the add-node operation ran. That isn't necessarily the machine that ran the deployment or the one you started the add-node operation on, and it isn't the machine being added. `Get-ClusterGroup | Where-Object { $_.Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group' } | Format-Table Name, OwnerNode`, run on a machine that's already in the cluster, shows the group's current owner as `OwnerNode`. If it shows no row, the owner can't be read, so check every machine in the cluster. If the group has moved since the failure, check the other machines in the cluster too. In both cases the failing machine named in the record can be another one. For a run you start yourself, it's the machine you ran it on.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The command above returns nothing on the affected machine. `Invoke-AzStackHciHardwareValidation -Include Test-NetAdapter -PassThru` returns the record shown in [Symptoms](#symptoms). |
| Azure portal | shown | During deployment, the portal's validation results come from the instance's `deploymentSettings/default` resource, property `properties.reportedProperties.validationStatus.steps`. A failed validator step there has `status` `Error`, and its `exception` holds the failing result records with their `Name` and `Detail`. This check runs in the step **Azure Local Hardware** (**Azure Stack HCI Hardware** on older versions). The **Updates** page doesn't show this check: it lists the results of the pre-update health check (`updateSummaries/default`, property `properties.healthCheckResult`), which doesn't run it. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205 at level Warning: one event each time the check fails. The message is the check's result record in JSON, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. A run that passes writes the combined result `"Name": "AzStackHci_Hardware_NetAdapter"` at level Information instead. The event is on the machine that ran the validator. |
| Cluster logs using Get-ClusterLog | not-evident | The cluster log of the machine that ran the check, for a period that includes a failed check, has no line about it. The check reads the machine's adapters and doesn't touch a cluster resource. |
| Windows Failover Cluster Manager | not-evident | While the check fails, no role, resource or node changes state because of it, and no failover clustering warning or error is logged. If all the physical adapters of a machine that's already in a cluster go down, the other machines log Event ID 1135, the machine leaves the cluster and its roles move to other machines. That's the outage itself, not this check. One adapter going down while another stays Up doesn't remove the machine. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | Each run of the validator writes `AzStackHciEnvironmentReport.json` and `AzStackHciEnvironmentReport.xml` on the machine that ran it: a run you start yourself writes them under `$env:USERPROFILE\.AzStackHci` of your account, and deployment and add-node runs write them under `$env:LocalRootFolderPath\MASLogs`, with the same two names. Copies there with a date in the name are earlier reports that another operation renamed before its own run; they can still hold an earlier run's results, including this check's record, so check them by content and time. A later run (one you start yourself, a deployment or add-node retry, or on a deployed cluster the pre-update health check) replaces the `Hardware` results in these files, so copy the file before you run the validation again. The report holds the same result record under `Hardware`, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. |

## Cause

The cause can be one or more of the following:
- NetAdapters must have a Status of Up.
- NetAdapters must be Physical Ethernet adapters
- NetAdapters must not be a USB device.
- NetAdapters must not be virtual.
- NetAdapters must be consistent across all Azure Local nodes.

This check fails only when a machine has no physical adapter that meets the first four requirements. One adapter that's down, while another on the same machine qualifies, doesn't make it fail. Neither does a difference in adapters between machines, which is a separate consistency check.

## Mitigation Details

To verify which of the requirements are not met, run the following on all nodes.

```
Get-NetAdapter -Physical | Format-Table NdisMedium, Status, NdisPhysicalMedium, PnPDeviceID
```

Common issues:  
- NdisPhysicalMedium is 0 (Unspecified). Ensure the network adapter being used is qualified. https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements?view=azloc-24113#select-a-network-adapter and the drivers OEM drivers are installed. Inbox drivers are not allowed. 
- Interfaces is down during validation. Ensure the interface is Up.

### Bring an interface back Up

**Operator action.** If every physical adapter on a machine is down, you probably can't reach it over the network. A person signs in at the machine's console, for example through the remote console of its baseboard management controller (BMC), opens Windows PowerShell as an administrator, and runs the steps below there. Done when you have an elevated PowerShell window on the machine's console.

#### Step 1: List the adapters that aren't Up

```powershell
Get-NetAdapter -Physical | Where-Object { $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*' -and $_.Status -ne 'Up' } | Format-Table Name, InterfaceDescription, Status -AutoSize
```

#### Step 2: Check each adapter's status

For each adapter in the list that this machine uses, look at its `Status`. `Disabled` means the adapter is turned off in Windows: turn it on with step 3. `Disconnected` means it's on in Windows but has no link.

**Operator action.** For an adapter that's `Disconnected`, a person checks its cable, its transceiver and the switch port it connects to, at the server and at the switch. Step 4 checks this. Done when step 4 prints `NETADAPTER_UP` and `Get-NetAdapter -Name '<adapter name>'` shows that adapter's `Status` as `Up`. If the link doesn't come back after that, escalate to the network owner with the output of step 1.

#### Step 3: Turn on each disabled adapter this machine uses

**Stop here and confirm.** Before an adapter is turned on, a cluster administrator (or, before deployment, the machine's administrator) confirms it's safe: the adapter is one this machine uses, cabled for its network intents, and nobody turned it off on purpose, for example for a known fault or a change in progress. If it was turned off on purpose, don't turn it on; escalate to whoever turned it off. Replace `<adapter name>` with the `Name` from step 1, and run the block once for each adapter that's safe to turn on. Done when the block shows that adapter's `Status` as `Up`. The link can take 30 seconds or more to come up, so if it isn't `Up` yet, run the block's last line again every 15 seconds for up to 2 minutes. If it still isn't `Up` after 2 minutes, stop: if it shows `Disconnected`, see step 2; otherwise escalate to the cluster's network owner.

```powershell
$adapterName = '<adapter name>'
Enable-NetAdapter -Name $adapterName -Confirm:$false
Start-Sleep -Seconds 15
Get-NetAdapter -Name $adapterName | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

**Changes:** turns the adapter on in Windows. It doesn't change the adapter's IP address, VLAN or network intent settings. If the machine left its cluster because all its adapters were down, it usually rejoins within a few minutes once they're Up; step 4 checks this.

If the adapter shows `Disconnected` instead, see step 2. If turning it on disrupts the machine's network (another adapter drops, or you lose a connection that worked before), turn the same adapter off again in the same window with `Disable-NetAdapter -Name $adapterName -Confirm:$false`, and escalate to the cluster's network owner before you retry.

#### Step 4: Verify the fix

The link can take 15 seconds or more to come up; if it prints `NO_NETADAPTER_UP`, run it again every 15 seconds for up to 2 minutes. If it still prints `NO_NETADAPTER_UP`, go back to step 1 only if it lists an adapter you haven't handled yet. Otherwise stop and escalate, with the output of step 1 and of the table in Mitigation Details: to the network owner, or to the hardware vendor if the adapters show `NdisPhysicalMedium` 0. This prints `NETADAPTER_UP` and lists the adapters that meet the check's requirements, or prints `NO_NETADAPTER_UP` if none does yet. It's the check's own pass criterion: it doesn't tell you that every adapter you turned on is Up, so confirm those with step 3's output.

```powershell
$upAdapters = @(Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*'})
if ($upAdapters.Count -gt 0) { 'NETADAPTER_UP' } else { 'NO_NETADAPTER_UP' }
$upAdapters | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

On a machine that's already in a cluster, also check that the machine is a running cluster member. This prints `CLUSTER_NODE_UP` when its state is `Up`, `CLUSTER_NODE_NOT_UP` otherwise, or `CLUSTER_NODE_STATE_UNKNOWN` if the cluster can't be read from this machine:

```powershell
$clusterNode = $null
try { $clusterNode = Get-ClusterNode -Name $env:COMPUTERNAME -ErrorAction Stop } catch { $clusterNode = $null }
if ($null -eq $clusterNode) { 'CLUSTER_NODE_STATE_UNKNOWN' } elseif ("$($clusterNode.State)" -eq 'Up') { 'CLUSTER_NODE_UP' } else { 'CLUSTER_NODE_NOT_UP' }
$clusterNode | Format-Table Name, State, StatusInformation -AutoSize
```

If it doesn't print `CLUSTER_NODE_UP`, run it again every 30 seconds for up to 5 minutes. If it still doesn't, read the `State` and `StatusInformation` columns of its output.

**Stop here and confirm.** If `StatusInformation` is `Quarantined`, the machine left the cluster too often (by default 3 times in an hour) and stays out for a set time (by default 2 hours). A cluster administrator confirms that what took its adapters down is fixed before it's brought back. Done when the cluster node check above prints `CLUSTER_NODE_UP`.

```powershell
Start-ClusterNode -Name $env:COMPUTERNAME -ClearQuarantine
```

**Changes:** lets this machine rejoin the cluster now instead of after the quarantine time. Roles that moved to other machines don't move back by themselves.

**Stop here and confirm.** If `State` is `Paused`, a cluster administrator confirms that the machine should host roles again. Done when the cluster node check above prints `CLUSTER_NODE_UP`.

```powershell
Resume-ClusterNode -Name $env:COMPUTERNAME
```

**Changes:** lets this machine host roles again. Without `-Failback`, it doesn't move roles back to it.

In any other case, including `CLUSTER_NODE_STATE_UNKNOWN`, escalate to the cluster administrator with the check's output.

When it prints `NETADAPTER_UP` on every machine (and `CLUSTER_NODE_UP` on every machine that's in a cluster), run the validation again. That run replaces the `Hardware` results in the report files, so if you need the failing record, copy `AzStackHciEnvironmentReport.json` first, from the machine that [Where this failure appears](#where-this-failure-appears) names for the run that failed. On a machine that's already deployed, also do step 5.

#### Step 5: On a deployed machine, check Network ATC

After an adapter comes back Up, Network ATC can leave the network intent that uses it in `Failed` after its retries run out, and it stays there. This lists each intent, its adapters and its status on this machine, and prints `NETINTENT_FAILED` if an intent on this machine has failed, `NETINTENT_OK` if none has, or `NETINTENT_STATUS_UNKNOWN` if the status can't be read or has no row for this machine:

```powershell
$intentStatus = $null
try { $intentStatus = @(Get-NetIntentStatus -ErrorAction Stop | Where-Object { $_.Host -eq $env:COMPUTERNAME }) } catch { $intentStatus = $null }
if ($null -eq $intentStatus -or $intentStatus.Count -eq 0) { 'NETINTENT_STATUS_UNKNOWN' } elseif (@($intentStatus | Where-Object { "$($_.ConfigurationStatus)" -eq 'Failed' }).Count -gt 0) { 'NETINTENT_FAILED' } else { 'NETINTENT_OK' }
Get-NetIntent | Select-Object IntentName, @{ n = 'Adapters'; e = { $_.NetAdapterNamesAsList -join ', ' } } | Format-Table -AutoSize
$intentStatus | Format-Table IntentName, Host, ConfigurationStatus, ProvisioningStatus, Error, RetryCount -AutoSize
```

**Stop here and confirm.** If the intent that uses the adapter you turned on or recabled is `Failed` on this machine, a cluster administrator confirms that the intent uses that adapter and that what took the adapter down is fixed. Retry only that intent: replace `<intent name>` with its `IntentName`. Don't retry an intent whose fault isn't fixed, or one that doesn't use a recovered adapter; escalate those instead. Done when step 6 prints `NETINTENT_OK`.

```powershell
Set-NetIntentRetryState -Name '<intent name>' -NodeName $env:COMPUTERNAME
```

**Changes:** resets the retry state of that intent on this machine, so Network ATC applies it again. It doesn't change the intent's settings.

#### Step 6: Verify Network ATC

Run it again every 30 seconds for up to 15 minutes; it can take a minute or more, and an intent can pass through `Validating`, `Retrying`, `Pending` or `Provisioning` on the way. This prints `NETINTENT_OK` only when this machine has at least one intent status row and every row has `ConfigurationStatus` `Success` and `ProvisioningStatus` `Completed`. It prints `NETINTENT_NOT_READY` if a row is in any other state, and `NETINTENT_STATUS_UNKNOWN` if the status can't be read or has no row for this machine. Check that the intent you retried has its own row; if it doesn't, its status is unknown. If it doesn't print `NETINTENT_OK` within 15 minutes, stop retrying and escalate to the cluster's network owner with this output.

```powershell
$intentStatus = $null
try { $intentStatus = @(Get-NetIntentStatus -ErrorAction Stop | Where-Object { $_.Host -eq $env:COMPUTERNAME }) } catch { $intentStatus = $null }
if ($null -eq $intentStatus -or $intentStatus.Count -eq 0) { 'NETINTENT_STATUS_UNKNOWN' } elseif (@($intentStatus | Where-Object { "$($_.ConfigurationStatus)" -ne 'Success' -or "$($_.ProvisioningStatus)" -ne 'Completed' }).Count -gt 0) { 'NETINTENT_NOT_READY' } else { 'NETINTENT_OK' }
$intentStatus | Format-Table IntentName, Host, ConfigurationStatus, ProvisioningStatus, Error, RetryCount -AutoSize
```
