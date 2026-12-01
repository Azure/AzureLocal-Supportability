<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "eventlog",
    "signal": "Microsoft-Windows-Windows Defender/Operational event ID 1121 for rule ID D1E49AAC-8F56-4280-B9BA-993A6D77406C"
  }
}
-->

# Solution Update CAU Run fails due to Windows Defender blocking WMI commands

## Table of contents

- [Overview](#overview)
- [Symptoms](#symptoms)
- [Where this failure appears](#where-this-failure-appears)
- [Issue Validation](#issue-validation)
- [Cause](#cause)
- [Mitigation Details](#mitigation-details)
  - [Version 2609 and earlier](#version-2609-and-earlier)
  - [Version 2610 and later](#version-2610-and-later)
- [Other symptoms observed](#other-symptoms-observed)

## Overview

If the Windows Defender attack surface reduction rule **Block Process Creations originating from PSExec & WMI commands** is configured to Block or Warn, the Azure Local Solution Update will fail to run.

The rule stops Cluster-Aware Updating (CAU) from starting the update installer on a node, so that node fails to update and the update stops. It's a Defender setting, not a hardware problem. The Azure Local administrator runs the checks in this article. The fix changes the rule on the nodes, so agree it with your security team first. On version 2610 and later, the owner of the policy that sets the rule, for example in Group Policy, makes the change. Allow up to 90 minutes after the change reaches the nodes before you check them again.

In short:

1. On the node that the error names, check whether Defender blocked the update installer during the failed update run, as described in [Issue Validation](#issue-validation).
2. Find your Azure Local version and follow its steps in [Mitigation Details](#mitigation-details).
3. Resume the update only when the check in step 1 of [Version 2610 and later](#version-2610-and-later) prints `NO-BLOCK`.

## Symptoms

Azure Local Solution Update fails in CAU.  The error reported is:

```text
CAU Run failed. The latest cluster update status is 'Failed'. The overall FullyQualifiedErrorId is 'MaxFailedNodesExceeded'. The node 'NODENAME' failed to update.
```

In the Azure portal, **Azure Update Manager** > **History** lists the update as **Failed to update**. Open the update and select **View details** on the error to see this message. The message can continue with more detail from the node. The node that it names is the first one to check in [Issue Validation](#issue-validation).

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The script in [Issue Validation](#issue-validation) lists event ID 1121 for rule ID `D1E49AAC-8F56-4280-B9BA-993A6D77406C` during the failed update run and prints `BLOCKED-DURING-FAILED-RUN`. The check in step 1 of [Version 2610 and later](#version-2610-and-later) shows `Block (1)` or `Warn (6)` in the RuleAction field, or a GPO that sets `1` or `6` in the GroupPolicy field, for each affected node and prints `BLOCK-SET` with their names. |
| Azure portal | shown | **Azure Update Manager** > **History** lists the update as **Failed to update**, and **View details** on the error shows the message from [Symptoms](#symptoms). |
| Windows event logs | shown | Event Viewer > Applications and Services Logs > Microsoft > Windows > Windows Defender > Operational, event ID 1121 (Warning) on the node that failed to update, logged during the failed update run, with `ID: D1E49AAC-8F56-4280-B9BA-993A6D77406C`, `Process Name: C:\Windows\System32\wbem\WmiPrvSE.exe`, and a `Target Commandline` that runs `InstallMsuFiles.ps1`. In Audit mode, the same rule logs event ID 1122 instead. |
| Cluster logs (`Get-ClusterLog`) | absent | Not characterized. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files | shown | On the node that failed to update, `C:\Windows\System32\LogFiles\ClusterUpdate\CauWmi<date>.log` records `Failed to create process` with `Error: 5`. `C:\Windows\Logs\DISM\dism.log` can record `hr:0x80070005`. The CAU debug trace, which `Save-CauDebugTrace` saves to a zip file, records `Fail to launch installer. Error code: 0x80070005`. See [Other symptoms observed](#other-symptoms-observed). |

`absent` marks a surface that isn't characterized. It isn't proof that the failure doesn't appear there.

## Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm you are seeing the following behavior(s):

Check the Microsoft-Windows-Windows Defender/Operational event log for any event ID 1121 like below to see if a Defender rule is blocking a WmiPrvSE.exe process from CAU in the Azure Local Solution Update process. Check it on the node that the error in [Symptoms](#symptoms) names.

Date Time  Microsoft-Windows-Windows Defender  Warning      1121  nodename.contoso.com  (pid:4284 - tid:15748)  
Microsoft Defender Exploit Guard has blocked an operation that is not allowed by your IT administrator.  
For more information please contact your IT administrator.  
  ID: D1E49AAC-8F56-4280-B9BA-993A6D77406C  
  Detection time: 2025-09-05T04:31:25.019Z  
  User: NT AUTHORITY\SYSTEM  
  Path: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe  
  Process Name: C:\Windows\System32\wbem\WmiPrvSE.exe  
**Target Commandline: "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -File "\\localhost\C$\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\CAUHotfix_All\InstallMsuFiles.ps1"** 
  Parent Commandline: C:\Windows\system32\wbem\wmiprvse.exe  
  Involved File:   
  Inheritance Flags: 0x00000000  
  Security intelligence Version: 1.435.584.0  
  Engine Version: 1.1.25070.4  
  Product Version: 4.18.25070.5

You can use this Powershell command to check:
```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -FilterXPath "*[System[(EventID=1121)]]" -MaxEvents 5 | Format-List
```

The command only reads the log. Use it to see what the events look like, not to decide: it lists only the five newest event ID 1121 entries, for every attack surface reduction rule and from any time. An event for this rule can come from an earlier update attempt, and newer events for other rules can push the one that matters out of the list. If it shows the error `No events were found that match the specified selection criteria.`, the log has no event ID 1121 entries now; still run the script below, because it also checks whether the log goes back far enough to cover the failed run.

To decide, run this script on the same node. It only reads. It finds the newest failed update run and its start and end times, reads every event ID 1121 for this rule without a count limit, and checks that the log goes back to the start of the run. It counts an event as during the run when it's no more than five minutes outside the run, to allow for clock differences between nodes. [Understand update phases of Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-phases-23h2#installation-phase) describes the update run and the times that it records.

```powershell
& {
    $runs = @(); $run = $null; $startUtc = $null; $endUtc = $null; $from = $null; $to = $null; $named = @()
    $records = @(); $ruleEvents = @(); $unread = 0; $during = @(); $before = @(); $after = @(); $oldest = $null
    $ruleId = 'D1E49AAC-8F56-4280-B9BA-993A6D77406C'
    $logName = 'Microsoft-Windows-Windows Defender/Operational'
    $inv = [System.Globalization.CultureInfo]::InvariantCulture
    function ConvertTo-UtcTime($time) {
        if ($null -eq $time) { return $null }
        if ($time.Kind -eq [DateTimeKind]::Local) { return $time.ToUniversalTime() }
        return [DateTime]::SpecifyKind($time, [DateTimeKind]::Utc)
    }
    function Get-StepMessage($step) {
        if ($null -eq $step) { return }
        $step.ErrorMessage
        $step.AggregatedErrorMessages
        foreach ($child in @($step.Steps | Where-Object { $_ })) { Get-StepMessage $child }
    }
    try {
        $runs = @(Get-SolutionUpdate -ErrorAction Stop | Where-Object { "$($_.State)" -eq 'InstallationFailed' } |
            Get-SolutionUpdateRun -ErrorAction Stop | Where-Object { "$($_.State)" -eq 'Failed' } |
            Sort-Object -Property TimeStarted -Descending)
    }
    catch {
        Write-Output "CHECK-INCOMPLETE: the update runs could not be read: $($_.Exception.Message)"
        return
    }
    if ($runs.Count -eq 0) {
        Write-Output 'NO-FAILED-RUN'
        return
    }
    $run = $runs[0]
    $startUtc = ConvertTo-UtcTime $run.Progress.StartTimeUtc
    if ($null -eq $startUtc) { $startUtc = ConvertTo-UtcTime $run.TimeStarted }
    if ($null -eq $startUtc) {
        Write-Output 'CHECK-INCOMPLETE: the failed update run has no start time.'
        return
    }
    $endUtc = ConvertTo-UtcTime $run.Progress.EndTimeUtc
    if ($null -eq $endUtc) { $endUtc = ConvertTo-UtcTime $run.Progress.LastUpdatedTimeUtc }
    if ($null -eq $endUtc -or $endUtc -lt $startUtc) {
        Write-Output 'CHECK-INCOMPLETE: the failed update run has no end time at or after its start time.'
        return
    }
    $from = $startUtc.AddMinutes(-5)
    $to = $endUtc.AddMinutes(5)
    Write-Output ([string]::Format($inv, 'Failed update run, UTC: {0:yyyy-MM-dd HH:mm:ss} to {1:yyyy-MM-dd HH:mm:ss}', $startUtc, $endUtc))
    $named = @(Get-StepMessage $run.Progress | ForEach-Object { [regex]::Matches([string]$_, "The node '([^']+)' failed to update") } |
        ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique)
    if ($named.Count -eq 0) {
        Write-Output 'The failed run does not name a node. Run this script on the node that the error names.'
    }
    elseif (-not ($named | Where-Object { ($_ -split '\.')[0] -eq $env:COMPUTERNAME })) {
        Write-Output "WRONG-NODE: the failed run names $($named -join ', '), not this node. Run this script there."
        return
    }
    else {
        Write-Output "Nodes that the failed run names: $($named -join ', ')"
    }
    try {
        $records = @(Get-WinEvent -LogName $logName -FilterXPath '*[System[(EventID=1121)]]' -ErrorAction Stop)
    }
    catch {
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
            Write-Output "CHECK-INCOMPLETE: the event log search failed: $($_.Exception.Message)"
            return
        }
        $records = @()
    }
    $ruleEvents = @(foreach ($record in $records) {
        try {
            $data = @{}
            foreach ($item in ([xml]$record.ToXml()).Event.EventData.Data) { $data[$item.GetAttribute('Name')] = $item.InnerText }
            $time = $record.TimeCreated.ToUniversalTime()
        }
        catch {
            $unread++
            continue
        }
        if ($data['ID'] -eq $ruleId) {
            $when = if ($time -lt $from) { 'before the run' } elseif ($time -gt $to) { 'after the run' } else { 'during the run' }
            [pscustomobject]@{ TimeUtc = $time; When = $when; TargetCommandline = $data['Target Commandline'] }
        }
    })
    $during = @($ruleEvents | Where-Object { $_.When -eq 'during the run' })
    $before = @($ruleEvents | Where-Object { $_.When -eq 'before the run' })
    $after = @($ruleEvents | Where-Object { $_.When -eq 'after the run' })
    Write-Output ('Events for this rule: {0} during the run, {1} before it, {2} after it.' -f $during.Count, $before.Count, $after.Count)
    foreach ($entry in @($ruleEvents | Sort-Object -Property TimeUtc)) {
        Write-Output ([string]::Format($inv, 'Blocked at {0:yyyy-MM-dd HH:mm:ss} UTC, {1}: {2}', $entry.TimeUtc, $entry.When, $entry.TargetCommandline))
    }
    if (@($during | Where-Object { $_.TargetCommandline -like '*InstallMsuFiles.ps1*' }).Count -gt 0) {
        Write-Output 'BLOCKED-DURING-FAILED-RUN'
        return
    }
    if ($during.Count -gt 0) {
        Write-Output 'OTHER-BLOCK-DURING-FAILED-RUN'
        return
    }
    if ($unread -gt 0) {
        Write-Output "CHECK-INCOMPLETE: $unread event ID 1121 entries could not be read."
        return
    }
    try {
        $oldest = (Get-WinEvent -LogName $logName -MaxEvents 1 -Oldest -ErrorAction Stop).TimeCreated.ToUniversalTime()
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') {
            Write-Output 'LOG-DOES-NOT-COVER-RUN'
            return
        }
        Write-Output "CHECK-INCOMPLETE: the oldest event in the log could not be read: $($_.Exception.Message)"
        return
    }
    Write-Output ([string]::Format($inv, 'Oldest event in the log, UTC: {0:yyyy-MM-dd HH:mm:ss}', $oldest))
    if ($oldest -gt $from) {
        Write-Output 'LOG-DOES-NOT-COVER-RUN'
        return
    }
    Write-Output 'NOT-BLOCKED-DURING-FAILED-RUN'
}
```

The script prints the start and end of the failed run, a `Blocked at` line with the time and command line of each event for this rule, and its result on the last line. The update cmdlets can also print `VERBOSE:` lines first; they aren't part of the result. Read the result like this:

- `BLOCKED-DURING-FAILED-RUN`: Defender blocked `InstallMsuFiles.ps1` on this node during the failed run. This is the issue in this article. Continue with [Mitigation Details](#mitigation-details).
- `OTHER-BLOCK-DURING-FAILED-RUN`: during the failed run, the rule blocked a process on this node that isn't `InstallMsuFiles.ps1`; its `Blocked at` line shows the command line. The rule can still be part of this failure, but this article doesn't cover that case. Don't change the rule because of this result alone: contact Microsoft Support with the output of the script and the full error message.
- `NOT-BLOCKED-DURING-FAILED-RUN`: the search finished, the log goes back to the start of the run, and the rule blocked nothing on this node during the run, so it didn't cause the failure on this node. If the script lists more than one node that the failed run names, run it on each of them. If none of them shows a block, search for the full error message as described in [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2#searching-for-known-issues-in-github). Events that the script lists before or after the run don't explain this failure: they come from an earlier attempt or from later activity, so don't change the rule because of them. Before you resume the update, run the check in step 1 of [Version 2610 and later](#version-2610-and-later), because a node that still has the rule in Block or Warn mode blocks the next attempt.
- `LOG-DOES-NOT-COVER-RUN`: the log doesn't go back to the start of the run, so it can't show whether the rule blocked the installer during it. Read the rule on every node with the check in step 1 of [Version 2610 and later](#version-2610-and-later) instead. It only reads settings, and it also runs on version 2609 and earlier. If it prints `BLOCK-SET`, the nodes that it names show `Block (1)` or `Warn (6)`, or a GPO that sets `1` or `6`, so the rule blocks the installer there: continue with [Mitigation Details](#mitigation-details). If it prints `NO-BLOCK`, the rule doesn't block the installer now: search for the full error message as described above. For any other result, follow the guidance in that step.
- `WRONG-NODE`: the failed run names a different node. Run the script on the node that it names.
- `NO-FAILED-RUN`: no update is in the failed state, for example because the update was resumed after it failed. Read the rule on every node with the check in step 1 of [Version 2610 and later](#version-2610-and-later) instead.
- `CHECK-INCOMPLETE`: the script couldn't finish, and the rest of the line says why. Don't decide from it: fix what the line names and run the script again. If it keeps printing the same line, contact Microsoft Support with the output of the script. If the line says that the failed update run has no start time or no end time, the script can't tell which events happened during the run, and running it again doesn't help: read the rule on every node with the check in step 1 of [Version 2610 and later](#version-2610-and-later), as for `LOG-DOES-NOT-COVER-RUN`, and include the output of both in a support request.

## Cause
A Windows Defender attack surface reduction rule named: **Block Process Creations originating from PSExec & WMI commands** has been enabled and set to Block (value 1) or Warn (value 6).  It has a rule ID: D1E49AAC-8F56-4280-B9BA-993A6D77406C .

CAU starts the update installer on each node through Windows Management Instrumentation (WMI): the WMI provider host, WmiPrvSE.exe, creates a PowerShell process that runs `InstallMsuFiles.ps1`. In Block mode, the rule stops that process from being created, so the installer never starts and the node fails to update. Warn mode blocks it the same way: in [Warn mode](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-overview#modes-for-asr-rules) the rule is enabled as if in Block mode and only lets a user select Unblock in a notification, and the installer process runs as SYSTEM with no user who could select it. The CAU logs record this as access denied, error 5 (`0x80070005`), as shown in [Other symptoms observed](#other-symptoms-observed).

The [Azure Local security baseline default](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline#view-and-download-security-settings) is Audit (value 2) for this rule.

A table mapping rule names to rule GUIDs is also available [here](https://learn.microsoft.com/defender-endpoint/defender-endpoint-demonstration-attack-surface-reduction-rules#test-files)

## Mitigation Details

The fix depends on your Azure Local version. To find it, run this command on any node and read the second number in `CurrentVersion` (for example, `2610` in a version that starts with `12.2610`). For more information, see [Verify the installation](https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2#step-8-verify-the-installation).

```powershell
Get-SolutionUpdateEnvironment | Format-Table State, CurrentVersion
```

- Version 2609 and earlier: follow [Version 2609 and earlier](#version-2609-and-earlier).
- Version 2610 and later: follow [Version 2610 and later](#version-2610-and-later).

Both paths end when you resume the update.

**Changes:** Resuming the update acts on the whole cluster: it continues like any solution update across every machine in the cluster, one machine at a time.

**Plan for:** Your usual update window.

### Version 2609 and earlier

1. On every node in the cluster, modify the rule from block (value 1) or warn (value 6) to audit (value 2) to prevent it from blocking Azure Local Solution Update installer with this powershell command. The command changes only the node you run it on, and the CAU run installs updates on every node, so any node you skip still blocks the installer:

```powershell
Set-OSConfigDesiredConfiguration -Scenario Defender/Antivirus -Setting ASRBlockProcessCreationFromPSExecAndWMICommands -Value "2"
```

The command prints a line such as `Processed 1 out of 1 settings.`, and it can also recommend a restart. Don't restart the node for that recommendation outside a maintenance window; step 3 checks the result. If the command reports a conflict, or asks you to confirm that it removes something, answer No and contact Microsoft Support.

**Changes:** Sets this rule to Audit (value 2), the Azure Local security baseline default, on the node where you run it. Defender then logs process creation from PSExec and WMI commands on that node as event ID 1122 instead of blocking it.

> [!WARNING]
> This changes a security setting: on each node where you run it, Defender stops blocking process creation from PSExec and WMI commands and only logs it. Agree the change with your security team first. Putting the rule back to Block or Warn makes the update fail again.

2. There are other places that this rule can be enabled, such as [Group policy (GP)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#group-policy "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#group-policy"), [Mobile Device Management (MDM)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#mdm "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#mdm"), Microsoft Defender for Endpoint security settings management, and [Microsoft Configuration Manager](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#microsoft-configuration-manager "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#microsoft-configuration-manager").  You may need to explore these configurations and modify the rule there as well to avoid them overwriting the Azure Local security baseline setting configured in step 1.

    Such a source is usually a policy that also applies to other devices. Change it only for the Azure Local nodes, as in step 2 of [Version 2610 and later](#version-2610-and-later): agree the change with the owner of the policy, record its current setting for this rule and its assignments, and then exclude the nodes from the assignment that sets Block or Warn, or assign the nodes a policy that sets this rule to Audit.

    **Changes:** Stops that source from setting this rule to Block or Warn on the Azure Local nodes. The policy doesn't change for any other device.

3. After you change every node, and any source from step 2, run the check in step 1 of [Version 2610 and later](#version-2610-and-later). It only reads settings, and it also runs on these versions. Continue only when it prints `NO-BLOCK`, which means that it read every node and its Group Policy, and that no node shows `Block (1)` or `Warn (6)`, or a GPO that sets `1` or `6`. `Audit (2)` is the expected value; `Not configured` doesn't block the installer either. You can then [resume the update](https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2#step-7-resume-the-update-if-needed).

    If the check prints `BLOCK-SET`, stop and don't resume the update. A source from step 2 still sets Block or Warn on the nodes that it names. If no such source applies to a node, contact Microsoft Support with the output of the check. For `POLICY-NOT-READ` or `NODE-NOT-CHECKED`, follow step 1 of [Version 2610 and later](#version-2610-and-later).

### Version 2610 and later

Starting with version 2610, this rule is one of the [settings you can't customize](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline#settings-you-cant-customize). `Set-AzsSecurity` rejects a new value for it, and on versions 2610 and 2611 it also refuses to reset it with `-Default`. Changing it any other way, including with `Set-OSConfigDesiredConfiguration`, Group Policy or the registry, isn't supported. The baseline value is Audit (value 2), so a node that has the rule in Block or Warn mode got that value from a source outside Azure Local, such as Group Policy, Mobile Device Management (MDM), Microsoft Defender for Endpoint or Microsoft Configuration Manager.

1. Check the rule on every node: the value Defender applies, whether [drift control](https://learn.microsoft.com/azure/azure-local/concepts/security-features) is on, and whether a Group Policy object (GPO) sets the rule. Run this from one node. It only reads settings:

```powershell
& {
    $nodes = @(); $results = @(); $checked = @(); $notChecked = @(); $blockSet = @(); $notRead = @()
    $ruleId = 'd1e49aac-8f56-4280-b9ba-993a6d77406c'
    $nodes = @((Get-ClusterNode -ErrorAction Stop).Name | Where-Object { $_ })
    if ($nodes.Count -eq 0) {
        Write-Output 'NODE-NOT-CHECKED: the cluster nodes could not be listed.'
        return
    }
    $results = @(Invoke-Command -ComputerName $nodes -ArgumentList $ruleId -ScriptBlock {
        param($ruleId)
        $pref = Get-MpPreference -ErrorAction Stop
        $ids = @($pref.AttackSurfaceReductionRules_Ids)
        $actions = @($pref.AttackSurfaceReductionRules_Actions)
        $action = 'Not configured'
        for ($i = 0; $i -lt $ids.Count; $i++) {
            if ($ids[$i] -eq $ruleId) {
                switch ([int]$actions[$i]) {
                    0 { $action = 'Disabled (0)' }
                    1 { $action = 'Block (1)' }
                    2 { $action = 'Audit (2)' }
                    6 { $action = 'Warn (6)' }
                    default { $action = "Other ($($actions[$i]))" }
                }
            }
        }
        try {
            Import-Module AzureStackOSConfigAgent -ErrorAction Stop 3>$null 4>$null
            $drift = Get-AzsSecurity -FeatureName DriftControl -Local 3>$null 4>$null
            $driftControl = if ($null -eq $drift) { 'Unknown' } else { [string]$drift }
        }
        catch {
            $driftControl = "Unknown: $($_.Exception.Message)"
        }
        try {
            $gpoNames = @{}
            Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_GPO' -ErrorAction Stop | ForEach-Object { $gpoNames[$_.id] = $_.name }
            if ($gpoNames.Count -eq 0) { throw 'no Group Policy results were found on this node' }
            $gpoRows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -Filter "RegistryKey = 'Software\\Policies\\Microsoft\\Windows Defender\\Windows Defender Exploit Guard\\ASR\\Rules'" -ErrorAction Stop |
                Where-Object { $_.ValueName -eq $ruleId -and $_.Precedence -eq 1 })
            $groupPolicy = 'None'
            if ($gpoRows.Count -gt 0) {
                $groupPolicy = ($gpoRows | ForEach-Object {
                    $name = if ($gpoNames.ContainsKey($_.GPOID)) { $gpoNames[$_.GPOID] } else { $_.GPOID }
                    $value = ([System.Text.Encoding]::Unicode.GetString([byte[]]$_.Value)).Trim([char]0)
                    "$($name): $value"
                }) -join '; '
            }
        }
        catch {
            $groupPolicy = "Unknown: $($_.Exception.Message)"
        }
        [pscustomobject]@{ Node = $env:COMPUTERNAME; RuleAction = $action; DriftControl = $driftControl; GroupPolicy = $groupPolicy }
    })
    $checked = @($results | ForEach-Object { $_.PSComputerName })
    $notChecked = @($nodes | Where-Object { $checked -notcontains $_ })
    $blockSet = @($results | Where-Object { $_.RuleAction -in 'Block (1)', 'Warn (6)' -or $_.GroupPolicy -match ': (1|6)(;|$)' } | ForEach-Object { $_.Node })
    $notRead = @($results | Where-Object { $_.GroupPolicy -like 'Unknown*' } | ForEach-Object { $_.Node })
    if ($blockSet.Count -gt 0) { Write-Output "BLOCK-SET: $($blockSet -join ', ')" }
    if ($notRead.Count -gt 0) { Write-Output "POLICY-NOT-READ: $($notRead -join ', ')" }
    if ($notChecked.Count -gt 0) { Write-Output "NODE-NOT-CHECKED: $($notChecked -join ', ')" }
    if ($blockSet.Count + $notRead.Count + $notChecked.Count -eq 0) { Write-Output 'NO-BLOCK' }
    $results | Select-Object Node, RuleAction, DriftControl, GroupPolicy | Format-List
}
```

The command prints its result first, and then one entry for each node, for example:

```text
BLOCK-SET: NODE01

Node         : NODE01
RuleAction   : Block (1)
DriftControl : True
GroupPolicy  : Contoso Server Policy: 1

Node         : NODE02
RuleAction   : Audit (2)
DriftControl : True
GroupPolicy  : None
```

If the check can't connect to a node or read the Defender settings on it, it shows an error for that node, checks the others, and prints `NODE-NOT-CHECKED` with the name of the node. Fix what the error names and run the command again before you continue.

Read the result like this:

- **RuleAction** is the value Defender applies on the node now. **GroupPolicy** names the GPO that sets this rule on the node and the value it sets, for example `Default Domain Policy: 1`; `None` means no GPO sets it. Settings from MDM, Microsoft Defender for Endpoint and Configuration Manager don't appear in this field, so check those in their own consoles. `Unknown` in either field means the check couldn't read that value on the node; RuleAction is still valid. An `Unknown` GroupPolicy field doesn't show that no GPO sets the rule, so the check reports that node in `POLICY-NOT-READ`.
- **DriftControl `True`:** Azure Local keeps this rule's baseline value, Audit (2), in the same registry value that Group Policy writes, and drift control writes it back at its next refresh, within 90 minutes. A GPO that sets Block or Warn writes it again the next time it applies, so the rule can switch between the two values: a node can show `Audit (2)` while a GPO still sets `1` or `6`, and the update can fail on some attempts and not others. Use the GroupPolicy field, not RuleAction alone, to find the nodes a GPO still targets.
- **DriftControl `False`:** nothing writes the baseline value back. A node that shows `Block (1)` or `Warn (6)` keeps it for as long as the source applies it, so every update attempt fails the same way. After you remove a GPO in step 2, the rule shows `Not configured` instead of `Audit (2)`, because removing the GPO deletes the value and drift control doesn't restore it.
- **The first lines** sum up all nodes. `BLOCK-SET` names the nodes that show `Block (1)` or `Warn (6)`, or where GroupPolicy names a GPO that sets `1` or `6`; step 2 fixes them. `POLICY-NOT-READ` names the nodes where GroupPolicy is `Unknown`. `NODE-NOT-CHECKED` names the nodes that the check couldn't reach or read. `NO-BLOCK` means that the check read every node and its Group Policy, and found no `Block (1)` or `Warn (6)` value and no GPO that sets `1` or `6`. Resume the update only after `NO-BLOCK`. If the check prints none of these lines, it stopped before it finished: fix the error that it shows and run it again.

For a node in `POLICY-NOT-READ`, the text after `Unknown:` in its GroupPolicy field is the error from the read. On that node, check that the Group Policy Client service is running (`Get-Service gpsvc`) and that `gpresult /r /scope computer` lists the applied Group Policy objects. Fix what the error names, and then run the check again. Don't resume the update while the GroupPolicy field of a node shows `Unknown`: the check can't show whether a GPO sets Block or Warn on that node, and a GPO that does sets it again at its next refresh. If the read keeps failing, contact Microsoft Support with the output of the check.

2. For each node that shows `Block (1)` or `Warn (6)`, or where GroupPolicy names a GPO that sets `1` or `6`, remove the Block or Warn setting for this rule at the source that sets it: [Group policy (GP)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#group-policy), [Mobile Device Management (MDM)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#mdm), Microsoft Defender for Endpoint security settings management, or [Microsoft Configuration Manager](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#microsoft-configuration-manager). If you skip this step, that source applies Block or Warn again.

    That source is usually a policy that also applies to other devices, so don't remove Block or Warn from the policy itself. Agree the change with the owner of the policy, record its current setting for this rule and its assignments, and then change it only for the Azure Local nodes: exclude the nodes from the assignment that sets Block or Warn, or assign the nodes a policy that sets this rule to Audit or Not configured.

    **Changes:** Stops that source from setting this rule to Block or Warn on the Azure Local nodes. Once the change reaches the nodes, [drift control](https://learn.microsoft.com/azure/azure-local/concepts/security-features) returns the rule to the baseline value, Audit (value 2), at its next refresh, which can take up to 90 minutes, so this step stops the blocking. If drift control is off, the rule is left `Not configured` instead, which also stops the blocking. The policy doesn't change for any other device.

    **Plan for:** The agreement of the policy owner and your security team, because the rule stops blocking on the Azure Local nodes, and the time the policy takes to reach the nodes, for example the next Group Policy refresh or `gpupdate /force` on each node.

> [!WARNING]
> This step stops Defender from blocking process creation from PSExec and WMI commands on the Azure Local nodes; where drift control is on, it logs it instead. On a node where drift control is off, the rule is left [Not configured](https://learn.microsoft.com/defender-endpoint/attack-surface-reduction-rules-overview#modes-for-asr-rules), so Defender neither blocks nor logs process creation from PSExec and WMI commands there until drift control is turned back on. On version 2610 and later this can't be undone with a supported method: Audit is the baseline value for this setting, and Block and Warn aren't supported.

If the change reaches devices other than the Azure Local nodes, put back the setting and assignments you recorded for those devices. Don't put Block or Warn back on the Azure Local nodes: on version 2610 and later neither is a supported value for this rule, and both block the update installer again.

3. After the change from step 2 reaches the nodes, allow up to 90 minutes for drift control to set the rule back to Audit (value 2). Then run the command from step 1 again. Continue only when it prints `NO-BLOCK` and every node shows `Audit (2)`. `NO-BLOCK` also means that no GPO still sets `1` or `6` on any node, so a node that shows `Audit (2)` only because drift control wrote it back after such a GPO last applied doesn't pass. On a node where DriftControl is `False`, expect `Not configured` instead of `Audit (2)`; the rule no longer blocks there either. In Audit mode Defender logs event ID 1122 instead of blocking, so new event ID 1121 entries for rule ID D1E49AAC-8F56-4280-B9BA-993A6D77406C should stop. Then [resume the update](https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2#step-7-resume-the-update-if-needed).

    If the check prints `BLOCK-SET`, stop and don't resume the update. A node that it names is usually still in scope of the source from step 2, so check that source again. If the source no longer applies to the node and it still shows Block or Warn after 90 minutes, contact Microsoft Support with the output of step 1. For `POLICY-NOT-READ` or `NODE-NOT-CHECKED`, follow step 1.

    To return a `Not configured` node to the baseline value, turn drift control back on as described in [Enable drift control](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline#enable-drift-control). You don't need to do it before you resume the update.

    **Changes:** Turns drift control on. Choose the scope: `-Local` changes only the node where you run it, and `-Cluster` changes every node in the cluster. Drift control then also returns every other protected setting that changed while it was off to its baseline or customized value on those nodes, so agree this with your security team first.

### **Additional Notes**
More background information on Defender attack surface reduction rules is available [here](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction"):
You can enable attack surface reduction rules by using any of the following methods:

*   [Mobile Device Management (MDM)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#mdm "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#mdm")
*   [Microsoft Configuration Manager](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#microsoft-configuration-manager "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#microsoft-configuration-manager")
*   [Group policy (GP)](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#group-policy "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#group-policy")
*   [PowerShell](https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#powershell "https://learn.microsoft.com/defender-endpoint/enable-attack-surface-reduction#powershell")


### **Other symptoms observed**
**Note:**  It is not necessary to confirm these other symptoms if you have already confirmed the presence of Microsoft-Windows-Windows Defender event ID 1121 with rule ID: D1E49AAC-8F56-4280-B9BA-993A6D77406C blocking InstallMsuFiles.ps1 during the failed update run.  These symptoms are provided here to lead you to check for the Microsoft-Windows-Windows Defender event ID 1121 as the cause of the issue.

### 0x80070005 (access denied) errors in CAU debug trace

To collect the CAU debug trace, run [`Save-CauDebugTrace`](https://learn.microsoft.com/powershell/module/clusterawareupdating/save-caudebugtrace) on a node with `-FilePath` set to the zip file to create.

```text
[0] 85F4.6FEC::<date><time> : [<date><time>] [ 6]: Fail to launch installer. Error code: 0x80070005
[0] 85F4.6FEC::<date><time> : [<date><time>] [ 6]: Failed to run a hotfix installer. Message: Cannot start hotfix installer on cluster node NODENAME. Program path: %systemroot%\System32\WindowsPowerShell\v1.0\powershell.exe. Parameters: -File $update$. Update path: \\localhost\C$\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\CAUHotfix_All\InstallMsuFiles.ps1. Error code: 0x80070005., ErrorCode: 0x80070005.
```

### 0x80070005 (access denied) errors in CauWmi.log

Each node writes this log to `C:\Windows\System32\LogFiles\ClusterUpdate`, with the date in the file name, for example `CauWmi<date>.log`.

```
[<date><time> 1aa4] +++++ CauRunUpdateInstallerOperation::RunUpdateInstaller 
[<date><time> 1aa4] +++++ CauOperation::MarkInstall 
[<date><time> 1aa4] CauWmiV2!CauOperation::MarkInstall: Set the Install Key
[<date><time> 1aa4] ----- CauOperation::MarkInstall 
[<date><time> 1aa4] CauWmiV2!RunUpdateInstallerHelper::RunUpdateInstaller: Running installer "%systemroot%\System32\WindowsPowerShell\v1.0\powershell.exe". pcszParameters: -File $update$. Update: \\localhost\C$\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\CAUHotfix_All\InstallMsuFiles.ps1
[<date><time> 1aa4] CauWmiV2!RunUpdateInstallerHelper::RunUpdateInstaller: Reg key BypassIntegrityCheck is set to 1. Integrity check will be skipped
[<date><time> 1aa4] CauWmiV2!RunUpdateInstallerHelper::RunUpdateInstaller: Failed to create process. Command line: "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -File "\\localhost\C$\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\CAUHotfix_All\InstallMsuFiles.ps1". Error: 5
[<date><time> 1aa4] +++++ CauOperation::UnmarkInstall 
[<date><time> 1aa4] CauWmiV2!CauOperation::UnmarkInstall: Reset the Install Key
[<date><time> 1aa4] ----- CauOperation::UnmarkInstall 
[<date><time> 1aa4] CauWmiV2!CauRunUpdateInstallerOperation::RunUpdateInstaller: Failed to start the hotfix installer. Installer path: "%systemroot%\System32\WindowsPowerShell\v1.0\powershell.exe". Parameters: -File $update$. Update path: \\localhost\C$\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\CloudMedia\Platform\CAUHotfix_All\InstallMsuFiles.ps1. HRESULT 0x80070005.
[<date><time> 1aa4] +++++ CauOperation::SetComplete 
[<date><time> 1aa4] CauWmiV2!CauOperation::SetComplete: Operation 0x000002BE3140F520 (type= 4) is now completed
[<date><time> 1aa4] ----- CauOperation::SetComplete 
[<date><time> 1aa4] ----- CauRunUpdateInstallerOperation::RunUpdateInstaller 
```

### 0x80070005 (access denied) errors in C:\Windows\Logs\DISM\dism.log

```
<date> <time>, Info         DISM   DISM Manager: PID=13912 TID=14268 Create session event 0x384 for current DISM session and event name is Global\{00000000-0000-0000-0000-000000000000}  - CDISMManager::CheckSessionAndLock
<date> <time>, Info         DISM   DISM Manager: PID=13912 TID=14268 Copying DISM from "C:\Windows\System32\Dism" - CDISMManager::CreateImageSessionFromLocation
<date> <time>, Info         DISM   DISM Manager: PID=13912 TID=14268 No Sandbox was created, DISM running in-place. - CDISMManager::CreateImageSessionFromLocation
<date> <time>, Error        DISM   DismHostLib: PID=13912 TID=14268 Failed to create dismhost.exe servicing process. - DismCreateObjectInHostFromCLSID(hr:0x80070005)
<date> <time>, Error        DISM   DISM Manager: PID=13912 TID=14268 Failed to create Dism Image Session in host. - CDISMManager::LoadRemoteImageSession(hr:0x80070005)
<date> <time>, Warning      DISM   DISM Manager: PID=13912 TID=14268 A problem occurred loading the image session. Retrying...  - CDISMManager::CreateImageSession(hr:0x80070005)
<date> <time>, Info         DISM   DISM Manager: PID=13912 TID=14268 Copying DISM from "C:\Windows\System32\Dism" - CDISMManager::CreateImageSessionFromLocation
<date> <time>, Info         DISM   DISM Manager: PID=13912 TID=14268 No Sandbox was created, DISM running in-place. - CDISMManager::CreateImageSessionFromLocation
<date> <time>, Error        DISM   DismHostLib: PID=13912 TID=14268 Failed to create dismhost.exe servicing process. - DismCreateObjectInHostFromCLSID(hr:0x80070005)
<date> <time>, Error        DISM   DISM Manager: PID=13912 TID=14268 Failed to create Dism Image Session in host. - CDISMManager::LoadRemoteImageSession(hr:0x80070005)
<date> <time>, Error        DISM   DISM Manager: PID=13912 TID=14268 Failed to load the image session from location: C:\Windows\System32\Dism - CDISMManager::CreateImageSession(hr:0x80070005)
<date> <time>, Error        DISM   API: PID=13912 TID=14268 m_pDismManager->CreateImageSession failed - CDismCore::CacheImageSession(hr:0x80070005)
<date> <time>, Error        DISM   API: PID=13912 TID=14268 InternalExecute failed - CBaseCommandObject::Execute(hr:0x80070005)
<date> <time>, Error        DISM   API: PID=13912 TID=14216 CAttachPathCommandObject failed - DismOpenSessionInternal(hr:0x80070005)
```


---
