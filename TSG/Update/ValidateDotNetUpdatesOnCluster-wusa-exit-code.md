# ValidateDotNetUpdatesOnCluster wusa.exe process completed with exit code

.NET update validation fails due to an unexpected exit code from wusa.exe (usually 5).

| Field | Value |
| --- | --- |
| Failing step | `ValidateDotNetUpdatesOnCluster` (role `OsUpdate` on earlier releases, `CAU` on later ones) |
| Component | Solution update, .NET Framework cumulative update on each node |
| Severity | The solution update stops at this step and can't finish until the .NET update is installed on every node. The failure itself doesn't stop or move running workloads. Installing the update may need a node restart. No firmware, driver, or Solution Builder Extension (SBE) action is needed. |
| Who fixes it | The cluster administrator, with an account that can sign in to each node directly |

In short:

1. Check the installed .NET rollup version on every node ([Check the .NET update on every node](#check-the-net-update-on-every-node)).
2. On each node that is below the expected version, install the update directly on that node ([Mitigation Details](#mitigation-details)), and restart it if the installer asks.
3. Check every node again, then resume the update ([Resuming the Solution update](#resuming-the-solution-update)).

# Symptoms
You would see a failed Solution update with a message similar to:
```
Type 'ValidateDotNetUpdatesOnCluster' of Role 'OsUpdate' raised an exception: Windows11.0-KB5046270-x64-NDP481.msu was not successfully installed on HOST01. wusa.exe process completed with exit code: 5 (0x00000005).
at Test-InstalledDotNetUpdates, C:\NugetStore\Microsoft.AzureStack.Role.OsUpdate.2.2411.0.21\content\Roles\OsUpdate\Common.psm1: line 380
at ValidateDotNetUpdatesOnCluster, C:\NugetStore\Microsoft.AzureStack.Role.OsUpdate.2.2411.0.21\content\Classes\OsUpdate\OsUpdate.psm1: line 166
```

# Issue Validation
See example message above that you would see in Azure portal or action plan output. 

To confirm the failure on the node named in the message, run this read-only check in an elevated Windows PowerShell session on that node. It checks only the .NET update files (`*KB*NDP*.msu`) that the solution update staged, the same files that the failed step installs. For each of them, it reads the newest WUSA install result from the node's Setup log for the last 30 days, and takes the error code from the event's error code field. A restart counts as still to do while Windows lists a .NET rollup package as `InstallPending`. It prints the times in UTC.

```powershell
& {
    # The .NET update files that the solution update staged: the same files that the failed step installs.
    $cloudMedia = 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia'
    $targets = @(Get-ChildItem -Path "$cloudMedia\Platform\MSU\DotNet", "$cloudMedia\Platform\MSU", "$cloudMedia\KBs\DotNet\CAUHotfix_All" -Filter '*.msu' -File -ErrorAction SilentlyContinue |
        Where-Object { $_.Name -match 'KB' -and $_.Name -match 'NDP' } | ForEach-Object { $_.Name } | Select-Object -Unique)
    if ($targets.Count -eq 0) { Write-Output "WUSA_DOTNET_NO_STAGED_FILE: no .NET update .msu file under $cloudMedia"; return }
    # WUSA install results from this node's Setup log, from the last 30 days (2592000000 milliseconds) and not later than now.
    try {
        $events = @(Get-WinEvent -LogName 'Setup' -FilterXPath '*[System[Provider[@Name="Microsoft-Windows-WUSA"] and (EventID=2 or EventID=3 or EventID=4) and TimeCreated[timediff(@SystemTime) >= 0 and timediff(@SystemTime) <= 2592000000]]]' -ErrorAction Stop)
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() }
        else { Write-Output "WUSA_LOG_READ_ERROR: $($_.Exception.Message)"; return }
    }
    $results = @(foreach ($e in $events) {
        # The command line is the last field of event IDs 2, 3 and 4. The error code is the second field of event ID 3.
        $commandLine = "$($e.Properties[$e.Properties.Count - 1].Value)"
        $file = @($targets | Where-Object { $commandLine.IndexOf($_, [StringComparison]::OrdinalIgnoreCase) -ge 0 }) | Select-Object -First 1
        if ($file) {
            $code = $null
            if ($e.Id -eq 3) { $code = [uint32]$e.Properties[1].Value }
            # The event time in UTC, from the event's own record.
            $utc = [DateTime]::Parse(([xml]$e.ToXml()).Event.System.TimeCreated.SystemTime, [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
            [pscustomobject]@{ File = $file; Id = $e.Id; Record = $e.RecordId; Utc = $utc; Code = $code }
        }
    })
    # Only the newest result for each file counts. The record ID orders the events; it always increases, so a clock change can't reorder them.
    $latest = @(foreach ($t in $targets) { $results | Where-Object { $_.File -eq $t } | Sort-Object Record -Descending | Select-Object -First 1 })
    $missing = @($targets | Where-Object { @($latest | ForEach-Object { $_.File }) -notcontains $_ })
    # Error 2359302 (0x00240006) means the update is already installed, so it is not a failure.
    $failed = @($latest | Where-Object { $_.Id -eq 3 -and $_.Code -ne 2359302 })
    # A .NET rollup installed with exit code 3010 stays InstallPending until the node restarts. WUSA can log "installed" after "restart needed",
    # so the package state, not the newest event, says whether the restart is still to do. It doesn't depend on the clock.
    # Each .NET rollup package names its KB in its description or support link; only the package of a staged update counts.
    try {
        $packages = @(Get-WindowsPackage -Online -ErrorAction Stop | Where-Object { $_.PackageName -match 'DotNetRollup' } | ForEach-Object {
            $detail = Get-WindowsPackage -Online -PackageName $_.PackageName -ErrorAction Stop
            [pscustomobject]@{ Name = $_.PackageName; State = "$($_.PackageState)"; Text = "$($detail.Description) $($detail.SupportInformation)" } })
    }
    catch { Write-Output "WUSA_LOG_READ_ERROR: can't read the Windows package list: $($_.Exception.Message)"; return }
    $restart = @(); $unknown = @(); $ours = @()
    foreach ($t in $targets) {
        $kb = if ($t -match 'KB(\d+)') { $Matches[1] } else { $null }
        $mine = @(if ($kb) { $packages | Where-Object { $_.Text -match "(?<!\d)$kb(?!\d)" } })
        $ours += $mine
        $restart += @($mine | Where-Object { $_.State -eq 'InstallPending' })
        # A logged "restart needed" (event ID 4) is done only when the staged update's package is Installed (or replaced by a newer rollup).
        $asked = @($results | Where-Object { $_.File -eq $t -and $_.Id -eq 4 }).Count -gt 0
        if ($asked -and @($mine | Where-Object { $_.State -in 'InstallPending', 'Installed', 'Superseded' }).Count -eq 0) { $unknown += $t }
    }
    $others = @($packages | Where-Object { $_.State -eq 'InstallPending' -and @($ours | ForEach-Object { $_.Name }) -notcontains $_.Name })
    if (@($failed | Where-Object { $_.Code -eq 2147942405 }).Count -gt 0) { Write-Output 'WUSA_DOTNET_ACCESS_DENIED' }
    elseif ($failed.Count -gt 0) { Write-Output 'WUSA_DOTNET_INSTALL_FAILED' }
    elseif ($missing.Count -gt 0) { Write-Output 'WUSA_DOTNET_NO_RESULT' }
    elseif ($restart.Count -gt 0) { Write-Output 'WUSA_DOTNET_RESTART_PENDING' }
    elseif ($unknown.Count -gt 0) { Write-Output 'WUSA_DOTNET_RESTART_STATE_UNKNOWN' }
    else { Write-Output 'WUSA_DOTNET_INSTALLED' }
    foreach ($r in $latest) {
        $utc = $r.Utc.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
        $what = switch ($r.Id) { 2 { 'installed' } 3 { 'error {0} (0x{0:X8})' -f $r.Code } 4 { 'installed, restart needed' } }
        Write-Output ('{0} UTC, event ID {1}, {2}: {3}' -f $utc, $r.Id, $r.File, $what)
    }
    foreach ($m in $missing) { Write-Output "No result logged in the last 30 days: $m" }
    foreach ($p in $restart) { Write-Output "Waits for a restart: $($p.Name)" }
    foreach ($u in $unknown) { Write-Output "Needed a restart, but Windows lists no package state for this update: $u" }
    foreach ($o in $others) { Write-Output "Not a staged update, also waits for a restart: $($o.Name)" }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `WUSA_DOTNET_ACCESS_DENIED` | The newest install of a staged .NET update on this node failed with access denied (error 2147942405, 0x80070005). A common cause is an install that ran in a remote session. | Go to [Mitigation Details](#mitigation-details). |
| `WUSA_DOTNET_INSTALL_FAILED` | The newest install of a staged .NET update on this node failed with another error. Its line shows the error code. | Check the installed version as described in [Additional notes](#additional-notes), then go to [Mitigation Details](#mitigation-details). |
| `WUSA_DOTNET_NO_RESULT` | For at least one staged .NET update, no install result is logged on this node in the last 30 days. This doesn't prove that the installer didn't run: the result can be older, or the log can have been cleared. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_DOTNET_RESTART_PENDING` | A staged .NET update on this node is installed but waits for a restart: Windows lists the .NET rollup package for that update's KB as `InstallPending`. The lines after the marker name it. | [Restart the node](#restart-a-node-after-exit-code-3010), then [check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_DOTNET_INSTALLED` | For each staged .NET update, the newest logged install on this node succeeded, or reported that the update is already installed (error 2359302, 0x00240006), and the .NET rollup package for that update doesn't wait for a restart. If an install needed a restart, Windows lists that package as `Installed`, so the restart is done. A line that starts with "Not a staged update" names another .NET rollup that waits for a restart; this check doesn't decide it. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_DOTNET_RESTART_STATE_UNKNOWN` | An install of a staged .NET update on this node needed a restart (event ID 4), but Windows lists no .NET rollup package for that update's KB, so the check can't tell whether the restart is done. The lines after the marker name the file. | [Check the .NET update on every node](#check-the-net-update-on-every-node). A node that is below the expected version and returned 3010 needs its [restart](#restart-a-node-after-exit-code-3010). |
| `WUSA_DOTNET_NO_STAGED_FILE` | The check found no staged .NET update file, so it doesn't know which update to check. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_LOG_READ_ERROR` | The Setup log or the Windows package list couldn't be read, so the check tells you nothing about the installs. | Run the check once more in an elevated session on the node itself. If it prints `WUSA_LOG_READ_ERROR` again, [check the .NET update on every node](#check-the-net-update-on-every-node) instead. |

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The install command in [Mitigation Details](#mitigation-details) prints one result line with wusa.exe's exit code for each .msu file, and the check in [Check the .NET update on every node](#check-the-net-update-on-every-node) prints each node's highest installed .NET rollup version. |
| Azure portal | shown | The failed update run in your Azure Local instance > **Settings** > **Updates** shows the message in [Symptoms](#symptoms). |
| Windows event logs | shown | Event Viewer > Windows Logs > **Setup**, source `WUSA` (`Microsoft-Windows-WUSA`), one event for each wusa.exe install, including the attempts the update made, with the full wusa.exe command line. Event ID **3** (Error): `Windows update could not be installed because of error <code>`; the error is a decimal number, for example access denied is 2147942405 (0x80070005). Event ID **2** (Information): the update was installed. Event ID **4** (Warning): the update needs a restart to finish. A node that is missing the update writes no event of its own until an install runs. |
| Cluster logs (`Get-ClusterLog`) | not-evident | `Get-ClusterLog` from every node, for a period when a node is missing the .NET update, contains no entry for it. A .NET update is not a cluster resource. |
| Windows Failover Cluster Manager | not-evident | No role, resource, or node changes state, and no FailoverClustering critical, error, or warning event is raised, while a node is missing the .NET update. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files | absent | Not characterized. The logs of a failed update run were not checked. |

# Cause
This validation failure can happen for a few reasons. The most common reason is that the CAU did not succeed and that one or more nodes do not have their .NET framework updates installed. When the .msu file is invoked on the node, it is invoked in a remote PowerShell command. When this command determines that the update is missing, it tries to invoke WU APIs, which fail by design when invoked in a remote context. For details, see [Windows Update Standalone Installer (WUSA) returns 0x5 ERROR_ACCESS_DENIED](https://learn.microsoft.com/troubleshoot/windows-server/installing-updates-features-roles/windows-update-standalone-installer-returns-error).

Sometimes we see a different error code like -939523070 (0xC8000402). 

# Mitigation Details

To install the updates, connect directly to the node (for example, over remote desktop) and run the following in an elevated Windows PowerShell session there. Don't run it in a remote PowerShell session (`Enter-PSSession` or `Invoke-Command`): there, wusa.exe fails with exit code 5 for an update that still needs to be installed. (An update that is already installed returns 2359302 in any session.)

**Changes:** Installs the .NET Framework cumulative update from the .msu files that the solution update staged. It changes nothing else, and it doesn't restart the node (`/norestart`).

The command installs every .NET update (`*KB*NDP*.msu`) that the update staged in the infrastructure share, the same files the failed step installs. Current releases stage them in `CloudMedia\Platform\MSU\DotNet`, some releases in `CloudMedia\Platform\MSU`, and earlier releases in `CloudMedia\KBs\DotNet\CAUHotfix_All`. For each file, it prints one line that starts with the result of this install, taken from the exit code of wusa.exe.

```powershell
#-------------------
# Manually install the .NET update .msu files
# Note: Run this directly on the node. In a remote PowerShell session, an update that still needs to be installed fails with exit code 5.
#-------------------

$cloudMedia = "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia"
$msuFiles = @(Get-ChildItem -Path "$cloudMedia\Platform\MSU\DotNet", "$cloudMedia\Platform\MSU", "$cloudMedia\KBs\DotNet\CAUHotfix_All" -Filter "*.msu" -File -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -match "KB" -and $_.Name -match "NDP" } | Sort-Object -Property Name -Unique)
if ($msuFiles.Count -eq 0)
{
    Write-Output "WUSA_INSTALL_NO_FILE: No .NET update .msu file found under $cloudMedia."
}
foreach ($msu in $msuFiles)
{
    $msuFilePath = $msu.FullName
    $process = Start-Process -FilePath "C:\WINDOWS\system32\wusa.exe" -ArgumentList "$msuFilePath /quiet /norestart" -Wait -NoNewWindow -PassThru
    $code = $process.ExitCode
    $result = switch ($code)
    {
        0 { 'WUSA_INSTALL_OK' }
        3010 { 'WUSA_INSTALL_RESTART_NEEDED' }
        2359302 { 'WUSA_INSTALL_ALREADY_INSTALLED' }
        -2145124329 { 'WUSA_INSTALL_NOT_APPLICABLE' }
        5 { 'WUSA_INSTALL_ACCESS_DENIED' }
        2 { 'WUSA_INSTALL_FILE_NOT_FOUND' }
        3 { 'WUSA_INSTALL_FILE_NOT_FOUND' }
        default { 'WUSA_INSTALL_FAILED' }
    }
    Write-Output ("{0}: {1}, exit code {2} (0x{2:X8})" -f $result, $msu.Name, $code)
}
```

Each line is the result of the install that you just ran, for one .msu file. Act on every line:

| The command prints | What it means | What to do |
| --- | --- | --- |
| `WUSA_INSTALL_OK` | Exit code 0: the update was installed. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_INSTALL_RESTART_NEEDED` | Exit code 3010 (0x00000BC2): the update was installed, and the node must restart to finish. | [Restart the node](#restart-a-node-after-exit-code-3010), then [check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_INSTALL_ALREADY_INSTALLED` | Exit code 2359302 (0x00240006): the update is already installed. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_INSTALL_NOT_APPLICABLE` | Exit code -2145124329 (0x80240017): the update doesn't apply to this node, usually because a newer .NET rollup is already installed. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_INSTALL_ACCESS_DENIED` | Exit code 5: wusa.exe was denied access. A common cause is a remote session. | If you ran the command in a remote session, run it on the node itself, for example over remote desktop. If you already ran it on the node itself in an elevated session, don't run it again: contact Microsoft Support. |
| `WUSA_INSTALL_FILE_NOT_FOUND` | Exit code 2 or 3: the file or its folder wasn't found. | Check the path and the file name, then run the command again, once. If it prints `WUSA_INSTALL_FILE_NOT_FOUND` again, contact Microsoft Support. |
| `WUSA_INSTALL_FAILED` | Another exit code, shown on the line. | Check the installed version as described in [Additional notes](#additional-notes), or contact Microsoft Support. |
| `WUSA_INSTALL_NO_FILE` | The command found no staged .NET update file, so it installed nothing. | Search for the .msu file named in your error message with `Get-ChildItem C:\ClusterStorage -Recurse -Filter <file name>`, and run the `Start-Process` line with that path. |

## Restart a node after exit code 3010

Restart the node that returned 3010 with the supported maintenance procedure in [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance), one node at a time. Then check it again (next section). Until it restarts, the node doesn't count the new update as installed.

**Plan for:** Suspending the node moves its workloads to the other nodes first. On a single-node cluster there is nowhere to move them, so schedule a maintenance window.

## Check the .NET update on every node

Before you resume, verify the result on every node. The resume script below marks the .NET check as skipped, so it won't catch a node that is still missing the update.

**Changes:** Nothing. This only reads each node's servicing package list.

Run this on one node of the cluster. It prints each node's highest installed .NET rollup version:

```powershell
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    $packages = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\Packages"
    $versions = Get-ChildItem $packages | Where-Object Name -match "DotNetRollup" |
        Where-Object { (Get-ItemProperty -LiteralPath $_.PSPath -Name CurrentState).CurrentState -in 112, 80 } |
        ForEach-Object { [int]($_.PSChildName.Split('~')[-1].Split('.')[2]) }
    [pscustomobject]@{ Node = $env:COMPUTERNAME; HighestDotNetRollup = [int](($versions | Measure-Object -Maximum).Maximum) }
} | Format-Table Node, HighestDotNetRollup
```

Every node must show the version of the KB named in your error message, or higher. A node that returned 3010 shows it only after its restart. Find the version in the table in [Additional notes](#additional-notes). On later releases, the version the update expects is also the `DotNetVersion` value in `C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\OSImageRecipe.xml`, when that file exists.

If any node shows a lower version or 0, don't resume: install the update on that node again, or contact Microsoft Support. When every node passes, resume the update.

## If a workload has problems after the update

Contact Microsoft Support before you remove the update: the solution update expects it, so the `ValidateDotNetUpdatesOnCluster` step fails again until it is installed.

**Changes:** Removes the .NET rollup package from one node. The removal finishes when the node restarts.

**Plan for:** A restart of the node, with the same suspend and resume procedure as above.

On the affected node, list the .NET rollup packages, then remove the newest installed one by its `PackageName`:

```powershell
Get-WindowsPackage -Online | Where-Object PackageName -match "DotNetRollup" | Format-Table PackageName, PackageState
Remove-WindowsPackage -Online -PackageName "<PackageName>" -NoRestart
```

Restart the node as described in [Restart a node after exit code 3010](#restart-a-node-after-exit-code-3010), then run the check again to confirm the version it reports.

# Resuming the Solution update

Save the following script with a .ps1 extension to create a PowerShell script file. Then, execute it from one of the nodes within the cluster environment

```powershell
$ErrorActionPreference = "Stop"

$failedUpdates = Get-ActionPlanInstances | where Status -eq "Failed" | where { $_.RuntimeParameters.updateId -match "Solution" }
if (-not $failedUpdates)
{
    throw "Cannot find the failed update action plan in ECE."
}

$update = $null
if ($failedUpdates.Count -gt 1)
{
    Write-Host "Found $($failedUpdates.Count) failed update action plans in ECE. Getting the most recently failed one."
    $update = $failedUpdates | sort EndDateTime | select -Last 1
}
else
{
    $update = $failedUpdates
}

Write-Host "Found action plan $($update.InstanceID) for update version $($update.RuntimeParameters.UpdateVersion)."

$xml = [xml]($update.ProgressAsXml)
$validateDotnetInterfaces = $xml.SelectNodes("//Task") | where InterfaceType -eq "ValidateDotNetUpdatesOnCluster"
if (-not $validateDotnetInterfaces)
{
    throw "Cannot find interfaces of type 'ValidateDotNetUpdatesOnCluster' in the action plan."
}

Write-Host "Modifying status of $($validateDotnetInterfaces.Count) ValidateDotNetUpdatesOnCluster interfaces to 'Skipped'."
foreach ($interface in $validateDotnetInterfaces)
{
    if ($interface.HasAttribute("Status"))
    {
        $interface.Status = "Skipped"
    }
    else
    {
        $newStatusAttribute = $xml.CreateAttribute("Status")
        $newStatusAttribute.Value = "Skipped"
        $interface.Attributes.SetNamedItem($newStatusAttribute) | Out-Null
    }
}

$modifiedActionPlanPath = Join-Path $env:TEMP "modifiedUpdateValidateDotnetSkipped.xml"
Write-Host "Saving modified action plan to $modifiedActionPlanPath"
$xml.Save($modifiedActionPlanPath)

Write-Host "Resuming update action plan using the modified action plan XML."
Invoke-ActionPlanInstance -ActionPlanPath $modifiedActionPlanPath -ExclusiveLock -Retries 3
```

# Additional notes
Especially in the case of an unexpected error code from wusa.exe (not 5), there may be another cause to the failure. In this case, you can check the packages in CBS on the impacted node to determine if the package we are expecting, or a higher version, is already installed. 

To directly query CBS installed packages, the following script can be used.

```powershell
$installedPackagesRaw = ls "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\Packages" | ? Name -match "DotNetRollup"

$highestInstalledVersion = 0

foreach ($pkg in $installedPackagesRaw)
{
    Write-Host "Processing package $($pkg | Out-String)"
    $fullVersion = $pkg.Name.Split('~')[-1]
    Write-Host "Package full version: $fullVersion"
    $majorVersion = [int]($fullVersion.Split('.')[2])
    Write-Host "Major version: $majorVersion"

    $state = $pkg | Get-ItemProperty -Name CurrentState | % CurrentState

    # 112: Installed
    # 80: Superseded
    if ($state -in @("112", "80"))
    {
        Write-Host "State for $majorVersion is $state"

        if ($highestInstalledVersion -lt $majorVersion)
        {
            $highestInstalledVersion = $majorVersion
        }
        else
        {
            Write-Host "Not using $majorVersion because version $highestInstalledVersion is already higher or the same"
        }
    }
} 

Write-Host "Highest version package installed was: $highestInstalledVersion"
```

You can then reference the highest version installed against the version associated with the .NET framework KB: 

| KB | Operating system | Version |
| --- | --- | --- |
| KB5127690 | Microsoft server operating system, version 24H2 | 9363 |
| KB5054705 | Microsoft server operating system, version 23H2 | 9305 |
| KB5049620 | Microsoft server operating system, version 23H2 | 9294 |
| KB5046270 | Microsoft server operating system, version 23H2 | 9287 |
| KB5044028 | Microsoft server operating system, version 23H2 | 9277 |

If the KB in your error message is not in the table, open its Microsoft Support article and download the file information list. The version is the third part of the `Clr.dll` version; for example, `4.8.9305.0` for KB5054705.

If that version or a higher one is already installed on all nodes, nothing further needs to be done and you can resume the update using the steps in [Resuming the Solution update](#resuming-the-solution-update).