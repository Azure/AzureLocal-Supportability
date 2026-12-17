# AzStackHci_Hardware_Test_SystemDrive_Free_Space

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_Hardware_Test_SystemDrive_Free_Space</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Telemetry / health-scanner name</th>
    <td><strong>AzStackHci_Hardware_SystemDriveFreeSpace</strong> (same check; this is the name used in Azure telemetry and the health-fault scanner)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Display name</th>
    <td>Test System Drive Free Space</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>Hardware (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Critical</strong>: this validator blocks deployment and update operations until the machine is back above the minimum.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Required free space</th>
    <td><strong>30 GB</strong> on the system drive (<code>C:</code>) of every machine.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>Deployment, Add Node, and Update / Upgrade (pre-update health check).</td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td>Azure Local, version 23H2 and later.</td>
  </tr>
</table>

## Overview

This validator checks that the system drive (the `C:` drive) on each Azure Local
machine has enough free space for the platform to operate and to install updates.
It fails when free space on `C:` drops below the required minimum of **30 GB** on
any machine in the cluster.

A low system drive is a real problem, not just a warning. While the check is
failing:

- Solution (Azure Local) updates and upgrades are blocked at pre-update
  validation, so the cluster cannot be patched.
- Adding a machine to the cluster can fail validation.
- New Arc and Kubernetes extensions may fail to deploy.
- Existing workloads keep running, but the machine cannot be lifecycle-managed
  reliably, and a drive that fills to zero can destabilize the node.

## Where this failure appears

You can see this failure in two places, the Azure portal and the machine itself.
Both show the same underlying result.

### In the Azure portal

The check runs as part of the update readiness and system health checks, so it
shows up in Azure Update Manager:

1. Go to **Azure Update Manager > Resources > Azure Local**, or open the **Azure
   Local** resource and its **Updates** page.
2. In the system list, select the **Update readiness** status. A system that needs
   attention shows a **Critical** or **Warning** state.
3. Review the list of readiness checks. On current builds this appears as **System
   Drive Free Space** (earlier builds: **Test System Drive Free Space**).
4. Select the link under **Details**. The details pane shows the per-machine
   results and a **Remediation** link (`https://aka.ms/hci-envch`).

The portal does not show the raw JSON shown below. It renders the same result as a
row in the readiness check list, with the display name, the Critical severity, the
affected machine, and the remediation link.

This check is reported in two scenarios, and the results can differ between them
because each uses a different version of the validation logic:

- **System health checks**, which run once every 24 hours.
- **Update readiness checks**, which run after the update content is downloaded
  and before installation.

### On the machine

Two on-box sources carry the result.

**Event log (per machine).** The Environment Checker writes every check result to
the **AzStackHciEnvironmentChecker** event log, located at
`C:\Windows\System32\winevt\Logs\AzStackHciEnvironmentChecker.evtx`. Each result is
the JSON body of an **Event ID 17205** entry. To read this check's most recent
result on a machine:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    Where-Object { $_.Message -match 'AzStackHci_Hardware_(Test_SystemDrive_Free_Space|SystemDriveFreeSpace)' } |
    Select-Object -First 1 -ExpandProperty Message
```

**Pre-update health check result file (cluster-wide).** The pre-update health
check writes its full result set to the cluster infrastructure share:

```
C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json
```

This file is on cluster storage, so it is the same from any machine in the
cluster. The newest `HealthCheckResult.EnvironmentChecker.*.json` holds the latest
run. (A separate `HealthCheckResult.CheckCloudHealth.*.json` covers other checks
and does not contain this one.)

In both sources the result for this check looks like this:

```json
{
  "Name": "AzStackHci_Hardware_SystemDriveFreeSpace",
  "DisplayName": "System Drive Free Space",
  "Title": "System Drive Free Space",
  "Severity": "Critical",
  "Status": "FAILURE",
  "Description": "Checking System Drive Free Space",
  "TargetResourceType": "Disk",
  "TargetResourceName": "Machine: AzL-Node-01, Class: Disk, DriveLetter: C:",
  "Remediation": "https://aka.ms/hci-envch",
  "AdditionalData": {
    "Detail": "Checking Hostname AzL-Node-01 for free space on root folder path 'C:' 25 GB. Expected at least 30 GB.",
    "Status": "FAILURE",
    "Resource": "AzL-Node-01"
  }
}
```

> [!NOTE]
> The `Name`, `DisplayName`, and `Title` vary by build. Current builds emit the
> telemetry / health-scanner name shown above (`AzStackHci_Hardware_SystemDriveFreeSpace` /
> `System Drive Free Space`); earlier builds emit the env-checker name
> (`AzStackHci_Hardware_Test_SystemDrive_Free_Space` / `Test System Drive Free Space`). The
> `Detail` line is identical on both, and the `Get-WinEvent` filter above matches either name.

The `Detail` line is the key part. It names the machine (`AzL-Node-01` above), the
free space it found (25 GB), and the minimum it expected (30 GB). A passing result
has `Status` of `0` or `SUCCESS`; a failing result has a non-zero status or
`FAILURE`.

## Requirements

1. Each Azure Local machine must have at least **30 GB** free on its system drive
   (`C:`).
2. You run the steps below on the affected machine, signed in as an administrator,
   in a PowerShell session.

## Troubleshooting Steps

### 1. Confirm which machine is low

Check the free space directly on each machine. This check is read-only. It prints
one result on the first line, then the free space it measured:

```powershell
& {
    try {
        $drive = Get-PSDrive -Name C -ErrorAction Stop
        $free = $drive.Free
        $used = $drive.Used
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if ($null -eq $free) {
        Write-Output 'SYSTEM_DRIVE_CHECK_UNAVAILABLE: Get-PSDrive returned no free space for C:.'
        return
    }
    $freeGB = [math]::Floor($free / 1GB * 10) / 10
    $usedGB = [math]::Round($used / 1GB, 1)
    if ($free -lt 30GB) { Write-Output 'SYSTEM_DRIVE_LOW_CONFIRMED' } else { Write-Output 'SYSTEM_DRIVE_LOW_NONE' }
    Write-Output ('Machine {0}: {1} GB free and {2} GB used on C:. The check needs at least 30 GB free.' -f $env:COMPUTERNAME, $freeGB, $usedGB)
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `SYSTEM_DRIVE_LOW_CONFIRMED` | This machine has less than 30 GB free, so this check fails on it. | Go to [2. Find what is using the system drive](#2-find-what-is-using-the-system-drive). |
| `SYSTEM_DRIVE_LOW_NONE` | This machine has at least 30 GB free. | Run the check on the other machines. If none of them prints `SYSTEM_DRIVE_LOW_CONFIRMED`, go to [4. Verify the fix](#4-verify-the-fix) to refresh the result the portal shows. |
| `SYSTEM_DRIVE_CHECK_UNAVAILABLE` | The free space of `C:` couldn't be read. | Run the check once more. If it prints this result again, see [When to escalate](#when-to-escalate). |

To check every machine in the cluster at once:

```powershell
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    [pscustomobject]@{ Node = $env:COMPUTERNAME
        FreeGB = [math]::Round((Get-PSDrive C).Free/1GB,1) }
} | Sort-Object FreeGB
```

### 2. Find what is using the system drive

Before deleting anything, see where the space went. These commands are read-only.

```powershell
# Largest top-level folders on C: (this recursive scan can take a minute or two)
Get-ChildItem C:\ -Directory -Force -ErrorAction SilentlyContinue | ForEach-Object {
    $b = (Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue |
          Measure-Object Length -Sum).Sum
    [pscustomobject]@{ Folder = $_.Name; GB = [math]::Round($b/1GB,2) }
} | Sort-Object GB -Descending | Select-Object -First 12

# How much the Windows component store (WinSxS) can reclaim
Dism.exe /Online /Cleanup-Image /AnalyzeComponentStore

# Largest Windows event logs
Get-ChildItem C:\Windows\System32\winevt\Logs -File | Sort-Object Length -Descending |
    Select-Object -First 8 Name, @{n='GB';e={[math]::Round($_.Length/1GB,2)}}
```

On an Azure Local machine the usual large consumers are the Windows folder
(including the WinSxS component store), the monitoring agent cache
(`C:\GMACache`), Windows event logs, and the Windows Update download cache.

One specific cause worth ruling out is leftover Environment Checker package folders
piling up under the orchestrator's temp directory. If you see many folders there,
follow the dedicated guide:
[Known Issue: High Disk Space Usage in TEMP](./Known-Issue-High-Disk-Space-usage-in-TEMP.md).

### 3. Reclaim space safely

Start with the [quick fix](#quick-fix-clear-the-windows-update-cache-and-temporary-files)
below. It runs Tier 1b and Tier 1d, which only remove downloaded update files and
temporary files, and then measures the free space again. Its result table says
when to continue with [Remaining fixes if the machine is still low](#remaining-fixes-if-the-machine-is-still-low),
which covers the rest of Tier 1 and Tier 2.

**Production safety at a glance.** None of the steps below require cluster downtime
or a reboot. A few need light coordination:

| Action | Safe while fully in production? |
| --- | --- |
| Tier 1a: WinSxS component cleanup | Yes, no reboot. It is IO and CPU intensive and can take several minutes, so prefer a quieter period. |
| Tier 1b: clear Windows Update cache | Yes, but not while a solution update or upgrade is in progress, because it briefly stops the Windows Update and BITS services. |
| Tier 1c: remove crash dumps | Yes, deletes files only. |
| Tier 1d: clear temporary files | Yes, deletes files only. |
| Tier 2: clear large event logs | Yes for uptime, but this erases diagnostic and audit history, and clearing the Security log has compliance implications. Export first. |
| Tier 3: platform-managed areas | Do not delete. Fixing the cause has no workload impact. |

If a machine is already near zero free space and at risk of dropping out of the
cluster, treat that one machine as a maintenance action: pause and drain it first
so its workloads move to other machines, then clean up, then resume. The cluster
stays in production throughout, because the workloads live-migrate.

```powershell
Suspend-ClusterNode -Name <node> -Drain    # move workloads off this machine
# ... run the cleanup steps below ...
Resume-ClusterNode  -Name <node>           # return the machine to service
```

#### Quick fix: clear the Windows Update cache and temporary files

Run this block on the affected machine. It does Tier 1b and Tier 1d below in one
step, then measures the free space again. It reads the solution update state first
and deletes nothing while a solution update or a health check is in progress or
starting,
because clearing the cache briefly stops the Windows Update and BITS services. Don't
run it while an upgrade is in progress either.

On a machine that isn't in a cluster yet (during deployment, or the new machine in an
Add Node operation), there is no solution update or Cluster-Aware Updating state to
read. The block finds this itself: if the cluster service isn't running and the
machine has no cluster database, it skips those update checks and says so in a note.
If it can't tell whether the machine is in a cluster, it changes nothing.
Before you run it on such a machine, confirm that no deployment or Add Node operation
is running on it. On a machine in a cluster, the update checks always run.

**Changes:** Deletes the files in `C:\Windows\SoftwareDistribution\Download`,
`C:\Windows\Temp`, and the temporary folder of the account that runs it, and stops
and restarts the `wuauserv` and BITS services. A service whose startup type is
`Disabled` isn't started again, so it stays stopped. Files in use are skipped. It doesn't
change any other folder, service, or setting. If a solution update is downloading,
preparing, health checking, installing, or scheduled to install, a health check is
running (including a system health check that `Get-SolutionUpdateEnvironment` reports),
`Get-SolutionUpdateEnvironment` reports `State` `UpdateInProgress` or
`PreparationInProgress` (as it does from the moment an update is applied, before its
install starts), an update schedule is pending or starting, `Get-CauRun` doesn't report
`RunNotInProgress` or `RunFailed`, or the update state can't be read, it changes
nothing. On a machine that isn't in a cluster yet, it skips these update checks.

> [!WARNING]
> This block permanently deletes the downloaded update files in
> `C:\Windows\SoftwareDistribution\Download`, and the files in `C:\Windows\Temp` and in
> the temporary folder of the account that runs it. This can't be undone. Windows
> downloads the update files again when it needs them, but a temporary file that a
> program or an open support case still needs is gone.

```powershell
& {
    $notes = @()
    # A machine is in a cluster if the cluster service is running or it has a cluster database.
    try {
        $clusterService = @(Get-Service -ErrorAction Stop | Where-Object { $_.Name -eq 'ClusSvc' })
        $hasClusterDb = $true
        try {
            $null = Get-Item -LiteralPath (Join-Path -Path $env:windir -ChildPath 'Cluster\CLUSDB') -Force -ErrorAction Stop
        }
        catch [System.Management.Automation.ItemNotFoundException] {
            $hasClusterDb = $false
        }
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_UPDATE_STATE_UNKNOWN: could not tell whether this machine is in a cluster, so nothing was deleted: {0}' -f $_.Exception.Message)
        return
    }
    $inCluster = ($clusterService.Count -gt 0 -and "$($clusterService[0].Status)" -eq 'Running') -or $hasClusterDb
    if ($inCluster) {
        # Don't stop the services or delete files while an update or a health check may be running.
        try {
            $updates = @(Get-SolutionUpdate -ErrorAction Stop 4>$null)
            $environments = @(Get-SolutionUpdateEnvironment -ErrorAction Stop 4>$null)
            $schedules = @()
            if (Get-Command Get-SolutionUpdateSchedule -ErrorAction SilentlyContinue) {
                $schedules = @(Get-SolutionUpdateSchedule -ErrorAction Stop | Where-Object { "$($_.State)" -in 'Pending', 'NotReady', 'Triggering' })
            }
            $cauRun = @(Get-CauRun -ErrorAction Stop)
        }
        catch {
            Write-Output ('SYSTEM_DRIVE_UPDATE_STATE_UNKNOWN: could not read the update state, so nothing was deleted: {0}' -f $_.Exception.Message)
            return
        }
        $active = @($updates | Where-Object { ("$($_.State)" -in 'Downloading', 'Preparing', 'HealthChecking', 'Installing', 'ScanInProgress', 'ScheduledToInstall') -or ("$($_.HealthState)" -eq 'InProgress') })
        $active += @($environments | Where-Object { ("$($_.HealthState)" -eq 'InProgress') -or ("$($_.State)" -in 'UpdateInProgress', 'PreparationInProgress') })
        $cauState = if ($cauRun.Count -gt 0) { "$($cauRun[0])" } else { 'nothing' }
        if ($active.Count -gt 0 -or $schedules.Count -gt 0 -or @('RunNotInProgress', 'RunFailed') -notcontains $cauState) {
            Write-Output ('SYSTEM_DRIVE_RECLAIM_BLOCKED: an update or a health check may be running or about to start ({0} solution update(s) or health check(s) in progress or scheduled; {1} update schedule(s) pending or starting; Get-CauRun reports {2}), so nothing was deleted.' -f $active.Count, $schedules.Count, $cauState)
            return
        }
    }
    else {
        $notes += 'Note: this machine is not in a cluster yet, so the solution update and Cluster-Aware Updating checks were skipped.'
    }
    try {
        $beforeFree = (Get-PSDrive -Name C -ErrorAction Stop).Free
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_CHECK_UNAVAILABLE: the free space of C: could not be read, so nothing was deleted: {0}' -f $_.Exception.Message)
        return
    }
    if ($null -eq $beforeFree) {
        Write-Output 'SYSTEM_DRIVE_CHECK_UNAVAILABLE: Get-PSDrive returned no free space for C:, so nothing was deleted.'
        return
    }
    $beforeGB = [math]::Floor($beforeFree / 1GB * 10) / 10
    try {
        Stop-Service -Name wuauserv, bits -ErrorAction Stop
        Remove-Item 'C:\Windows\SoftwareDistribution\Download\*' -Recurse -Force -ErrorAction SilentlyContinue
    }
    catch {
        $notes += ('Note: the Windows Update cache was not cleared: {0}' -f $_.Exception.Message)
    }
    finally {
        try {
            Get-Service -Name wuauserv, bits -ErrorAction Stop | Where-Object { "$($_.StartType)" -ne 'Disabled' } | Start-Service -ErrorAction Stop
        }
        catch {
            $notes += ('Note: a service did not start: {0}' -f $_.Exception.Message)
        }
    }
    # A service whose status or startup type can't be read counts as not running.
    $disabled = @()
    $stopped = @()
    foreach ($name in 'wuauserv', 'bits') {
        $status = ''
        $startType = ''
        try {
            $found = @(Get-Service -Name $name -ErrorAction Stop)
            if ($found.Count -eq 1) {
                $status = "$($found[0].Status)"
                $startType = "$($found[0].StartType)"
            }
        }
        catch {
            $status = ''
        }
        if ([string]::IsNullOrEmpty($status) -or [string]::IsNullOrEmpty($startType)) {
            $stopped += $name
            $notes += ('Note: the status of {0} could not be read, so it counts as not running.' -f $name)
        }
        elseif ($startType -eq 'Disabled' -and $status -ne 'Running') {
            $disabled += $name
        }
        elseif ($status -ne 'Running') {
            $stopped += $name
        }
    }
    if ($disabled.Count -gt 0) {
        $notes += ('Note: {0} is disabled on this machine, so it was left stopped.' -f ($disabled -join ', '))
    }
    if ($stopped.Count -gt 0) {
        Write-Output ('SYSTEM_DRIVE_SERVICES_NOT_RUNNING: {0} is not running after the block stopped and restarted it, so the temporary files were not deleted.' -f ($stopped -join ', '))
        $notes | ForEach-Object { Write-Output $_ }
        return
    }
    Remove-Item C:\Windows\Temp\* -Recurse -Force -ErrorAction SilentlyContinue
    if (-not [string]::IsNullOrWhiteSpace($env:TEMP)) {
        Remove-Item (Join-Path -Path $env:TEMP -ChildPath '*') -Recurse -Force -ErrorAction SilentlyContinue
    }
    try {
        $afterFree = (Get-PSDrive -Name C -ErrorAction Stop).Free
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_CHECK_UNAVAILABLE: the free space of C: could not be read after the cleanup: {0}' -f $_.Exception.Message)
        $notes | ForEach-Object { Write-Output $_ }
        return
    }
    if ($null -eq $afterFree) {
        Write-Output 'SYSTEM_DRIVE_CHECK_UNAVAILABLE: Get-PSDrive returned no free space for C: after the cleanup.'
        $notes | ForEach-Object { Write-Output $_ }
        return
    }
    $afterGB = [math]::Floor($afterFree / 1GB * 10) / 10
    if ($afterFree -lt 30GB) { Write-Output 'SYSTEM_DRIVE_LOW_CONFIRMED' } else { Write-Output 'SYSTEM_DRIVE_LOW_NONE' }
    Write-Output ('Machine {0}: {1} GB free on C: before, {2} GB after. The check needs at least 30 GB free.' -f $env:COMPUTERNAME, $beforeGB, $afterGB)
    $notes | ForEach-Object { Write-Output $_ }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `SYSTEM_DRIVE_LOW_NONE` | The machine has at least 30 GB free again. | Go to [4. Verify the fix](#4-verify-the-fix). |
| `SYSTEM_DRIVE_LOW_CONFIRMED` | The cleanup ran, and the machine still has less than 30 GB free. | Go to [Remaining fixes if the machine is still low](#remaining-fixes-if-the-machine-is-still-low). |
| `SYSTEM_DRIVE_SERVICES_NOT_RUNNING` | The Windows Update or BITS service that the line names didn't start again. The temporary files weren't deleted. | Start only the service or services that the line names, with `Start-Service`, and check with `Get-Service` that each one shows `Running`. A service that a `Note:` line reports as disabled stays stopped: don't start it. If every service the line names is running, run this block once more. If a named service doesn't start, or its status can't be read, don't run the block again; see [When to escalate](#when-to-escalate). |
| `SYSTEM_DRIVE_RECLAIM_BLOCKED` | A solution update or a health check may be running or about to start. Nothing was deleted. | Wait until `Get-SolutionUpdate` shows no update downloading, preparing, health checking, installing, or scheduled, `Get-SolutionUpdateEnvironment` shows neither `HealthState` `InProgress` nor `State` `UpdateInProgress` or `PreparationInProgress`, no update schedule is pending or starting, and `Get-CauRun` reports `RunNotInProgress` or `RunFailed`. Then run this block once more. If it prints this result again, see [When to escalate](#when-to-escalate). |
| `SYSTEM_DRIVE_UPDATE_STATE_UNKNOWN` | The block couldn't read the update state, or couldn't tell whether the machine is in a cluster. Nothing was deleted. | Go to [Remaining fixes if the machine is still low](#remaining-fixes-if-the-machine-is-still-low). |
| `SYSTEM_DRIVE_CHECK_UNAVAILABLE` | The free space of `C:` couldn't be read. | Run this block once more. If it prints this result again, see [When to escalate](#when-to-escalate). |

If the block prints a `Note:` line after its result, the line says what it skipped:
the Windows Update cache, a service start, a service it left stopped because its
startup type is `Disabled`, or the update checks on a machine that isn't in a
cluster yet.

#### Remaining fixes if the machine is still low

**Stop here and confirm.** The administrator who manages the cluster decides which
of the remaining steps below to run on this machine, top to bottom. When the quick
fix printed `SYSTEM_DRIVE_UPDATE_STATE_UNKNOWN`, the administrator first confirms that
no deployment, solution update, upgrade, health check, update schedule, or
Cluster-Aware Updating run is in progress or about to start on this machine (the
conditions the quick fix checks), then runs Tier 1b and Tier 1d by hand. If they
can't confirm all of that, they skip Tier 1b, which stops the update services, and
see [When to escalate](#when-to-escalate). After that come Tier 1a and Tier 1c, then Tier 2 if the
machine is still low. Tier 1a can take several minutes, Tier 1c deletes crash dumps
an open support case might need, and Tier 2 erases event log history. Done when the
check below prints `SYSTEM_DRIVE_LOW_NONE` on this machine.

After the chosen steps, run this read-only check on this machine:

```powershell
& {
    try {
        $free = (Get-PSDrive -Name C -ErrorAction Stop).Free
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if ($null -eq $free) {
        Write-Output 'SYSTEM_DRIVE_CHECK_UNAVAILABLE: Get-PSDrive returned no free space for C:.'
        return
    }
    $freeGB = [math]::Floor($free / 1GB * 10) / 10
    if ($free -lt 30GB) { Write-Output 'SYSTEM_DRIVE_LOW_CONFIRMED' } else { Write-Output 'SYSTEM_DRIVE_LOW_NONE' }
    Write-Output ('Machine {0}: {1} GB free on C:. The check needs at least 30 GB free.' -f $env:COMPUTERNAME, $freeGB)
}
```

| Result | What to do |
| --- | --- |
| `SYSTEM_DRIVE_LOW_NONE` | Go to [4. Verify the fix](#4-verify-the-fix). |
| `SYSTEM_DRIVE_LOW_CONFIRMED` after Tier 2, or `SYSTEM_DRIVE_CHECK_UNAVAILABLE` | See [When to escalate](#when-to-escalate). |

#### Tier 1: safe to reclaim now

**a. Clean the Windows component store (WinSxS).** This removes superseded update
components and is fully supported. It is usually the largest safe win. Safe to run
while fully in production with no reboot; it is IO and CPU intensive and can take
several minutes to complete, so prefer a quieter period. A small number of packages
can need a reboot to finish, so if the analysis still reports reclaimable packages
afterward, a maintenance reboot completes the cleanup.

```powershell
Dism.exe /Online /Cleanup-Image /StartComponentCleanup
```

**b. Clear the Windows Update download cache.** The quick fix above already does
this. Safe to clear; Windows re-downloads what it needs. Do not run this while a solution update, upgrade, health check, or
Cluster-Aware Updating run is in progress or about to start, because it briefly stops the Windows Update (`wuauserv`) and BITS services. Outside
an active update there is no workload impact.

Paste or run the whole block at once, so that nothing is deleted if the services
can't be stopped:

```powershell
& {
    try {
        Stop-Service wuauserv, bits -ErrorAction Stop
        Remove-Item 'C:\Windows\SoftwareDistribution\Download\*' -Recurse -Force -ErrorAction SilentlyContinue
    } finally {
        Get-Service wuauserv, bits | Where-Object { "$($_.StartType)" -ne 'Disabled' } | Start-Service
    }
}
```

> [!WARNING]
> Tier 1c permanently deletes the crash dumps on this machine: `C:\Windows\MEMORY.DMP`,
> the minidumps, the live kernel reports, and the queued Windows Error Reporting
> files. This can't be undone. A support case may need them, so copy them to a
> volume other than `C:` or to a network share first.

**c. Remove crash dumps.** Collect them first if a support case needs them or might
need them. Safe in production; this deletes files only.

```powershell
Remove-Item C:\Windows\MEMORY.DMP -Force -ErrorAction SilentlyContinue
Remove-Item C:\Windows\Minidump\* -Force -ErrorAction SilentlyContinue
Remove-Item C:\Windows\LiveKernelReports\* -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "$env:ProgramData\Microsoft\Windows\WER\ReportQueue\*" -Recurse -Force -ErrorAction SilentlyContinue
```

**d. Clear temporary files.** The quick fix above already does this. Safe in
production; this deletes files only, and files in use are skipped.

```powershell
Remove-Item C:\Windows\Temp\* -Recurse -Force -ErrorAction SilentlyContinue
if (-not [string]::IsNullOrWhiteSpace($env:TEMP)) { Remove-Item (Join-Path -Path $env:TEMP -ChildPath '*') -Recurse -Force -ErrorAction SilentlyContinue }
```

**Run Tier 1 across all nodes at once.** For at-scale deployment prep, fan the Tier 1
reclamation out to every machine in the cluster with a single `Invoke-Command` instead of
repeating it node by node. For example, the WinSxS component cleanup (Tier 1a, the largest
safe win):

```powershell
# -ThrottleLimit caps how many nodes run this IO/CPU-intensive cleanup at once, so the
# cluster does not spike all at once; the returned per-node exit code confirms success
# (0 = succeeded). Raise the throttle only if the cluster has headroom.
Invoke-Command -ComputerName (Get-ClusterNode).Name -ThrottleLimit 2 -ScriptBlock {
    Dism.exe /Online /Cleanup-Image /StartComponentCleanup
    [pscustomobject]@{ Node = $env:COMPUTERNAME; ExitCode = $LASTEXITCODE }
} | Sort-Object Node | Format-Table -AutoSize
```

Wrap any of the Tier 1 a-d commands the same way. Do not fan out the Windows Update cache
clear (Tier 1b) while a solution update or upgrade is in progress, because it briefly stops
the `wuauserv` and BITS services on every node.

#### Tier 2: diagnostic logs (reclaim with care)

Large event logs such as `Microsoft-Windows-FailoverClustering%4Diagnostic` and
`Security` can each be 1 GB or more. They hold troubleshooting history and they
regrow to their configured maximum size, so clearing them is a temporary gain.
Clearing a log needs no reboot or downtime, but it erases troubleshooting and audit
history, and clearing the Security log has compliance implications, so treat it as
a data-retention decision.

If you do not need the history, clear the log directly:

```powershell
wevtutil clear-log 'Microsoft-Windows-FailoverClustering/Diagnostic'   # example
```

If you want to keep the history, export first, then clear. Write the export to a
volume other than `C:` or to a network share, because the export is the same size
as the log (often 1 GB or more), so writing it to `C:` would consume the very space
you are trying to reclaim. Delete the export once you confirm you no longer need it.

```powershell
$log  = 'Microsoft-Windows-FailoverClustering/Diagnostic'   # example
$dest = '<NON_C_DRIVE_OR_SHARE>'                             # e.g. E:\logbackup or \\server\share (must not be C:)
New-Item -ItemType Directory $dest -Force | Out-Null
wevtutil export-log $log (Join-Path $dest (($log -replace '/','_') + '.evtx')) /overwrite:true
wevtutil clear-log $log
```

Do not disable or permanently shrink platform diagnostic logs without guidance,
because they are needed to investigate cluster issues.

#### Tier 3: platform-managed areas (do not delete; find the cause)

Some large folders are managed by the platform. Deleting them can break monitoring
or updates, and it does not fix the underlying cause.

- **`C:\GMACache` (monitoring agent cache).** A large `GMACache`, especially
  `GMACache\TelemetryCache`, usually means the machine cannot upload telemetry to
  Azure, so the data backs up on disk. The fix is to restore outbound connectivity
  and the Arc connection so the cache drains on its own. Concretely, that means
  restoring the node's outbound HTTPS (TCP 443) to the Azure Arc and Azure Local
  service endpoints (see the [Azure Local firewall and outbound connectivity
  requirements](https://learn.microsoft.com/azure/azure-local/concepts/firewall-requirements))
  and confirming the Arc agent is connected (`(azcmagent show -j | ConvertFrom-Json).status`
  returns `Connected`). Do not delete the cache to
  free space; that loses buffered data, and the folder simply refills while
  connectivity is broken.
- **`C:\Observability`, `C:\NugetStore`, `C:\ImageComposition`, `C:\CloudContent`,
  `C:\Agents`.** These hold platform logs, solution packages, and update content.
  They are managed and rotated automatically. Do not delete them. If one of them is
  unusually large, open a support case rather than removing files.

### 4. Verify the fix

First confirm the machine is back above the minimum. This is the same read-only
check as in step 1:

```powershell
& {
    try {
        $drive = Get-PSDrive -Name C -ErrorAction Stop
        $free = $drive.Free
        $used = $drive.Used
    }
    catch {
        Write-Output ('SYSTEM_DRIVE_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if ($null -eq $free) {
        Write-Output 'SYSTEM_DRIVE_CHECK_UNAVAILABLE: Get-PSDrive returned no free space for C:.'
        return
    }
    $freeGB = [math]::Floor($free / 1GB * 10) / 10
    $usedGB = [math]::Round($used / 1GB, 1)
    if ($free -lt 30GB) { Write-Output 'SYSTEM_DRIVE_LOW_CONFIRMED' } else { Write-Output 'SYSTEM_DRIVE_LOW_NONE' }
    Write-Output ('Machine {0}: {1} GB free and {2} GB used on C:. The check needs at least 30 GB free.' -f $env:COMPUTERNAME, $freeGB, $usedGB)
}
```

| Result | What to do |
| --- | --- |
| `SYSTEM_DRIVE_LOW_NONE` | Re-validate with one of the two options below. |
| `SYSTEM_DRIVE_LOW_CONFIRMED` | Go to [3. Reclaim space safely](#3-reclaim-space-safely) once more. If this check prints `SYSTEM_DRIVE_LOW_CONFIRMED` again after that, see [When to escalate](#when-to-escalate). |
| `SYSTEM_DRIVE_CHECK_UNAVAILABLE` | Run the check once more. If it prints this result again, see [When to escalate](#when-to-escalate). |

You have two options to re-validate.

**Fast: run just this one validator.** The Environment Checker module ships on every
Azure Local machine, so you can run this single hardware check directly and get a
result back in a few seconds, without running the full pre-update health check:

```powershell
$r = Invoke-AzStackHciHardwareValidation -Include Test-SystemDriveFreeSpace -PassThru
$r | Select-Object Name, Status, Severity
$r.AdditionalData.Detail
```

A healthy machine returns `Status` of `SUCCESS` and a detail line like
`Checking Hostname <NODE> for free space on root folder path 'C:' 56 GB. Expected at least 30 GB.`
This is the quickest way to confirm your cleanup worked on the machine you just
fixed. (`-Include Test-SystemDriveFreeSpace` runs only this check; drop the
`-Include` to run the full hardware validation.)

**Authoritative: re-run the pre-update health check.** This is what the portal
readiness view and the cluster-wide result file reflect, so run it to clear the
failure everywhere it is reported. It runs the full readiness check, so allow
several minutes for the results to refresh:

```powershell
Invoke-SolutionUpdatePrecheck
```

After the re-run, **Test System Drive Free Space** should report success. You can
confirm it in any of the places listed under [Where this failure
appears](#where-this-failure-appears): the portal readiness checks, the
`AzStackHciEnvironmentChecker` event log (Event ID 17205), or the newest
`HealthCheckResult.EnvironmentChecker.*.json` on the infrastructure share.

> **The portal can show a stale failure right after you reclaim space.** The
> portal readiness view and the `HealthCheckResult.EnvironmentChecker.*.json` file
> report the result of the *last* health check, so they keep showing the failure
> until that result is refreshed, either by the pre-update health check above or by
> the next scheduled periodic health check (roughly once a day). The fast targeted
> check reflects the machine's live free space immediately, so use it to confirm
> your fix and do not wait on the portal to update.

If it still fails, repeat step 2 to see what refilled the drive. A drive that
refills quickly is usually caused by a backed-up `GMACache` (a connectivity
problem) or a runaway log, not a one-time pile of files.

## When to escalate

Open a support case if any of the following are true:

- The drive refills faster than you can reclaim it, even after you fix outbound
  connectivity.
- A platform-managed folder (Tier 3) is the dominant consumer, and you cannot find
  a connectivity or update cause.
- The machine is at or near zero free space and will not boot or stay in the
  cluster.
- The quick fix in step 3 keeps printing `SYSTEM_DRIVE_RECLAIM_BLOCKED` after the
  solution update has failed or finished.
- A check in this article prints `SYSTEM_DRIVE_CHECK_UNAVAILABLE` twice in a row. The
  free space of `C:` can't be read on this machine, and the validator reads it the same
  way, so it can't pass there either.
- The Windows Update (`wuauserv`) or BITS service doesn't start again after the quick
  fix (`SYSTEM_DRIVE_SERVICES_NOT_RUNNING`, and `Start-Service` doesn't bring it back).
- The machine still has less than 30 GB free after the Tier 1 and Tier 2 steps, or
  after a second pass through step 3.

## Related

- [Known Issue: High Disk Space Usage in TEMP](./Known-Issue-High-Disk-Space-usage-in-TEMP.md)
- General Environment Checker remediation link shown in the validator output:
  https://aka.ms/hci-envch
- Azure Local low-capacity requirements:
  https://aka.ms/azurelocallowcapacityrequirements
