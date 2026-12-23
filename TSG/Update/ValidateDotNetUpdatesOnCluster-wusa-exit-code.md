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

To confirm the failure on the node named in the message, run this read-only check in an elevated Windows PowerShell session on that node. It reads the WUSA install results for .NET updates (`*NDP*.msu`) from the node's Setup log for the last 30 days. For each .msu file, only the newest result counts, so an older failure that a later install fixed doesn't show as a failure. A result with error 2359302 (the update is already installed) doesn't count as a failure. It prints the times in UTC.

```powershell
& {
    # Reads the WUSA install results of the last 30 days (2592000000 milliseconds) from this node's Setup log.
    try {
        $events = @(Get-WinEvent -LogName 'Setup' -FilterXPath '*[System[Provider[@Name="Microsoft-Windows-WUSA"] and (EventID=2 or EventID=3 or EventID=4) and TimeCreated[timediff(@SystemTime) <= 2592000000]]]' -ErrorAction Stop)
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() }
        else { Write-Output "WUSA_LOG_READ_ERROR: $($_.Exception.Message)"; return }
    }
    $results = @(foreach ($e in $events) {
        if ("$($e.Message)" -match '[^\s"\\]*NDP[^\s"\\]*\.msu') {
            [pscustomobject]@{ File = $Matches[0]; Id = $e.Id; Record = $e.RecordId; Time = $e.TimeCreated; Text = ("$($e.Message)" -split "`r?`n")[0] }
        }
    })
    # Only the newest result for each .msu file counts. An older failure that a later install fixed is ignored.
    # The record ID orders the events; it always increases, so a daylight saving clock change can't reorder them.
    $latest = @($results | Group-Object File | ForEach-Object { $_.Group | Sort-Object Record -Descending | Select-Object -First 1 })
    # Error 2359302 (0x00240006) means the update is already installed, so it is not a failure.
    $failed = @($latest | Where-Object { $_.Id -eq 3 -and $_.Text -notmatch '\b2359302\b' })
    if ($latest.Count -eq 0) { Write-Output 'WUSA_DOTNET_NO_RESULT' }
    elseif (@($failed | Where-Object { $_.Text -match '2147942405|0x80070005' }).Count -gt 0) { Write-Output 'WUSA_DOTNET_ACCESS_DENIED' }
    elseif ($failed.Count -gt 0) { Write-Output 'WUSA_DOTNET_INSTALL_FAILED' }
    elseif (@($latest | Where-Object { $_.Id -eq 4 }).Count -gt 0) { Write-Output 'WUSA_DOTNET_RESTART_PENDING' }
    else { Write-Output 'WUSA_DOTNET_INSTALLED' }
    foreach ($r in $latest) {
        $utc = $r.Time.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
        Write-Output ('{0} UTC, event ID {1}, {2}: {3}' -f $utc, $r.Id, $r.File, $r.Text)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `WUSA_DOTNET_ACCESS_DENIED` | The newest install of a .NET update on this node failed with access denied (exit code 5). | Go to [Mitigation Details](#mitigation-details). |
| `WUSA_DOTNET_INSTALL_FAILED` | The newest install of a .NET update on this node failed with another error. | Check the installed version as described in [Additional notes](#additional-notes), then go to [Mitigation Details](#mitigation-details). |
| `WUSA_DOTNET_RESTART_PENDING` | The newest install of a .NET update on this node needed a restart to finish. The event stays in the log after the restart, so the check prints this result again after the node restarts. | If the node hasn't restarted since the time on the event ID 4 line, [restart the node](#restart-a-node-after-exit-code-3010). `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime.ToUniversalTime()` shows when the node last started, in UTC. After the restart, [check the .NET update on every node](#check-the-net-update-on-every-node) instead of running this check again. |
| `WUSA_DOTNET_INSTALLED` | The newest install of each .NET update on this node succeeded, or reported that the update is already installed (error 2359302). | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_DOTNET_NO_RESULT` | No .NET update install was logged on this node in the last 30 days. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_LOG_READ_ERROR` | The Setup log couldn't be read, so the check tells you nothing about the installs. | Run the check once more in an elevated session on the node itself. If it prints `WUSA_LOG_READ_ERROR` again, [check the .NET update on every node](#check-the-net-update-on-every-node) instead. |

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The install command in [Mitigation Details](#mitigation-details) prints wusa.exe's exit code for each .msu file, and the check in [Check the .NET update on every node](#check-the-net-update-on-every-node) prints each node's highest installed .NET rollup version. |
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

To install the updates, connect directly to the node (for example, over remote desktop) and run the following in an elevated Windows PowerShell session there. Don't run it in a remote PowerShell session (`Enter-PSSession` or `Invoke-Command`): wusa.exe then fails with exit code 5.

**Changes:** Installs the .NET Framework cumulative update from the .msu files that the solution update staged. It changes nothing else, and it doesn't restart the node (`/norestart`).

The command installs every .NET update (`*KB*NDP*.msu`) that the update staged in the infrastructure share, the same files the failed step installs. Later releases stage them in `CloudMedia\Platform\MSU`, and earlier releases in `CloudMedia\KBs\DotNet\CAUHotfix_All`. If it finds no file, search for the .msu file named in your error message with `Get-ChildItem C:\ClusterStorage -Recurse -Filter <file name>`, and run the `Start-Process` line with that path.

```powershell
#-------------------
# Manually install the .NET update .msu files
# Note: Run this directly on the node. It fails with exit code 5 in a remote PowerShell session.
#-------------------

