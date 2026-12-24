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

- **Causes this guide covers:** an intent adapter that is disabled or not connected, or whose driver doesn't provide the VlanId or RSS property, and, on builds whose validator checks it, a Compute VMSwitch with no VM network adapter.
- **Who fixes it:** the scripted steps enable disabled intent adapters on the node and don't restart it. Cabling and switch ports belong to your network team, and adapter drivers come from your hardware vendor (OEM).

## Requirements

The validator enforces the following requirements on each node:

1. Each Adapter defined in the intent must have a DNS Client Configuration. Adapters that are members of an external VMSwitch are exempt: their IP configuration, including DNS, moves to the virtual network adapter on the switch (for example `vManagement(<intent name>)`), so they have no DNS Client Configuration of their own. On a deployed node the management and compute intent adapters are normally VMSwitch members.
2. Hyper-V must be running on the host node.
3. The Management VM Network Adapter must be connected to the Management VMSwitch.
4. All adapters defined in any intent must be physical NICs and in the "Up" state.
5. Management, Compute, and Storage intents must be defined in the system with the same adapters (they may be converged or non-converged).

Terms used in this guide:

- **Intent:** a Network ATC intent names the physical adapters for one or more traffic types (management, compute, storage) and the configuration Network ATC applies to them.
- **External VMSwitch:** a Hyper-V virtual switch connected to physical adapters. Its member adapters carry no IP configuration of their own.
- **VlanId advanced property:** an adapter driver setting (registry keyword `VlanId`) for the VLAN ID the adapter tags its traffic with.
- **RSS:** Receive Side Scaling, which spreads an adapter's received traffic across processors.

## Troubleshooting Steps

Start with the validator's detail for the node: [Review Environment Validator Output](#review-environment-validator-output) says where to find it. Each `ERROR:` line in it maps to one section:

