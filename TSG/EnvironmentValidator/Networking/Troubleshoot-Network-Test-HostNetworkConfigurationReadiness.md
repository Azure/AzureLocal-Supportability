# AzStackHci_Network_Test_HostNetworkConfigurationReadiness

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_HostNetworkConfigurationReadiness</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment, Add Node, Pre-Update</strong></td>
  </tr>
</table>

## Overview

This validator is run per-node and checks that the Host Network Configuration is in an expected state.

## Requirements

The validator enforces the following requirements on each node:

1. Each Adapter defined in the intent must have a DNS Client Configuration (excluding storage adapters). Adapters that are members of an external VMSwitch are exempt: their IP configuration, including DNS, moves to the virtual network adapter on the switch (for example `vManagement(<intent name>)`), so they have no DNS Client Configuration of their own. On a deployed node the management and compute intent adapters are normally VMSwitch members.
2. Hyper-V must be running on the host node.
3. The Management VM Network Adapter must be connected to the Management VMSwitch.
4. All adapters defined in any intent must be physical NICs and in the "Up" state.
5. Management, Compute, and Storage intents must be defined in the system with the same adapters (they may be converged or non-converged).

## Troubleshooting Steps

### Check the host network configuration on each node

Run the script below in an elevated PowerShell session on each node. It reads the node's Network ATC intents and checks the intent adapters the way the validator does: requirement 1, requirement 4, and the VlanId and RSS properties. It doesn't check requirements 2, 3 and 5. It changes nothing. It prints the intent adapters, the adapters that are members of an external VMSwitch, one line for each failed check, and then one result line.

