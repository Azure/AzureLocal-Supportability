<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": [
    "Azure Local"
  ],
  "detector": {
    "type": "command",
    "signal": "(Get-Cluster).UseRdmaForStorage"
  }
}
-->

# Storage Spaces Direct stopped using RDMA for storage traffic

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Component</th>
    <td><strong>Storage Spaces Direct, RDMA storage networking</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Medium</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Running cluster (day-to-day operations)</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td><strong>All versions</strong></td>
  </tr>
</table>

> **At a glance**
> - **Owner:** the customer's network administrator finds and fixes the cause. The setting change at the end is one PowerShell command.
> - **Impact:** storage traffic keeps flowing over TCP/IP instead of RDMA, so storage performance is lower, most of all under heavy load. Data stays available.
> - **Effort and downtime:** the setting change needs no restart and no drain. Fixing the network cause can need switch changes.
> - **Before you change anything:** do not turn RDMA back on until the network cause is fixed. If the cause remains, the cluster turns RDMA off again.

## Overview

The cluster watches the SMB connections that carry Storage Spaces Direct traffic. When RDMA
connections disconnect again and again with no clear reason (for example, not because a machine
restarted), the cluster stops using RDMA for storage as a precaution. It sets the cluster property
`UseRdmaForStorage` to `0`, and storage traffic continues over TCP/IP.

The usual cause is a network configuration problem on the RDMA path. RoCE (RDMA over Converged
Ethernet) needs Priority Flow Control (PFC) configured on every host, switch, and router on the
storage network. Without it, packets are lost and RDMA connections drop.

## Symptoms

- `Get-HealthFault` or Windows Admin Center can report a fault whose description says that Storage
  Spaces Direct has stopped using remote direct memory access (RDMA) and that storage traffic
  continues with lower performance over TCP/IP.
- Storage performance is lower than usual, most of all when the cluster is busy.
- `(Get-Cluster).UseRdmaForStorage` returns `0`.
- The `Microsoft-Windows-FailoverClustering/Operational` log on each machine has Event ID 5163:

```
Cluster service disabled RDMA on the SMB instance for CSV IO on this node. All IO for this instance will now go over TCP connections only.
Cluster service disabled RDMA on the SMB instance for SBL IO on this node. All IO for this instance will now go over TCP connections only.
```

- Before Event ID 5163, the `Microsoft-Windows-SMBClient/Connectivity` log often has many Event ID
  30804 entries ("A network connection was disconnected", connection type `Rdma`) in a short time.

## Issue Validation

### Step 1: Confirm that the cluster stopped using RDMA

Run this read-only check on any machine in the cluster. Paste or run the whole block at once.

```powershell
& {
    $cluster = Get-Cluster -ErrorAction Stop
    $value = $cluster.UseRdmaForStorage
    if ($value -eq 0) {
        Write-Output 'RDMA_FOR_STORAGE_DISABLED'
        Write-Output "  UseRdmaForStorage = $value"
    } elseif ($value -eq 1) {
        Write-Output 'RDMA_FOR_STORAGE_ENABLED'
        Write-Output "  UseRdmaForStorage = $value"
    } else {
        Write-Output 'RDMA_FOR_STORAGE_UNKNOWN'
        Write-Output "  UseRdmaForStorage = '$value'"
    }
    # Event ID 5163 on this machine in the last 7 days. -FilterXPath reports a log it can't read
    # as an error, so an empty result here means no event, not an unreadable log.
    try {
        $events = @(Get-WinEvent -LogName 'Microsoft-Windows-FailoverClustering/Operational' `
            -FilterXPath '*[System[EventID=5163 and TimeCreated[timediff(@SystemTime) <= 604800000]]]' `
            -ErrorAction Stop)
        foreach ($e in $events) {
            $t = $e.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
            Write-Output "  Event 5163 at $t UTC: $($e.Message)"
        }
    } catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') {
            Write-Output '  No Event ID 5163 on this machine in the last 7 days.'
        } else {
            Write-Output "  The FailoverClustering log couldn't be read: $($_.Exception.Message)"
        }
    }
}
```

