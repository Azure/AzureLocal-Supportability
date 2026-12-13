# TSG | 2509 | Update Service terminated repeatedly by ALM due to high memory usage

Update service can be frequently terminated due to exceeding the maximum configured memory limit. If the service is terminated in this way during preparation, preparation may be unable to complete successfully.

**Impact and owner:** while this happens, update preparation can't finish. Running VMs, storage, and the cluster keep running; only the update service is stopped and restarted. The cluster administrator fixes it with an account that can run PowerShell on every machine. No network or hardware change is needed.

# Symptoms
One symptom observed is that update service is continuously terminated in the middle of every update preparation attempt, while update service is waiting for the health check action plan to complete.

# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm you are seeing the following behavior(s)

## PowerShell script

Update service process termination can be detected in the Windows Event logs by examining events in Event Viewer or through PowerShell on the cluster node that is the owner of the `Azure Stack HCI Update Service Cluster Group`. 

Find the current update service owner node:
```powershell
Get-ClusterGroup "Azure Stack HCI Update Service Cluster Group"
```

Sample output:
```
Name                                         OwnerNode State
----                                         --------- -----
Azure Stack HCI Update Service Cluster Group Node01    Online
```

The service that enforces the update service memory limit writes these events to the Application log, with event ID 1 and level Error. On older releases it is the Agent Lifecycle Agent (ALM), and its events use the provider name `AzureStack Agent Lifecycle Agent`. On newer releases, including 2701, the Resource Governor Agent (`AzureStack Resource Governor Agent`) writes them, and its events use the provider name `ResourceGovernorAgent`. The message text is the same for both.

