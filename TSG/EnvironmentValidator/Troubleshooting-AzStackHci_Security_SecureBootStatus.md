# AzStackHci_Security_SecureBootStatus

> **At a glance**
> - **What it is:** an Environment Validator (Environment Checker) security check that reports each node's **Secure Boot 2023 certificate rollout** posture (the CVE-2023-24932 / BlackLotus mitigation, tied to the 2011 Secure Boot certificates expiring in June 2026).
> - **Owner:** delivered and orchestrated by the Azure Local platform update; some hardware also needs an OEM BIOS/UEFI firmware update. It is not an Azure Local software defect and the fix is not a manual per-node registry edit.
> - **Impact:** a security-posture gap, not an outage. Nodes keep booting and running; some Secure Boot protections are limited once the 2011 certificates expire.
> - **Read the Detail, not the Status:** this validator is informational and always reports a SUCCESS status. The actionable state is in the result **Detail**, see the detection note below.

## Overview

This check reports whether each node has completed the **2023 Secure Boot certificate update**. A node is healthy when its Windows Boot Manager is updated to the Windows UEFI CA 2023 signed version and in use, and all four expected certificates are installed:

- **Windows UEFI CA 2023** (in the Secure Boot `db`)
- **Microsoft UEFI CA 2023** (in `db`)
- **Microsoft Option ROM UEFI CA 2023** (in `db`)
- **Microsoft Corporation KEK 2K CA 2023** (in the `KEK`)

- **Severity:** Informational. The check does not fail with an error status; it reports posture. See the detection note.
- **When it runs:** the Environment Checker runs this check during **pre-deployment readiness** and during the **pre-update health check**. Starting with Azure Local release 2604, the pre-update prechecks verify that the Secure Boot certificates and the CVE-2023-24932 mitigation are in place, so in practice you will most often see this surface as part of a pre-update readiness run. It is not tied to a single node reboot; it reflects the cluster's current certificate posture whenever the checker runs.
- **Read the Detail, not the Status (IMPORTANT).** This validator always reports a SUCCESS status, so a filter that looks for a non-success status finds nothing. A node needs attention when its **Detail** shows a certificate `Installed: False`, or a `Boot Manager Update Status` other than `BootManagerUpdatedAndInUse`. The steps below read the Detail.
- **Who owns the fix.** The 2023 certificates are installed by the Azure Local platform update's built-in orchestration (a Cluster-Aware Updating plugin), delivered starting with the 2603 Solution Update, and by OEM BIOS/UEFI firmware where the hardware requires it. The operator's role is to apply the Solution Update (and any required OEM firmware) and confirm completion, not to hand-edit Secure Boot registry values.

## Requirements

- Administrative (local administrator) access to each Azure Local node.
- The cluster on Azure Local Solution Update **2603 or later** (the release that carries the Secure Boot mitigation orchestration).
- For some hardware, the latest OEM BIOS/UEFI firmware (see the OEM minimum-BIOS note in remediation).
- The BitLocker recovery key for every node, backed up before any firmware or Secure Boot change (`manage-bde -protectors -get $env:SystemDrive`). Secure Boot changes are measured-boot changes and can trigger BitLocker recovery.

## Troubleshooting Steps

### 1. Confirm the failure and see where it appears

Because this check always reports a SUCCESS status, confirm it by reading the result **Detail**, not the status. Read the newest health-check result file and flag any node whose Detail shows a certificate `Installed: False` or a Boot Manager status other than `BootManagerUpdatedAndInUse`:

```powershell
$base = 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System'
if (-not (Test-Path $base)) {
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
}
$latest = $null
if ($base) {
    $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
        Sort-Object LastWriteTime -Descending | Select-Object -First 1
}
if (-not $latest) {
    Write-Warning "No HealthCheck result on this node; use the on-node check below or read the AzStackHciEnvironmentChecker event log (Event ID 17205)."
} else {
    (Get-Content $latest.FullName -Raw | ConvertFrom-Json) | ForEach-Object { $_ } |
        Where-Object { $_.Name -eq 'AzStackHci_Security_SecureBootStatus' } |
        ForEach-Object {
            $d = $_.AdditionalData.Detail
            [pscustomobject]@{
                Node = $_.TargetResourceName
                NeedsAttention = ($d -match 'Installed:\s*False') -or ($d -notmatch 'BootManagerUpdatedAndInUse')
                Detail = $d
            }
        } | Format-List
}
```