| Result | What it means | What to do |
|---|---|---|
| `RDMA_FOR_STORAGE_DISABLED` | The cluster stopped using RDMA for storage. | Go to [Step 2](#step-2-find-and-fix-the-network-cause). |
| `RDMA_FOR_STORAGE_ENABLED` | The cluster uses RDMA for storage. This article does not apply. | Stop here. Look for another cause of the performance problem. |
| `RDMA_FOR_STORAGE_UNKNOWN` | The property has an unexpected value. | Go to [Escalation](#escalation). |

## Where this failure appears

| Surface | Status | Evidence |
|---|---|---|
| PowerShell on an Azure Local node | shown | `(Get-Cluster).UseRdmaForStorage` returns `0` (Step 1), on any machine in the cluster. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `Microsoft-Windows-FailoverClustering/Operational`, provider `Microsoft-Windows-FailoverClustering`, Event ID 5163 ("Cluster service disabled RDMA on the SMB instance for CSV IO on this node", and the same for SBL IO), on each machine. Before it, log `Microsoft-Windows-SMBClient/Connectivity`, provider `Microsoft-Windows-SMBClient`, often has many Event ID 30804 entries with connection type `Rdma`. |
| Cluster logs using Get-ClusterLog | absent | Not characterized. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | absent | Not characterized. |
## Root Cause

The cluster saw repeated, unexplained disconnects of the RDMA connections that carry storage
traffic, so it turned off RDMA for storage. The disconnects usually come from an RDMA network
misconfiguration, most often missing or mismatched Priority Flow Control (PFC) settings on the
hosts or switches.

## Resolution

### Step 2: Find and fix the network cause

**Operator action.** Your network administrator checks the RDMA configuration on every host and
on every switch and other network appliance on the storage network, working from their own
management machine, and fixes what is wrong. For RoCE, Priority Flow Control
(PFC) must be configured for the storage traffic class on every host, switch, and router on the
path. Use [Troubleshoot: LLDP, DCBX, and PFC Configuration for RoCEv2](../Networking/Top-Of-Rack-Switch/Troubleshoot-TOR-LLDP-DCBX-PFC-RoCEv2.md)
and the [physical network requirements](https://learn.microsoft.com/azure/azure-local/concepts/host-network-requirements)
for the settings to check. Done when the network administrator confirms the cause is fixed and
the check below prints `RDMA_ADAPTERS_ENABLED`.

Then run this read-only check on each machine. It finds the storage adapters from the storage
intent and confirms that RDMA is still turned on for each of them. When the storage intent also
carries management or compute traffic, the storage adapters are the `vSMB(<intent>#<adapter>)`
virtual adapters.

```powershell
& {
    $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet })
    $aliases = @()
    foreach ($intent in $intents) {
        $nics = @(@($intent.NetAdapterNamesAsList) | ForEach-Object { "$_" -split ',' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        foreach ($nic in $nics) {
            if ($intent.IsManagementIntentSet -or $intent.IsComputeIntentSet) { $aliases += "vSMB($($intent.IntentName)#$nic)" } else { $aliases += $nic }
        }
    }
    $adapters = @(Get-NetAdapterRdma -ErrorAction Stop | Where-Object { $aliases -contains $_.Name })
    $missing = @($aliases | Where-Object { @($adapters.Name) -notcontains $_ })
    $disabled = @($adapters | Where-Object { -not $_.Enabled })
    if ($aliases.Count -eq 0 -or $missing.Count -gt 0) {
        Write-Output 'RDMA_ADAPTERS_NOT_FOUND'
        foreach ($m in $missing) { Write-Output "  No RDMA information for: $m" }
    } elseif ($disabled.Count -gt 0) {
        Write-Output 'RDMA_ADAPTER_DISABLED'
        foreach ($a in $disabled) { Write-Output "  RDMA is off on: $($a.Name)" }
    } else {
        Write-Output 'RDMA_ADAPTERS_ENABLED'
        foreach ($a in $adapters) { Write-Output "  RDMA is on: $($a.Name)" }
    }
}
```

| Result | What it means | What to do |
|---|---|---|
| `RDMA_ADAPTERS_ENABLED` | RDMA is on for the adapters. | When the network administrator has also confirmed the fix, go to [Step 3](#step-3-turn-rdma-for-storage-back-on). |
| `RDMA_ADAPTER_DISABLED` | RDMA is off on at least one adapter. | Fix the adapter configuration with your network administrator, then run this check again. If it still prints `RDMA_ADAPTER_DISABLED`, go to [Escalation](#escalation). |
| `RDMA_ADAPTERS_NOT_FOUND` | No storage intent was found, or a storage adapter it names has no RDMA information. | Go to [Escalation](#escalation). |

### Step 3: Turn RDMA for storage back on

**Changes:** sets the cluster property `UseRdmaForStorage` to `1` for the whole cluster. It does
not restart anything, and running workloads keep running. Run it once, on any one machine.

```powershell
& {
    $cluster = Get-Cluster -ErrorAction Stop
    if ($cluster.UseRdmaForStorage -eq 1) {
        Write-Output 'RDMA_FOR_STORAGE_ALREADY_ENABLED'
        return
    }
    $cluster.UseRdmaForStorage = 1
    $after = (Get-Cluster -ErrorAction Stop).UseRdmaForStorage
    if ($after -eq 1) {
        Write-Output 'RDMA_FOR_STORAGE_SET'
    } else {
        Write-Output 'RDMA_FOR_STORAGE_NOT_SET'
        Write-Output "  UseRdmaForStorage = '$after'"
    }
}
```

| Result | What to do |
|---|---|
| `RDMA_FOR_STORAGE_SET` or `RDMA_FOR_STORAGE_ALREADY_ENABLED` | Go to [Step 4](#step-4-verify-that-storage-uses-rdma-again). |
| `RDMA_FOR_STORAGE_NOT_SET` | Go to [Escalation](#escalation). |

### Step 4: Verify that storage uses RDMA again

Wait 2 minutes, then run this read-only check on each machine.

```powershell
& {
    if ((Get-Cluster -ErrorAction Stop).UseRdmaForStorage -ne 1) {
        Write-Output 'RDMA_FOR_STORAGE_NOT_ENABLED'
        return
    }
    $sbl = @(Get-SmbMultichannelConnection -SmbInstance SBL -ErrorAction Stop | Where-Object { $_.ClientRdmaCapable })
    $csv = @(Get-SmbMultichannelConnection -SmbInstance CSV -ErrorAction Stop | Where-Object { $_.ClientRdmaCapable })
    if ($sbl.Count -gt 0 -and $csv.Count -gt 0) {
        Write-Output 'RDMA_STORAGE_IN_USE'
    } else {
        Write-Output 'RDMA_STORAGE_NOT_IN_USE'
        Write-Output "  RDMA-capable connections: SBL $($sbl.Count), CSV $($csv.Count)"
    }
}
```

| Result | What to do |
|---|---|
| `RDMA_STORAGE_IN_USE` on every machine | The issue is resolved. Event ID 5164 ("Cluster service enabled RDMA on the SMB instance") is logged on each machine. |
| `RDMA_STORAGE_NOT_IN_USE` | Wait 2 more minutes and run the check once more. If it still prints `RDMA_STORAGE_NOT_IN_USE`, go to [Escalation](#escalation). |
| `RDMA_FOR_STORAGE_NOT_ENABLED` | The cluster turned RDMA off again, so the network cause is still there. Go back to [Step 2](#step-2-find-and-fix-the-network-cause) once. If the cluster turns RDMA off again after that, go to [Escalation](#escalation). |

### Rollback

To go back to TCP/IP for storage traffic, run `(Get-Cluster).UseRdmaForStorage = 0` on any one
machine.

**Changes:** storage traffic for the whole cluster moves to TCP/IP. Data stays available, and
storage performance is lower.

## Escalation

Contact Microsoft Support if any of these is true:

- Step 1 prints `RDMA_FOR_STORAGE_UNKNOWN`.
- The cluster turns RDMA off again after the network cause was fixed twice.
- Step 4 still prints `RDMA_STORAGE_NOT_IN_USE` after the second check.

Include the output of Steps 1 to 4 and the Event ID 5163 and 30804 entries from each machine.

## Related Issues

- [Troubleshoot: LLDP, DCBX, and PFC Configuration for RoCEv2](../Networking/Top-Of-Rack-Switch/Troubleshoot-TOR-LLDP-DCBX-PFC-RoCEv2.md)
- [Physical network requirements for Azure Local](https://learn.microsoft.com/azure/azure-local/concepts/host-network-requirements)
