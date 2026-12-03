# Overview

Environment Validator runs NetAdapter checks during Deployment, Update and ScaleOut actions in AzureLocal. The tool detects issues with NetAdapter requirements for Azure Local.

# Symptoms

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

# Issue Validation

If impacted, when the following PowerShell is run on a node, it returns no result.

```
Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*'}
```

## Where this failure appears

The event and the report files below are written only on the machine that ran the validator, so check each machine that reported the failure.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The command above returns nothing on the affected machine. `Invoke-AzStackHciHardwareValidation -Include Test-NetAdapter -PassThru` returns the record shown in [Symptoms](#symptoms). |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205 at level Warning: one event each time the check fails. The message is the check's result record in JSON, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. The event is on the machine that ran the validator. |
| Cluster logs using Get-ClusterLog | not-evident | The cluster log of the machine that ran the check, for a period that includes a failed check, has no line about it. The check reads the machine's adapters and doesn't touch a cluster resource. |
| Windows Failover Cluster Manager | not-evident | While the check fails, no role, resource or node changes state because of it, and no failover clustering warning or error is logged. If the adapters of a machine that's already in a cluster go down, the other machines log Event ID 1135, the machine leaves the cluster and its roles move to other machines. That's the outage itself, not this check. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | Each run of the validator writes `AzStackHciEnvironmentReport.json` and `AzStackHciEnvironmentReport.xml` under `$env:USERPROFILE\.AzStackHci` of the account that ran it, on the machine that ran it. The report holds the same result record under `Hardware`, with `"Name": "AzStackHci_Hardware_Test_NetAdapter"`. |

# Cause

The cause can be one or more of the following:
- NetAdapters must have a Status of Up.
- NetAdapters must be Physical Ethernet adapters
- NetAdapters must not be a USB device.
- NetAdapters must not be virtual.
- NetAdapters must be consistent across all Azure Local nodes.

# Mitigation Details

To verify which of the requirements are not met, run the following on all nodes.

```
Get-NetAdapter -Physical | Format-Table NdisMedium, Status, NdisPhysicalMedium, PnPDeviceID
```

Common issues:  
- NdisPhysicalMedium is 0 (Unspecified). Ensure the network adapter being used is qualified. https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements?view=azloc-24113#select-a-network-adapter and the drivers OEM drivers are installed. Inbox drivers are not allowed. 
- Interfaces is down during validation. Ensure the interface is Up.

## Bring an interface back Up

If every physical adapter on a machine is down, you probably can't reach it over the network. Sign in at its console, for example through the server's BMC remote console.

1. List the physical Ethernet adapters that aren't Up:

```powershell
Get-NetAdapter -Physical | Where-Object { $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*' -and $_.Status -ne 'Up' } | Format-Table Name, InterfaceDescription, Status -AutoSize
```

2. For each adapter in the list that this machine uses, look at its `Status`:

    - `Disabled`: the adapter is turned off in Windows. Turn it on with step 3.
    - `Disconnected`: the adapter is on in Windows but has no link. Check the cable, the transceiver and the switch port.

3. Turn on a disabled adapter. Replace `<adapter name>` with the `Name` from step 1, and run it once for each disabled adapter this machine uses:

```powershell
Enable-NetAdapter -Name '<adapter name>' -Confirm:$false
```

**Changes:** turns the adapter on in Windows. It doesn't change the adapter's IP address, VLAN or network intent settings. On a machine that's already in a cluster, the machine rejoins the cluster once its adapters are Up.

4. Check the result. The link can take 15 seconds or more to come up. This lists at least one adapter with `Status` `Up` when the machine meets this requirement:

```powershell
Get-NetAdapter -Physical | Where-Object { $_.NdisMedium -eq 0 -and $_.Status -eq 'Up' -and $_.NdisPhysicalMedium -eq 14 -and $_.PnPDeviceID -notlike 'USB\*'} | Format-Table Name, InterfaceDescription, Status, LinkSpeed -AutoSize
```

When it lists an adapter on every machine, run the validation again.
