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

The event and the report files below are written only on the machine that ran the validator, so check each machine that reported the failure.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The command above returns nothing on the affected machine. `Invoke-AzStackHciHardwareValidation -Include Test-NetAdapter -PassThru` returns the record shown in [Symptoms](#symptoms). |
| Azure portal | shown | During deployment, the portal's validation results come from the instance's `deploymentSettings/default` resource, property `properties.reportedProperties.validationStatus.steps`. A failed validator step there has `status` `Error`, and its `exception` holds the failing result records with their `Name` and `Detail`. This check runs in the step **Azure Local Hardware** (**Azure Stack HCI Hardware** on older versions). The **Updates** page doesn't show this check: it lists the results of the pre-update health check (`updateSummaries/default`, property `properties.healthCheckResult`), which doesn't run it. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205 at level Warning: one event each time the check fails. The message is the check's result record in JSON, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. A run that passes writes the combined result `"Name": "AzStackHci_Hardware_NetAdapter"` at level Information instead. The event is on the machine that ran the validator. |
| Cluster logs using Get-ClusterLog | not-evident | The cluster log of the machine that ran the check, for a period that includes a failed check, has no line about it. The check reads the machine's adapters and doesn't touch a cluster resource. |
| Windows Failover Cluster Manager | not-evident | While the check fails, no role, resource or node changes state because of it, and no failover clustering warning or error is logged. If all the physical adapters of a machine that's already in a cluster go down, the other machines log Event ID 1135, the machine leaves the cluster and its roles move to other machines. That's the outage itself, not this check. One adapter going down while another stays Up doesn't remove the machine. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | Each run of the validator writes `AzStackHciEnvironmentReport.json` and `AzStackHciEnvironmentReport.xml` under `$env:USERPROFILE\.AzStackHci` of the account that ran it, on the machine that ran it. The report holds the same result record under `Hardware`, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. |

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

**Operator action.** If every physical adapter on a machine is down, you probably can't reach it over the network. A person signs in at the machine's console, for example through the remote console of its baseboard management controller (BMC), and runs the steps below there. Done when you're signed in at the console.

#### Step 1: List the adapters that aren't Up

```powershell
Get-NetAdapter -Physical | Where-Object { $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*' -and $_.Status -ne 'Up' } | Format-Table Name, InterfaceDescription, Status -AutoSize
```

#### Step 2: Check each adapter's status

For each adapter in the list that this machine uses, look at its `Status`. `Disabled` means the adapter is turned off in Windows: turn it on with step 3. `Disconnected` means it's on in Windows but has no link.

**Operator action.** For an adapter that's `Disconnected`, a person checks its cable, its transceiver and the switch port it connects to, at the server and at the switch. Step 4 checks this. Done when step 4 prints `NETADAPTER_UP`.

#### Step 3: Turn on each disabled adapter this machine uses

**Stop here and confirm.** The machine's administrator decides which disabled adapters this machine uses: the ones cabled for its network intents. Replace `<adapter name>` with the `Name` from step 1, and run the command once for each of those adapters. Step 4 checks this. Done when step 4 prints `NETADAPTER_UP`.

```powershell
Enable-NetAdapter -Name '<adapter name>' -Confirm:$false
```

**Changes:** turns the adapter on in Windows. It doesn't change the adapter's IP address, VLAN or network intent settings. If the machine left its cluster because all its adapters were down, it rejoins once they're Up.

#### Step 4: Verify the fix

The link can take 15 seconds or more to come up. This prints `NETADAPTER_UP` and lists the adapters that meet this requirement, or prints `NO_NETADAPTER_UP` if none does yet:

```powershell
$upAdapters = @(Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*'})
if ($upAdapters.Count -gt 0) { 'NETADAPTER_UP' } else { 'NO_NETADAPTER_UP' }
$upAdapters | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

When it prints `NETADAPTER_UP` on every machine, run the validation again. On a machine that's already deployed, also do step 5.

#### Step 5: On a deployed machine, check Network ATC

After an adapter comes back Up, Network ATC can leave the network intent that uses it in `Failed` after its retries run out, and it stays there. This lists this machine's intents and prints `NETINTENT_FAILED` if one has failed, or `NETINTENT_OK` if none has:

```powershell
$intentStatus = @(Get-NetIntentStatus | Where-Object { $_.Host -eq $env:COMPUTERNAME })
$failedIntents = @($intentStatus | Where-Object { $_.ConfigurationStatus -eq 'Failed' })
if ($failedIntents.Count -gt 0) { 'NETINTENT_FAILED' } else { 'NETINTENT_OK' }
$intentStatus | Format-Table IntentName, Host, ConfigurationStatus, ProvisioningStatus, Error, RetryCount -AutoSize
```

If it prints `NETINTENT_FAILED`, tell Network ATC to try again for each failed intent on this machine:

```powershell
$failedIntents = @(Get-NetIntentStatus | Where-Object { $_.Host -eq $env:COMPUTERNAME -and $_.ConfigurationStatus -eq 'Failed' })
foreach ($intent in $failedIntents) { Set-NetIntentRetryState -Name $intent.IntentName -NodeName $env:COMPUTERNAME }
```

**Changes:** resets the retry state of the failed intents on this machine, so Network ATC applies them again. It doesn't change the intents' settings.

#### Step 6: Verify Network ATC

It can take a minute or more. This prints `NETINTENT_OK` when no intent on this machine is `Failed`:

```powershell
$intentStatus = @(Get-NetIntentStatus | Where-Object { $_.Host -eq $env:COMPUTERNAME })
$failedIntents = @($intentStatus | Where-Object { $_.ConfigurationStatus -eq 'Failed' })
if ($failedIntents.Count -gt 0) { 'NETINTENT_FAILED' } else { 'NETINTENT_OK' }
$intentStatus | Format-Table IntentName, Host, ConfigurationStatus, ProvisioningStatus, Error, RetryCount -AutoSize
```