Run the following block to find events indicating that the update service was terminated due to exceeding the memory limit. It checks both provider names, so it works on every release. On a machine where [step 2 of Verify the fix](#step-2-prepare-the-update-again-with-preparation-only-and-note-the-start-time) recorded the start time of a new preparation, it reads only events written since that time, so terminations from before the mitigation aren't reported and the result shows whether the fix worked. On any other machine it reads only events written in the last `$hoursBack` hours (24 by default), so terminations from a problem that ended earlier aren't reported; set `$hoursBack` on the first line so that the window covers your most recent update preparation attempt. The result line says which start time it used. This block changes nothing.

```powershell
$hoursBack = 24
$start = [DateTime]::UtcNow.AddHours(-$hoursBack)
$startSource = "the last $hoursBack hours"
$recordNote = $null
$recordFile = Join-Path $env:ProgramData 'AzureLocal-UpdateServiceMemory\prep-start-utc.txt'
if (Test-Path -Path $recordFile) {
    $recorded = $null
    try {
        $recorded = [datetime]::Parse((Get-Content -Path $recordFile -Raw -ErrorAction Stop).Trim(), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind)
    }
    catch {
        $recorded = $null
    }
    if ($recorded -and $recorded.Kind -eq [DateTimeKind]::Utc) {
        $start = $recorded
        $startSource = 'the preparation start recorded by step 2 of Verify the fix'
    }
    else {
        $recordNote = "The recorded preparation start time in $recordFile couldn't be read, so the block used the last $hoursBack hours instead."
    }
}
$startUtc = $start.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', [Globalization.CultureInfo]::InvariantCulture)
$events = $null
$readError = $null
try {
    $events = @(Get-WinEvent -LogName Application -FilterXPath "*[System[Provider[@Name='AzureStack Agent Lifecycle Agent' or @Name='ResourceGovernorAgent'] and TimeCreated[@SystemTime>='$startUtc']]]" -ErrorAction Stop |
        Where-Object { $_.Message -match "Azure Stack HCI Update Service: Memory Error Limit Reached" })
}
catch {
    if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() } else { $readError = $_.Exception.Message }
}
if ($readError) {
    "EVENT_LOG_NOT_READ on $($env:COMPUTERNAME): the Application log couldn't be read, so this result says nothing about terminations. Error: $readError"
} elseif ($events.Count -gt 0) {
    "UPDATE_SERVICE_TERMINATED: $($events.Count) update service termination event(s) on $($env:COMPUTERNAME) since $startUtc (UTC), $startSource."
    $events | Select-Object @{n='TimeCreatedUtc';e={$_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)}}, ProviderName, Id, Message | Format-List
} else {
    $oldest = $null
    try { $oldest = Get-WinEvent -LogName Application -Oldest -MaxEvents 1 -ErrorAction Stop } catch { $oldest = $null }
    if ($oldest -and $oldest.TimeCreated.ToUniversalTime() -le $start) {
        "NO_TERMINATION_IN_WINDOW: no update service termination events on $($env:COMPUTERNAME) since $startUtc (UTC), $startSource."
    } else {
        "LOG_DOES_NOT_COVER_WINDOW on $($env:COMPUTERNAME): the Application log holds no events from before $startUtc (UTC). It was cleared or has rolled over, so terminations in the window may have been lost."
    }
}
if ($recordNote) { $recordNote }
```

The block prints one result line first:

- `UPDATE_SERVICE_TERMINATED`: the update service was terminated for exceeding its memory limit on this machine during the window. The events follow, newest first, with their times in UTC. This is the issue documented in this article.
- `NO_TERMINATION_IN_WINDOW`: no such termination on this machine during the window. If the line says it used the preparation start recorded by step 2 of Verify the fix, the window covers that preparation. Otherwise, if your most recent preparation attempt started before the time the line prints, the window doesn't cover it: raise `$hoursBack` to cover it and run the block once more. If that attempt started inside the window and has finished, the update service wasn't terminated for exceeding its memory limit on this machine during it. If it's still running, run the block once more after it finishes.
- `LOG_DOES_NOT_COVER_WINDOW`: the Application log on this machine doesn't go back to the start of the window, so the block can't tell whether the update service was terminated. If the window starts at the preparation start recorded by step 2 of Verify the fix, the log no longer holds that preparation: run step 2 and step 3 of [Verify the fix](#verify-the-fix) again, once, and run step 3 as soon as preparation ends; if this block then prints `LOG_DOES_NOT_COVER_WINDOW` again, contact Microsoft Support. Otherwise, set `$hoursBack` to a smaller window that still covers your most recent preparation attempt and run the block once more. If it prints `LOG_DOES_NOT_COVER_WINDOW` again, the log no longer holds that attempt: use [Verify the fix](#verify-the-fix) during the next preparation instead.
- `EVENT_LOG_NOT_READ`: the Application log couldn't be read, so the block found nothing either way. Fix the cause in the error (for example, run PowerShell as an administrator) and run the block once more. If it prints `EVENT_LOG_NOT_READ` again, contact Microsoft Support.

Sample output from an older release (on newer releases, `ProviderName` is `ResourceGovernorAgent`):
```
UPDATE_SERVICE_TERMINATED: 1 update service termination event(s) on Node01 since 2025-10-09T19:00:00.000Z (UTC), the last 24 hours.

TimeCreatedUtc : 2025-10-10 18:46:46
ProviderName   : AzureStack Agent Lifecycle Agent
Id             : 1
Message        : Azure Stack HCI Update Service: Memory Error Limit Reached, terminating process. Current private memory usage = 4294967384 bytes, memory limit = 4294967296 bytes.
```

The same events can be viewed in Event Viewer, in the Windows Logs > Application log.

Each event is written on the machine where the update service was running when it was terminated. If the update service cluster group has moved between machines, run the command on each machine.


# Cause

There is a bug found in 2509 which is a memory leak in a serializer used by the update service cache. This leak can be exacerbated by a large number of health check result objects. These objects are retained even for installed updates and are reported in the corresponding update object returned by `Get-SolutionUpdate`.

# Mitigation Details

## Remove health check result files for installed updates
Health check result files are stored in the `C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck` directory on the infrastructure volume. Within that directory, there will be a subdirectory named `System` and additional subdirectories containing the names of installed updates like (for example) `Solution11.2508.1001.51` or `SBE4.1.2508.1`. Directories that correspond to updates that are already installed can be cleaned up.

The following command can be used to clean up all the directories. Save this script on one of the cluster nodes and run it, or paste the whole block into a PowerShell session at once: it runs as one unit and stops at the first error.

The script uses the default infrastructure volume path. Before you run it, check that `Test-Path "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck"` returns `True`. If it returns `False`, don't edit the path; contact Microsoft Support.

```powershell
& {
    $ErrorActionPreference = "Stop"

    Write-Host "Checking for installed updates."
    $installedUpdates = Get-SolutionUpdate | where State -eq Installed
    $resourceIds = @( $installedUpdates | % { $_.ResourceId.Split('/')[-1] } )
    Write-Host "Found $($installedUpdates.Count) installed updates: $($resourceIds -join ", ")"

    $removedHC = $false

    if ($resourceIds.Count -gt 0)
    {
        foreach ($resourceId in $resourceIds)
        {
            $healthCheckPath = Join-Path "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck" $resourceId
            if (Test-Path $healthCheckPath)
            {
                Write-Host "Removing health check directory for $resourceId"
                $removedHC = $true
                Remove-Item -Path $healthCheckPath -Recurse -Force -Verbose
            }
            else
            {
                Write-Host "No health check found for $resourceId at $healthCheckPath"
            }
        }
    }

    $systemHealthPath = Join-Path "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck" "System"
    if (Test-Path $systemHealthPath)
    {
        $oldSystemChecks = Get-ChildItem $systemHealthPath | sort LastWriteTime | select -SkipLast 10
        if ($oldSystemChecks)
        {
            Write-Host "Removing $($oldSystemChecks.Count) old system health check results."
            $removedHC = $true
            $oldSystemChecks | Remove-Item -Force -Verbose
        }
        else
        {
            Write-Host "No stale health checks found at $systemHealthPath"
        }
    }

    if ($removedHC)
    {
        Write-Host "Some health checks were removed, so clearing update service cache."
        $clientCert = ls Cert:\LocalMachine\My\ | ? Subject -match "URP" | sort NotAfter | select -last 1
        $updateEndpoint = "https://$(Get-ClusterGroup "Azure Stack HCI Update Service Cluster Group" | % OwnerNode | % Name).$($env:USERDNSDOMAIN):4900"
        $clearCacheResult = Invoke-WebRequest -Certificate $clientCert -UseBasicParsing -Uri "$updateEndpoint/caches/Update" -Method "Delete"
        if ([int]::TryParse($clearCacheResult.Content, [ref]$null))
        {
            Write-Host "Removed $($clearCacheResult.Content) updates from the cache."
        }
        else
        {
            Write-Host "Result from clearing the cache: $($clearCacheResult | Out-String)"
        }
    }
}
```

## Remove failed Update action plan instances
Delete all failed Update action plans except for the last failed one.

**Changes:** deletes the records of failed update action plan runs, except the newest one. Installed updates, the cluster, and running VMs don't change.

> [!WARNING]
> Deleted action plan records can't be restored. To see which runs the block deletes, run its first three lines on their own first, then run `$failedUpdates | Format-Table InstanceID, ActionPlanName, Status, LastModifiedDateTime -AutoSize` to list them. Nothing is deleted until the `foreach` loop runs.

```
Import-Module ECEClient -DisableNameChecking
$failedUpdates = Get-ActionPlanInstances | ? { $_.Status -eq "Failed" -and $_.ActionPlanName -match "MAS Update" } | sort LastModifiedDateTime -Descending | select -Skip 1
$instanceIDs = $failedUpdates.InstanceID

$eceClient = Create-ECEClusterServiceClient
$deleteActionPlanInstanceDescription = New-Object Microsoft.AzureStack.Solution.Deploy.EnterpriseCloudEngine.Controllers.Models.DeleteActionPlanInstanceDescription

foreach ($actionPlanInstanceID in $instanceIDs) {
    # remove old instance
    $deleteActionPlanInstanceDescription.ActionPlanInstanceID = $actionPlanInstanceID
    $eceClient.DeleteActionPlanInstance($deleteActionPlanInstanceDescription).Wait()
}
```

## (Last Resort) Increase update service memory limit
If the problem is still occurring, the final thing to do is to temporarily increase the configured memory limit for the update service.

This can be done by changing the configured value for the memory limit in the update service agent manifest on each node and restarting the ALM agent. To do so, set the expected values at the top of this script in MB (existing suggested values are warning: 5.5GB and error: 6GB) and run this script **on every cluster node**.

Releases that use ALM are the ones where the ALM agent's service, `AzureStack Agent Lifecycle Agent`, is installed. On newer releases, including 2701, that service isn't installed and the Resource Governor Agent enforces the limit. A `C:\Agents\AgentManifests` folder can be left over from an earlier release, but nothing enforces the manifest in it. The update service limits appear in two files on each node: the update service's registration file, `Azure Stack HCI Update Service.json` in `C:\ProgramData\Microsoft\AzureStack\ResourceGovernance`, and `AgentManifest.json` in the update service package folder under `C:\NugetStore`. On 2701 both files hold the suggested values (warning 5632 MB, error 6144 MB). The script edits the ALM agent manifest only on a node where both the `AzureStack Agent Lifecycle Agent` service and the `C:\Agents\AgentManifests` folder exist. On any other node it reads both files and changes nothing: it reports the limits in each file, or stops if a file holds lower values than those at the top of the script. It also stops if it can't find one of the files, because one file alone can't confirm the limits. Don't edit either file; if the script stops, contact Microsoft Support.

> [!NOTE]
> On releases that use ALM (the `AzureStack Agent Lifecycle Agent` service is installed), the maximum value allowed by ALM resource governance is **8GB (8192 MB)**. If the configured error limit exceeds this, the next Solution update will fail at patching the update service. If the error limit is configured higher than 8GB temporarily, it must be reset down to 8192 or lower before taking the next Solution update.

**Changes:** on releases that use ALM, the script raises the update service memory limits in the ALM agent manifest on each node where they are below the values at the top of the script. On those nodes it then restarts the ALM agent (`AzureStack Agent Lifecycle Agent`) and, if the update service is running there, the update service. It never lowers a limit, so a node whose limits are already at or above the suggested values is left unchanged. It prints each node's limits before changing them; to restore them, set those values back in the same file and restart the ALM agent. On a node without the ALM service or the `C:\Agents\AgentManifests` folder, the script changes nothing.

**Plan for:** restarting the update service interrupts any update preparation in progress. Run the script when no update or update preparation is running.

The script stops without changing a node if the error limit would be above the 8192 MB ALM maximum, or if the node's manifest doesn't hold both limits. To check the result, follow [Verify the fix](#verify-the-fix) during the next update preparation. If it shows that the update service was terminated again, contact Microsoft Support; a higher limit doesn't stop every case.

```powershell
$nodes = Get-ClusterNode | % Name

Write-Host "Running script block on nodes: $($nodes -join ', ')"
Invoke-Command -ComputerName $nodes -ScriptBlock {
    $ErrorActionPreference = "Stop"

    # Values in MB
    $memoryWarningLimit = 5632
    $memoryErrorLimit = 6144

    if ($memoryErrorLimit -lt 4096)
    {
        throw "[$($env:ComputerName)] Current memory limit is 4096. If this TSG is being used, the suggested memory limit should be higher."
    }

    if ($memoryErrorLimit -lt $memoryWarningLimit)
    {
        throw "[$($env:ComputerName)] Warning limit ($memoryWarningLimit) must be lower than the Error limit $($memoryErrorLimit)"
    }

    if (-not (Test-Path "C:\Agents\AgentManifests") -or -not (Get-Service "AzureStack Agent Lifecycle Agent" -ErrorAction SilentlyContinue))
    {
        # No ALM service (newer releases, including 2701), even if an old AgentManifests folder is left over. Report the limits from both files that hold them, and change nothing.
        $limitFiles = @(Join-Path $env:ProgramData "Microsoft\AzureStack\ResourceGovernance\Azure Stack HCI Update Service.json")
        $notFound = @()
        $updateService = Get-CimInstance -ClassName Win32_Service -Filter "Name='Azure Stack HCI Update Service'"
        if ($updateService -and $updateService.PathName -match '^"?([^"]+\.exe)')
        {
            $limitFiles += Join-Path (Split-Path $Matches[1] -Parent) "AgentManifest.json"
        }
        else
        {
            $notFound += "AgentManifest.json (the Azure Stack HCI Update Service is not installed on this node)"
        }
        $lowerLimits = $false
        foreach ($limitFile in $limitFiles)
        {
            if (-not (Test-Path -LiteralPath $limitFile))
            {
                $notFound += $limitFile
                continue
            }
            $limits = @{}
            Select-String -LiteralPath $limitFile -Pattern '"(WarningMemoryLimitMB|ErrorMemoryLimitMB)"\s*:\s*(\d+)' -AllMatches |
                ForEach-Object { $_.Matches } | ForEach-Object { $limits[$_.Groups[1].Value] = [int]$_.Groups[2].Value }
            Write-Host "[$($env:ComputerName)] $limitFile sets Warning limit $($limits["WarningMemoryLimitMB"])MB and Error limit $($limits["ErrorMemoryLimitMB"])MB"
            if (-not ($limits["WarningMemoryLimitMB"] -ge $memoryWarningLimit -and $limits["ErrorMemoryLimitMB"] -ge $memoryErrorLimit))
            {
                $lowerLimits = $true
            }
        }
        if ($lowerLimits)
        {
            throw "[$($env:ComputerName)] The update service memory limits are lower than the suggested values. Don't edit these files; contact Microsoft Support."
        }
        if ($notFound.Count -gt 0)
        {
            throw "[$($env:ComputerName)] Can't confirm the update service memory limits on this node, because not every file that holds them was found. Not found: $($notFound -join '; '). Contact Microsoft Support."
        }
        Write-Host "[$($env:ComputerName)] No changes needed. Both files set at least the suggested values."
        return
    }

    if ($memoryErrorLimit -gt 8192)
    {
        throw "[$($env:ComputerName)] Error limit $($memoryErrorLimit)MB is above 8192MB, the maximum that ALM allows. Set a lower value at the top of the script."
    }

    $updateAgentManifestFileName = ls "C:\Agents\AgentManifests\*Update Service*"
    if ($updateAgentManifestFileName.Count -gt 1)
    {
        throw "[$($env:ComputerName)] Unexpectedly found more than one update service agent manifest in C:\Agents"
    }

    if (-not $updateAgentManifestFileName)
    {
        throw "[$($env:ComputerName)] Unable to find the update agent manifest at C:\Agents\AgentManifests"
    }

    Write-Host "[$($env:ComputerName)] Found update agent manifest at $($updateAgentManifestFileName.FullName)"
    $updateAgentManifest = Get-Content $updateAgentManifestFileName.FullName -Raw | ConvertFrom-Json
    $limits = $updateAgentManifest.WindowsServiceInstallationParameters.ResourceGovernanceConfiguration
    if ($null -eq $limits.WarningMemoryLimitMB -or $null -eq $limits.ErrorMemoryLimitMB)
    {
        throw "[$($env:ComputerName)] The update agent manifest doesn't contain both memory limits. Contact Microsoft Support."
    }
    $currentWarningLimit = [int]$limits.WarningMemoryLimitMB
    $currentErrorLimit = [int]$limits.ErrorMemoryLimitMB
    Write-Host "[$($env:ComputerName)] Current limits: Warning $($currentWarningLimit)MB and Error $($currentErrorLimit)MB"

    if ($currentErrorLimit -gt 8192)
    {
        throw "[$($env:ComputerName)] The configured Error limit ($($currentErrorLimit)MB) is above 8192MB, so the next Solution update will fail at patching the update service. Contact Microsoft Support."
    }

    # Raise only: keep any limit that is already at or above the suggested value.
    $newWarningLimit = [Math]::Max($currentWarningLimit, $memoryWarningLimit)
    $newErrorLimit = [Math]::Max($currentErrorLimit, $memoryErrorLimit)
    if ($newErrorLimit -lt $newWarningLimit)
    {
        throw "[$($env:ComputerName)] Keeping the existing Warning limit ($($currentWarningLimit)MB) would leave it above the Error limit ($($newErrorLimit)MB). Contact Microsoft Support."
    }

    if ($newWarningLimit -ne $currentWarningLimit -or $newErrorLimit -ne $currentErrorLimit)
    {
        Write-Host "[$($env:ComputerName)] Setting Warning limit to $($newWarningLimit)MB and Error limit to $($newErrorLimit)MB"
        $limits.WarningMemoryLimitMB = $newWarningLimit
        $limits.ErrorMemoryLimitMB = $newErrorLimit

        Write-Host "[$($env:ComputerName)] Saving edited agent manifest back to $($updateAgentManifestFileName.FullName)"
        $updateAgentManifest | ConvertTo-Json -Depth 10 | Set-Content -Path $updateAgentManifestFileName.FullName

        Write-Host "[$($env:ComputerName)] Restarting ALM agent to pick up new config."
        Get-Service "AzureStack Agent Lifecycle Agent" | Restart-Service

        $updateService = Get-Service "Azure Stack HCI Update Service"
        if ($updateService.Status -eq "Running")
        {
            Write-Host "[$($env:ComputerName)] Restarting update service to be monitored with new memory limit values."
            $updateService | Restart-Service
        }
        else
        {
            Write-Host "[$($env:ComputerName)] Update service is not primary on this node. Current status: $($updateService.Status)"
        }
    }
    else
    {
        Write-Host "[$($env:ComputerName)] No changes needed. The existing limits are already at or above the suggested values."
    }
}
```

# Verify the fix

## Step 1: Choose the update to prepare again

First check whether an update actually failed. Prepare an update again only if one did: if no update failed, there is nothing to prepare again. This read-only check runs on one machine in the cluster.

```powershell
& {
    $updates = $null
    try {
        $updates = @(Get-SolutionUpdate -ErrorAction Stop)
    }
    catch {
        Write-Output "UPDATE_STATE_UNAVAILABLE: Get-SolutionUpdate failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    $failed = @($updates | Where-Object { "$($_.State)" -like '*Failed' })
    if ($failed.Count -gt 0) {
        Write-Output "FAILED_UPDATE_FOUND: $($failed.Count) update(s) in a failed state."
        foreach ($u in $failed) { Write-Output "  $($u.DisplayName) | $($u.State) | $($u.ResourceId)" }
    }
    else {
        Write-Output "NO_FAILED_UPDATE: no update is in a failed state."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `FAILED_UPDATE_FOUND` | An update is in a failed state. | Continue with the rest of step 1 and with step 2 for that update. |
| `NO_FAILED_UPDATE` | No update failed. | Don't prepare one again. Skip the rest of step 1 and step 2, and run step 3 with the time you finished the mitigation (in UTC, for example `2026-12-08T16:30:12Z`) as its start time, to confirm the update service hasn't been terminated since. |
| `UPDATE_STATE_UNAVAILABLE` | The update state couldn't be read. | Fix the error it prints and run the check once more. If it prints `UPDATE_STATE_UNAVAILABLE` again, contact Microsoft Support. |

If an update failed, list the updates and note the `ResourceId` of the update whose preparation was failing. This step changes nothing.

```powershell
Get-SolutionUpdate | Format-Table ResourceId, DisplayName, State
```

## Step 2: Prepare the update again, with preparation only, and note the start time

**Changes:** starts preparation (download and pre-update health checks) for that one update. It doesn't install the update, and running VMs aren't affected.

**Stop here and confirm.** The cluster administrator confirms which update was being prepared and puts its `ResourceId` from step 1 on the first line of the block below. The block takes the start time in UTC and starts preparation right after it, so step 3 counts only terminations from this preparation. It also saves that start time in a folder under `$env:ProgramData` on this machine, so the detection block in [Issue Validation](#issue-validation) counts only terminations since then on this machine. It uses `-PrepareOnly`, so nothing is installed; after it, install this update with PowerShell, not the Azure portal. Run the block on one machine in the cluster, preferably the owner of the `Azure Stack HCI Update Service Cluster Group`. Done when the administrator has put the update's `ResourceId` in the block.

```powershell
$updateId = '<ResourceId of the update you were preparing>'
try {
    $update = @(Get-SolutionUpdate -Id $updateId -ErrorAction Stop)
    if ($update.Count -ne 1) { throw "No single update has the ResourceId $updateId. Check it against step 1." }
    $prepStart = (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture)
    $update[0] | Start-SolutionUpdate -PrepareOnly -ErrorAction Stop | Out-Null
    "USM_PREP_STARTED: preparation of $updateId started at $prepStart (UTC)."
    try {
        $recordFolder = Join-Path $env:ProgramData 'AzureLocal-UpdateServiceMemory'
        New-Item -Path $recordFolder -ItemType Directory -Force -ErrorAction Stop | Out-Null
        Set-Content -Path (Join-Path $recordFolder 'prep-start-utc.txt') -Value $prepStart -Encoding Ascii -ErrorAction Stop
        "The start time is saved in $recordFolder on $($env:COMPUTERNAME)."
    }
    catch {
        "The start time couldn't be saved on $($env:COMPUTERNAME) ($($_.Exception.Message)). Step 3 still works with the time on the line above."
    }
}
catch {
    "USM_PREP_NOT_STARTED: $($_.Exception.Message)"
}
```

- `USM_PREP_STARTED`: preparation started. Copy the start time from this line (the text after `started at`, for example `2026-12-08T16:30:12.1234567Z`); step 3 needs it on every machine. Wait until the update's `State` in `Get-SolutionUpdate` shows that preparation has ended: `ReadyToInstall`, or a failed state such as `HealthCheckFailed`. Then go to step 3.
- `USM_PREP_NOT_STARTED`: preparation didn't start, so don't run step 3 yet. Fix the cause in the error (for example, a `ResourceId` that doesn't match step 1) and run the block once more. If it prints `USM_PREP_NOT_STARTED` again, contact Microsoft Support.

## Step 3: Verify that the update service wasn't terminated again, on every machine

A termination is logged only in the Application log of the machine where the update service was running, so check every machine in the cluster. This read-only block checks only the machine it runs on: it reads that machine's Application log for terminations since the start time from step 2, and checks that the log still goes back that far. It doesn't connect to other machines, so it works in a remote session opened to the machine itself (for example, `Enter-PSSession -ComputerName <machine name>` from your management computer), at the machine's console, or over Remote Desktop. Open the session to each machine directly; don't open it from inside a remote session on another machine, because that session can't pass your credentials on to a second machine.

Put the start time that step 2 printed on the first line, then run the block on each machine after preparation ends. You can also run it while preparation runs to see the result so far, but only a run after preparation ends covers the whole preparation. It prints one result line for the machine first, then the names of all machines in the cluster (so you can tell which ones are left to check), a line for the update service cluster group, and the update states.

```powershell
$prepStartText = '<start time that step 2 printed, for example 2026-12-08T16:30:12.1234567Z>'
$prepStart = $null
try {
    $prepStart = [datetime]::Parse($prepStartText.Trim(), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind)
}
catch {
    $prepStart = $null
}
if (-not $prepStart -or $prepStart.Kind -ne [DateTimeKind]::Utc) {
    "USM_NO_PREP_START on $($env:COMPUTERNAME): '$prepStartText' isn't the UTC start time from step 2, so nothing was checked."
} else {
    $startUtc = $prepStart.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', [Globalization.CultureInfo]::InvariantCulture)
    $found = $null
    $readError = $null
    try {
        $found = @(Get-WinEvent -LogName Application -FilterXPath "*[System[Provider[@Name='AzureStack Agent Lifecycle Agent' or @Name='ResourceGovernorAgent'] and TimeCreated[@SystemTime>='$startUtc']]]" -ErrorAction Stop |
            Where-Object { $_.Message -match 'Azure Stack HCI Update Service: Memory Error Limit Reached' }).Count
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $found = 0 } else { $readError = $_.Exception.Message }
    }
    $oldest = $null
    try { $oldest = Get-WinEvent -LogName Application -Oldest -MaxEvents 1 -ErrorAction Stop } catch { $oldest = $null }
    if ($readError) {
        "EVENT_LOG_NOT_READ on $($env:COMPUTERNAME): the Application log couldn't be read, so this result says nothing about terminations on this machine. Error: $readError"
    } elseif ($found -gt 0) {
        "USM_TERMINATED_AGAIN on $($env:COMPUTERNAME): $found update service termination event(s) since $startUtc (UTC)."
    } elseif (-not ($oldest -and $oldest.TimeCreated.ToUniversalTime() -le $prepStart)) {
        "USM_LOG_NOT_COVERED on $($env:COMPUTERNAME): the Application log doesn't go back to $startUtc (UTC). It was cleared or has rolled over, so terminations on this machine may have been lost."
    } else {
        "USM_RAN_CLEAN_SINCE_START on $($env:COMPUTERNAME): no update service termination since $startUtc (UTC)."
    }
    try {
        "Machines in the cluster: $((@(Get-ClusterNode -ErrorAction Stop | ForEach-Object { $_.Name })) -join ', ')"
    }
    catch {
        "Machines in the cluster: couldn't be listed ($($_.Exception.Message)). Use the machine list from Failover Cluster Manager or the Azure portal."
    }
    try {
        $group = Get-ClusterGroup -Name 'Azure Stack HCI Update Service Cluster Group' -ErrorAction Stop
        if ([string]$group.State -eq 'Online') {
            "USM_GROUP_ONLINE: the update service cluster group is Online on $($group.OwnerNode)."
        } else {
            "USM_GROUP_NOT_ONLINE: the update service cluster group is $($group.State) on $($group.OwnerNode)."
        }
    }
    catch {
        "USM_GROUP_STATE_UNKNOWN: couldn't read the update service cluster group ($($_.Exception.Message))."
    }
    Get-SolutionUpdate | Format-Table DisplayName, State
}
```

Check the result line on every machine the `Machines in the cluster` line names. Each run checks only its own machine, so a clean result on one machine says nothing about another:

- `USM_RAN_CLEAN_SINCE_START` on every machine, from runs after preparation ended: the update service ran through this preparation cleanly. The group line should be `USM_GROUP_ONLINE`, and the update's `State` should be `ReadyToInstall`. If the group line is `USM_GROUP_NOT_ONLINE`, run the block once more after 5 minutes; if it still isn't `USM_GROUP_ONLINE`, contact Microsoft Support with this output. `USM_GROUP_STATE_UNKNOWN` means the block couldn't read the cluster group: fix the cause in the error and run the block once more, and if it prints `USM_GROUP_STATE_UNKNOWN` again, contact Microsoft Support.
- `USM_TERMINATED_AGAIN` on any machine: the update service was terminated again on that machine. Try the next mitigation in order. If terminations continue after the last-resort step, contact Microsoft Support with this output and the output of the detection command in [Issue Validation](#issue-validation) from each machine that printed it.
- `EVENT_LOG_NOT_READ`: this machine's Application log couldn't be read, and the line says why. Fix the cause (for example, run PowerShell as an administrator) and run the block once more on that machine. If the error is `Access is denied` and you ran the block through a session opened from another remote session, open the session to this machine directly instead. If it prints `EVENT_LOG_NOT_READ` again, contact Microsoft Support.
- `USM_LOG_NOT_COVERED`: no termination was found, but this machine's Application log no longer goes back to the start time, so this machine can't be confirmed clean. Run step 2 and step 3 again, once, and run step 3 on every machine as soon as preparation ends. If it prints `USM_LOG_NOT_COVERED` again, contact Microsoft Support with this output.
- `USM_NO_PREP_START`: the first line doesn't hold the start time from step 2, so nothing was checked. Put the time from the `USM_PREP_STARTED` line on the first line, ending in `Z`, and run the block once more; if step 2 hasn't printed `USM_PREP_STARTED`, run step 2 first.

If the check prints `USM_RAN_CLEAN_SINCE_START` on every machine, but once preparation ends the update's `State` isn't `ReadyToInstall`, the update service wasn't terminated during this preparation. Don't apply another mitigation from this article: for `HealthCheckFailed`, find and fix the failed health checks with the PowerShell steps in [Troubleshoot health check failures](https://learn.microsoft.com/azure/azure-local/manage/troubleshoot-health-check-failures?pivots=management-tool-powershell#viewing-health-check-or-readiness-results), not **Try again** in the Azure portal, because this update was prepared with PowerShell; for another failed state, such as `DownloadFailed` or `PreparationFailed`, find and fix the cause with [Troubleshoot solution updates](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2), but don't use its **Resume an update** steps: `Start-SolutionUpdate` without `-PrepareOnly` continues into installation, and **Try again** in the Azure portal isn't supported after a PowerShell preparation. Then run step 2 and step 3 again, once. If the update still doesn't reach `ReadyToInstall`, contact Microsoft Support.

## Step 4: Remove the recorded start time

As the last step of this article, remove the start time that step 2 saved. Run this block on the machine where you ran step 2. The detection block in [Issue Validation](#issue-validation) on that machine counts only terminations since that preparation as long as the saved time is there.

**Changes:** deletes only the `%ProgramData%\AzureLocal-UpdateServiceMemory` folder that step 2 created on this machine. Nothing else changes.

```powershell
& {
    $recordFolder = Join-Path $env:ProgramData 'AzureLocal-UpdateServiceMemory'
    Remove-Item -LiteralPath $recordFolder -Recurse -Force -ErrorAction SilentlyContinue
    if (Test-Path -LiteralPath $recordFolder) { "USM_RECORD_NOT_REMOVED on $($env:COMPUTERNAME): delete $recordFolder as an administrator." }
    else { "USM_RECORD_REMOVED on $($env:COMPUTERNAME)." }
}
```