| `ERROR:` line starts with | Go to |
| --- | --- |
| `External VMSwitch ... is not having any VMNetworkAdapter attached to it` | [The empty VMSwitch failure](#failure-external-vmswitch-computeswitchintent-name-is-not-having-any-vmnetworkadapter-attached-to-it-error-please-remove-the-vmswich-or-add-at-least-one-vmnetworkadapter-to-it). Step 1 doesn't check this. |
| `DNS Client configuration is missing` | [Step 1](#step-1-check-the-host-network-configuration-on-each-node), then the Step 2 section it names |
| `The following adapter(s) are not physical adapter or not Up` | [Step 1](#step-1-check-the-host-network-configuration-on-each-node), then the Step 2 section it names |
| `Cannot find valid advanced property VlanId` | [Step 1](#step-1-check-the-host-network-configuration-on-each-node), then the Step 2 section it names |
| `Cannot find valid RSS property` or `RSS property [Enabled] does not have any value` | [Step 1](#step-1-check-the-host-network-configuration-on-each-node), then the Step 2 section it names |
| Any other `ERROR:` line | This guide has no steps for it. Contact Microsoft Support with the detail. |

### Step 1: Check the host network configuration on each node

Run the script below in an elevated PowerShell session on each node. It reads the node's Network ATC intents and checks the intent adapters the way the validator does: requirement 1, requirement 4, and the VlanId and RSS properties. It doesn't check requirements 2, 3 and 5. It changes nothing. It prints the intent adapters, the adapters that are members of an external VMSwitch, one line for each failed check, and then one result line.

```powershell
& {
    # Reads this machine's Network ATC intents, network adapters, DNS client entries and VMSwitches. Changes nothing.
    try {
        $intents = @(Get-NetIntent -ErrorAction Stop)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
        $dnsClientAliases = @(Get-DnsClient -ErrorAction Stop | ForEach-Object { "$($_.InterfaceAlias)" })
        # No adapter with a VlanId property is not a read failure; any other error is.
        $vlanIds = @(try { Get-NetAdapterAdvancedProperty -RegistryKeyword 'VlanId' -ErrorAction Stop } catch { if ("$($_.CategoryInfo.Category)" -ne 'ObjectNotFound') { throw } })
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

    $intentAdapters = @($intents | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
    if ($intentAdapters.Count -eq 0) { 'HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE: No intent lists an adapter.'; return }
    $switchGuids = @($switches | ForEach-Object { $_.NetAdapterInterfaceGuid } | Where-Object { $_ } | ForEach-Object { ([guid]"$_").ToString() })
    $switchMembers = @($physical | Where-Object { $switchGuids -contains ([guid]"$($_.InterfaceGuid)").ToString() } | ForEach-Object { "$($_.Name)" })
    "Intent adapters: $($intentAdapters -join ', ')"
    "VMSwitch members (no DNS client of their own): $($switchMembers -join ', ')"

    # Requirement 1: intent adapters that are not bound to an external VMSwitch need a DNS client entry.
    $dnsMissing = @($intentAdapters | Where-Object {
        $name = $_
        ($switchMembers -notcontains $name) -and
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
| `DNS_CLIENT_CONFIG_MISSING_FOUND` | The named intent adapters are not bound to an external VMSwitch and have no DNS client configuration. | Follow [If the check prints `DNS_CLIENT_CONFIG_MISSING_FOUND`](#if-the-check-prints-dns_client_config_missing_found) in Step 2. |
| `PHYSICAL_ADAPTER_DOWN_FOUND` | The named intent adapters are missing, not physical, or not Up. | Follow [If the check prints `PHYSICAL_ADAPTER_DOWN_FOUND`](#if-the-check-prints-physical_adapter_down_found) in Step 2. |
| `VLAN_ID_PROPERTY_MISSING_FOUND` | The named intent adapters have no VlanId advanced property, or it has no value. | Follow [If the check prints `VLAN_ID_PROPERTY_MISSING_FOUND`](#if-the-check-prints-vlan_id_property_missing_found) in Step 2. |
| `RSS_PROPERTY_MISSING_FOUND` | The named intent adapters return no RSS settings, or RSS Enabled has no value. | Follow [If the check prints `RSS_PROPERTY_MISSING_FOUND`](#if-the-check-prints-rss_property_missing_found) in Step 2. |
| `HOST_NETWORK_READINESS_FAILURE_CONFIRMED` | At least one check failed. A line above it names the check and the adapters. | Follow [Step 2](#step-2-fix-the-adapters-the-check-names) for each `_FOUND` line it printed, then run [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE` | The script couldn't read the node's configuration, or no Network ATC intent is defined on this node, so it checked nothing. This isn't evidence that the node is healthy. | Fix the error it printed, and run the script once more. Before deployment, the intents exist only in the deployment configuration, so check the adapters named in the validator's detail with the steps for that failure below. |

#### Where this failure appears

How this failure looks in each administrator tool. A `shown` row names the signal and where to find it, a `not-evident` row states the scoped check that found nothing, and an `absent` row is not characterized yet.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On each node, [Step 1](#step-1-check-the-host-network-configuration-on-each-node) prints `PHYSICAL_ADAPTER_DOWN_FOUND` with the adapter's name for an intent adapter that isn't Up (and `DNS_CLIENT_CONFIG_MISSING_FOUND` when that adapter isn't a VMSwitch member), then `HOST_NETWORK_READINESS_FAILURE_CONFIRMED`. It reports only the node it runs on. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Event Viewer > AzStackHciEnvironmentChecker (source AzStackHciEnvironmentChecker/Telemetry, Event ID 17205) records it: `{"ActionPlanId":"<guid>", "Name": "AzStackHci_Network_Test_HostNetworkConfigurationReadiness", "DisplayName": "Test if host network requirement meets for the deployment on all servers", "Tags": { }, "Title": "Test host network configuration...`. Filter on `Name` = `AzStackHci_Network_Test_HostNetworkConfigurationReadiness`: Event ID 17205 is written for every check, at level Warning for a failure and Information for a pass. The event is on the machine that ran the health check; if you are not sure which node that was, check each one. |
| Cluster logs using Get-ClusterLog | absent | Not characterized. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | shown | In Windows Admin Center, Events shows Event ID 17205 from AzStackHciEnvironmentChecker/Telemetry in the AzStackHciEnvironmentChecker log: `{"ActionPlanId":"<guid>", "Name": "AzStackHci_Network_Test_HostNetworkConfigurationReadiness", "DisplayName": "Test if host network requirement meets for the deployment on all servers", "Tags": { }, "Title": "Test host network configuration...`. Connect Events to the node that ran the check. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | The system health check result file `C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` records it: `"Name": "AzStackHci_Network_Test_HostNetworkConfigurationReadiness",`. The system health check run writes that file, under `Updates\HealthCheck\System\` on the infrastructure share, only for the daily run and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (after a validator exception it holds only the exception records), and only the newest few runs are kept. A pre-update health check for a specific update writes to `Updates\HealthCheck\<update name>\` instead, and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check. |

### Step 2: Fix the adapters the check names

Follow the section below for each `_FOUND` line the check printed. Start with `PHYSICAL_ADAPTER_DOWN_FOUND` when the check prints it: an adapter that is disabled or not connected also fails the other three checks. Run each script in an elevated PowerShell session on the node that printed the line. Each script finds the adapters the same way the check does: it reads the intent adapters again and exempts the members of an external VMSwitch from the DNS check. When nothing needs fixing, it prints a line that ends in `_FIX_NOT_NEEDED` and changes nothing.

#### If the check prints `PHYSICAL_ADAPTER_DOWN_FOUND`

This script enables each intent adapter that the check reports as not Up and that is disabled, as in [the physical adapter failure](#failure-error-the-following-adapters-are-not-physical-adapter-or-not-up-in-the-system-adapter-names). It then waits up to 30 seconds for the adapter to come Up.

**Changes:** Enables the disabled intent adapters that the check reports as not Up. It doesn't change an adapter that is enabled, and doesn't change cabling, switch ports, or intents.

```powershell
& {
    # Enables the intent adapters that the check reports as not Up and that are disabled. Changes no other adapter.
    $find = {
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
        $intentAdapters | Where-Object {
            $name = $_
            @($physical | Where-Object { "$($_.Name)" -eq $name -and "$($_.Status)" -eq 'Up' }).Count -eq 0
        }
    }
    try {
        $intentAdapters = @(Get-NetIntent -ErrorAction Stop | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
        $affected = @(& $find)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
    } catch {
        "PHYSICAL_ADAPTER_FIX_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    if ($intentAdapters.Count -eq 0) { 'PHYSICAL_ADAPTER_FIX_UNAVAILABLE: No intent lists an adapter.'; return }
    if ($affected.Count -eq 0) { 'PHYSICAL_ADAPTER_FIX_NOT_NEEDED: Every intent adapter is a physical adapter in the Up state.'; return }

    $disabled = @($physical | Where-Object { $affected -contains "$($_.Name)" -and "$($_.Status)" -eq 'Disabled' } | ForEach-Object { "$($_.Name)" })
    foreach ($name in $disabled) {
        try { Get-NetAdapter -Physical | Where-Object { $_.Name -eq $name } | Enable-NetAdapter -Confirm:$false -ErrorAction Stop; "ADAPTER_ENABLED: $name" }
        catch { "ADAPTER_ENABLE_FAILED: ${name}: $($_.Exception.Message)" }
    }
    # Gives an enabled adapter up to 30 seconds to come Up.
    $deadline = (Get-Date).AddSeconds(30)
    while ($disabled.Count -gt 0 -and (Get-Date) -lt $deadline -and @($affected | Where-Object { $disabled -contains $_ }).Count -gt 0) {
        Start-Sleep -Seconds 3
        try { $affected = @(& $find) } catch { $affected = @($affected) }
    }
    if ($affected.Count -eq 0) { 'PHYSICAL_ADAPTER_FIXED'; return }
    $physicalRead = $true
    $physical = @(try { Get-NetAdapter -Physical -ErrorAction Stop } catch { $physicalRead = $false })
    $detail = @($affected | ForEach-Object {
        $name = $_
        $adapter = @($physical | Where-Object { "$($_.Name)" -eq $name })
        if (-not $physicalRead) { "$name (state couldn't be read)" }
        elseif ($adapter.Count -gt 0) { "$name ($($adapter[0].Status))" } else { "$name (not found as a physical adapter)" }
    })
    "PHYSICAL_ADAPTER_NEEDS_PERSON: $($detail -join ', ')"
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `PHYSICAL_ADAPTER_FIX_NOT_NEEDED` | Every intent adapter is a physical adapter in the Up state. Nothing was changed. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `PHYSICAL_ADAPTER_FIXED` | The script enabled the adapters on the `ADAPTER_ENABLED` lines, and every intent adapter is now Up. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `PHYSICAL_ADAPTER_NEEDS_PERSON` | The named adapters are still not Up. The state in parentheses says why: `Disconnected`, `Disabled` (an `ADAPTER_ENABLE_FAILED` line gives the error), or not found as a physical adapter. | Follow [If the fix prints `PHYSICAL_ADAPTER_NEEDS_PERSON`](#if-the-fix-prints-physical_adapter_needs_person). |
| `PHYSICAL_ADAPTER_FIX_UNAVAILABLE` | The script couldn't read the node's intents or adapters, and changed nothing. | Fix the error it printed, and run the script once more. If it prints this again, contact Microsoft Support with its output. |

##### If the fix prints `PHYSICAL_ADAPTER_NEEDS_PERSON`

**Operator action.** A person with access to the machine and its network switch checks each adapter the fix names. For an adapter that is `Disconnected`, connect its cable or bring up its switch port. For an adapter that is still `Disabled`, contact Microsoft Support with the error on the `ADAPTER_ENABLE_FAILED` line. For an adapter that isn't found as a physical adapter, the intent names an adapter this machine doesn't have: contact Microsoft Support before you change an intent. The script leaves enabled the adapters on its `ADAPTER_ENABLED` lines. If someone disabled one of them on purpose, for example while its hardware waits for a repair, disable it again with `Disable-NetAdapter -Name <adapter name> -Confirm:$false` and contact Microsoft Support. Done when the check in Step 3 prints `HOST_NETWORK_READINESS_FAILURE_NONE`, or no longer prints a `PHYSICAL_ADAPTER_DOWN_FOUND` line. Step 3 checks this.

#### If the check prints `DNS_CLIENT_CONFIG_MISSING_FOUND`

An intent adapter that isn't a member of an external VMSwitch gets a DNS client configuration when it is enabled and has an IP interface. As [the DNS Client configuration failure](#failure-error-dns-client-configuration-is-missing-for-the-following-adapters-adapter-names) says, the usual cause is an adapter that is down. This script enables each adapter the check names that is disabled, then waits up to 30 seconds for its DNS client configuration.

**Changes:** Enables the disabled intent adapters that the check reports with no DNS client configuration. It doesn't change an adapter that is enabled, and doesn't change IP or DNS settings.

```powershell
& {
    # Enables the intent adapters that the check reports with no DNS client configuration and that are disabled. Changes no other adapter.
    $find = {
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
        $dnsClientAliases = @(Get-DnsClient -ErrorAction Stop | ForEach-Object { "$($_.InterfaceAlias)" })
        $intentAdapters | Where-Object {
            $name = $_
            ($switchMembers -notcontains $name) -and
            (@($physical | Where-Object { "$($_.Name)" -eq $name }).Count -gt 0) -and
            ($dnsClientAliases -notcontains $name)
        }
    }
    try {
        $intentAdapters = @(Get-NetIntent -ErrorAction Stop | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
        $switches = @()
        if (Get-Command -Name 'Get-VMSwitch' -ErrorAction SilentlyContinue) {
            $switches = @(Get-VMSwitch -SwitchType 'External' -ErrorAction Stop)
        }
        $switchGuids = @($switches | ForEach-Object { $_.NetAdapterInterfaceGuid } | Where-Object { $_ } | ForEach-Object { ([guid]"$_").ToString() })
        $switchMembers = @(Get-NetAdapter -Physical -ErrorAction Stop | Where-Object { $switchGuids -contains ([guid]"$($_.InterfaceGuid)").ToString() } | ForEach-Object { "$($_.Name)" })
        $affected = @(& $find)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
    } catch {
        "DNS_CLIENT_FIX_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    if ($intentAdapters.Count -eq 0) { 'DNS_CLIENT_FIX_UNAVAILABLE: No intent lists an adapter.'; return }
    if ($affected.Count -eq 0) { 'DNS_CLIENT_FIX_NOT_NEEDED: Every intent adapter outside an external VMSwitch has a DNS client configuration.'; return }

    $disabled = @($physical | Where-Object { $affected -contains "$($_.Name)" -and "$($_.Status)" -eq 'Disabled' } | ForEach-Object { "$($_.Name)" })
    foreach ($name in $disabled) {
        try { Get-NetAdapter -Physical | Where-Object { $_.Name -eq $name } | Enable-NetAdapter -Confirm:$false -ErrorAction Stop; "ADAPTER_ENABLED: $name" }
        catch { "ADAPTER_ENABLE_FAILED: ${name}: $($_.Exception.Message)" }
    }
    # Gives an enabled adapter up to 30 seconds to get its settings.
    $deadline = (Get-Date).AddSeconds(30)
    while ($disabled.Count -gt 0 -and (Get-Date) -lt $deadline -and @($affected | Where-Object { $disabled -contains $_ }).Count -gt 0) {
        Start-Sleep -Seconds 3
        try { $affected = @(& $find) } catch { $affected = @($affected) }
    }
    if ($affected.Count -eq 0) { 'DNS_CLIENT_FIXED'; return }
    $physicalRead = $true
    $physical = @(try { Get-NetAdapter -Physical -ErrorAction Stop } catch { $physicalRead = $false })
    $detail = @($affected | ForEach-Object {
        $name = $_
        $adapter = @($physical | Where-Object { "$($_.Name)" -eq $name })
        if (-not $physicalRead) { "$name (state couldn't be read)" }
        elseif ($adapter.Count -gt 0) { "$name ($($adapter[0].Status))" } else { "$name (not found as a physical adapter)" }
    })
    "DNS_CLIENT_NEEDS_PERSON: $($detail -join ', ')"
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `DNS_CLIENT_FIX_NOT_NEEDED` | Every intent adapter outside an external VMSwitch has a DNS client configuration. Nothing was changed. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `DNS_CLIENT_FIXED` | The script enabled the adapters on the `ADAPTER_ENABLED` lines, and they now have a DNS client configuration. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `DNS_CLIENT_NEEDS_PERSON` | The named adapters still have no DNS client configuration. The state in parentheses is the adapter's state. | Follow [If the fix prints `DNS_CLIENT_NEEDS_PERSON`](#if-the-fix-prints-dns_client_needs_person). |
| `DNS_CLIENT_FIX_UNAVAILABLE` | The script couldn't read the node's intents, adapters, DNS client entries, or VMSwitches, and changed nothing. | Fix the error it printed, and run the script once more. If it prints this again, contact Microsoft Support with its output. |

##### If the fix prints `DNS_CLIENT_NEEDS_PERSON`

**Operator action.** A person with access to the machine and its network switch checks each adapter the fix names. For an adapter that isn't `Up`, connect its cable or bring up its switch port. An adapter that is `Up` and still has no DNS client configuration has no IP interface. This guide has no safe scripted fix for that, because the node's network intents manage these adapters' settings: contact Microsoft Support with the output of Step 1 and of this script. Done when the check in Step 3 prints `HOST_NETWORK_READINESS_FAILURE_NONE`, or no longer prints a `DNS_CLIENT_CONFIG_MISSING_FOUND` line. Step 3 checks this.

#### If the check prints `VLAN_ID_PROPERTY_MISSING_FOUND`

As [the VlanId failure](#failure-error-cannot-find-valid-advanced-property-vlanid-for-adapter-adapter-name) says, an adapter that is down or has an out-of-date driver can be missing the VlanId advanced property. This script enables each adapter the check names that is disabled, then waits up to 30 seconds for the property. It doesn't set a VlanId value: an adapter that is missing the property needs a driver that provides it.

**Changes:** Enables the disabled intent adapters that the check reports with no VlanId property. It doesn't change an adapter that is enabled, and doesn't change advanced properties or drivers.

```powershell
& {
    # Enables the intent adapters that the check reports with no VlanId property and that are disabled. Changes no other adapter.
    $find = {
        $vlanIds = @(try { Get-NetAdapterAdvancedProperty -RegistryKeyword 'VlanId' -ErrorAction Stop } catch { if ("$($_.CategoryInfo.Category)" -ne 'ObjectNotFound') { throw } })
        $intentAdapters | Where-Object {
            $name = $_
            @($vlanIds | Where-Object { "$($_.Name)" -eq $name -and $null -ne $_.RegistryValue }).Count -eq 0
        }
    }
    try {
        $intentAdapters = @(Get-NetIntent -ErrorAction Stop | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
        $affected = @(& $find)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
    } catch {
        "VLAN_ID_FIX_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    if ($intentAdapters.Count -eq 0) { 'VLAN_ID_FIX_UNAVAILABLE: No intent lists an adapter.'; return }
    if ($affected.Count -eq 0) { 'VLAN_ID_FIX_NOT_NEEDED: Every intent adapter has the VlanId advanced property with a value.'; return }

    $disabled = @($physical | Where-Object { $affected -contains "$($_.Name)" -and "$($_.Status)" -eq 'Disabled' } | ForEach-Object { "$($_.Name)" })
    foreach ($name in $disabled) {
        try { Get-NetAdapter -Physical | Where-Object { $_.Name -eq $name } | Enable-NetAdapter -Confirm:$false -ErrorAction Stop; "ADAPTER_ENABLED: $name" }
        catch { "ADAPTER_ENABLE_FAILED: ${name}: $($_.Exception.Message)" }
    }
    # Gives an enabled adapter up to 30 seconds to get its settings.
    $deadline = (Get-Date).AddSeconds(30)
    while ($disabled.Count -gt 0 -and (Get-Date) -lt $deadline -and @($affected | Where-Object { $disabled -contains $_ }).Count -gt 0) {
        Start-Sleep -Seconds 3
        try { $affected = @(& $find) } catch { $affected = @($affected) }
    }
    if ($affected.Count -eq 0) { 'VLAN_ID_FIXED'; return }
    $physicalRead = $true
    $physical = @(try { Get-NetAdapter -Physical -ErrorAction Stop } catch { $physicalRead = $false })
    $detail = @($affected | ForEach-Object {
        $name = $_
        $adapter = @($physical | Where-Object { "$($_.Name)" -eq $name })
        $readFailed = $false
        $property = @(try { Get-NetAdapterAdvancedProperty -RegistryKeyword 'VlanId' -ErrorAction Stop | Where-Object { "$($_.Name)" -eq $name } } catch { if ("$($_.CategoryInfo.Category)" -ne 'ObjectNotFound') { $readFailed = $true } })
        $state = if (-not $physicalRead) { "state couldn't be read" } elseif ($adapter.Count -gt 0) { "$($adapter[0].Status)" } else { 'not found as a physical adapter' }
        if ($readFailed) { "$name ($state, VlanId property couldn't be read)" }
        elseif ($property.Count -gt 0) { "$name ($state, VlanId has no value)" } else { "$name ($state, no VlanId property)" }
    })
    "VLAN_ID_NEEDS_PERSON: $($detail -join ', ')"
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `VLAN_ID_FIX_NOT_NEEDED` | Every intent adapter has the VlanId advanced property with a value. Nothing was changed. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `VLAN_ID_FIXED` | The script enabled the adapters on the `ADAPTER_ENABLED` lines, and they now have the VlanId property. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `VLAN_ID_NEEDS_PERSON` | The named adapters still have no VlanId property with a value. The parentheses give the adapter's state and whether the property is missing or has no value. | Follow [If the fix prints `VLAN_ID_NEEDS_PERSON`](#if-the-fix-prints-vlan_id_needs_person). |
| `VLAN_ID_FIX_UNAVAILABLE` | The script couldn't read the node's intents or adapters, and changed nothing. | Fix the error it printed, and run the script once more. If it prints this again, contact Microsoft Support with its output. |

##### If the fix prints `VLAN_ID_NEEDS_PERSON`

**Changes:** Installs a new driver on the named adapters. It doesn't change other adapters or the intents.

**Plan for:** One node at a time, with its workloads moved off first. Out-of-band access to the machine (its BMC console), in case the adapter carries your remote session. The OEM's driver rollback or support path.

> [!WARNING]
> Updating an adapter driver restarts that adapter, so it can drop the adapter's traffic, including a Remote Desktop session that uses it.

**Operator action.** A person signed in to the machine at its console or with Remote Desktop handles each adapter the fix names, one node at a time. For an adapter with no VlanId property: before the change, check that every virtual disk is Healthy and no storage repair job is running, then suspend the node as described in [Suspend and resume Azure Local machines for maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Before you touch the adapter, wait until `(Get-ClusterNode -Name <node name>).DrainStatus` is `Completed`. If the drain fails, or the status doesn't reach `Completed`, stop: leave the node as it is and follow the OEM's recovery path, or contact Microsoft Support. Update its driver from your hardware vendor's Solution Builder Extension package or validated driver package for Azure Local, following the vendor's installation steps, not a generic driver download; the hardware details in [the VlanId failure](#failure-error-cannot-find-valid-advanced-property-vlanid-for-adapter-adapter-name) identify the adapter. After the change, run the check in Step 3. Only when it prints `HOST_NETWORK_READINESS_FAILURE_NONE`, as the [Step 3 results table](#step-3-verify-the-fix-run-the-check-again) says, resume the node as described in the same article, and wait until every virtual disk is Healthy and no repair job is running before you go to the next node. If it prints anything else, keep the node suspended and follow the OEM's recovery path, or contact Microsoft Support. For an adapter whose VlanId has no value, don't set the property by hand: Network ATC manages the configuration of intent adapters, including the VLANs of storage adapters, and corrects changes to it. Contact Microsoft Support with the output of this script. Done when the check in Step 3 prints `HOST_NETWORK_READINESS_FAILURE_NONE`, or no longer prints a `VLAN_ID_PROPERTY_MISSING_FOUND` line. Step 3 checks this.

#### If the check prints `RSS_PROPERTY_MISSING_FOUND`

As [the RSS failure](#failure-error-cannot-find-valid-rss-property-for-adapter-adapter-name) says, an adapter that is down, has an out-of-date driver, or doesn't support RSS returns no RSS settings. RSS that is turned off doesn't fail this check, because the adapter still returns its RSS settings, so `Enable-NetAdapterRss` doesn't fix this finding. This script enables each adapter the check names that is disabled, then waits up to 30 seconds for its RSS settings.

**Changes:** Enables the disabled intent adapters that the check reports with no RSS settings. It doesn't change an adapter that is enabled, and doesn't change RSS settings or drivers.

```powershell
& {
    # Enables the intent adapters that the check reports with no RSS settings and that are disabled. Changes no other adapter.
    $find = {
        $rss = @(Get-NetAdapterRss -ErrorAction Stop)
        $intentAdapters | Where-Object {
            $name = $_
            @($rss | Where-Object { "$($_.Name)" -eq $name -and "$($_.Enabled)" -ne '' }).Count -eq 0
        }
    }
    try {
        $intentAdapters = @(Get-NetIntent -ErrorAction Stop | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
        $affected = @(& $find)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
    } catch {
        "RSS_FIX_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    if ($intentAdapters.Count -eq 0) { 'RSS_FIX_UNAVAILABLE: No intent lists an adapter.'; return }
    if ($affected.Count -eq 0) { 'RSS_FIX_NOT_NEEDED: Every intent adapter returns RSS settings with a value for Enabled.'; return }

    $disabled = @($physical | Where-Object { $affected -contains "$($_.Name)" -and "$($_.Status)" -eq 'Disabled' } | ForEach-Object { "$($_.Name)" })
    foreach ($name in $disabled) {
        try { Get-NetAdapter -Physical | Where-Object { $_.Name -eq $name } | Enable-NetAdapter -Confirm:$false -ErrorAction Stop; "ADAPTER_ENABLED: $name" }
        catch { "ADAPTER_ENABLE_FAILED: ${name}: $($_.Exception.Message)" }
    }
    # Gives an enabled adapter up to 30 seconds to get its settings.
    $deadline = (Get-Date).AddSeconds(30)
    while ($disabled.Count -gt 0 -and (Get-Date) -lt $deadline -and @($affected | Where-Object { $disabled -contains $_ }).Count -gt 0) {
        Start-Sleep -Seconds 3
        try { $affected = @(& $find) } catch { $affected = @($affected) }
    }
    if ($affected.Count -eq 0) { 'RSS_FIXED'; return }
    $physicalRead = $true
    $physical = @(try { Get-NetAdapter -Physical -ErrorAction Stop } catch { $physicalRead = $false })
    $detail = @($affected | ForEach-Object {
        $name = $_
        $adapter = @($physical | Where-Object { "$($_.Name)" -eq $name })
        if (-not $physicalRead) { "$name (state couldn't be read)" }
        elseif ($adapter.Count -gt 0) { "$name ($($adapter[0].Status))" } else { "$name (not found as a physical adapter)" }
    })
    "RSS_NEEDS_PERSON: $($detail -join ', ')"
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `RSS_FIX_NOT_NEEDED` | Every intent adapter returns RSS settings with a value for Enabled. Nothing was changed. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `RSS_FIXED` | The script enabled the adapters on the `ADAPTER_ENABLED` lines, and they now return RSS settings. | Go to [Step 3](#step-3-verify-the-fix-run-the-check-again). |
| `RSS_NEEDS_PERSON` | The named adapters still return no RSS settings. The state in parentheses is the adapter's state. | Follow [If the fix prints `RSS_NEEDS_PERSON`](#if-the-fix-prints-rss_needs_person). |
| `RSS_FIX_UNAVAILABLE` | The script couldn't read the node's intents, adapters, or RSS settings, and changed nothing. | Fix the error it printed, and run the script once more. If it prints this again, contact Microsoft Support with its output. |

##### If the fix prints `RSS_NEEDS_PERSON`

**Changes:** Installs a new driver on the named adapters, or replaces an adapter that doesn't support RSS. It doesn't change other adapters or the intents.

**Plan for:** One node at a time, with its workloads moved off first. Out-of-band access to the machine (its BMC console), in case the adapter carries your remote session. The OEM's driver rollback or support path.

> [!WARNING]
> Updating an adapter driver restarts that adapter, so it can drop the adapter's traffic, including a Remote Desktop session that uses it. Replacing an adapter is a hardware change on the machine.

**Operator action.** A person signed in to the machine at its console or with Remote Desktop works on one node at a time. Before the change, check that every virtual disk is Healthy and no storage repair job is running, then suspend the node as described in [Suspend and resume Azure Local machines for maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Before you touch the adapter, wait until `(Get-ClusterNode -Name <node name>).DrainStatus` is `Completed`. If the drain fails, or the status doesn't reach `Completed`, stop: leave the node as it is and follow the OEM's recovery path, or contact Microsoft Support. Then they update the driver of each adapter the fix names to a version that supports RSS, from your hardware vendor's Solution Builder Extension package or validated driver package for Azure Local, following the vendor's installation steps, not a generic driver download. If the adapter model doesn't support RSS, they replace it with an adapter that does, following the OEM's replacement procedure. After the change, run the check in Step 3. Only when it prints `HOST_NETWORK_READINESS_FAILURE_NONE`, as the [Step 3 results table](#step-3-verify-the-fix-run-the-check-again) says, resume the node as described in the same article, and wait until every virtual disk is Healthy and no repair job is running before you go to the next node. If it prints anything else, keep the node suspended and follow the OEM's recovery path, or contact Microsoft Support. Done when the check in Step 3 prints `HOST_NETWORK_READINESS_FAILURE_NONE`, or no longer prints an `RSS_PROPERTY_MISSING_FOUND` line. Step 3 checks this.

### Step 3: Verify the fix: run the check again

Run the check from Step 1 once more on the node. It changes nothing.

```powershell
& {
    # Reads this machine's Network ATC intents, network adapters, DNS client entries and VMSwitches. Changes nothing.
    try {
        $intents = @(Get-NetIntent -ErrorAction Stop)
        $physical = @(Get-NetAdapter -Physical -ErrorAction Stop)
        $dnsClientAliases = @(Get-DnsClient -ErrorAction Stop | ForEach-Object { "$($_.InterfaceAlias)" })
        # No adapter with a VlanId property is not a read failure; any other error is.
        $vlanIds = @(try { Get-NetAdapterAdvancedProperty -RegistryKeyword 'VlanId' -ErrorAction Stop } catch { if ("$($_.CategoryInfo.Category)" -ne 'ObjectNotFound') { throw } })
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

    $intentAdapters = @($intents | ForEach-Object { @($_.NetAdapterNamesAsList -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ }) } | Where-Object { $_ } | Sort-Object -Unique)
    if ($intentAdapters.Count -eq 0) { 'HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE: No intent lists an adapter.'; return }
    $switchGuids = @($switches | ForEach-Object { $_.NetAdapterInterfaceGuid } | Where-Object { $_ } | ForEach-Object { ([guid]"$_").ToString() })
    $switchMembers = @($physical | Where-Object { $switchGuids -contains ([guid]"$($_.InterfaceGuid)").ToString() } | ForEach-Object { "$($_.Name)" })
    "Intent adapters: $($intentAdapters -join ', ')"
    "VMSwitch members (no DNS client of their own): $($switchMembers -join ', ')"

    # Requirement 1: intent adapters that are not bound to an external VMSwitch need a DNS client entry.
    $dnsMissing = @($intentAdapters | Where-Object {
        $name = $_
        ($switchMembers -notcontains $name) -and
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
| `HOST_NETWORK_READINESS_FAILURE_NONE` | The intent adapters on this node pass every check. | A node suspended in Step 2 for a driver update or an adapter replacement is now ready to come back, as the [VlanId](#if-the-fix-prints-vlan_id_needs_person) and [RSS](#if-the-fix-prints-rss_needs_person) person steps say. This node is ready for the validation. If the validator still reports a failure for this node, read its detail as described in [Review Environment Validator Output](#review-environment-validator-output). The failure is in a requirement this script doesn't check. |
| `HOST_NETWORK_READINESS_FAILURE_CONFIRMED` | At least one check still fails. A `_FOUND` line above it names the check and the adapters. | The first time, follow [Step 2](#step-2-fix-the-adapters-the-check-names) once more for each `_FOUND` line, then run this step once more. If it prints this the second time, stop and contact Microsoft Support with the output of Step 1, Step 2, and this step. Keep a node you suspended for a driver update or an adapter replacement suspended, and follow the OEM's recovery path or contact Microsoft Support. |
| `HOST_NETWORK_READINESS_FAILURE_UNAVAILABLE` | The script couldn't read the node's configuration, so it checked nothing. This isn't evidence that the node is healthy. | Fix the error it printed, and run this step once more. If it prints this again, contact Microsoft Support with its output. Keep a node you suspended for a driver update or an adapter replacement suspended, and follow the OEM's recovery path or contact Microsoft Support. |

### Review Environment Validator Output

On the machine that ran the validation, each Environment Checker result is written to Event Viewer > Applications and Services Logs > **AzStackHciEnvironmentChecker**, source `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205. Every check writes this event, so use the event whose JSON message has `"Name": "AzStackHci_Network_Test_HostNetworkConfigurationReadiness"`.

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

1. On each node that reports this error, run the following PowerShell command to create a temporary VM Network Adapter. Use the VMSwitch name from the error message, for example `ComputeSwitch(compute)` in `External VMSwitch ComputeSwitch(compute) is not having any VMNetworkAdapter attached to it`.

   **Changes:** Adds a VM network adapter named TempVMNetAdapter to the management OS, connected to the named VMSwitch. Changes no other adapter. The new adapter uses default IP settings, so it gets an address from DHCP when a DHCP server answers on that network, or an automatic private (169.254.x.x) address.

   ```powershell
   $switchName = "ComputeSwitch(compute)" # <-- Replace with your Compute VMSwitch name (refer to error message)
   $adapterName = "TempVMNetAdapter"

   # Create a temporary VM Network Adapter on the host (Management OS)
   Add-VMNetworkAdapter -ManagementOS -Name $adapterName -SwitchName $switchName
   ```

##### Verify the fix: retry the validation

**Operator action.** Retry the validation once, the way you started it, for example the update's readiness check in the Azure portal. Done when the validation no longer reports this error for the node; then proceed with the update operation. The check below prints `VMSWITCH_ADAPTERS_ATTACHED` when every external VMSwitch on the node has at least one VM network adapter, which is what this error reports. It changes nothing.

```powershell
& {
    # Reads this machine's external VMSwitches and VM network adapters. Changes nothing.
    try {
        $switches = @(Get-VMSwitch -SwitchType 'External' -ErrorAction Stop)
        $vmAdapters = @(Get-VMNetworkAdapter -All -ErrorAction Stop)
    } catch {
        "VMSWITCH_CHECK_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    $withoutAdapter = @($switches | Where-Object {
        $switchName = "$($_.Name)"
        @($vmAdapters | Where-Object { "$($_.SwitchName)" -eq $switchName }).Count -eq 0
    } | ForEach-Object { "$($_.Name)" })
    if ($withoutAdapter.Count -gt 0) {
        "VMSWITCH_WITHOUT_ADAPTER_FOUND: $($withoutAdapter -join ', ')"
    } else {
        'VMSWITCH_ADAPTERS_ATTACHED'
    }
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `VMSWITCH_ADAPTERS_ATTACHED` | Every external VMSwitch on this node has at least one VM network adapter. | Proceed with the update operation, then [remove the temporary adapter](#remove-the-temporary-vm-network-adapter-after-the-update). |
| `VMSWITCH_WITHOUT_ADAPTER_FOUND` | The named external VMSwitches still have no VM network adapter. | Run [step 1](#create-a-temporary-vm-network-adapter-and-attach-it-to-the-compute-vmswitch) for the named switch, then run this check once more. If it prints this again, contact Microsoft Support with its output. |
| `VMSWITCH_CHECK_UNAVAILABLE` | The check couldn't read the node's VMSwitches or VM network adapters, so it checked nothing. | Fix the error it printed, and run the check once more. If it prints this again, contact Microsoft Support with its output. |

##### Remove the temporary VM Network Adapter after the update

After the update is complete, remove the temporary VM Network Adapter. If the node still has no VM connected to that VMSwitch, the next readiness check can report this error again.

**Changes:** Removes the VM network adapter named TempVMNetAdapter from the management OS. Changes no other adapter.

```powershell
$switchName = "ConvergedSwitch(compute)" # <-- Replace with your Compute VMSwitch name (refer to error message)
$adapterName = "TempVMNetAdapter"

# Remove the VM Network Adapter
Remove-VMNetworkAdapter -ManagementOS -Name $adapterName
try {
    $all = @(Get-VMNetworkAdapter -ManagementOS -ErrorAction Stop)
    if (@($all | Where-Object { $_.Name -eq $adapterName }).Count -gt 0) { 'TEMP_ADAPTER_STILL_PRESENT' } else { 'TEMP_ADAPTER_REMOVED' }
} catch {
    "TEMP_ADAPTER_CHECK_FAILED: $($_.Exception.Message)"
}
```

| It prints | What to do |
| --- | --- |
| `TEMP_ADAPTER_REMOVED` | Nothing more. The temporary adapter is gone. |
| `TEMP_ADAPTER_STILL_PRESENT` | Run the block once more. If it prints this again, contact Microsoft Support with its output. |
| `TEMP_ADAPTER_CHECK_FAILED` | The block couldn't list the management OS VM network adapters, so it can't say whether the adapter is gone. Run the block once more. If it prints this again, contact Microsoft Support with its output. |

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

