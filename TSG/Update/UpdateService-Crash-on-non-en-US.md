<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "eventlog",
    "signal": "Application log, source .NET Runtime, Event ID 1025, message contains: The compaction percentage must be between 0 and 1"
  }
}
-->

# TSG: 2508 Update: UpdateBootstrap ResetOverrideDiscoveryUri  A WebException occurred

This failure can occur in the 2508 update. It is found in environments that use a non-en-US locale, such as German (de-DE); [Cause](#cause) lists the locales it affects. This happens because of a persistent crash of the update service in these environments. The update service is the clustered service, `Azure Stack HCI Update Service`, that runs solution updates and answers cmdlets such as `Get-SolutionUpdate`.

| Field | Value |
| --- | --- |
| Applies to | Azure Local clusters that are installing the 2508 solution update. The update service in 2509 and later includes the fix. |
| Severity | High. The update can't finish, and update cmdlets don't respond, until the update service is fixed. The crash itself doesn't stop running VMs. |
| Who should act | The cluster administrator. This isn't a network, hardware, or firmware issue. |
| Where to run the steps | An elevated Windows PowerShell 5.1 session on a cluster node, with permission to run commands on every cluster node. |
| Time needed | About 15 minutes to confirm and fix, plus the time to finish the update. |
| Fastest path | Run the Application log check in [Issue Validation](#issue-validation). If it finds the crash event, run step 1 of [Mitigation Details](#mitigation-details), check that `Get-SolutionUpdate` responds (step 2), and resume the update (step 3). |
| What the fix changes | It adds six cache settings to the update service's `Settings.xml` file on each node. This needs no restart and no maintenance window. Resuming the update afterwards needs the same maintenance window as the original update. |

## Table of contents

- [Symptoms](#symptoms)
- [Issue Validation](#issue-validation)
- [Where this failure appears](#where-this-failure-appears)
- [Cause](#cause)
- [Mitigation Details](#mitigation-details)
- [Rollback](#rollback)
- [Escalation](#escalation)

# Symptoms
There are two symptoms that may be observed. 

1. The update action plan will fail with an exception similar to:
```
Type 'ResetOverrideDiscoveryUri' of Role 'UpdateBootstrap' raised an exception:

A WebException occurred while sending a RestRequest. WebException.Status: ConnectFailure on https://host1.domain.local:4900/providers/Microsoft.Update.Admin/discoveryDiagnosticInfo?api-version=2022-08-01

at ResetOverrideDiscoveryUri, C:\NugetStore\Microsoft.AS.UpdateBootstrap.10.2508.0.5\content\Classes\UpdateBootstrap\UpdateBootstrap.psm1: line 646
```

The `WebException.Status` value can also be `ProtocolError`. Either way, the update service that listens on port 4900 isn't running because it keeps crashing. This isn't a network problem.

2. The update action plan fails due to another issue earlier in the action plan and update service cmdlets like `Get-SolutionUpdate` are non-responsive.

In addition, because the condition causes update service to continually crash, update progress may not be shown in the portal and Solution update cmdlets (`Get-SolutionUpdate`, `Get-SolutionUpdateEnvironment`) would time out or fail.

# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm you are seeing the following behavior(s). The checks in this section change nothing.

In some cases, the update will fail at the `ResetOverrideDiscoveryUri` step. This can be detected by checking the error message associated with the most recently failed action plan, the record of the steps that an update ran. Output from the command below shows that the most recent failed solution update failed at this step. That step can also fail for other reasons, so confirm the crash with the Application log check that follows. No output means that the most recent failed solution update didn't fail at this step; continue with the Application log check.

```powershell
Get-ActionPlanInstances | where { $_.RuntimeParameters.updateId -match "Solution" } | where Status -eq "Failed" | sort EndDateTime | select -Last 1 | where ProgressAsXml -match "Type 'ResetOverrideDiscoveryUri' of Role 'UpdateBootstrap' raised an exception" | ft InstanceId
```

Whether or not the latest update failure was associated with the ResetOverrideDiscoveryUri interface, the crash can be detected by checking the Application log on the node owning the update service cluster group, the clustered role that runs the service.

```powershell
Get-ClusterGroup *Update*
```

Sample output:
```
Name                                         OwnerNode State
----                                         --------- -----
Azure Stack HCI Update Service Cluster Group Node02    Online
```

The state is usually `Online` even while the service keeps crashing, because the cluster restarts the service about a second after each crash.

In a PowerShell session on that node, you can then check for update service crashes in the Application log with the specified message. Each crash writes an Error event from the source `.NET Runtime` with Event ID 1025. The command reads only the `.NET Runtime` events, which is much faster than reading every event in the log. It shows nothing when no event matches, and a line that starts with `READ ERROR` when it can't read the log. The presence of a matching event confirms the issue.

```powershell
try {
    Get-WinEvent -LogName 'Application' -FilterXPath "*[System[Provider[@Name='.NET Runtime']]]" -ErrorAction Stop |
        Where-Object Message -match 'The compaction percentage must be between 0 and 1' |
        Select-Object -First 1 | Format-List TimeCreated, Id, Message
} catch {
    if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
        Write-Host "READ ERROR: the Application log couldn't be read, so nothing was checked. $($_.Exception.Message)"
    }
}
```

Sample output, shortened:
```
TimeCreated : 9/2/2025 8:14:31 AM
Id          : 1025
Message     : Application: Microsoft.AzureStack.UpdateService.WinSvcHost.exe
              Framework Version: v4.0.30319
              Description: The application requested process termination through System.Environment.FailFast(string message).
              Message: ... CacheSettings is not valid: The compaction percentage must be between 0 and 1. ...
```

The command shows the newest matching event. While the issue is active, the cluster keeps restarting the service and each start crashes again, so `TimeCreated` is only seconds or minutes old. An older event alone can be left over from a crash that has already been fixed.

No output means that this node's Application log has no such event. A `READ ERROR` line means that the command couldn't read the log, so it didn't check for the event: fix the cause, for example by running it in an elevated session as an administrator of the node, and run it again. The update service can run on any node, so run the same command on the other nodes. If no node has the event, this article doesn't apply. See [Escalation](#escalation).

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The checks in [Issue Validation](#issue-validation) find the failed action plan and the crash event. `Get-SolutionUpdate` and `Get-SolutionUpdateEnvironment` time out or fail. `Get-ClusterGroup *Update*` usually still shows `Online`, so that state doesn't rule out this issue. |
| Azure portal | not-evident | The portal doesn't show this crash. The cluster sends Azure the update information that its update service supplies. While the service crashes, nothing new is sent, so the update state that the portal shows can be out of date. Use the checks in [Issue Validation](#issue-validation) instead. |
| Windows event logs | shown | Application log: one Error event from `.NET Runtime`, Event ID 1025, for each crash, with `The compaction percentage must be between 0 and 1` in its message. Each crash also writes an `Application Error` event, Event ID 1000, for `Microsoft.AzureStack.UpdateService.WinSvcHost.exe` with exception code `0x80131623`. That event doesn't contain the message, and other problems can cause it too. Applications and Services Logs > Microsoft > Windows > FailoverClustering > Operational: Event ID 1637 shows the resource `Azure Stack HCI Update Service` change from state `Online` to state `ProcessingFailure` at each crash, and Event ID 1817 shows it online again after the cluster restarts it. |
| Cluster logs (`Get-ClusterLog`) | shown | The cluster log of the node that hosts the role records the same state changes that Event ID 1637 shows, as lines such as `[RCM] TransitionToState(Azure Stack HCI Update Service) Online-->ProcessingFailure. (Generic Service)`. |
| Windows Failover Cluster Manager | shown | Roles: `Azure Stack HCI Update Service Cluster Group` changes to `Pending` while the cluster restarts the service after each crash, and then returns to `Online`, so at a glance it looks healthy. |
| Windows Admin Center (standalone host) | shown | Connected to the node that hosts the role, the Events tool lists the same Application log errors from `.NET Runtime`, Event ID 1025, that the check in [Issue Validation](#issue-validation) finds. Windows Admin Center isn't a [supported interface for Azure Local updates](https://learn.microsoft.com/en-us/azure/azure-local/update/about-updates-23h2#unsupported-interfaces-for-updates), so don't use it to retry the update. |
| Windows Admin Center in the Azure portal | shown | For the node that hosts the role, the Events tool lists the same Application log errors from `.NET Runtime`, Event ID 1025. [Updates aren't supported](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/azure/manage-hci-clusters#known-issues) in Windows Admin Center in the Azure portal, so it has no update view for this failure. |
| Component / tool log files (on disk) | shown | The update service's trace files on the node that hosts the role, `C:\Observability\URP\*AzureStack.Update.Admin*`, record each crash with the text `Self hosted service crash. Exception :` and the compaction message. They're binary event traces, and the files of the last five days are kept. You don't need them to confirm this issue, because the check in [Issue Validation](#issue-validation) finds the same message. |

# Cause
This is caused by an incorrect handling of locale-specific string conversion in the update service that causes the service to crash continuously. Specifically, the service writes the default compaction percentage of its caches, a value of type `double` (0.05), as the text `0.05`, and then reads it back using the number format of the locale it runs in.

In locales that use a comma (,) as the decimal separator and a period (.) to group digits, such as German (de-DE), Italian (it-IT), or Spanish (es-ES), `0.05` is read as `5`. That value fails the check that the compaction percentage is between 0 and 1, and the service stops every time it starts. In locales that group digits with a space, such as French (fr-FR), the text can't be read at all, the service uses the default value instead, and this check passes.

The update service that the 2508 update installs has this issue. The update service in 2509 and later reads these values the same way in every locale.

# Mitigation Details

Run these steps only if the Application log check in [Issue Validation](#issue-validation) found the crash event.

1. **Modify update service settings to stop the crash**

The script adds six parameters to `Settings.xml`, the configuration file of the update service, on every cluster node. Each one sets the compaction percentage of one of the service's caches to `1`. The service reads `1` the same way in every locale, and `1` is in the allowed range, so the check passes and the service can start.

**Changes:** adds the six `Cache/Memory/CompactionPercentage/...` parameters, each with the value `1`, to `Settings.xml` in the folder that the update service runs from on each node, and first saves a copy of the original file as `Settings.xml.<UTC time>.bak` in the same folder. Parameters that already exist are left as they are, and a node where all six exist is not changed. Saving rewrites the layout of the file, but no other setting changes. The update service reads the file when it starts. Running VMs are not affected.

Execute the following script in an elevated PowerShell session on one of the cluster nodes. Paste or run the whole block at once.

```powershell

$settingsMitigation = {
    $ErrorActionPreference = "Stop"

    # Use the Settings.xml in the folder that the update service starts from on this node.
    $service = Get-CimInstance -ClassName Win32_Service -Filter "Name='Azure Stack HCI Update Service'"
    $exePath = ([regex]::Match([string]$service.PathName, '^\s*"?([^"]+?\.exe)')).Groups[1].Value
    if (-not $exePath) {
        throw "[$($env:ComputerName)] Unable to find the Azure Stack HCI Update Service on this node. No changes were made."
    }
    $settingsFilePath = Join-Path (Split-Path $exePath) "Settings.xml"

    Write-Host "[$($env:ComputerName)] $($service.DisplayName): reading Settings.xml from $settingsFilePath"
    if (-not (Test-Path $settingsFilePath)) {
        throw "[$($env:ComputerName)] Unable to find Settings.xml at the expected path: $settingsFilePath. No changes were made."
    }

    Add-Type -AssemblyName "System.Xml.Linq"  

    $xml = [xml](Get-Content $settingsFilePath)
    $nsMgr = New-Object System.Xml.XmlNamespaceManager($xml.NameTable)
    $nsMgr.AddNamespace("fab", "http://schemas.microsoft.com/2011/01/fabric")

    $targetSection = $xml.SelectSingleNode("//fab:Section[@Name='ServiceConfigSection']", $nsMgr)
    if (-not $targetSection)
    {
        throw "[$($env:ComputerName)] Unable to find the ServiceConfigSection section in Settings.xml. No changes were made."
    }

    $paramsToAdd = @(
        "Cache/Memory/CompactionPercentage/UpdateLocation",
        "Cache/Memory/CompactionPercentage/Update",
        "Cache/Memory/CompactionPercentage/UpdateRun",
        "Cache/Memory/CompactionPercentage/DiscoveryDiagnosticInfo",
        "Cache/Memory/CompactionPercentage/ActionPlanInstance",
        "Cache/Memory/CompactionPercentage/CloudParametersXml"
    )

    $added = 0
    foreach ($param in $paramsToAdd) {
        $existingParam = $targetSection.Parameter | Where-Object Name -eq $param
        if ($existingParam) {
            Write-Host "[$($env:ComputerName)] Parameter $param already exists (Value=$($existingParam.Value)). Skipping addition." -Foregroundcolor Gray
            continue
        }

        $newParam = $xml.CreateElement("Parameter", "http://schemas.microsoft.com/2011/01/fabric")
        $newParam.SetAttribute("Name", $param)
        $newParam.SetAttribute("Value", "1")

        $targetSection.AppendChild($newParam) | Out-Null
        Write-Host "[$($env:ComputerName)] Added parameter: $param"
        $added++
    }

    if ($added -eq 0) {
        Write-Host "[$($env:ComputerName)] All parameters already exist. Settings.xml was not changed."
        return
    }

    # Keep a copy of the original file for rollback, then save the updated XML
    $backupPath = "$settingsFilePath.$((Get-Date).ToUniversalTime().ToString("yyyyMMdd'T'HHmmss'Z'", [Globalization.CultureInfo]::InvariantCulture)).bak"
    Copy-Item -LiteralPath $settingsFilePath -Destination $backupPath
    Write-Host "[$($env:ComputerName)] Saved a copy of the original file as $backupPath"
    Write-Host "[$($env:ComputerName)] Saving modified Settings.xml to $settingsFilePath"
    $xml.Save($settingsFilePath)
}

$nodes = Get-ClusterNode | % Name

Write-Host "Running command on nodes: $($nodes -join ', ')"
Invoke-Command -ComputerName $nodes -ScriptBlock $settingsMitigation
```

Sample output, shortened to one node:
```
Running command on nodes: Node01, Node02
[Node01] Azure Stack HCI Update Service 2.2508.0.15: reading Settings.xml from C:\Agents\Microsoft.AzureStack.UpdateWinService.2.2508.0.15\content\UpdateWinService\Settings.xml
[Node01] Added parameter: Cache/Memory/CompactionPercentage/UpdateLocation
[Node01] Added parameter: Cache/Memory/CompactionPercentage/Update
[Node01] Added parameter: Cache/Memory/CompactionPercentage/UpdateRun
[Node01] Added parameter: Cache/Memory/CompactionPercentage/DiscoveryDiagnosticInfo
[Node01] Added parameter: Cache/Memory/CompactionPercentage/ActionPlanInstance
[Node01] Added parameter: Cache/Memory/CompactionPercentage/CloudParametersXml
[Node01] Saved a copy of the original file as C:\Agents\Microsoft.AzureStack.UpdateWinService.2.2508.0.15\content\UpdateWinService\Settings.xml.20250902T081431Z.bak
[Node01] Saving modified Settings.xml to C:\Agents\Microsoft.AzureStack.UpdateWinService.2.2508.0.15\content\UpdateWinService\Settings.xml
```

Expected result: for each node, the script prints the update service name and version (on an affected cluster, the version starts with `2.2508`), the path of `Settings.xml`, an `Added parameter` line for each parameter that was missing, and the path of the saved copy. If you run the script again, it prints `already exists (Value=1)` for all six parameters and changes nothing. A parameter that already existed keeps its value; if one shows a value other than `1` and the service still crashes after step 4, see [Escalation](#escalation).

If a node reports an error, the script stopped on that node. If the error came from saving `Settings.xml`, restore that node's file from the copy in the `Saved a copy of the original file as` line just before the error, as described in [Rollback](#rollback), and run the script again. For any other error, that node's file was not changed: fix the cause, such as remote access to the node, and run the script again. Every node needs the same parameters, because the update service can run on any node.

2. **Validate update service state**

If the service was continuously crashing and restarting prior to this mitigation, it will be up and running as soon as the script above completes and Settings.xml file is updated.

If the service was for some reason no longer being started by the cluster resource, it may need to be manually started. Check the status of the update service cluster group. This command changes nothing.

```powershell
Get-ClusterGroup *Update*
```

Sample output:
```
Name                                         OwnerNode State
----                                         --------- -----
Azure Stack HCI Update Service Cluster Group Node02    Online
```

`Online` alone doesn't show that the service is healthy, because the group also shows `Online` between crashes. Step 4 confirms that the crashes stopped.

If the state is not `Online`, start the service using:

**Changes:** brings the update service cluster group online. Nothing else changes.

```powershell
Get-ClusterGroup *Update* | Start-ClusterGroup
```

Expected result: the group is listed with the state `Online`. If it stays `Failed` or `Pending`, stop and see [Escalation](#escalation).

You can then run `Get-SolutionUpdate` to validate that the service is responsive again. It returns the list of updates instead of timing out.

3. **Resume the update**

Resume the update from the portal or using `Start-SolutionUpdate`. Resuming retries the failed update run, so if the update failed at an earlier step for another reason (the second symptom), fix that failure first.

**Changes:** resumes the failed 2508 update on the whole cluster, and its state changes from `InstallationFailed` to `Installing`. **Plan for:** the maintenance window of the original update. Machines might restart during the installation, as in any solution update, and a single-machine system has downtime.

> [!WARNING]
> On a single-machine system, running VMs are unavailable whenever the update restarts the machine.

```powershell
$update = Get-SolutionUpdate | where ResourceId -match "2508.1001" | where State -eq "InstallationFailed"
if ($update) { $update | Start-SolutionUpdate } else { Write-Host "No failed 2508 update was found. Nothing was resumed." }
```

Expected result: `Get-SolutionUpdate | where ResourceId -match "2508.1001"` shows the state `Installing`. If the update fails again with the same error, stop and see [Escalation](#escalation).

4. **Verify the fix**

Wait at least ten minutes after the script in step 1 completes. Then, on the node that owns the update service cluster group, check that the service hasn't crashed again in the last five minutes. This command changes nothing.

```powershell
try {
    Get-WinEvent -LogName 'Application' -FilterXPath "*[System[Provider[@Name='.NET Runtime'] and TimeCreated[timediff(@SystemTime) <= 300000]]]" -ErrorAction Stop |
        Where-Object Message -match 'The compaction percentage must be between 0 and 1' |
        Measure-Object | Select-Object Count
} catch {
    if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') {
        [pscustomobject]@{ Count = 0 }
    } else {
        Write-Host "READ ERROR: the Application log couldn't be read, so nothing was checked. $($_.Exception.Message)"
    }
}
```

Expected result: `Count` is `0`, and `Get-SolutionUpdate` returns the list of updates. If the command prints a `READ ERROR` line instead of `Count`, it couldn't read the log and checked nothing: fix the cause and run it again. The older crash events stay in the log, so the check in [Issue Validation](#issue-validation) still finds them; that is expected. If `Count` is greater than `0`, the service still crashes: check that the script in step 1 reported the six parameters on every node, then see [Escalation](#escalation).

# Rollback

Restore a saved copy only if saving `Settings.xml` failed on a node, or if Microsoft Support asks you to. On an affected cluster, a copy without the six parameters brings the crash back.

**Changes:** replaces `Settings.xml` of the update service on this node with the copy that you name. Running VMs are not affected.

You, or Microsoft Support, choose the copy to restore. Each run of step 1 that changes a node saves a new copy, so a node can have several, and the oldest one isn't always the right one. After a failed save, use the path in the `Saved a copy of the original file as` line that step 1 printed for that node just before the error. In the first line of the block, replace the text between the quotes with that full path.

Run the block in an elevated PowerShell session on the node that the copy belongs to. Paste or run the whole block at once. It restores nothing unless the path is a copy that step 1 saved in the folder of the `Settings.xml` that the update service runs from on this node.

```powershell
$backupPath = '<full path from the "Saved a copy of the original file as" line for this node>'
& {
    param([string]$BackupPath)
    $ErrorActionPreference = "Stop"
    $service = Get-CimInstance -ClassName Win32_Service -Filter "Name='Azure Stack HCI Update Service'"
    $exePath = ([regex]::Match([string]$service.PathName, '^\s*"?([^"]+?\.exe)')).Groups[1].Value
    if (-not $exePath) {
        throw "[$($env:ComputerName)] Unable to find the Azure Stack HCI Update Service on this node. Nothing was restored."
    }
    $settingsFilePath = Join-Path (Split-Path $exePath) "Settings.xml"
    try { $backup = Get-Item -LiteralPath $BackupPath.Trim() -ErrorAction Stop } catch { $backup = $null }
    if (-not $backup -or $backup.PSIsContainer -or
        $backup.DirectoryName -ne (Get-Item -LiteralPath (Split-Path $settingsFilePath)).FullName -or
        $backup.Name -notmatch '^Settings\.xml\.\d{8}T\d{6}Z\.bak$') {
        throw "[$($env:ComputerName)] $BackupPath isn't a copy that step 1 saved next to $settingsFilePath. Nothing was restored."
    }
    Copy-Item -LiteralPath $backup.FullName -Destination $settingsFilePath -Force
    Write-Host "[$($env:ComputerName)] Restored $settingsFilePath from $($backup.Name)"
} $backupPath
```

Expected result: a `Restored` line that names the copy. If the block reports that the path isn't a copy that step 1 saved, it changed nothing: check that you copied the whole path from the line for this node and that you're on that node, then run it again.

# Escalation

Contact Microsoft Support if no node has the crash event while update cmdlets still time out, if the script in step 1 or one of the checks reports an error that you can't fix, or if the service still crashes after the change. Include:

- the output of the checks in [Issue Validation](#issue-validation), including the newest crash event;
- the output of the script in step 1 from every node;
- the Azure Local version you are updating from, and the update you are installing.

To collect logs for the support case, see [Collect diagnostic logs for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/collect-logs). For general update troubleshooting, see [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/update/update-troubleshooting-23h2).