$cloudMedia = "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia"
$msuFiles = @(Get-ChildItem -Path "$cloudMedia\Platform\MSU", "$cloudMedia\KBs\DotNet\CAUHotfix_All" -Filter "*.msu" -File -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -match "KB" -and $_.Name -match "NDP" })
if ($msuFiles.Count -eq 0)
{
    Write-Host "No .NET update .msu file found under $cloudMedia. Search for the file named in your error message."
}
foreach ($msu in $msuFiles)
{
    $msuFilePath = $msu.FullName
    $process = Start-Process -FilePath "C:\WINDOWS\system32\wusa.exe" -ArgumentList "$msuFilePath /quiet /norestart" -Wait -NoNewWindow -PassThru
    Write-Host ("{0}: exit code {1} (0x{1:X8})" -f $msu.Name, $process.ExitCode)
}
```

| Exit code | Meaning | What to do |
| --- | --- | --- |
| 0 | The update was installed. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| 3010 (0x00000BC2) | The update was installed, and the node must restart to finish. | [Restart the node](#restart-a-node-after-exit-code-3010), then check it again. |
| 2359302 (0x00240006) | The update is already installed. | Nothing more on this node. |
| -2145124329 (0x80240017) | The update doesn't apply to this node, usually because a newer .NET rollup is already installed. | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| 2 (0x00000002) or 3 (0x00000003) | The file or its folder wasn't found. | Check the path and the file name, then run the command again. |
| 5 (0x00000005) | Access is denied. wusa.exe returns this when it has to install the update from a remote session. | Run the command on the node itself, for example over remote desktop. |

To confirm the result on this node, run the same read-only check as in [Issue Validation](#issue-validation) again. It counts only the newest result for each .msu file, so it reflects the install you just ran, and it prints the times in UTC. The event IDs are described in [Where this failure appears](#where-this-failure-appears).

```powershell
& {
    # Reads the WUSA install results of the last 30 days (2592000000 milliseconds) from this node's Setup log.
    try {
        $events = @(Get-WinEvent -LogName 'Setup' -FilterXPath '*[System[Provider[@Name="Microsoft-Windows-WUSA"] and (EventID=2 or EventID=3 or EventID=4) and TimeCreated[timediff(@SystemTime) <= 2592000000]]]' -ErrorAction Stop)
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() }
        else { Write-Output "WUSA_LOG_READ_ERROR: $($_.Exception.Message)"; return }
    }
    $results = @(foreach ($e in $events) {
        if ("$($e.Message)" -match '[^\s"\\]*NDP[^\s"\\]*\.msu') {
            [pscustomobject]@{ File = $Matches[0]; Id = $e.Id; Record = $e.RecordId; Time = $e.TimeCreated; Text = ("$($e.Message)" -split "`r?`n")[0] }
        }
    })
    # Only the newest result for each .msu file counts. An older failure that a later install fixed is ignored.
    # The record ID orders the events; it always increases, so a daylight saving clock change can't reorder them.
    $latest = @($results | Group-Object File | ForEach-Object { $_.Group | Sort-Object Record -Descending | Select-Object -First 1 })
    # Error 2359302 (0x00240006) means the update is already installed, so it is not a failure.
    $failed = @($latest | Where-Object { $_.Id -eq 3 -and $_.Text -notmatch '\b2359302\b' })
    if ($latest.Count -eq 0) { Write-Output 'WUSA_DOTNET_NO_RESULT' }
    elseif (@($failed | Where-Object { $_.Text -match '2147942405|0x80070005' }).Count -gt 0) { Write-Output 'WUSA_DOTNET_ACCESS_DENIED' }
    elseif ($failed.Count -gt 0) { Write-Output 'WUSA_DOTNET_INSTALL_FAILED' }
    elseif (@($latest | Where-Object { $_.Id -eq 4 }).Count -gt 0) { Write-Output 'WUSA_DOTNET_RESTART_PENDING' }
    else { Write-Output 'WUSA_DOTNET_INSTALLED' }
    foreach ($r in $latest) {
        $utc = $r.Time.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
        Write-Output ('{0} UTC, event ID {1}, {2}: {3}' -f $utc, $r.Id, $r.File, $r.Text)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `WUSA_DOTNET_INSTALLED` | The newest install of each .NET update on this node succeeded, or reported that the update is already installed (error 2359302). | [Check the .NET update on every node](#check-the-net-update-on-every-node). |
| `WUSA_DOTNET_RESTART_PENDING` | The update is installed, and the node must restart to finish. The event stays in the log after the restart, so this check prints this result again after the node restarts. | [Restart the node](#restart-a-node-after-exit-code-3010) when it hasn't restarted since the time on the event ID 4 line. `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime.ToUniversalTime()` shows when the node last started, in UTC. Then [check the .NET update on every node](#check-the-net-update-on-every-node) instead of running this check again. |
| `WUSA_DOTNET_ACCESS_DENIED` | The install ran from a remote session. | Run the install command on the node itself, for example over remote desktop, then run this check once more. If it prints `WUSA_DOTNET_ACCESS_DENIED` again, contact Microsoft Support. |
| `WUSA_DOTNET_INSTALL_FAILED` | The install failed with another error. | Find the exit code in the table above. If the update still doesn't install, check the installed version as described in [Additional notes](#additional-notes), or contact Microsoft Support. |
| `WUSA_DOTNET_NO_RESULT` | No .NET update install was logged on this node in the last 30 days. | The install command didn't run wusa.exe for a .NET update. Check its output for "No .NET update .msu file found", fix the path, and run the install again. |
| `WUSA_LOG_READ_ERROR` | The Setup log couldn't be read, so the check tells you nothing about the installs. | Run the check once more in an elevated session on the node itself. If it prints `WUSA_LOG_READ_ERROR` again, [check the .NET update on every node](#check-the-net-update-on-every-node) instead. |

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