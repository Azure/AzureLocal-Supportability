<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "command",
    "signal": "A failed step of the last solution update run (Get-SolutionUpdate | Get-SolutionUpdateRun) has an error that matches 'Could not (update|install) IgvmAgent on physical node'"
  }
}
-->

# Troubleshoot IgvmAgent update failures: "Unable to create a new version folder" or access denied on AszIgvmAgent.exe

## Table of contents

- [Revision history](#revision-history)
- [At a glance](#at-a-glance)
- [Overview](#overview)
- [Symptoms](#symptoms)
- [Cause](#cause)
- [Terms used in this article](#terms-used-in-this-article)
- [Before you start](#before-you-start)
- [Issue Validation](#issue-validation)
- [Mitigation Details](#mitigation-details)
- [Verify the fix](#verify-the-fix)
- [Resume the update](#resume-the-update)
- [Rollback](#rollback)
- [When to contact Microsoft support](#when-to-contact-microsoft-support)
- [Prevention](#prevention)
- [Related documentation](#related-documentation)

## Revision history

| Date | Summary |
| --- | --- |
| 2026-12-08 | Rewritten. Adds every error variant, read-only checks for the failed update, the leftover IgvmAgent folders, and the files still in use, a version check, a one-machine-at-a-time restart, an automated rerun of the IgvmAgent deployment action plan, a guarded update resume, rollback, and support guidance. Explains which error each release can still hit: from release 2506 on, the access-denied error no longer stops the update, but the folder-limit error can still occur when old version folders can't be removed. |

## At a glance

| | |
| --- | --- |
| What happens | A solution update stops at the **Update IgvmAgent** step with `Could not update IgvmAgent on physical node` and either `Unable to create a new version folder with in 10 tries` or `Cannot remove item ...\AszIgvmAgent.exe: Access to the path ... is denied`. |
| Applies to | Azure Local systems that update from release 2411 or later. Most failures occur while updating from release 2411, 2503, 2504, or 2505. From release 2506 on, the access-denied error no longer stops the update, but the folder-limit error can still occur when old version folders can't be removed. |
| Severity | High. The update stays blocked until the step succeeds. Running virtual machines (VMs) keep running. |
| Is it a network, hardware, or OEM problem? | No. A file that Windows still holds open cannot be deleted. No firmware, driver, or network change is needed. |
| Who should act | An administrator with local administrator rights on every machine of the cluster, plus the person who can approve restarting each machine. |
| Time to fix | About 15 minutes per machine for the restarts, usually a few minutes for the action plan, then the rest of the update. |
| Impact | Each machine restarts once, one at a time, with its VMs moved to the other machines first. On a single-machine system, the restart stops all VMs, and Trusted launch VMs may not start again until Step 7 prints `IGVM_PLAN_SUCCEEDED`. |
| First step | Run [Step 1](#step-1-check-the-failed-update-for-this-error). |

## Overview

Azure Local installs the IgvmAgent on every machine. It supports Trusted launch VMs. Its files live in a version folder under `<deployment root>\IgvmAgent`, for example `C:\CloudContent\IgvmAgent\_v1`, and two Windows services run from that folder on every machine:

| Service | Runs | Account |
| --- | --- | --- |
| `IGVmAgent` | `AszIgvmAgent.exe -runasservice` | `NT AUTHORITY\LocalService` |
| `IGVmSystem` | `IgvmSystemService.exe -runasservice` | `LocalSystem` |

The registry value `IgvmInstallationPath` under `HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery` records the folder in use. On a healthy machine there is one version folder, the registry value points to it, and both services run from it.

During a solution update, the step **Update IgvmAgent** (action `UpdateIgvmAgent` of the role `IgvmAgentDeployment`) runs on every machine at the same time. On each machine it creates a new version folder, installs the new files there, and removes the previous folder's files.

## Symptoms

The update fails in the step **Update IgvmAgent**, part of **Update agents for confidential computing**. The update's `State` becomes `InstallationFailed`. The error does not name the machine where it happened; [Step 2](#step-2-check-the-version-folders-on-each-machine) finds it. The error takes one of these forms; the drive, the folder name, and the file name vary.

**The folder limit is reached:**

```text
Type 'UpdateIgvmAgent' of Role 'IgvmAgentDeployment' raised an exception:
Could not update IgvmAgent on physical node Exception: Unable to create a new version folder with in 10 tries.
```

**A file in a version folder is still in use:**

```text
Could not update IgvmAgent on physical node Exception: Cannot remove item C:\CloudContent\IgvmAgent\_v2\AszIgvmAgent.exe: Access to the path 'C:\CloudContent\IgvmAgent\_v2\AszIgvmAgent.exe' is denied.
```

The same error can name:

- a folder named after the old deployment package instead of `_v<number>`, for example `C:\CloudContent\IgvmAgent\Microsoft.AzureStack.IgvmAgentDeployment.1.0.20241030.4\AszIgvmAgent.exe`, with or without a `_1` suffix;
- the `D:` drive instead of `C:`, when the system was deployed to `D:`;
- `IgvmSystemService.exe` instead of `AszIgvmAgent.exe`.

When you run the IgvmAgent deployment action plan yourself, the same errors start with `Type 'InstallIgvmAgent'` and `Could not install IgvmAgent on physical node`.

On a machine that hit the access-denied error several times, the folder-limit error usually follows: each failed attempt leaves another version folder behind.

## Cause

- Release 2411 and earlier put the IgvmAgent in a folder named after its deployment package. The next releases (2503, 2504, and 2505) move it to numbered version folders (`_v1` to `_v10`) and delete the previous folder's files as part of the move.
- A process can still hold the previous `AszIgvmAgent.exe` open after its service stops, so Windows refuses the delete with "Access ... is denied". In those releases a failed delete stops the update step, and repeated attempts of the step can leave new version folders behind until the update reports that it cannot create another one ("Unable to create a new version folder with in 10 tries").
- Release 2506 and later treat that delete as best effort: the update continues and the old files stay until they can be removed. This doesn't change the limit of ten version folders, so the folder-limit error can still occur on later releases when old version folders can't be removed. A restart releases the files, which is why the workaround is to restart once and run the step one more time; [Step 7](#step-7-run-the-igvmagent-deployment-action-plan-again) says what to do when it still fails.

## Terms used in this article

| Term | Meaning |
| --- | --- |
| IgvmAgent | The Azure Local agent behind Trusted launch VMs. It runs as the `IGVmAgent` and `IGVmSystem` services on every machine. |
| Version folder | A folder under `<deployment root>\IgvmAgent` that holds one installed copy of the agent, such as `_v1`. |
| Active folder | The version folder that `IgvmInstallationPath` points to and that the services run from. |
| Leftover folder | Any other version folder. A leftover folder that a process still runs from, or whose files cannot be opened, is **locked**. |
| Deployment root | The folder Azure Local was deployed to, stored in `$env:LocalRootFolderPath`. It is usually `C:\CloudContent`. |
| Drain | Pausing a machine in the cluster and moving its VMs to the other machines, so it can restart without stopping them. `Suspend-ClusterNode -Drain` does this. |
| Core resources owner | The machine that currently owns the cluster's `Cluster Group`. Steps that act once for the whole cluster run only there, so two machines never start them at the same time. |
| Action plan | A sequence of deployment tasks that the Azure Local orchestrator runs. `DeployIgvmAgent` installs, configures, and starts the IgvmAgent on every machine. |
| Result line | A line in capital letters, for example `IGVM_BINARY_LOCKED`, that a script prints first to report its result. Each step says what to do for each result line. |

## Before you start

- Open **Windows PowerShell 5.1** (`powershell.exe`) with **Run as administrator** on each machine. Do not use PowerShell 7.
- Run the steps in order. The checks in Steps 1 to 3 change nothing.
- **Automation boundary:** two steps need a person: the choice of path in Step 4 and the machine restarts in Step 6. Every other step is a script that runs on the machines and prints a result line.
- Do not delete files from `C:\NugetStore`, and do not delete the `IGVmAgent` or `IGVmSystem` services. Deleting package files there has broken later update steps. If a step tells you to, contact Microsoft support instead.

## Issue Validation

### Step 1: Check the failed update for this error

Run this on one machine. It changes nothing. It reads the last run of each failed solution update and looks for the error in [Symptoms](#symptoms). If the update service answers that another request is already in progress, it waits and tries again, up to three times.

```powershell
& {
    if ($PSVersionTable.PSEdition -ne 'Desktop') {
        Write-Output 'WINDOWS_POWERSHELL_REQUIRED'
        Write-Output 'Run this in Windows PowerShell 5.1 (powershell.exe), not in PowerShell 7.'
        return
    }
    $prefix = 'Could not (update|install) IgvmAgent on physical node'
    $pattern = 'Could not (update|install) IgvmAgent on physical node\s+Exception:\s*(Unable to create a new version folder|Cannot remove item [^"<]*?Access to the path [^"<]*? is denied)'
    $updates = $null
    $readError = $null
    foreach ($attempt in 1..3) {
        try { $updates = @(Get-SolutionUpdate -ErrorAction Stop 4>$null); break }
        catch { $readError = $_.Exception.Message }
        if ($readError -notlike '*already in progress*') { break }
        if ($attempt -lt 3) { Start-Sleep -Seconds (Get-Random -Minimum 5 -Maximum 21) }
    }
    if ($null -eq $updates) {
        Write-Output 'UPDATE_STATE_UNKNOWN'
        Write-Output "Could not read solution updates: $readError"
        return
    }
    $failedUpdates = @($updates | Where-Object { "$($_.State)" -like '*Failed' })
    $hits = @()
    $unread = @()
    foreach ($update in $failedUpdates) {
        $lastRun = $null
        try { $lastRun = @($update | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Sort-Object -Property TimeStarted)[-1] } catch { }
        if ($null -eq $lastRun -or -not $lastRun.PSObject.Properties['Progress']) { $unread += "$($update.DisplayName) $($update.Version)"; continue }
        $pending = New-Object System.Collections.Stack
        $pending.Push($lastRun.Progress)
        while ($pending.Count -gt 0) {
            $step = $pending.Pop()
            if ($null -eq $step) { continue }
            $props = $step.PSObject.Properties
            if ($props['Status'] -and ('Error', 'Failed' -contains "$($step.Status)")) {
                foreach ($field in 'ErrorMessage', 'AggregatedErrorMessages') {
                    if ($props[$field] -and ($null -ne $step.$field)) {
                        $text = $step.$field | ConvertTo-Json -Depth 10 -Compress
                        if ($text -match $prefix) {
                            $hits += [pscustomobject]@{ Update = "$($update.DisplayName)"; Version = "$($update.Version)"; State = "$($update.State)"; Step = "$($step.Name)"; Error = $text }
                        }
                    }
                }
            }
            if ($props['Steps']) { foreach ($child in @($step.Steps)) { if ($null -ne $child) { $pending.Push($child) } } }
        }
    }
    $matched = @($hits | Where-Object { $_.Error -match $pattern })
    if ($matched.Count -gt 0) {
        Write-Output 'IGVM_UPDATE_FAILED_MATCH'
        $hit = $matched[0]
        Write-Output "Update: $($hit.Update) $($hit.Version), state $($hit.State)"
        Write-Output "Failed step: $($hit.Step)"
        if ($hit.Error -match 'new version folder') { Write-Output 'Error form: the folder limit is reached.' }
        else { Write-Output 'Error form: a file is still in use.' }
        $hit.Error.Substring(0, [Math]::Min(600, $hit.Error.Length))
    } elseif ($hits.Count -gt 0) {
        Write-Output 'IGVM_UPDATE_FAILED_OTHER_IGVM_ERROR'
        $hit = $hits[0]
        Write-Output "Update: $($hit.Update) $($hit.Version), state $($hit.State)"
        $hit.Error.Substring(0, [Math]::Min(600, $hit.Error.Length))
    } elseif ($unread.Count -gt 0) {
        Write-Output 'UPDATE_STATE_UNKNOWN'
        Write-Output "Could not read the last run of: $($unread -join ', ')"
    } elseif ($failedUpdates.Count -gt 0) {
        Write-Output 'IGVM_UPDATE_FAILED_OTHER'
        $failedUpdates | ForEach-Object { "$($_.DisplayName) $($_.Version) is $($_.State), but its last run does not show this error." }
    } else {
        Write-Output 'IGVM_NO_FAILED_UPDATE'
        Write-Output 'No solution update is in a failed state.'
    }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `IGVM_UPDATE_FAILED_MATCH` | A failed update shows the error from this article. The lines after it name the update, the step, and the error form, and show the start of the error. The error does not name the machine. | Run [Step 2](#step-2-check-the-version-folders-on-each-machine) on every machine. |
| `IGVM_UPDATE_FAILED_OTHER_IGVM_ERROR` | The IgvmAgent step failed, but with an error other than the two in [Symptoms](#symptoms). | Do not follow the steps in this article. [Contact Microsoft support](#when-to-contact-microsoft-support) with the error shown. |
| `IGVM_UPDATE_FAILED_OTHER` | An update failed for another reason. | This article does not apply. See [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2). |
| `IGVM_NO_FAILED_UPDATE` | No update has failed. | If you are here because Step 2 found leftover folders before an update, see [Prevention](#prevention). Otherwise this article does not apply. |
| `UPDATE_STATE_UNKNOWN` | The solution update service did not answer, or the last run of a failed update could not be read. The line after it shows the reason. | Wait five minutes and run Step 1 again, once. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `WINDOWS_POWERSHELL_REQUIRED` | The script ran in PowerShell 7 and did nothing. | Run it in Windows PowerShell 5.1. |

### Step 2: Check the version folders on each machine

Run this on every machine. It changes nothing. It lists the version folders, finds the active one (the folder the services are set to run from), and reports the leftover folders and whether a process still holds their files. For each file in a folder that no running IgvmAgent service uses, it asks Windows only for permission to delete the file, without deleting it, and closes the request at once. That request fails only when another process holds the file open without allowing deletion. It also lists programs that run from those folders. Do not run it while an IgvmAgent update or the action plan in Step 7 is running.

```powershell
& {
    if ($PSVersionTable.PSEdition -ne 'Desktop') {
        Write-Output 'WINDOWS_POWERSHELL_REQUIRED'
        Write-Output 'Run this in Windows PowerShell 5.1 (powershell.exe), not in PowerShell 7.'
        return
    }
    $recoveryKey = 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery'
    $installPath = $null
    $parentPath = $null
    try {
        $record = Get-ItemProperty -Path $recoveryKey -ErrorAction Stop
        $installPath = [string]$record.IgvmInstallationPath
        $parentPath = [string]$record.IgvmParentPath
    } catch { }
    try { $services = @(Get-CimInstance -ClassName Win32_Service -Filter "Name = 'IGVmAgent' OR Name = 'IGVmSystem'" -ErrorAction Stop) }
    catch {
        Write-Output 'IGVM_CHECK_FAILED'
        Write-Output "Could not read the IgvmAgent services on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    $roots = @()
    if ($parentPath) { $roots += $parentPath }
    if ($installPath) { $roots += (Split-Path -Path $installPath -Parent) }
    if ($env:LocalRootFolderPath) { $roots += (Join-Path $env:LocalRootFolderPath 'IgvmAgent') }
    $roots += 'C:\CloudContent\IgvmAgent', 'D:\CloudContent\IgvmAgent'
    $roots = @($roots | Where-Object { $_ -and (Test-Path -LiteralPath $_ -PathType Container) } | ForEach-Object { (Get-Item -LiteralPath $_).FullName.TrimEnd('\') } | Sort-Object -Unique)
    if ($roots.Count -eq 0 -and $services.Count -eq 0 -and -not $installPath) {
        Write-Output 'IGVM_NOT_PRESENT'
        Write-Output "The IgvmAgent is not installed on $env:COMPUTERNAME."
        return
    }
    $serviceFolders = @()
    $runningFolders = @()
    foreach ($service in $services) {
        if ("$($service.PathName)" -match '^"?([^"]+)\\[^\\"]+\.exe') {
            $serviceFolders += $Matches[1].TrimEnd('\')
            if ("$($service.State)" -eq 'Running') { $runningFolders += $Matches[1].TrimEnd('\') }
        }
    }
    $active = @($serviceFolders | Sort-Object -Unique)
    if ($active.Count -eq 0 -and $installPath) { $active = @($installPath.TrimEnd('\')) }
    try { $folders = @(foreach ($root in $roots) { Get-ChildItem -LiteralPath $root -Directory -Force -ErrorAction Stop }) }
    catch {
        Write-Output 'IGVM_CHECK_FAILED'
        Write-Output "Could not list the version folders on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if ($folders.Count -eq 0) {
        Write-Output 'IGVM_CHECK_FAILED'
        Write-Output "No version folder was found to check on $env:COMPUTERNAME, although the IgvmAgent services or IgvmInstallationPath exist."
        return
    }
    $leftovers = @($folders | Where-Object { $active -notcontains $_.FullName.TrimEnd('\') })
    $installRoot = $null
    foreach ($candidate in @($parentPath) + @($active | ForEach-Object { Split-Path -Path $_ -Parent })) {
        if (-not $installRoot -and $candidate -and $roots -contains $candidate.TrimEnd('\')) { $installRoot = $candidate.TrimEnd('\') }
    }
    $numbered = @($folders | Where-Object { $_.Name -match '^_v([1-9]|10)$' })
    $numberedCount = 0
    foreach ($group in @($numbered | Group-Object -Property { $_.Parent.FullName.TrimEnd('\') })) {
        if ((-not $installRoot -or $group.Name -eq $installRoot) -and $group.Count -gt $numberedCount) { $numberedCount = $group.Count }
    }
    try { $processes = @(Get-CimInstance -ClassName Win32_Process -ErrorAction Stop | Where-Object { $_.ExecutablePath }) }
    catch {
        Write-Output 'IGVM_CHECK_FAILED'
        Write-Output "Could not list the running processes on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    $locked = @()
    $unchecked = @()
    foreach ($folder in @($folders | Where-Object { $runningFolders -notcontains $_.FullName.TrimEnd('\') })) {
        $prefix = $folder.FullName.TrimEnd('\') + '\'
        foreach ($process in $processes) {
            if ($process.ExecutablePath.StartsWith($prefix, [StringComparison]::OrdinalIgnoreCase)) { $locked += "$($process.ExecutablePath) is running (process ID $($process.ProcessId))." }
        }
        $files = $null
        try { $files = @(Get-ChildItem -LiteralPath $folder.FullName -File -Recurse -Force -ErrorAction Stop) }
        catch {
            Write-Output 'IGVM_CHECK_FAILED'
            Write-Output "Could not list the files in $($folder.FullName): $($_.Exception.Message)"
            return
        }
        foreach ($file in $files) {
            try {
                $stream = [System.IO.FileStream]::new($file.FullName, [System.IO.FileMode]::Open, [System.Security.AccessControl.FileSystemRights]::Delete, [System.IO.FileShare]'ReadWrite, Delete', 4096, [System.IO.FileOptions]::None)
                $stream.Dispose()
            } catch {
                $ioError = $_.Exception
                while ($ioError -and -not ($ioError -is [System.IO.IOException])) { $ioError = $ioError.InnerException }
                if ($ioError -and $ioError.HResult -eq -2147024864) { $locked += "$($file.FullName) is held open by another process." }
                else { $unchecked += "$($file.FullName): $($_.Exception.Message)" }
            }
        }
    }
    if ($numberedCount -ge 10) { Write-Output 'IGVM_VERSION_FOLDERS_EXHAUSTED' }
    elseif ($locked.Count -gt 0) { Write-Output 'IGVM_BINARY_LOCKED' }
    elseif ($unchecked.Count -gt 0) {
        Write-Output 'IGVM_CHECK_FAILED'
        Write-Output "Some files in the version folders could not be checked on $env:COMPUTERNAME; the Not checked: lines name them."
    }
    elseif ($leftovers.Count -gt 0) { Write-Output 'IGVM_LEFTOVER_FOLDERS' }
    else { Write-Output 'IGVM_FOLDERS_CLEAN' }
    Write-Output "Machine: $env:COMPUTERNAME"
    Write-Output "IgvmInstallationPath: $installPath"
    if ($installRoot) { Write-Output "Installation root: $installRoot ($numberedCount of 10 numbered folders used)" }
    else { Write-Output "Installation root: not found; the fullest root has $numberedCount of 10 numbered folders" }
    foreach ($service in $services) { Write-Output "Service $($service.Name): $($service.State), runs $($service.PathName)" }
    foreach ($folder in $folders) {
        $exe = Join-Path $folder.FullName 'AszIgvmAgent.exe'
        $version = ''
        if (Test-Path -LiteralPath $exe) { $version = (Get-Item -LiteralPath $exe).VersionInfo.FileVersion }
        $role = 'leftover'
        if ($active -contains $folder.FullName.TrimEnd('\')) { $role = 'active' }
        elseif ($installRoot -and $folder.Parent.FullName.TrimEnd('\') -ne $installRoot) { $role = 'leftover, outside the installation root' }
        Write-Output "Version folder: $($folder.FullName) ($role) AszIgvmAgent.exe $version"
    }
    if ($installPath -and $serviceFolders.Count -gt 0 -and $serviceFolders -notcontains $installPath.TrimEnd('\')) {
        Write-Output "Mismatch: the services are set to run from $($serviceFolders[0]), but IgvmInstallationPath names $installPath. A failed IgvmAgent update leaves this on the machine where it failed."
    }
    $locked | Sort-Object -Unique | ForEach-Object { "In use: $_" }
    $unchecked | ForEach-Object { "Not checked: $_" }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `IGVM_VERSION_FOLDERS_EXHAUSTED` | All ten numbered folders (`_v1` to `_v10`) exist in the installation root on this machine (the `Installation root:` line), so the update has no free version folder left. This matches the folder-limit error. | Continue with [Step 3](#step-3-check-the-installed-release). The restart and the action plan in Steps 5 to 7 are the fix. |
| `IGVM_BINARY_LOCKED` | A file in a version folder is still in use on this machine. The `In use:` lines name the process or file. | Continue with Step 3. The restart in Step 6 releases the files. |
| `IGVM_LEFTOVER_FOLDERS` | Leftover folders exist but nothing holds their files. | Continue with Step 3. If Step 1 printed `IGVM_UPDATE_FAILED_MATCH`, follow Steps 4 to 9. |
| `IGVM_FOLDERS_CLEAN` | One active folder, no leftovers, and no file in use on this machine. | Run Step 2 on the other machines. The affected machine is the one that prints `IGVM_VERSION_FOLDERS_EXHAUSTED`, `IGVM_BINARY_LOCKED`, or a `Mismatch:` line. |
| `IGVM_NOT_PRESENT` | The IgvmAgent is not installed on this machine. | This article does not apply to this machine. |
| `IGVM_CHECK_FAILED` | The IgvmAgent services, the running processes, the version folders, or their files could not be read, no version folder was found, or a file in a leftover folder could not be checked (the `Not checked:` lines), so the check is not complete. The line after it shows why. | Run the check once more in an administrator console. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `WINDOWS_POWERSHELL_REQUIRED` | The script ran in PowerShell 7 and did nothing. | Run it in Windows PowerShell 5.1. |

A `Mismatch:` line marks the machine where the update failed with the access-denied error: the services were installed into a new folder, and `IgvmInstallationPath` still names the folder that could not be removed. After a failed update, the services are often `Stopped` or missing on every machine; the action plan in Step 7 installs and starts them again. `Not checked:` lines name files that the check could not open for another reason, such as permissions. When the check finds neither ten numbered folders nor a file in use, such a file makes it print `IGVM_CHECK_FAILED`, because it cannot tell whether that file is in use. When it prints `IGVM_VERSION_FOLDERS_EXHAUSTED` or `IGVM_BINARY_LOCKED`, the restart in Step 6 covers those files too.

The `Installation root:` line names the folder that holds the active version folder; only numbered folders there count toward the limit of ten. Version folders under another root, such as an older deployment drive, are listed as `leftover, outside the installation root`.

On a healthy machine, the `Microsoft-Windows-IGVmAgent/Operational` event log can hold Error events with Event ID 256 ("A Failure has occurred: HResult = The request is not supported") that report a processor feature check at service start. They are not part of this problem.

### Step 3: Check the installed release

Run this on one machine. It changes nothing. It reads the installed solution version and tells you whether release 2506 or later is installed. Use its result only to choose a path in [Step 4](#step-4-choose-a-path); it never decides whether the problem is present.

```powershell
& {
    $version = $null
    try { $version = "$((Get-StampInformation -ErrorAction Stop).StampVersion)" } catch { }
    if (-not $version -or $version -notmatch '^\d+\.(\d{4})\.') {
        Write-Output 'VERSION_UNKNOWN'
        Write-Output "Could not read the solution version. Read it under Updates for your Azure Local instance in the Azure portal."
        return
    }
    $release = [int]$Matches[1]
    if ($release -ge 2411 -and $release -le 2505) { Write-Output 'VERSION_IN_AFFECTED_RANGE' }
    elseif ($release -ge 2506) { Write-Output 'VERSION_AFTER_FIX' }
    else { Write-Output 'VERSION_BEFORE_AFFECTED_RANGE' }
    Write-Output "Installed solution version: $version (release $release)"
    try {
        Get-SolutionUpdate -ErrorAction Stop 4>$null | ForEach-Object { "Update $($_.DisplayName) $($_.Version): $($_.State)" }
    } catch { Write-Output "Could not list solution updates: $($_.Exception.Message)" }
}
```

| Result | Meaning |
| --- | --- |
| `VERSION_IN_AFFECTED_RANGE` | The system runs release 2411, 2503, 2504, or 2505. Updating from these releases can hit either error. |
| `VERSION_AFTER_FIX` | The system runs release 2506 or later, where the access-denied error no longer stops the update. The folder-limit error can still occur. If Step 1 printed `IGVM_UPDATE_FAILED_MATCH`, follow the steps below; if its error form is "a file is still in use", [contact Microsoft support](#when-to-contact-microsoft-support) as well. |
| `VERSION_BEFORE_AFFECTED_RANGE` | An earlier release. The steps below still apply if Step 1 printed `IGVM_UPDATE_FAILED_MATCH`. |
| `VERSION_UNKNOWN` | The version could not be read. Continue; the version only guides the choice in Step 4. |

### Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | [Step 1](#step-1-check-the-failed-update-for-this-error) prints `IGVM_UPDATE_FAILED_MATCH` from the failed step of `Get-SolutionUpdate \| Get-SolutionUpdateRun` on any machine. [Step 2](#step-2-check-the-version-folders-on-each-machine) run on every machine, shows the version folders and the files in use; the affected machine is the one that prints `IGVM_VERSION_FOLDERS_EXHAUSTED`, `IGVM_BINARY_LOCKED`, or a `Mismatch:` line. |
| Azure portal | absent | Not characterized. |
| Windows event logs | not-evident | Scope checked: every Windows event log on every machine, for the minutes the failed update ran. No event holds the error text. The System, Security and `Microsoft-Windows-IGVmAgent/Operational` logs only record the IGVmAgent and IGVmSystem services stopping, being installed again, and starting (for example, provider `Service Control Manager`, Event ID 7036 and 7045), which a successful IgvmAgent update also does. |
| Cluster logs (`Get-ClusterLog`) | not-evident | Scope checked: the failover clustering diagnostic log, which `Get-ClusterLog` renders, on every machine, for the minutes the failed update ran. It has no entry about IgvmAgent, because the IgvmAgent services aren't cluster resources. |
| Windows Failover Cluster Manager | not-evident | Scope checked: every machine, during and after the failed update. All machines stayed up, no role or resource changed state, and no failover clustering warning or error was logged, because the IgvmAgent services aren't cluster roles or resources. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | not-evident | Scope checked: the deployment, update and observability log folders on every machine (`C:\CloudDeployment`, `C:\MASLogs`, `C:\Observability`, `$env:LocalRootFolderPath\MASLogs`) and the cluster shared volumes on the machine that runs the orchestrator. No file written during or after the failed update holds the error text, because the action plan keeps it only in its own record, shown in the PowerShell row. |

## Mitigation Details

These steps follow the documented workaround for this error. Each step says how many times to repeat it and when to stop and contact Microsoft support.

### Step 4: Choose a path

**Stop here and confirm.** The owner of the Azure Local system decides, from the results of Steps 1 to 3, how to continue. If Step 1 printed `IGVM_UPDATE_FAILED_MATCH`, the update already failed during installation: fix it with Steps 5 to 9, in a window when each machine can be restarted once. An update that failed during installation is normally resumed, not replaced, so ask Microsoft support before you start a different update while one is `InstallationFailed`. If no update has started yet and Step 3 lists release 2506 or later as available, updating straight to that release avoids the access-denied error; run Step 2 on every machine first, because the folder-limit error can still occur. Done when the owner has chosen to run Steps 5 to 9 now, to wait for a window, or to update to release 2506 or later.

Each path starts with a script that prints a result line. To run Steps 5 to 9, start with Step 5 and continue when it prints `RESTART_START_RECORDED`. To wait for a window, start again from Step 1 when the window begins, because the update state can change while you wait. To update to release 2506 or later, first run Step 2 on every machine and follow [Prevention](#prevention) for its result.

### Step 5: Record the time before the restarts

Run this on every machine, just before you start the restarts in Step 6. It saves the current time so that Step 6 can confirm that each machine restarted afterwards.

**Changes:** writes the current time (UTC) to `IgvmAgentUpdateFix\RestartStartedUtc.txt` under your local application data folder (`$env:LOCALAPPDATA`), replacing an earlier file, and removes the update version and resume time that Step 8 saved in that folder during an earlier attempt. Nothing else changes.

```powershell
& {
    $folder = Join-Path $env:LOCALAPPDATA 'IgvmAgentUpdateFix'
    $file = Join-Path $folder 'RestartStartedUtc.txt'
    try {
        $null = New-Item -ItemType Directory -Path $folder -Force -ErrorAction Stop
        $now = [DateTime]::UtcNow.ToString('o', [Globalization.CultureInfo]::InvariantCulture)
        Set-Content -LiteralPath $file -Value $now -Encoding ASCII -ErrorAction Stop
        foreach ($old in @('ResumedUpdateVersion.txt', 'ResumeStartedUtc.txt')) {
            $oldFile = Join-Path $folder $old
            if (Test-Path -LiteralPath $oldFile) { Remove-Item -LiteralPath $oldFile -ErrorAction Stop }
        }
        Write-Output 'RESTART_START_RECORDED'
        Write-Output "Saved $now on $env:COMPUTERNAME."
    } catch {
        Write-Output 'RESTART_START_NOT_RECORDED'
        Write-Output "Could not save the time: $($_.Exception.Message)"
    }
}
```

Run Step 6 under the same account, because the file is saved for your account only.

| Result | What to do |
| --- | --- |
| `RESTART_START_RECORDED` | The time is saved on this machine. When every machine that you are about to restart prints this, go to Step 6. |
| `RESTART_START_NOT_RECORDED` | Nothing was saved. Fix the reason on the next line and run this step again, once. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |

### Step 6: Restart each machine, one at a time

**Operator action.** A person restarts every machine of the cluster, one at a time, from the machine's console or a remote session. For each machine: run the first check below, which must print `STORAGE_HEALTHY`; pause and drain the machine (`Suspend-ClusterNode -Name <machine name> -Drain`), wait until its VMs have moved, sign in to another machine of the cluster that is `Up`, remove the drained machine from the Azure Local VM configuration there so that no new VM is placed on it (`Remove-MocPhysicalNode -NodeName <machine name>`, which refuses to remove the machine it runs on), and run the second check below on that other machine, which must print `MOC_NODE_REMOVED`. Then restart the drained machine, wait until it is back and shows `Up` or `Paused` in `Get-ClusterNode`, resume it (`Resume-ClusterNode -Name <machine name> -Failback Immediate`), add it back to the Azure Local VM configuration from the other machine (`New-MocPhysicalNode -NodeName <machine name>`, which fails while the machine is `Paused`), run the check after the restart on the restarted machine, and only then move to the next machine. These are the steps in [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Restart every machine, because the update step runs on all of them. If the drain fails or a VM cannot move, stop: do not restart that machine until you know why its VMs could not move. On a single-machine system, skip the pause, the drain, the Azure Local VM configuration commands, and the second check: in a maintenance window, shut down its VMs gracefully, restart the machine, and start the other VMs again when it is back. Trusted launch VMs may not start until Step 7 prints `IGVM_PLAN_SUCCEEDED`, because the failed update can leave the machine without the IgvmAgent services; start them after Step 7. Done when the check after the restart prints `RESTART_CONFIRMED` on every machine.

**Changes:** restarts each machine once, and removes it from the Azure Local VM configuration until it is back, so no new VM is placed on it meanwhile. Removing it also removes the Azure Local VM agents from it until `New-MocPhysicalNode` adds it back. Its VMs move to the other machines while it restarts and can move back when you resume it. On a single-machine system there is no other machine to move to, so the restart stops all its VMs, and its Trusted launch VMs stay stopped until Step 7 prints `IGVM_PLAN_SUCCEEDED`.

**Plan for:** a window in which each machine can be drained and restarted. On a single-machine system, a maintenance window for its VMs that lasts until Step 7 has finished, for its Trusted launch VMs.

> [!WARNING]
> Do not restart a machine while another machine is drained, restarting, or down, or while storage is repairing. The check after the restart prints `STORAGE_REPAIR_RUNNING` until storage has finished repairing after a restart. On a single-machine system, every VM is unavailable until the machine is back up and the VMs are started again, and Trusted launch VMs until Step 7 prints `IGVM_PLAN_SUCCEEDED`.

Before you pause and drain a machine, run this check on it. It changes nothing. It confirms that no storage repair job is unfinished and that every volume is `Healthy` and `OK`, so that storage stays available while the machine is down.

```powershell
& {
    $jobs = $null
    $disks = $null
    try {
        $jobs = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.Name)" -match 'Repair|Regeneration' -and 'Completed', 'Failed' -notcontains "$($_.JobState)" })
        $disks = @(Get-VirtualDisk -ErrorAction Stop)
    } catch {
        Write-Output 'STORAGE_STATE_UNKNOWN'
        Write-Output "Could not read the storage jobs or volumes: $($_.Exception.Message)"
        return
    }
    $unhealthy = @($disks | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' -or "$($_.OperationalStatus)" -ne 'OK' })
    if ($disks.Count -eq 0) {
        Write-Output 'STORAGE_STATE_UNKNOWN'
        Write-Output 'No volume was returned, so storage health could not be confirmed.'
        return
    }
    if ($jobs.Count -eq 0 -and $unhealthy.Count -eq 0) { Write-Output 'STORAGE_HEALTHY' } else { Write-Output 'STORAGE_NOT_HEALTHY' }
    $jobs | ForEach-Object { "Storage job: $($_.Name) is $($_.JobState), $($_.PercentComplete) percent complete" }
    $unhealthy | ForEach-Object { "Volume: $($_.FriendlyName) is $($_.HealthStatus), $($_.OperationalStatus)" }
}
```

| Result | What to do |
| --- | --- |
| `STORAGE_HEALTHY` | Continue with the operator action above for this machine. |
| `STORAGE_NOT_HEALTHY` | Stop here: keep every machine running and in the cluster. The `Storage job:` and `Volume:` lines show what is not finished or not healthy. Run this check every 10 minutes, up to 12 times. If it still prints this after two hours, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `STORAGE_STATE_UNKNOWN` | The check could not confirm that storage is healthy, which is not evidence that it is. Stop here: keep every machine running and in the cluster. Run the check once more. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |

After the drain, before you restart the machine, run this check on the other machine where you ran `Remove-MocPhysicalNode`, with the drained machine's name in the `$machine` line. On a single-machine system, skip it. It changes nothing. It confirms that the drained machine is no longer in the Azure Local VM configuration.

```powershell
& {
    $machine = '<machine name>'
    if ($machine -eq '<machine name>' -or $machine -eq $env:COMPUTERNAME) {
        Write-Output 'MOC_CHECK_WRONG_MACHINE'
        Write-Output 'Set $machine to the name of the drained machine and run this on another machine of the cluster that is Up.'
        return
    }
    $mocNodes = $null
    try {
        $mocNodes = @((Get-MocNode -location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).name)
    } catch {
        Write-Output 'MOC_NODE_STATE_UNKNOWN'
        Write-Output "Could not read the Azure Local VM configuration: $($_.Exception.Message)"
        return
    }
    if ($mocNodes -contains $machine) { Write-Output 'MOC_NODE_STILL_LISTED' } else { Write-Output 'MOC_NODE_REMOVED' }
    Write-Output "Machines in the Azure Local VM configuration: $($mocNodes -join ', ')"
}
```

| Result | What to do |
| --- | --- |
| `MOC_NODE_REMOVED` | Restart the drained machine. When it is back and `Up` or `Paused`, resume it, then run `New-MocPhysicalNode -NodeName <machine name>` on this other machine to add it back. Then run the check after the restart on the restarted machine. |
| `MOC_NODE_STILL_LISTED` | Do not restart the drained machine. On this other machine, run `Remove-MocPhysicalNode -NodeName <machine name>` once more, then this check. If it prints this again, run the second-to-last block in [Rollback](#rollback) on the drained machine, which resumes it, and the last block on this other machine, which confirms that the drained machine is in the Azure Local VM configuration, and [contact Microsoft support](#when-to-contact-microsoft-support). |
| `MOC_NODE_STATE_UNKNOWN` | Do not restart the drained machine. Run the check once more. If it prints this again, run the second-to-last block in [Rollback](#rollback) on the drained machine, which resumes it, and the last block on this other machine, which adds the drained machine back to the Azure Local VM configuration, and [contact Microsoft support](#when-to-contact-microsoft-support). |
| `MOC_CHECK_WRONG_MACHINE` | The `$machine` line still has the placeholder, or the check ran on the drained machine. Set `$machine` to the drained machine's name and run the check on another machine of the cluster that is `Up`. |

Run this check on each machine after its restart, on the restarted machine, and only after `New-MocPhysicalNode` has added it back from another machine. Until then it cannot read the Azure Local VM configuration on the restarted machine. It changes nothing.

```powershell
& {
    $file = Join-Path $env:LOCALAPPDATA 'IgvmAgentUpdateFix\RestartStartedUtc.txt'
    if (-not (Test-Path -LiteralPath $file)) {
        Write-Output 'RESTART_START_TIME_MISSING'
        Write-Output 'Step 5 has not saved a time on this machine for this account.'
        return
    }
    $started = (Get-Content -LiteralPath $file -TotalCount 1) -as [datetime]
    $boot = $null
    $node = $null
    $repairs = $null
    $disks = $null
    try {
        $boot = (Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction Stop).LastBootUpTime
        $node = Get-ClusterNode -Name $env:COMPUTERNAME -ErrorAction Stop
        $repairs = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.Name)" -match 'Repair|Regeneration' -and 'Completed', 'Failed' -notcontains "$($_.JobState)" })
        $disks = @(Get-VirtualDisk -ErrorAction Stop)
        $repairs += @($disks | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' -or "$($_.OperationalStatus)" -ne 'OK' })
        $mocNodes = @((Get-MocNode -location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).name)
    } catch {
        Write-Output 'RESTART_STATE_UNKNOWN'
        Write-Output "Could not read the restart, cluster, storage, or Azure Local VM configuration state: $($_.Exception.Message)"
        return
    }
    if ($disks.Count -eq 0) {
        Write-Output 'RESTART_STATE_UNKNOWN'
        Write-Output 'No volume was returned, so storage health could not be confirmed.'
        return
    }
    if ($null -eq $started) {
        Write-Output 'RESTART_START_TIME_MISSING'
        Write-Output 'The saved time could not be read. Run Step 5 once more before the restarts.'
    } elseif ($boot -le $started) {
        Write-Output 'RESTART_NOT_DONE'
        Write-Output "$env:COMPUTERNAME has not restarted since Step 5."
    } elseif ($null -eq $node -or "$($node.State)" -ne 'Up') {
        Write-Output 'RESTART_DONE_NODE_NOT_UP'
        Write-Output "$env:COMPUTERNAME restarted but is $($node.State) in the cluster. Resume it with Resume-ClusterNode."
    } elseif ($mocNodes -notcontains $env:COMPUTERNAME) {
        Write-Output 'RESTART_DONE_NOT_IN_VM_CONFIG'
        Write-Output "$env:COMPUTERNAME restarted and is Up, but it is not in the Azure Local VM configuration. Add it back by running New-MocPhysicalNode on another machine that is Up."
    } elseif ($repairs.Count -gt 0) {
        Write-Output 'STORAGE_REPAIR_RUNNING'
        Write-Output "$env:COMPUTERNAME restarted and is Up, but a storage repair job is unfinished or a volume is not Healthy and OK. Wait before you restart the next machine."
    } else {
        Write-Output 'RESTART_CONFIRMED'
        Write-Output "$env:COMPUTERNAME restarted after Step 5 and is Up."
    }
}
```

| Result | What to do |
| --- | --- |
| `RESTART_CONFIRMED` | This machine is done and back in the Azure Local VM configuration, no storage repair job is unfinished, and every volume is `Healthy` and `OK`. Continue with the next machine. When every machine prints this, go to Step 7. |
| `STORAGE_REPAIR_RUNNING` | Do not restart the next machine yet. Run this check every 10 minutes, up to 12 times. If storage is still repairing after two hours, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESTART_NOT_DONE` | This machine still needs the operator action above. |
| `RESTART_DONE_NODE_NOT_UP` | Resume the machine, then run the check once more. If it prints this again, the machine did not rejoin the cluster; see [When to contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESTART_DONE_NOT_IN_VM_CONFIG` | The machine is back and `Up`, but no new VM can be placed on it yet. On another machine of the cluster that is `Up`, run `New-MocPhysicalNode -NodeName <machine name>` with this machine's name, then run this check once more on this machine. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESTART_STATE_UNKNOWN` | The check could not read the cluster, storage, or Azure Local VM configuration state, or no volume was returned, so it cannot confirm that it is safe to continue. Do not restart the next machine. If `New-MocPhysicalNode` has not yet added this machine back from another machine, do that first. Run the check again in a few minutes, up to three times. If it still prints this, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESTART_START_TIME_MISSING` | Run Step 5 on this machine, then the operator action above for this machine, then this check, once. |

### Step 7: Run the IgvmAgent deployment action plan again

Run this on any machine after Step 6 printed `RESTART_CONFIRMED` on every machine. It starts the action plan `DeployIgvmAgent` of the role `IgvmAgentDeployment` once for the whole cluster, from the machine that owns the cluster's core resources, and waits for it for up to 45 minutes. On the other machines it changes nothing and names the machine that runs it.

It looks up the `DeployIgvmAgent` plans that the orchestrator knows about for the whole cluster, so it gives the same answer on any machine and account:

- If a plan is running, it waits for that plan and never starts another.
- If a plan started after the failed update's last run, it reports that plan's result and starts nothing, so running this step again is safe.
- Otherwise no plan has run for this failure yet, and it starts one.

To start another plan after one has already run for this failure, change the line `$startNewPlan = $false` at the top of the block to `$startNewPlan = $true`. Make that change only when a result below tells you to, and set the line back to `$startNewPlan = $false` after that one run, so that running this step again finds that plan instead of starting another. If that run printed `IGVM_PLAN_NOT_STARTED` or `IGVM_PLAN_RUN_ON_OTHER_MACHINE`, it started no plan, so run it again with the line at `$true` (on the machine it names, change the line there too).

**Changes:** when it starts a plan: on every machine, installs the IgvmAgent into a new version folder, removes the previous folder, points `IgvmInstallationPath` at the new one, and restarts the `IGVmAgent` and `IGVmSystem` services, which stop briefly while it runs. When it only reports an earlier plan, nothing changes. It does not start or stop VMs, and it does not delete `C:\NugetStore` files.

**Plan for:** Trusted launch VMs cannot start while the IgvmAgent restarts, for a few minutes. Running VMs keep running.

```powershell
& {
    # Leave this at $false. Change it to $true only when a result in this article tells you to start another plan.
    $startNewPlan = $false
    if ($PSVersionTable.PSEdition -ne 'Desktop') { Write-Output 'WINDOWS_POWERSHELL_REQUIRED'; return }
    $pattern = 'Could not (update|install) IgvmAgent on physical node\s+Exception:\s*(Unable to create a new version folder|Cannot remove item [^"<]*?Access to the path [^"<]*? is denied)'
    $owner = $null
    try { $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)" } catch { }
    if (-not $owner) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output 'Could not read the owner of the cluster core resources.'; return }
    if ($owner -ne $env:COMPUTERNAME) { Write-Output 'IGVM_PLAN_RUN_ON_OTHER_MACHINE'; Write-Output "Run this step on $owner."; return }
    if (-not (Get-Command -Name Create-EceClusterServiceClient -ErrorAction SilentlyContinue)) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output 'The orchestrator commands are not available in this session.'; return }
    $finishedStates = 'Completed', 'Failed', 'Canceled', 'Cancelled'
    try {
        $client = Create-EceClusterServiceClient
        $toUtc = { param($t) if ($t.Kind -eq [DateTimeKind]::Local) { $t.ToUniversalTime() } else { [DateTime]::SpecifyKind($t, [DateTimeKind]::Utc) } }
        $failedAt = $null
        try {
            $failedUpdates = @(Get-SolutionUpdate -ErrorAction Stop 4>$null | Where-Object { "$($_.State)" -eq 'InstallationFailed' })
            if ($failedUpdates.Count -eq 1) {
                $failedRun = @($failedUpdates[0] | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Sort-Object -Property TimeStarted)[-1]
                if ($failedRun -and $failedRun.TimeStarted) { $failedAt = & $toUtc ([datetime]$failedRun.TimeStarted) }
            }
        } catch { }
        $plans = @(Get-ActionPlanInstances -eceClient $client -ErrorAction Stop | Where-Object { "$($_.RolePath)" -match 'IgvmAgentDeployment' -and ("$($_.ActionTypeName)" -eq 'DeployIgvmAgent' -or "$($_.ActionPlanName)" -match 'DeployIgvmAgent') })
        $latest = @($plans | Sort-Object -Property StartDateTime)[-1]
        $id = $null
        if ($latest) {
            $started = & $toUtc ([datetime]$latest.StartDateTime)
            $latestFinished = $finishedStates -contains "$($latest.Status)"
            if (-not $latestFinished) {
                $id = "$($latest.InstanceID)"
                if ($startNewPlan) { Write-Output "Action plan $id is still $($latest.Status), so no new plan was started. This run reports it instead." }
            } elseif (-not $startNewPlan) {
                if ($null -eq $failedAt) {
                    Write-Output 'IGVM_PLAN_NOT_STARTED'
                    Write-Output "Could not find exactly one failed update, so it is not known whether action plan $($latest.InstanceID) ($($latest.Status)) belongs to this fix. If you have not run this step before for this failure, change the line at the top of the block to `$startNewPlan = `$true and run it once more."
                    return
                }
                if ($started -gt $failedAt) {
                    $id = "$($latest.InstanceID)"
                    Write-Output "Reporting action plan $id, which started after the update failed. No new plan was started."
                }
            }
        }
        if (-not $id) {
            $nodes = @()
            try { $nodes = @(Get-ClusterNode -ErrorAction Stop) } catch { }
            if ($nodes.Count -eq 0) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output 'Could not read the machines of the cluster.'; return }
            $notUp = @($nodes | Where-Object { "$($_.State)" -ne 'Up' })
            if ($notUp.Count -gt 0) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output "These machines are not Up: $(($notUp | ForEach-Object Name) -join ', ')"; return }
            $installing = $null
            try { $installing = @(Get-SolutionUpdate -ErrorAction Stop 4>$null | Where-Object { 'Installing', 'Preparing', 'Downloading', 'HealthChecking' -contains "$($_.State)" }) } catch { }
            if ($null -eq $installing) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output 'Could not read the solution updates, so it is not known whether an update is running.'; return }
            if ($installing.Count -gt 0) { Write-Output 'IGVM_PLAN_NOT_STARTED'; Write-Output "An update is $($installing[0].State); wait until it stops."; return }
            $id = Invoke-ActionPlanInstance -RolePath 'IgvmAgentDeployment' -ActionType 'DeployIgvmAgent' -EceClient $client
        }
        $instance = $null
        $readErrors = 0
        foreach ($poll in 1..90) {
            try { $instance = Get-ActionPlanInstance -eceClient $client -actionPlanInstanceID $id; $readErrors = 0 }
            catch { $readErrors++ }
            if ($readErrors -ge 5) { break }
            if ($instance -and $finishedStates -contains "$($instance.Status)") { break }
            Start-Sleep -Seconds 30
        }
        $status = "$($instance.Status)"
        if ($readErrors -ge 5) { Write-Output 'IGVM_PLAN_STATE_UNKNOWN' }
        elseif ($status -eq 'Completed') { Write-Output 'IGVM_PLAN_SUCCEEDED' }
        elseif ($status -eq 'Failed' -and "$($instance.ProgressAsXml)" -match $pattern) { Write-Output 'IGVM_PLAN_FAILED_SAME_ERROR' }
        elseif ($finishedStates -contains $status) { Write-Output 'IGVM_PLAN_FAILED' }
        else { Write-Output 'IGVM_PLAN_STILL_RUNNING' }
        Write-Output "Action plan $id is $status."
        if ($status -eq 'Failed' -and "$($instance.ProgressAsXml)" -match '<Message>([^<]{0,600})') { Write-Output "Error: $($Matches[1])" }
    } catch {
        Write-Output 'IGVM_PLAN_NOT_STARTED'
        Write-Output "The action plan could not be started or read: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `IGVM_PLAN_SUCCEEDED` | Go to [Verify the fix](#verify-the-fix). |
| `IGVM_PLAN_RUN_ON_OTHER_MACHINE` | Nothing ran here. Run this step on the machine it names. |
| `IGVM_PLAN_STILL_RUNNING` | The plan is still running after 45 minutes. Make sure the line at the top reads `$startNewPlan = $false` (or paste the block again unchanged), then run this step again, once; it waits for the same plan. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_PLAN_FAILED_SAME_ERROR` | A file was still in use. The error does not name the machine, so run [Step 2](#step-2-check-the-version-folders-on-each-machine) on every machine; the affected machine prints `IGVM_VERSION_FOLDERS_EXHAUSTED`, `IGVM_BINARY_LOCKED`, or a `Mismatch:` line. Go back to Step 5 and Step 6 for that machine only, then change the line at the top of this block to `$startNewPlan = $true` and run it once more. If it prints this a second time, stop and [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_PLAN_FAILED` | The plan failed or was canceled, shown in the `Action plan` and `Error:` lines. [Contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_PLAN_STATE_UNKNOWN` | The plan's state could not be read five times in a row. Make sure the line at the top reads `$startNewPlan = $false` (or paste the block again unchanged), then run this step once more; it finds the same plan instead of starting another. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_PLAN_NOT_STARTED` | A precondition failed or the plan could not start; the next line shows why. After the restarts, Azure Local can run a "Check System Update readiness" run for about 30 minutes, and the action plan cannot start until it finishes. If the line says that an update or another action plan is running, wait 10 minutes and run this step again, up to six times. For any other reason, fix it and run this step again, once. |
| `WINDOWS_POWERSHELL_REQUIRED` | Run it in Windows PowerShell 5.1. |

## Verify the fix

Run this on every machine. It changes nothing. It confirms that both services run from the active folder and that no leftover version folder remains.

```powershell
& {
    $installPath = $null
    try { $installPath = [string](Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery' -ErrorAction Stop).IgvmInstallationPath } catch { }
    try { $services = @(Get-CimInstance -ClassName Win32_Service -Filter "Name = 'IGVmAgent' OR Name = 'IGVmSystem'" -ErrorAction Stop) }
    catch { Write-Output 'IGVM_VERIFY_FAILED'; Write-Output "Could not read the IgvmAgent services on ${env:COMPUTERNAME}: $($_.Exception.Message)"; return }
    if (-not $installPath -and $services.Count -eq 0) { Write-Output 'IGVM_NOT_PRESENT'; return }
    $problems = @()
    if (-not $installPath) { $problems += 'IgvmInstallationPath is not set.' }
    elseif (-not (Test-Path -LiteralPath (Join-Path $installPath 'AszIgvmAgent.exe'))) { $problems += "AszIgvmAgent.exe is missing from $installPath." }
    foreach ($name in 'IGVmAgent', 'IGVmSystem') {
        $service = @($services | Where-Object { $_.Name -eq $name })
        if ($service.Count -eq 0) { $problems += "Service $name is missing." }
        else {
            if ("$($service[0].State)" -ne 'Running') { $problems += "Service $name is $($service[0].State)." }
            if ($installPath -and "$($service[0].PathName)".IndexOf($installPath.TrimEnd('\') + '\', [StringComparison]::OrdinalIgnoreCase) -lt 0) { $problems += "Service $name runs $($service[0].PathName), outside $installPath." }
        }
    }
    $leftovers = @()
    if ($installPath) {
        $parent = Split-Path -Path $installPath.TrimEnd('\') -Parent
        try { $leftovers = @(Get-ChildItem -LiteralPath $parent -Directory -Force -ErrorAction Stop | Where-Object { $_.FullName.TrimEnd('\') -ne $installPath.TrimEnd('\') }) }
        catch { Write-Output 'IGVM_VERIFY_FAILED'; Write-Output "Could not list the version folders in ${parent}: $($_.Exception.Message)"; return }
    }
    $stoppedOnly = $problems.Count -gt 0 -and @($problems | Where-Object { $_ -notmatch '^Service \S+ is Stopped\.$' }).Count -eq 0
    if ($problems.Count -eq 0 -and $leftovers.Count -eq 0) { Write-Output 'IGVM_AGENT_HEALTHY' }
    elseif ($problems.Count -eq 0) { Write-Output 'IGVM_LEFTOVER_FOLDERS_REMAIN' }
    elseif ($stoppedOnly) { Write-Output 'IGVM_SERVICE_STOPPED' }
    else { Write-Output 'IGVM_AGENT_NOT_HEALTHY' }
    Write-Output "Machine: $env:COMPUTERNAME"
    Write-Output "Active folder: $installPath"
    $problems | ForEach-Object { "Problem: $_" }
    $leftovers | ForEach-Object { "Leftover folder: $($_.FullName)" }
}
```

| Result | What to do |
| --- | --- |
| `IGVM_AGENT_HEALTHY` | This machine is fixed. When every machine prints this after the latest run of Step 7, go to [Resume the update](#resume-the-update). Step 7 installs the agent again on every machine, so a result from before its latest run does not count. |
| `IGVM_LEFTOVER_FOLDERS_REMAIN` | The services are healthy, but old version folders remain (the `Leftover folder:` lines). Do not resume the update yet. Go to [Remove the leftover folders](#remove-the-leftover-folders). |
| `IGVM_SERVICE_STOPPED` | The only problem is a stopped service, named in the `Problem:` lines. Run the block in [Rollback](#rollback) on this machine, then this check once more. |
| `IGVM_AGENT_NOT_HEALTHY` | Read the `Problem:` lines and [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_VERIFY_FAILED` | The IgvmAgent services or the version folders could not be read; the next line shows why, so the check is not complete. Run it once more. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_NOT_PRESENT` | The IgvmAgent is not installed on this machine. [Contact Microsoft support](#when-to-contact-microsoft-support) if Step 2 found it earlier. |

### Remove the leftover folders

Follow this only on a machine where the check above printed `IGVM_LEFTOVER_FOLDERS_REMAIN`. Do not resume the update yet.

Run [Step 7](#step-7-run-the-igvmagent-deployment-action-plan-again) once more with the line at the top of its block changed to `$startNewPlan = $true`; a second plan removes old folders that the first one left. Then set the line back to `$startNewPlan = $false`. If that run printed `IGVM_PLAN_NOT_STARTED` or `IGVM_PLAN_RUN_ON_OTHER_MACHINE`, it started no plan, so run it again with the line at `$true` (on the machine it names, change the line there too). Continue when Step 7 prints `IGVM_PLAN_SUCCEEDED`; for any other result, follow its table.

Then run this check on the machine that printed `IGVM_LEFTOVER_FOLDERS_REMAIN`. It changes nothing. It lists the version folders other than the active one.

```powershell
& {
    $installPath = $null
    try { $installPath = [string](Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery' -ErrorAction Stop).IgvmInstallationPath } catch { }
    if (-not $installPath) {
        Write-Output 'IGVM_VERIFY_FAILED'
        Write-Output "IgvmInstallationPath is not set on $env:COMPUTERNAME."
        return
    }
    $parent = Split-Path -Path $installPath.TrimEnd('\') -Parent
    $leftovers = @()
    try { $leftovers = @(Get-ChildItem -LiteralPath $parent -Directory -Force -ErrorAction Stop | Where-Object { $_.FullName.TrimEnd('\') -ne $installPath.TrimEnd('\') }) }
    catch {
        Write-Output 'IGVM_VERIFY_FAILED'
        Write-Output "Could not list the version folders in ${parent}: $($_.Exception.Message)"
        return
    }
    if ($leftovers.Count -eq 0) { Write-Output 'IGVM_LEFTOVER_FOLDERS_REMOVED' }
    else { Write-Output 'IGVM_LEFTOVER_FOLDER_STILL_PRESENT' }
    Write-Output "Machine: $env:COMPUTERNAME"
    Write-Output "Active folder: $installPath"
    $leftovers | ForEach-Object { "Leftover folder: $($_.FullName)" }
}
```

| Result | What to do |
| --- | --- |
| `IGVM_LEFTOVER_FOLDERS_REMOVED` | The second plan removed the leftover folders. Because Step 7 installed the agent again on every machine, run the check in [Verify the fix](#verify-the-fix) on every machine again and follow its result. |
| `IGVM_LEFTOVER_FOLDER_STILL_PRESENT` | A leftover folder is still listed (the `Leftover folder:` lines). Run [Step 2](#step-2-check-the-version-folders-on-each-machine) on this machine and keep its output; its `In use:` lines show what still holds the folder. Then run Step 5 and Step 6 for this machine only, run Step 7 once more with `$startNewPlan = $true`, and set the line back to `$startNewPlan = $false`. If that run printed `IGVM_PLAN_NOT_STARTED` or `IGVM_PLAN_RUN_ON_OTHER_MACHINE`, it started no plan, so run it again with the line at `$true` (on the machine it names, change the line there too). Run this check once more only after Step 7 prints `IGVM_PLAN_SUCCEEDED`; for any other result, follow its table. If it prints `IGVM_LEFTOVER_FOLDER_STILL_PRESENT` again after that restart, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `IGVM_VERIFY_FAILED` | The version folders could not be listed, so the check is not complete. Run it once more. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |

## Resume the update

### Step 8: Resume the failed update

Run this on any machine after [Verify the fix](#verify-the-fix) printed `IGVM_AGENT_HEALTHY` on every machine. It resumes the update only from the machine that owns the cluster's core resources, only when exactly one update is `InstallationFailed` with the error from this article, and only when no update is running. In every other case it changes nothing.

**Changes:** resumes the failed solution update from the step that failed, and saves its version and the time it was resumed to `IgvmAgentUpdateFix\ResumedUpdateVersion.txt` and `ResumeStartedUtc.txt` under `$env:LOCALAPPDATA` for Step 9. Nothing else changes.

After it resumes the update, it reads the update and its runs again every 30 seconds for up to 5 minutes. It prints `SOLUTION_UPDATE_RESUMED` only when the update is no longer `InstallationFailed`. If the update is still `InstallationFailed` but a run started after the resume, the resumed run has already failed, and it prints `SOLUTION_UPDATE_FAILED_AFTER_RESUME` instead of reporting that nothing started.

**Plan for:** the rest of the update installation, including any machine restarts that the update performs, as when you first started it.

```powershell
& {
    if ($PSVersionTable.PSEdition -ne 'Desktop') { Write-Output 'WINDOWS_POWERSHELL_REQUIRED'; return }
    $pattern = 'Could not (update|install) IgvmAgent on physical node\s+Exception:\s*(Unable to create a new version folder|Cannot remove item [^"<]*?Access to the path [^"<]*? is denied)'
    $owner = $null
    try { $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)" } catch { }
    if (-not $owner) { Write-Output 'SOLUTION_UPDATE_NOT_RESUMED'; Write-Output 'Could not read the owner of the cluster core resources, so the update was not resumed.'; return }
    if ($owner -ne $env:COMPUTERNAME) { Write-Output 'RESUME_RUN_ON_OTHER_MACHINE'; Write-Output "Run this step on $owner."; return }
    $folder = Join-Path $env:LOCALAPPDATA 'IgvmAgentUpdateFix'
    $versionFile = Join-Path $folder 'ResumedUpdateVersion.txt'
    $timeFile = Join-Path $folder 'ResumeStartedUtc.txt'
    $toUtc = { param($t) if ($t.Kind -eq [DateTimeKind]::Local) { $t.ToUniversalTime() } else { [DateTime]::SpecifyKind($t, [DateTimeKind]::Utc) } }
    $updates = $null
    $readError = $null
    foreach ($attempt in 1..3) {
        try { $updates = @(Get-SolutionUpdate -ErrorAction Stop 4>$null); break }
        catch { $readError = $_.Exception.Message }
        if ($readError -notlike '*already in progress*') { break }
        if ($attempt -lt 3) { Start-Sleep -Seconds (Get-Random -Minimum 5 -Maximum 21) }
    }
    if ($null -eq $updates) { Write-Output 'UPDATE_CHECK_BUSY'; Write-Output "Could not read solution updates: $readError"; return }
    $active = @($updates | Where-Object { 'Installing', 'Preparing', 'HealthChecking', 'Downloading', 'ScanInProgress' -contains "$($_.State)" })
    if ($active.Count -gt 0) {
        $since = $null
        try {
            $newest = @($active[0] | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Sort-Object -Property TimeStarted)[-1]
            if ($newest -and $newest.TimeStarted) { $since = & $toUtc ([datetime]$newest.TimeStarted) }
        } catch { }
        if ($null -eq $since) { Write-Output 'UPDATE_CHECK_BUSY'; Write-Output "$($active[0].DisplayName) is $($active[0].State), but the start time of its run could not be read."; return }
        try {
            $null = New-Item -ItemType Directory -Path $folder -Force -ErrorAction Stop
            Set-Content -LiteralPath $versionFile -Value "$($active[0].Version)" -Encoding ASCII -ErrorAction Stop
            Set-Content -LiteralPath $timeFile -Value $since.ToString('o', [Globalization.CultureInfo]::InvariantCulture) -Encoding ASCII -ErrorAction Stop
        }
        catch { Write-Output 'RESUME_RECORD_NOT_SAVED'; Write-Output "$($active[0].DisplayName) is $($active[0].State), but $versionFile could not be written: $($_.Exception.Message)"; return }
        Write-Output 'ALREADY_IN_PROGRESS'
        Write-Output "$($active[0].DisplayName) $($active[0].Version) is $($active[0].State)."
        return
    }
    $failed = @($updates | Where-Object { "$($_.State)" -eq 'InstallationFailed' })
    if ($failed.Count -eq 0) { Write-Output 'NO_UPDATE_TO_RESUME'; Write-Output 'No update is InstallationFailed.'; return }
    if ($failed.Count -gt 1) { Write-Output 'SOLUTION_UPDATE_NOT_RESUMED'; Write-Output 'More than one update is InstallationFailed, so none was resumed.'; return }
    $related = $false
    $runRead = $false
    $runError = 'No run with progress was found.'
    try {
        $lastRun = @($failed[0] | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Sort-Object -Property TimeStarted)[-1]
        if ($lastRun -and $lastRun.PSObject.Properties['Progress'] -and $null -ne $lastRun.Progress) {
            $related = ($lastRun.Progress | ConvertTo-Json -Depth 30 -Compress) -match $pattern
            $runRead = $true
        }
    } catch { $runError = $_.Exception.Message }
    if (-not $runRead) { Write-Output 'UPDATE_CHECK_BUSY'; Write-Output "The last run of $($failed[0].DisplayName) could not be read, so it was not resumed: $runError"; return }
    if (-not $related) { Write-Output 'UPDATE_FAILED_FOR_OTHER_REASON'; Write-Output "$($failed[0].DisplayName) did not fail with the error in this article, so it was not resumed."; return }
    try {
        $null = New-Item -ItemType Directory -Path $folder -Force -ErrorAction Stop
        Set-Content -LiteralPath $versionFile -Value "$($failed[0].Version)" -Encoding ASCII -ErrorAction Stop
        $resumeAt = [DateTime]::UtcNow
        Set-Content -LiteralPath $timeFile -Value $resumeAt.ToString('o', [Globalization.CultureInfo]::InvariantCulture) -Encoding ASCII -ErrorAction Stop
    } catch { Write-Output 'RESUME_RECORD_NOT_SAVED'; Write-Output "The files for Step 9 could not be written, so the update was not resumed: $($_.Exception.Message)"; return }
    $run = $null
    try { $run = $failed[0] | Start-SolutionUpdate -ErrorAction Stop 4>$null }
    catch { Write-Output 'SOLUTION_UPDATE_NOT_RESUMED'; Write-Output "Start-SolutionUpdate did not resume the update: $($_.Exception.Message)"; return }
    $state = 'InstallationFailed'
    $newRun = $false
    $runsRead = $false
    foreach ($poll in 1..10) {
        Start-Sleep -Seconds 30
        $runsRead = $false
        try {
            $current = @(Get-SolutionUpdate -ErrorAction Stop 4>$null | Where-Object { "$($_.Version)" -eq "$($failed[0].Version)" })
            if ($current.Count -eq 0) { throw 'The update is no longer listed.' }
            $state = "$($current[0].State)"
            $newRun = @($current[0] | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Where-Object { $_.TimeStarted -and (& $toUtc ([datetime]$_.TimeStarted)) -ge $resumeAt }).Count -gt 0
            $runsRead = $true
        } catch { }
        if ($state -and $state -ne 'InstallationFailed') { break }
    }
    if ($state -and $state -ne 'InstallationFailed') {
        Write-Output 'SOLUTION_UPDATE_RESUMED'
        Write-Output "Resumed $($failed[0].DisplayName) $($failed[0].Version); it is now $state. Update run: $run"
    } elseif ($newRun) {
        Write-Output 'SOLUTION_UPDATE_FAILED_AFTER_RESUME'
        Write-Output "$($failed[0].DisplayName) started a new run after it was resumed, and it is InstallationFailed again."
    } elseif (-not $runsRead) {
        Write-Output 'RESUME_STATE_UNKNOWN'
        Write-Output "Start-SolutionUpdate returned, but the runs of $($failed[0].DisplayName) could not be read, so it is not known whether a new run started."
    } else {
        Write-Output 'SOLUTION_UPDATE_NOT_RESUMED'
        Write-Output "Start-SolutionUpdate returned, but $($failed[0].DisplayName) is still InstallationFailed after 5 minutes. Another action plan, such as a readiness run, may be running."
    }
}
```

| Result | What to do |
| --- | --- |
| `SOLUTION_UPDATE_RESUMED` | Go to Step 9. |
| `RESUME_RUN_ON_OTHER_MACHINE` | Nothing ran here. Run this step on the machine it names. |
| `ALREADY_IN_PROGRESS` | An update is already running. Go to Step 9. |
| `UPDATE_CHECK_BUSY` | The update service did not answer, the start time of the running update's run could not be read, or the last run of the failed update could not be read; the next line shows which. Nothing was resumed. Wait five minutes and run this step again, once. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `UPDATE_FAILED_FOR_OTHER_REASON` | The failed update does not show this error any more. Read its error under **Updates** and see [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2). |
| `RESUME_RECORD_NOT_SAVED` | The files for Step 9 could not be written, so nothing was resumed and Step 9 cannot run. Fix the reason on the next line and run this step again, once. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `NO_UPDATE_TO_RESUME` | No update is `InstallationFailed`. Check the update state under **Updates**. |
| `SOLUTION_UPDATE_FAILED_AFTER_RESUME` | The update ran again and failed again. Do not run this step again. Go to Step 9, which reports whether the IgvmAgent step failed again. |
| `RESUME_STATE_UNKNOWN` | The update was resumed, but its runs could not be read, so it is not known whether it ran again. Do not run this step again. Go to Step 9, which reads the runs that started after the resume. |
| `SOLUTION_UPDATE_NOT_RESUMED` | The update did not start again, and no run started after the resume; the next line shows why. Another action plan, such as the readiness run that can follow the restarts, can hold it back. Wait 10 minutes and run this step again, up to six times. If it still prints this, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `WINDOWS_POWERSHELL_REQUIRED` | Run it in Windows PowerShell 5.1. |

### Step 9: Confirm the update passed the IgvmAgent step

Run this on the machine where Step 8 ran, under the same account, after Step 8 printed `SOLUTION_UPDATE_RESUMED`, `ALREADY_IN_PROGRESS`, `SOLUTION_UPDATE_FAILED_AFTER_RESUME`, or `RESUME_STATE_UNKNOWN`. It changes nothing. It reads the update version and resume time that Step 8 saved, watches only the runs of that update that started at or after that time, for up to 60 minutes, and reports whether its IgvmAgent steps passed. A resumed run first shows a copy of the failed run, so it counts an IgvmAgent step as failed only when that step ended after the resume time.

```powershell
& {
    $folder = Join-Path $env:LOCALAPPDATA 'IgvmAgentUpdateFix'
    $versionFile = Join-Path $folder 'ResumedUpdateVersion.txt'
    $timeFile = Join-Path $folder 'ResumeStartedUtc.txt'
    $target = $null
    $since = $null
    if (Test-Path -LiteralPath $versionFile) { $target = "$(Get-Content -LiteralPath $versionFile -TotalCount 1)".Trim() }
    if (Test-Path -LiteralPath $timeFile) {
        try { $since = [DateTime]::Parse("$(Get-Content -LiteralPath $timeFile -TotalCount 1)".Trim(), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind) } catch { }
    }
    if (-not $target -or $null -eq $since) {
        Write-Output 'RESUMED_UPDATE_UNKNOWN'
        Write-Output 'Step 8 has not saved the resumed update and its time on this machine for this account. Run this step on the machine where Step 8 ran.'
        return
    }
    $toUtc = { param($t) if ($t.Kind -eq [DateTimeKind]::Local) { $t.ToUniversalTime() } else { [DateTime]::SpecifyKind($t, [DateTimeKind]::Utc) } }
    $result = 'IGVM_UPDATE_STEP_NOT_REACHED'
    $detail = 'The update has not reached the IgvmAgent steps yet.'
    $readError = $null
    foreach ($poll in 1..60) {
        $runs = @()
        $states = @()
        $readError = $null
        try {
            $current = @(Get-SolutionUpdate -ErrorAction Stop 4>$null | Where-Object { "$($_.Version)" -eq $target })
            foreach ($update in $current) {
                $states += "$($update.State)"
                $runs += @($update | Get-SolutionUpdateRun -ErrorAction Stop 4>$null | Where-Object { $_.TimeStarted -and (& $toUtc ([datetime]$_.TimeStarted)) -ge $since } | Sort-Object -Property TimeStarted)[-1]
            }
        } catch { $readError = $_.Exception.Message }
        if ($readError) { $detail = "Could not read the update or its runs: $readError"; Start-Sleep -Seconds 60; continue }
        $runs = @($runs | Where-Object { $_ -and $_.PSObject.Properties['Progress'] })
        $igvmSteps = @()
        foreach ($run in $runs) {
            $pending = New-Object System.Collections.Stack
            $pending.Push($run.Progress)
            while ($pending.Count -gt 0) {
                $step = $pending.Pop()
                if ($null -eq $step) { continue }
                $props = $step.PSObject.Properties
                if ($props['Name'] -and "$($step.Name)" -match 'IgvmAgent' -and $props['Status']) { $igvmSteps += $step }
                if ($props['Steps']) { foreach ($child in @($step.Steps)) { if ($null -ne $child) { $pending.Push($child) } } }
            }
        }
        $failedSteps = @($igvmSteps | Where-Object { ('Error', 'Failed' -contains "$($_.Status)") -and $_.PSObject.Properties['EndTimeUtc'] -and $_.EndTimeUtc -and ((& $toUtc ([datetime]$_.EndTimeUtc)) -gt $since) })
        if ($failedSteps.Count -gt 0) { $result = 'IGVM_UPDATE_STEP_FAILED_AGAIN'; $detail = 'An IgvmAgent step failed again after the update was resumed.'; break }
        if ($igvmSteps.Count -gt 0 -and @($igvmSteps | Where-Object { "$($_.Status)" -ne 'Success' }).Count -eq 0) { $result = 'IGVM_UPDATE_STEP_PASSED'; $detail = "$($igvmSteps.Count) IgvmAgent steps passed."; break }
        if ($runs.Count -gt 0 -and $states -contains 'InstallationFailed') { $result = 'SOLUTION_UPDATE_FAILED_AGAIN'; $detail = 'The update is InstallationFailed again.'; break }
        if ($runs.Count -eq 0) { $detail = "No run of the update has started since Step 8 resumed it. The update is $($states -join ', ')." }
        Start-Sleep -Seconds 60
    }
    if ($result -eq 'IGVM_UPDATE_STEP_NOT_REACHED' -and $readError) { $result = 'RESUME_STATE_UNKNOWN' }
    Write-Output $result
    Write-Output $detail
}
```

| Result | What to do |
| --- | --- |
| `IGVM_UPDATE_STEP_PASSED` | The problem is fixed. Follow the rest of the update under **Updates**. |
| `IGVM_UPDATE_STEP_NOT_REACHED` | The update did not reach the IgvmAgent steps within 60 minutes. Run this step again, up to two more times. If the update is still running but never reaches them, follow it under **Updates**. If the second line still says that no run has started since Step 8 resumed it, do not run Step 8 again; [contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESUME_STATE_UNKNOWN` | The last read of the update or its runs failed, so it is not known whether the update reached the IgvmAgent steps. The next line shows the error. Do not run Step 8 again. Wait five minutes and run this step again, once. If it prints this again, [contact Microsoft support](#when-to-contact-microsoft-support). |
| `RESUMED_UPDATE_UNKNOWN` | Nothing was checked. Run this step on the machine where Step 8 ran, under the same account. |
| `SOLUTION_UPDATE_FAILED_AGAIN` | The update failed again, and this check did not see which step failed. Run [Step 1](#step-1-check-the-failed-update-for-this-error) and follow its result. |
| `IGVM_UPDATE_STEP_FAILED_AGAIN` | Run [Step 1](#step-1-check-the-failed-update-for-this-error). If it prints `IGVM_UPDATE_FAILED_MATCH` again after you followed Steps 5 to 8 twice, stop and [contact Microsoft support](#when-to-contact-microsoft-support). |

## Rollback

The restarts and the action plan do not need to be undone. If the action plan failed partway, the `IGVmAgent` or `IGVmSystem` service can be left stopped, and Trusted launch VMs then cannot start on that machine. Run this on that machine to start a stopped service whose program file is present. Run it only when [Verify the fix](#verify-the-fix) prints `IGVM_SERVICE_STOPPED`.

**Changes:** starts the `IGVmAgent` and `IGVmSystem` services if they are stopped and their program file exists. It starts nothing else and installs nothing.

```powershell
& {
    $results = @()
    foreach ($name in 'IGVmAgent', 'IGVmSystem') {
        $service = @(Get-CimInstance -ClassName Win32_Service -Filter "Name = '$name'" -ErrorAction SilentlyContinue)
        if ($service.Count -eq 0) { $results += "SERVICE_MISSING: $name"; continue }
        if ("$($service[0].State)" -eq 'Running') { $results += "SERVICE_RUNNING: $name"; continue }
        $exe = $null
        if ("$($service[0].PathName)" -match '^"?([^"]+\.exe)') { $exe = $Matches[1] }
        if (-not $exe -or -not (Test-Path -LiteralPath $exe)) { $results += "SERVICE_FILE_MISSING: $name"; continue }
        try { Start-Service -Name $name -ErrorAction Stop; $results += "SERVICE_RUNNING: $name" }
        catch { $results += "SERVICE_START_FAILED: $name $($_.Exception.Message)" }
    }
    if (@($results | Where-Object { $_ -notlike 'SERVICE_RUNNING*' }).Count -eq 0) { Write-Output 'SERVICES_RUNNING' } else { Write-Output 'SERVICES_NOT_RUNNING' }
    $results
}
```

If it prints `SERVICES_NOT_RUNNING`, [contact Microsoft support](#when-to-contact-microsoft-support). Do not copy program files into the folder or recreate the services by hand.

If you paused a machine in Step 6 and stopped before its restart was confirmed, run this on that machine to resume it in the cluster.

**Changes:** resumes this machine in the cluster if it is paused, so VMs can move back to it. It changes nothing on a machine that is not paused.

```powershell
& {
    $node = Get-ClusterNode -Name $env:COMPUTERNAME -ErrorAction SilentlyContinue
    if ($null -eq $node) { Write-Output 'NODE_STATE_UNKNOWN'; Write-Output 'Could not read this machine in the cluster.'; return }
    if ("$($node.State)" -ne 'Paused') { Write-Output 'NODE_NOT_PAUSED'; Write-Output "$env:COMPUTERNAME is $($node.State)."; return }
    try {
        $null = Resume-ClusterNode -Name $env:COMPUTERNAME -Failback Immediate -ErrorAction Stop
        Write-Output 'NODE_RESUMED'
        Write-Output "$env:COMPUTERNAME is resumed in the cluster."
    } catch {
        Write-Output 'NODE_NOT_RESUMED'
        Write-Output "Resume-ClusterNode failed: $($_.Exception.Message)"
    }
}
```

If it prints `NODE_NOT_RESUMED` or `NODE_STATE_UNKNOWN`, [contact Microsoft support](#when-to-contact-microsoft-support).

If you removed a machine from the Azure Local VM configuration in Step 6 and stopped before its restart was confirmed, run this on another machine of the cluster that is `Up`, with that machine's name in the `$machine` line, after the block above printed `NODE_RESUMED` or `NODE_NOT_PAUSED` on that machine, so that VMs can be placed on it again. `New-MocPhysicalNode` does not work when it runs on the machine it adds.

**Changes:** adds the named machine back to the Azure Local VM configuration with `New-MocPhysicalNode` if it is missing there. It changes nothing when the machine is already listed.

```powershell
& {
    $machine = '<machine name>'
    if ($machine -eq '<machine name>' -or $machine -eq $env:COMPUTERNAME) {
        Write-Output 'MOC_CHECK_WRONG_MACHINE'
        Write-Output 'Set $machine to the name of the drained machine and run this on another machine of the cluster that is Up.'
        return
    }
    $readNodes = { @((Get-MocNode -location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).name) }
    try { $mocNodes = & $readNodes }
    catch { Write-Output 'MOC_NODE_STATE_UNKNOWN'; Write-Output "Could not read the Azure Local VM configuration: $($_.Exception.Message)"; return }
    if ($mocNodes -contains $machine) { Write-Output 'MOC_NODE_LISTED'; Write-Output "$machine is in the Azure Local VM configuration."; return }
    try {
        $null = New-MocPhysicalNode -NodeName $machine
        $mocNodes = & $readNodes
    } catch { Write-Output 'MOC_NODE_NOT_ADDED'; Write-Output "New-MocPhysicalNode failed: $($_.Exception.Message)"; return }
    if ($mocNodes -contains $machine) { Write-Output 'MOC_NODE_ADDED'; Write-Output "$machine is back in the Azure Local VM configuration." }
    else { Write-Output 'MOC_NODE_NOT_ADDED'; Write-Output "New-MocPhysicalNode returned, but $machine is still not listed." }
}
```

If it prints `MOC_CHECK_WRONG_MACHINE`, set `$machine` to the name of the machine to add back and run the block on another machine that is `Up`. If it prints `MOC_NODE_NOT_ADDED`, make sure the named machine is `Up` in `Get-ClusterNode` and run the block once more. If it prints `MOC_NODE_NOT_ADDED` or `MOC_NODE_STATE_UNKNOWN` again, [contact Microsoft support](#when-to-contact-microsoft-support). You can delete the folder `IgvmAgentUpdateFix` under `$env:LOCALAPPDATA` when you are done.

## When to contact Microsoft support

Open a support request if any of these is true:

- Step 7 prints `IGVM_PLAN_FAILED_SAME_ERROR` a second time, after the machine that Step 2 found restarted again.
- Step 7 prints `IGVM_PLAN_FAILED`, or `IGVM_PLAN_STILL_RUNNING` twice.
- Step 9 prints `IGVM_UPDATE_STEP_FAILED_AGAIN` after you followed Steps 5 to 8 twice.
- [Remove the leftover folders](#remove-the-leftover-folders) prints `IGVM_LEFTOVER_FOLDER_STILL_PRESENT` again after that machine restarted again and Step 7 ran again.
- Step 3 prints `VERSION_AFTER_FIX` and Step 1 prints `IGVM_UPDATE_FAILED_MATCH` with the error form "a file is still in use".
- The error says `Cannot find path '...\IgvmAgent\...' because it does not exist`, `IgvmSystem failed to remove`, or `GetCloudDefinition failed`. These happen after folders, services, or package files were removed by hand and need guided recovery.

Include this information:

- The output of Steps 1, 2 (from every machine), 3, and 7.
- The exact error text and the time it occurred, from the failed update step under **Updates** in the Azure portal.
- The newest `C:\CloudDeployment\Logs\summary.<date>.log.xml` that contains `UpdateIgvmAgent`, from the machine that ran the update.
- The current and target solution versions.

Collect logs as described in [Collect diagnostic logs for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/collect-logs).

## Prevention

- Before you update from release 2411, 2503, 2504, or 2505, check whether release 2506 or later is offered under **Updates**, and update to it directly when your update path allows it. This avoids the access-denied error; the folder-limit error can still occur, so also run the check in the next item.
- Before you start such an update, run [Step 2](#step-2-check-the-version-folders-on-each-machine) on every machine. If it prints `IGVM_BINARY_LOCKED` or `IGVM_VERSION_FOLDERS_EXHAUSTED`, restart that machine first, as in Steps 5 and 6.

## Related documentation

- [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2)
- [Azure Local release information](https://learn.microsoft.com/azure/azure-local/release-information-23h2)
- [Suspend and resume Azure Local machines for planned maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance)
- [Collect diagnostic logs for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/collect-logs)
- [Trusted launch for Azure Local VMs](https://learn.microsoft.com/azure/azure-local/manage/trusted-launch-vm-overview)