The same record is on the Windows event log as Event ID 17205 in `AzStackHciEnvironmentChecker` (read `AdditionalData.Detail` the same way). The Azure portal doesn't show this check; see the table below.

**Cross-check with the product completion cmdlet.** The Azure Local Secure Boot cmdlet reports the same posture the validator reads and is the authoritative per-node completion check:

```powershell
Test-AzSSecureBootUpdateCompleted -Verbose
```

`True` means the Secure Boot update is complete on that node; `False` means at least one item is not finished or the node needs another restart. The `-Verbose` output lists the same components the validator checks: `WindowsUEFICAInstalled`, `MicrosoftUEFICAInstalled`, `MicrosoftOptionROMUEFICAInstalled`, `KEKInstalled`, and `BootEFISignerUpdated`. When all five are done, it also prints the line `Pending additional reboot to complete Boot Manager Update on <node>`, which reads `True` while the node still needs a restart to confirm the updated boot manager is in use. On nodes without that cmdlet, read the registry instead:

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\SecureBoot\Servicing\' -Name UEFICA2023Status
```

This value is only a hint: `InProgress` or `NotStarted` usually means an item is outstanding, but `Test-AzSSecureBootUpdateCompleted` returns `True` once all five components are done and its `-Verbose` line `Pending additional reboot to complete Boot Manager Update on <node>` reads `False`, even when this value doesn't read `Updated`, and a node can report `Updated` while a certificate still reads `Installed: False`. Confirm with the Detail from the first block.

**If the node's time zone isn't UTC, check the boot manager time yourself.** To decide whether the updated boot manager is in use, both `Test-AzSSecureBootUpdateCompleted` and the validator compare the time they first saw it, which they record in UTC, with the node's last boot time in the node's local time, without converting either. That moves the comparison by the node's UTC offset. On a node behind UTC (UTC-05:00, for example), a restart less than 5 hours after that time doesn't count, so the node keeps reporting `BootManagerUpdatedButUnableToDetermineInUseStatus`, and the cmdlet `False`, after the restart. On a node ahead of UTC, a restart up to that many hours before that time counts, so the node can report `BootManagerUpdatedAndInUse`, and the cmdlet `True`, before it has restarted on the updated boot manager. This block compares the two times in UTC. It changes nothing:

```powershell
& {
    $ic = [Globalization.CultureInfo]::InvariantCulture
    $recorded = (Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\AzureStack\SecureBoot' -ErrorAction SilentlyContinue).BootMgrUpdatedTimeUtc
    if ([string]::IsNullOrWhiteSpace($recorded)) {
        'BOOTMGR_NOT_SEEN: no time is recorded, so the updated boot manager has not been seen on this node yet.'
        return
    }
    try {
        $seen = [datetime]::Parse($recorded, $ic, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
    } catch {
        "BOOTMGR_TIME_UNREADABLE: the recorded time '$recorded' couldn't be read."
        return
    }
    $boot = (Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction Stop).LastBootUpTime.ToUniversalTime()
    if ($seen -lt $boot) { 'BOOTMGR_IN_USE: the node has restarted since the updated boot manager was first seen.' } else { 'RESTART_NEEDED: the node has not restarted since the updated boot manager was first seen.' }
    'First seen (UTC): ' + $seen.ToString('yyyy-MM-dd HH:mm:ss', $ic)
    'Last boot (UTC):  ' + $boot.ToString('yyyy-MM-dd HH:mm:ss', $ic)
    'Time zone: ' + (Get-TimeZone).Id
    $offset = [TimeZoneInfo]::Local.GetUtcOffset([datetime]::UtcNow)
    if ($offset -lt [TimeSpan]::Zero) {
        'The product counts only a restart after (UTC): ' + $seen.Subtract($offset).ToString('yyyy-MM-dd HH:mm:ss', $ic)
    }
}
```

`BOOTMGR_IN_USE` means the updated boot manager is in use. `RESTART_NEEDED` means the node needs a restart (step 5, Case B). On a node behind UTC, the block also prints the time after which the product counts a restart. If the block prints `BOOTMGR_IN_USE` while the Detail still reads `BootManagerUpdatedButUnableToDetermineInUseStatus`, the product won't show the node as done until it restarts once more after that time (step 5, Case B). `BOOTMGR_NOT_SEEN` means no time is recorded yet. The validator records it whenever it sees the updated boot manager, but `Test-AzSSecureBootUpdateCompleted` records it only once all four certificates and the boot manager are updated. So `BOOTMGR_NOT_SEEN` while the cmdlet's `-Verbose` output shows `BootEFISignerUpdated: True` means a certificate is still missing (step 5, Case A or B). `BOOTMGR_TIME_UNREADABLE` means the recorded time isn't in the format the product writes; contact Microsoft support.

#### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The first step 1 block prints `Node`, `NeedsAttention` and the `Detail` for each node from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. A pre-update health check for a specific update writes to `Updates\HealthCheck\<update name>\` instead, and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check. `Test-AzSSecureBootUpdateCompleted -Verbose` needs no health check: it reads the node where you run it, lists the same five components, and returns `False` until every one is done and its `Pending additional reboot to complete Boot Manager Update on <node>` line reads `False`. |
| Azure portal | not-evident | The health check results on the cluster's **Updates** tab list, for every node, only the checks whose status was Failed in the newest system health check, and the list changes each time a system health check runs. This check's `Status` is always `SUCCESS` (its `AdditionalData.Status` reads `Success`), so a node that needs attention is never listed there. To see which nodes need attention, use step 1, or the event log or report files below. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter on the check name: convert the message from JSON and compare its `Name` with `AzStackHci_Security_SecureBootStatus`, or search the message text for the name in quotes, `"AzStackHci_Security_SecureBootStatus"`. The message puts two spaces after `"Name":`, so a search for `"Name": "AzStackHci_Security_SecureBootStatus"` finds nothing. Each run logs one record per node, and `TargetResourceName` is the node it describes. A node that needs attention is still logged at level Information with `AdditionalData.Status` `Success`, because only the Detail changes, so read `AdditionalData.Detail`. The node is healthy only when it reads `Boot Manager Update Status: BootManagerUpdatedAndInUse`, all four certificates read `Installed: True`, and no error follows (step 2). Any other Boot Manager status, any certificate `Installed: False` or `Unknown`, or the text `An error occurred while checking Secure Boot status` means the node needs attention. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check or `EnvironmentChecker`. The check reads each node's Secure Boot servicing state, not a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it, even when a node needs attention. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport_<yyyyMMdd-HHmmss>.json` and `.xml`. The JSON holds one record per node under `Security`, with `Name` `AzStackHci_Security_SecureBootStatus` and `AdditionalData.Detail`. The run's log, `AzStackHciEnvironmentChecker_<yyyyMMdd-HHmmss>.log` in the same folder, names the validator, `Test-SecureBootUpdateStatus`, but not its result. Each `Test-AzSSecureBootUpdateCompleted` run writes its own log on the node where it ran, `$env:LocalRootFolderPath\MASLogs\ASSecurityOSConfigLogs\ASOSConfig_ASTestSecureBootUpdateCompleted_<yyyyMMdd-HHmmss>.log`, with a `Result details` line for the same five components. |

### 2. What it looks like: example failure signatures

The Detail is a single composite line. Representative non-healthy examples:

```
Boot Manager Update Status: BootManagerUpdatedAndInUse. Windows UEFI CA cert Installed: True. Microsoft UEFI CA cert Installed: False. Microsoft Option ROM UEFI CA cert Installed: False. KEK cert Installed: True.
```

```
Boot Manager Update Status: BootManagerNotUpdated. Windows UEFI CA cert Installed: False. Microsoft UEFI CA cert Installed: False. Microsoft Option ROM UEFI CA cert Installed: False. KEK cert Installed: False.
```

When the check hits an error, it appends the error to the same line. Values it didn't get to read show `Unknown`:

```
Boot Manager Update Status: Unknown. Windows UEFI CA cert Installed: Unknown. Microsoft UEFI CA cert Installed: Unknown. Microsoft Option ROM UEFI CA cert Installed: Unknown. KEK cert Installed: Unknown. An error occurred while checking Secure Boot status: <error text>
```

What each state means:

- **A certificate `Installed: False`**: that 2023 certificate has not yet been added to the node's UEFI database. The rollout has not completed on this node (most commonly because the node has not yet gone through the 2603+ Solution Update, or its firmware has not applied the update, see remediation Case A).
- **`BootManagerNotUpdated`**: the updated (Windows UEFI CA 2023 signed) boot manager has not been applied yet.
- **`BootManagerUpdatedButUnableToDetermineInUseStatus`**: the updated boot manager is present but not yet confirmed in use; this usually clears after a reboot. On a node whose time zone isn't UTC, use the time check in step 1 to see whether the node has restarted since.
- **`Unknown` values followed by `An error occurred while checking Secure Boot status`**: the check could not finish reading the node (for example, it could not read the UEFI variables). Resolve the error, then re-evaluate.

A healthy node reads: `Boot Manager Update Status: BootManagerUpdatedAndInUse` with all four certificates `Installed: True`.

### 3. Identify the affected nodes

```powershell
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    if (Get-Command Test-AzSSecureBootUpdateCompleted -ErrorAction SilentlyContinue) {
        [pscustomobject]@{ Completed = [string](Test-AzSSecureBootUpdateCompleted) }
    }
    else {
        $s = Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\SecureBoot\Servicing\' -Name UEFICA2023Status -ErrorAction SilentlyContinue
        [pscustomobject]@{ Completed = "UEFICA2023Status=$($s.UEFICA2023Status)" }
    }
} | Sort-Object PSComputerName | Select-Object PSComputerName, Completed
```

Nodes that return `False` are the ones to remediate. A node without the cmdlet returns its `UEFICA2023Status` instead, which is only a hint either way, so judge those nodes by their Detail in step 1. On every node that isn't set to UTC, also run the time check in step 1 on that node, whatever the cmdlet returns (the check prints the node's time zone, so run it on every node if you aren't sure): a node ahead of UTC can return `True` before it has restarted on the updated boot manager. Remediate a node where that check prints `RESTART_NEEDED` too (step 5, Case B).

### 4. Consequences if you do not fix this

There is no imminent impact: nodes keep booting and running. The cluster is not yet on the 2023 Secure Boot certificate baseline, so it remains exposed to the CVE-2023-24932 (BlackLotus) Secure Boot bypass class, and once the 2011 certificates expire (June 2026) some Secure Boot related functions become limited. The finding will keep surfacing in readiness and pre-update health checks until the rollout completes.

### 5. Remediation

On Azure Local the 2023 Secure Boot certificates are installed by the **platform update's built-in orchestration**, not by a manual per-node registry edit. Do not hand-edit `AvailableUpdates`; drive the fix through the Solution Update and, where required, OEM firmware. The two guides linked below own the detailed, validated procedure; this section summarizes it for this validator.

1. **Apply Azure Local Solution Update 2603 or later.** The update runs a Cluster-Aware Updating plugin that installs the 2023 certificates node by node, sequences the required reboots, and gates on safety (Secure Boot enabled, BitLocker handled). Use planned maintenance windows and validate on one node per hardware model first. Solution updates retry the Secure Boot certificate update on a best-effort basis across releases.

2. **If a node stays incomplete because of its BIOS version (Case A):** some OEM models require a minimum BIOS version before the certificates can be installed. Confirm the model and BIOS version, and apply the OEM BIOS/UEFI firmware update if it is below the minimum:

   ```powershell
   (Get-CimInstance -Class Win32_BIOS).SMBIOSBIOSVersion
   ```

   Apply Secure Boot updates and BIOS/UEFI firmware updates in separate maintenance steps, not on the same reboot. See the canonical Secure Boot TSG (linked below) for the per-OEM minimum-BIOS table and the firmware-update prerequisites. A firmware update outside the Solution Update needs the node restarted: update one node at a time, with the same storage checks, drain, Azure Local VM configuration steps, resume and resync wait as the reboot steps in Case B below.

3. **If a node stays incomplete because it needs another reboot (Case B):** the number of reboots required is not deterministic. Wait for the next Solution Update to continue, or, on a cluster of two or more nodes, reboot the nodes yourself, **one node at a time**, in the order that [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance) gives (that page applies to Azure Local 2311.2 and later, so it covers the releases this article needs). That page checks the Azure Local VM configuration with `Get-MocPhysicalNode`, which isn't in the Moc PowerShell module, so the steps below check it with `Get-MocNode` instead. On a single-node system, don't use these steps, because there's no other node to move the workloads to or to run the commands from: wait for the next Solution Update. Run these commands as a local administrator on another node of the cluster, not on the node you restart. For each node, replace `<node>` with its name:

   1. Confirm the volumes are healthy. Every volume must show `HealthStatus` `Healthy` and `OperationalStatus` `OK`. If any volume doesn't, stop: don't take a node down until storage is healthy.

      ```powershell
      Get-VirtualDisk | Format-Table FriendlyName, HealthStatus, OperationalStatus -AutoSize
      ```

   2. Pause the node and move its workloads to the other nodes. When the drain finishes, the node's `State` is `Paused` and its `DrainStatus` is `Completed`. While `DrainStatus` is `InProgress`, run the second command again. If the drain stops because storage is unhealthy, or `DrainStatus` is `Failed`, don't restart the node: resume it with `Resume-ClusterNode -Name '<node>'` and fix the cause first.

      ```powershell
      $null = Suspend-ClusterNode -Name '<node>' -Drain
      Get-ClusterNode -Name '<node>' | Format-Table Name, State, DrainStatus -AutoSize
      ```

   3. Once `DrainStatus` is `Completed`, remove the node from the Azure Local VM configuration, so no new VMs are placed on it while it's out. The block then lists the nodes in that configuration and checks the node you removed. The name check is case-insensitive. The last line must read `<node> is NOT listed`. If it reads `<node> is still listed` or `<node>: UNKNOWN` (the configuration couldn't be read), don't restart the node. Put it back in this order, because `New-MocPhysicalNode` fails while the node is `Paused`: resume it with `Resume-ClusterNode -Name '<node>'`, then run the check block in step 6. If the check doesn't read `<node> is listed`, follow step 6 to add the node back until it does. Then find out why before you try again.

      ```powershell
      $node = '<node>'
      Remove-MocPhysicalNode -NodeName $node
      $mocNodes = $null
      try { $mocNodes = @((Get-MocNode -location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).name) } catch { "Couldn't read the Azure Local VM configuration: $($_.Exception.Message)" }
      if ($null -eq $mocNodes) { "${node}: UNKNOWN" } elseif ($mocNodes -contains $node) { "Nodes: $($mocNodes -join ', ')"; "$node is still listed" } else { "Nodes: $($mocNodes -join ', ')"; "$node is NOT listed" }
      ```

   4. Restart the node. The first command returns when the node accepts PowerShell again, or fails after 30 minutes. If it fails because someone is signed in to the node, have them sign out first. Then confirm the node is back in the cluster: its `State` is `Paused`, because a paused node stays paused across a restart. If it shows `Down`, wait a few minutes and run the second command again. If it still shows `Down` 30 minutes after the restart, stop here: don't resume the node or take another node down, and find out why it didn't rejoin the cluster, or contact support.

      ```powershell
      Restart-Computer -ComputerName '<node>' -Wait -For PowerShell -Timeout 1800 -Delay 15
      Get-ClusterNode -Name '<node>' | Format-Table Name, State -AutoSize
      ```

   5. Resume the node so it takes workloads again. Its `State` changes to `Up`. Resuming doesn't move back the cluster groups the drain moved to other nodes, such as the update service, cloud management and SDDC groups. They keep running where they are, which is expected.

      ```powershell
      Resume-ClusterNode -Name '<node>'
      ```

   6. Add the node back to the Azure Local VM configuration. This can take a minute or two, and it prints a registry entry followed by `True`.

      ```powershell
      New-MocPhysicalNode -NodeName '<node>'
      ```

      Then list the nodes in that configuration and check the node. The last line must read `<node> is listed`. If it reads `<node> is NOT listed`, run `New-MocPhysicalNode -NodeName '<node>'` once more, then this check again. If it reads `<node>: UNKNOWN`, the configuration couldn't be read: resolve the error it shows, then run this check once more. `New-MocPhysicalNode` fails if the node is already listed, or if the node isn't `Up`. Don't take the next node down until the check reads `<node> is listed`; if it still doesn't after that second try, contact support.

      ```powershell
      $node = '<node>'
      $mocNodes = $null
      try { $mocNodes = @((Get-MocNode -location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).name) } catch { "Couldn't read the Azure Local VM configuration: $($_.Exception.Message)" }
      if ($null -eq $mocNodes) { "${node}: UNKNOWN" } elseif ($mocNodes -contains $node) { "Nodes: $($mocNodes -join ', ')"; "$node is listed" } else { "Nodes: $($mocNodes -join ', ')"; "$node is NOT listed" }
      ```

   7. Wait for storage to resync before you take the next node down. The block lists the storage jobs that haven't completed. Run it until it returns nothing, then run step 1 again and confirm every volume is `Healthy` and `OK`. Repair jobs can take from minutes to hours, depending on how much data changed. If a job's `PercentComplete` hasn't changed for an hour, stop: don't take the next node down, and contact support.

      ```powershell
      Get-StorageJob | Where-Object JobState -ne 'Completed' | Format-Table Name, JobState, PercentComplete -AutoSize
      ```

   Then re-check the node as in [3. Identify the affected nodes](#3-identify-the-affected-nodes).

   **Changes:** restarts one node at a time. Its VMs and other workloads move to the other nodes during the drain; resuming the node doesn't move them back unless a group is set to fail back. While the node is out of the Azure Local VM configuration (from step 3 to step 6), no new Azure Local VMs are placed on it; the VMs on the other nodes aren't affected. The other nodes keep running.

   **Plan for:** a maintenance window, enough free capacity on the other nodes to run the drained node's VMs, and the node's BitLocker recovery key backed up. Until step 6 adds the node back, Azure Local VMs can't be placed on it, so new VMs can use only the capacity of the other nodes.

**Background and step-by-step remediation (read these):**

- [Troubleshooting guide: Azure Local UEFI 2023 Secure Boot Update](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Security/TSG-Azure-Local-UEFI-2023-Secure-Boot-Update.md): the step-by-step completion checks, the per-OEM minimum-BIOS table, and the reboot/BIOS cases.
- [Manage Secure Boot updates (Microsoft Learn)](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-boot-updates): how Azure Local orchestrates the rollout, monitoring, and the recommended before/during/after workflow.

**Changes:** the rollout writes the 2023 certificates into each node's UEFI Secure Boot databases and replaces its boot manager, and it reboots the nodes one at a time. An OEM firmware update changes the node's BIOS/UEFI firmware.

**Plan for:** a maintenance window, and every node's BitLocker recovery key backed up first. Secure Boot changes are measured-boot changes and can trigger BitLocker recovery.

> [!WARNING]
> The DBX revocation stage can't be undone while Secure Boot stays enabled. Let the platform orchestration sequence it and follow the canonical TSG rather than forcing it by hand.

### 6. Verification: prove the failure cleared

On each remediated node, confirm the product completion cmdlet now returns `True`. On a node whose time zone isn't UTC, also run the time check in step 1 and confirm it prints `BOOTMGR_IN_USE`. If it does but the cmdlet returns `False` because its `Pending additional reboot to complete Boot Manager Update on <node>` line reads `True`, the product hasn't counted the restart yet: restart the node once more after the time the block prints (step 5, Case B). Run the cmdlet:

```powershell
Test-AzSSecureBootUpdateCompleted -Verbose
```

All five components (`WindowsUEFICAInstalled`, `MicrosoftUEFICAInstalled`, `MicrosoftOptionROMUEFICAInstalled`, `KEKInstalled`, `BootEFISignerUpdated`) should report as done, and the `-Verbose` line `Pending additional reboot to complete Boot Manager Update on <node>` should read `False`. `UEFICA2023Status` in the registry doesn't have to read `Updated`: the cmdlet returns `True` once both are true, whatever that value is. If every component is done but that line reads `True`, the node needs one more restart (step 5, Case B). On a node behind UTC, restart after the time the step 1 time check prints. Then re-run the system health check so the validator re-evaluates cluster-wide. `Invoke-SolutionUpdatePrecheck -SystemHealth` returns as soon as the health check starts, and the health check itself takes several minutes or longer. The block below starts it and waits for it to finish, checking once a minute for up to 90 minutes. If a health check is already running, the block waits for that one to finish first and then starts a new one, because a run that started before your fix can still report the old result. This step changes no configuration; the health check writes new result files and events.

```powershell
& {
    $waitUntil = (Get-Date).AddMinutes(90)
    $state = @(Get-SolutionUpdateEnvironment)[0]
    while ("$($state.HealthState)" -eq 'InProgress' -and (Get-Date) -lt $waitUntil) {
        Start-Sleep -Seconds 60
        $state = @(Get-SolutionUpdateEnvironment)[0]
    }
    if ($null -eq $state) {
        'HEALTH_CHECK_STATE_UNKNOWN: Get-SolutionUpdateEnvironment returned nothing.'
        return
    }
    if ("$($state.HealthState)" -eq 'InProgress') {
        'HEALTH_CHECK_BUSY: a health check that was already running had not finished after 90 minutes.'
        return
    }
    $before = $state.HealthCheckDate
    if ($null -eq $before) { $before = [datetime]::MinValue }
    $startedUtc = [datetime]::UtcNow
    try {
        $null = Invoke-SolutionUpdatePrecheck -SystemHealth -ErrorAction Stop
    } catch {
        "HEALTH_CHECK_NOT_STARTED: $($_.Exception.Message)"
        return
    }
    $sawRun = $false
    while ((Get-Date) -lt $waitUntil) {
        Start-Sleep -Seconds 60
        $state = @(Get-SolutionUpdateEnvironment)[0]
        if ($null -eq $state) { continue }
        if ("$($state.HealthState)" -eq 'InProgress') { $sawRun = $true; continue }
        if ($state.HealthCheckDate -gt $before) {
            $ic = [Globalization.CultureInfo]::InvariantCulture
            $folder = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
                ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
                Where-Object { Test-Path $_ } | Select-Object -First 1
            $file = $null
            if ($folder) {
                $file = Get-ChildItem $folder -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
                    Where-Object { $_.LastWriteTimeUtc -gt $startedUtc } | Sort-Object LastWriteTimeUtc -Descending | Select-Object -First 1
            }
            if (-not $file) {
                "HEALTH_CHECK_NO_CHECKER_RESULT: the health check finished but wrote no Environment Checker result file after $($startedUtc.ToString('yyyy-MM-dd HH:mm:ss', $ic)) UTC."
                return
            }
            "HEALTH_CHECK_FINISHED: HealthState $($state.HealthState), started $($startedUtc.ToString('yyyy-MM-dd HH:mm:ss', $ic)) UTC, result file $($file.Name)"
            return
        }
        if ($sawRun) {
            'HEALTH_CHECK_ENDED_NO_RESULT: the health check stopped without writing a new result.'
            return
        }
    }
    'HEALTH_CHECK_NOT_FINISHED: the health check had not finished after 90 minutes.'
}
```

The block prints one of these:

- `HEALTH_CHECK_FINISHED`: the new health check finished and wrote a new Environment Checker result file, named in the output. Continue below.
- `HEALTH_CHECK_BUSY` or `HEALTH_CHECK_NOT_FINISHED`: there's no new result yet. Check whether an update or another operation is running on the cluster, and run the block once more after it finishes.
- `HEALTH_CHECK_NOT_STARTED`: the cmdlet couldn't start the health check, and the text after the marker says why. Resolve that, then run the block once more.
- `HEALTH_CHECK_STATE_UNKNOWN`: the block couldn't read the health check state; any error above the marker says why. Resolve that, then run the block once more.
- `HEALTH_CHECK_ENDED_NO_RESULT` or `HEALTH_CHECK_NO_CHECKER_RESULT`: the health check stopped without writing a new Environment Checker result, so the result files hold only older runs. Contact Microsoft support.

If the second run also prints something other than `HEALTH_CHECK_FINISHED`, contact Microsoft support.

Then read the result with the first step 1 block. It reads the newest result file, which is now the one the block named. Every node should show `NeedsAttention` `False`, with `Boot Manager Update Status: BootManagerUpdatedAndInUse` and all four certificates `Installed: True`. If the step 1 block prints nothing, this run has no record for the check: read Event ID 17205 on the machine that ran the health check, as the table in step 1 describes, and use only records written after the start time the block printed. That time is in UTC; Event Viewer shows local time. Don't judge this check by `HealthState`: it's `Failure` only when a Critical check fails and `Warning` only when a Warning-severity check fails. This check's `Status` is always `SUCCESS`, so it never changes `HealthState`, and a `Warning` or `Failure` there comes from other checks.

> **Note:** the Azure portal readiness view and the cluster-wide health-check result refresh only when a full health check or `Invoke-SolutionUpdatePrecheck` runs, not on a targeted per-node re-test, so confirm the fix on-node with `Test-AzSSecureBootUpdateCompleted` rather than waiting on the portal.