```powershell
& {
    # Reads this machine's Network ATC intents, network adapters, DNS client entries and VMSwitches. Changes nothing.
    try {
        $intents = @(Get-NetIntent -ErrorAction Stop)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
        $dnsClientAliases = @(Get-DnsClient -ErrorAction Stop | ForEach-Object { "$($_.InterfaceAlias)" })
        $vlanIds = @(Get-NetAdapterAdvancedProperty -RegistryKeyword 'VlanId' -ErrorAction Stop)
        $rss = @(Get-NetAdapterRss -ErrorAction Stop)
        $switches = @()
        if (Get-Command -Name 'Get-VMSwitch' -ErrorAction SilentlyContinue) {
            $switches = @(Get-VMSwitch -SwitchType 'External' -ErrorAction Stop)
        }
    } catch {
        "HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    if ($intents.Count -eq 0) {
        'HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE: No Network ATC intent is defined on this machine.'
        return
    }

    $intentAdapters = @($intents | ForEach-Object { @($_.NetAdapterNamesAsList) } | Where-Object { $_ } | Sort-Object -Unique)
    $storageAdapters = @($intents | Where-Object { $_.IsStorageIntentSet } | ForEach-Object { @($_.NetAdapterNamesAsList) } | Where-Object { $_ })
    $switchGuids = @($switches | ForEach-Object { $_.NetAdapterInterfaceGuid } | Where-Object { $_ } | ForEach-Object { ([guid]"$_").ToString() })
    $switchMembers = @($physical | Where-Object { $switchGuids -contains ([guid]"$($_.InterfaceGuid)").ToString() } | ForEach-Object { "$($_.Name)" })
    "Intent adapters: $($intentAdapters -join ', ')"
    "VMSwitch members (no DNS client of their own): $($switchMembers -join ', ')"

    # Requirement 1: intent adapters that are not storage adapters and not bound to an external VMSwitch need a DNS client entry.
    $dnsMissing = @($intentAdapters | Where-Object {
        $name = $_
        ($storageAdapters -notcontains $name) -and ($switchMembers -notcontains $name) -and
        (@($physical | Where-Object { "$($_.Name)" -eq $name }).Count -gt 0) -and
        ($dnsClientAliases -notcontains $name)
    })
    # Requirement 4: every intent adapter is a physical adapter in the Up state.
    $notPhysicalUp = @($intentAdapters | Where-Object {
        $name = $_
        @($physical | Where-Object { "$($_.Name)" -eq $name -and "$($_.Status)" -eq 'Up' }).Count -eq 0
    })
    # Every intent adapter exposes the VlanId advanced property with a value.
    $vlanMissing = @($intentAdapters | Where-Object {
        $name = $_
        @($vlanIds | Where-Object { "$($_.Name)" -eq $name -and $null -ne $_.RegistryValue }).Count -eq 0
    })
    # Every intent adapter returns RSS settings with a value for Enabled.
    $rssMissing = @($intentAdapters | Where-Object {
        $name = $_
        @($rss | Where-Object { "$($_.Name)" -eq $name -and "$($_.Enabled)" -ne '' }).Count -eq 0
    })

    if ($dnsMissing.Count -gt 0) { "DNS_CLIENT_CONFIG_MISSING_FOUND: $($dnsMissing -join ', ')" }
    if ($notPhysicalUp.Count -gt 0) { "PHYSICAL_ADAPTER_DOWN_FOUND: $($notPhysicalUp -join ', ')" }
    if ($vlanMissing.Count -gt 0) { "VLAN_ID_PROPERTY_MISSING_FOUND: $($vlanMissing -join ', ')" }
    if ($rssMissing.Count -gt 0) { "RSS_PROPERTY_MISSING_FOUND: $($rssMissing -join ', ')" }
    if (($dnsMissing.Count + $notPhysicalUp.Count + $vlanMissing.Count + $rssMissing.Count) -gt 0) {
        'HOST_NETWORK_READINESS_FAILURE_CONFIRMED'
    } else {
        'HOST_NETWORK_READINESS_FAILURE_NONE'
    }
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `HOST_NETWORK_READINESS_FAILURE_NONE` | The intent adapters on this node pass every check above. | If the validator still reports a failure for this node, read its detail as described in [Review Environment Validator Output](#review-environment-validator-output). The failure is in a requirement this script doesn't check. |
| `DNS_CLIENT_CONFIG_MISSING_FOUND` | The named intent adapters are not storage adapters, are not bound to an external VMSwitch, and have no DNS client configuration. | Follow [the DNS Client configuration failure](#failure-error-dns-client-configuration-is-missing-for-the-following-adapters-adapter-names) for each named adapter. |
| `PHYSICAL_ADAPTER_DOWN_FOUND` | The named intent adapters are missing, not physical, or not Up. | Follow [the physical adapter failure](#failure-error-the-following-adapters-are-not-physical-adapter-or-not-up-in-the-system-adapter-names) for each named adapter. |
| `VLAN_ID_PROPERTY_MISSING_FOUND` | The named intent adapters have no VlanId advanced property, or it has no value. | Follow [the VlanId failure](#failure-error-cannot-find-valid-advanced-property-vlanid-for-adapter-adapter-name) for each named adapter. |
| `RSS_PROPERTY_MISSING_FOUND` | The named intent adapters return no RSS settings, or RSS Enabled has no value. | Follow [the RSS failure](#failure-error-cannot-find-valid-rss-property-for-adapter-adapter-name) for each named adapter. |
| `HOST_NETWORK_READINESS_FAILURE_CONFIRMED` | At least one check failed. A line above it names the check and the adapters. | Follow the row for each line it printed, then run the script once more. If it prints this again, read the validator's detail as described in [Review Environment Validator Output](#review-environment-validator-output). |
| `HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE` | The script couldn't read the node's configuration, or no Network ATC intent is defined on this node, so it checked nothing. This isn't evidence that the node is healthy. | Fix the error it printed, and run the script once more. Before deployment, the intents exist only in the deployment configuration, so check the adapters named in the validator's detail with the steps for that failure below. |

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for summary of which Hosts are not configured properly. You can identify the host by the `TargetResourceID` field.

Here is an example:

```json
{
  "Name": "AzStackHci_Network_Test_HostNetworkConfigurationReadiness",
  "DisplayName": "Test if host network requirement meets for the deployment on all servers",
  "Tags": {},
  "Title": "Test host network configuration readiness",
  "Status": 1,
  "Severity": 2,
  "Description": "Checking host network configuration readiness status on <hostnode>",
  "Remediation": "Make sure host network configuration readiness is correct. Review detail message to find out the issue.",
  "TargetResourceID": "<hostnode>",
  "TargetResourceName": "HostNetworkReadiness",
  "TargetResourceType": "HostNetworkReadiness",
  "Timestamp": "\\/Date(timestamp)\\/",
  "AdditionalData": {
    "Detail": "On <hostnode>:\\nERROR: External VMSwitch ComputeSwitch(compute) is not having any VMNetworkAdapter attached to it.\\nERROR: Please remove the VMSwich, or add at least one VMNetworkAdapter to it.\\nPASS: DNS Client configuration has valid data for all adapters defined in intent\\nPASS: Hyper-V is running correctly on the system\\nPASS: External VMSwitch ConvergedSwitch(Management) have 2 VMNetworkAdapter(s) attached to it\\nPASS: At least 1 VMSwitch is having the network adapter defined in the management intent\\nPASS: All adapters defined in intent are physical NICs and Up in the system\\nPASS: Intent Management is already defined in the system with same adapter(s)\\nPASS: Intent Compute is already defined in the system with same adapter(s)\\nPASS: Intent Storage is already defined in the system with same adapter(s)",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>",
    "Resource": "HostNetworkReadiness configuration status",
    "Source": "<hostnode>"
  }
}
```

---

### Failure: External VMSwitch ComputeSwitch('intent name') is not having any VMNetworkAdapter attached to it. ERROR: Please remove the VMSwich, or add at least one VMNetworkAdapter to it.

On clusters with separate Compute, Management, and Storage intents, this validator will incorrectly report an error if the Compute VMSwitch does not have any VMNetworkAdapters attached to it. This happens if a node does not have any Virtual Machines running in it. Refer to the remediation steps below to work around this issue.

#### Example Failures

```text
ERROR: External VMSwitch ComputeSwitch(compute) is not having any VMNetworkAdapter attached to it.
ERROR: Please remove the VMSwich, or add at least one VMNetworkAdapter to it.
```

#### Remediation Steps

##### Create a temporary VM Network Adapter and attach it to the Compute VMSwitch

To work around this issue, you can create a temporary VM Network Adapter and attach it to the Compute VMSwitch. After proceeding with the update, you can remove this temporary adapter.

1. On each node that reports this error, run the following PowerShell command to create a temporary VM Network Adapter:

   ```powershell
   $switchName = "ConvergedSwitch(compute)" # <-- Replace with your Compute VMSwitch name (refer to error message)
   $adapterName = "TempVMNetAdapter"

   # Create a temporary VM Network Adapter on the host (Management OS)
   Add-VMNetworkAdapter -ManagementOS -Name $adapterName -SwitchName $switchName
   ```

2. Retry the validation, and if the error is resolved, proceed with the update operation.

3. After the update is complete, remove the temporary VM Network Adapter

   ```powershell
   $switchName = "ConvergedSwitch(compute)" # <-- Replace with your Compute VMSwitch name (refer to error message)
   $adapterName = "TempVMNetAdapter"

   # Remove the VM Network Adapter
   Remove-VMNetworkAdapter -ManagementOS -Name $adapterName
   Get-VMNetworkAdapter -ManagementOS -Name $adapterName -ErrorAction SilentlyContinue
   ```

### Failure: ERROR: DNS Client configuration is missing for the following adapter(s): 'adapter name(s)'

This error indicates that the DNS Client configuration is missing for one or more adapters defined in the intent. Usually this is caused by the Network Adapter being in the "Down" state.

#### Example Failures

```text
ERROR: DNS Client configuration is missing for the following adapter(s): ethernet
```

#### Remediation Steps

##### Make sure the Network Adapter is Up

1. On each node that reports this error, check the state of the Network Adapter:

   ```powershell
   Get-NetAdapter -Name "ethernet" # <-- Replace with the adapter name from the error message
   ```

2. If the adapter is in the "Down" state, ensure that it is physically connected and enabled. You can enable it using:
   ```powershell
   Enable-NetAdapter -Name "ethernet" # <-- Replace with the adapter name from the error message
   ```

### Failure: ERROR: Cannot find valid advanced property VlanId for adapter 'adapter name'

This error indicates that the VLAN ID Advanced Property could not be found for the specified adapter. This may happen if:

- The adapter is down
- The adapter driver is out of date

#### Example Failures

```text
ERROR: Cannot find valid advanced property VlanId for adapter 'ethernet'
```

#### Remediation Steps

##### Check that the Adapter exposes the VLAN ID Advanced Property

1. On each node that reports this error, check the advanced properties of the Network Adapter.
   ```powershell
   Get-NetAdapterAdvancedProperty -Name "ethernet" -RegistryKeyword "VlanId" # <-- Replace with the adapter name from the error message
   ```
2. If the VLAN ID property is not found, ensure that the adapter driver is up to date. Refer to the manufacturer's documentation for instructions on updating the driver.
   ```powershell
   Get-NetAdapter -Name "Ethernet" | Get-NetAdapterHardwareInfo | Format-List #< -- Replace with the adapter name from the error message
   ```

### Failure: ERROR: Cannot find valid RSS property for adapter 'adapter name'

This error indicates that the RSS (Receive Side Scaling) property could not be found for the specified adapter. This may happen if:

- The adapter is down
- The adapter driver is out of date
- The adapter does not support RSS

#### Example Failures

```text
ERROR: Cannot find valid RSS property for adapter 'ethernet'
```

#### Remediation Steps

##### Check that the Adapter supports RSS

1. On each node that reports this error, check that the adapter supports RSS.

   ```powershell
   Get-NetAdapterRss -Name "ethernet" # <-- Replace with the adapter name from the error message
   ```

2. If the adapter does not support RSS, you may need to replace it with a compatible adapter or update the driver to a version that supports RSS.

### Failure: ERROR: The following adapter(s) are not physical adapter or not Up in the system: 'adapter name(s)'

This error indicates that one or more adapters defined in the intent are not physical adapters or are not in the "Up" state.

#### Example Failures

```text
ERROR: The following adapter(s) are not physical adapter or not Up in the system: ethernet. Intent adapters should be physical adapters and Up in the system.
```

#### Remediation Steps

##### Check the Adapter State

1. On each node that reports this error, check the state of the Network Adapter:
   ```powershell
   Get-NetAdapter -Name "ethernet" # <-- Replace with the adapter name from the error message
   ```
2. If the adapter is in the "Down" state, ensure that it is physically connected and enabled. You can enable it using:
   ```powershell
   Enable-NetAdapter -Name "ethernet" # <-- Replace with the adapter name from the error message
   ```

