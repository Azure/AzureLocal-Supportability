# Update Fails Due to Arc Agent Install Failure

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Component</th>
    <td><strong>Arc Agent</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Update</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td><strong>Arc Agent versions below 1.62</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Critical</strong> (the update can't complete)</td>
  </tr>
</table>

## Overview

Azure Local update may fail during Arc agent installation due to a file locking issue. The Arc agent installer may encounter problems when trying to lock the existing `azcmagent.log` file under `C:\ProgramData\AzureConnectedMachineAgent\Log`, preventing it from completing successfully.

> **Note:** This issue only affects Arc agent versions below 1.62. If you are running Arc agent 1.62 or later, this issue does not apply.

### Check your Arc Agent version

Run the following command on each node to confirm the installed Arc Agent version:

```powershell
azcmagent version
```

If the version is **1.62 or later**, this issue does not apply and you do not need to follow the steps below.

## Symptoms

- Solution update fails during Arc agent installation step.
- Arc agent install logs indicate a lockdown or file access issue.

**Diagnosing the issue:**

Check `C:\ImageComposition\ArcAgent\arcInstallLog.txt` on the affected node(s) for errors referencing a lockdown or inability to access the log file.

**Observable behaviors:**

- Update does not progress past the Arc agent installation phase.
- The `arcInstallLog.txt` file on one or more nodes contains lockdown-related errors.

## Resolution

### Prerequisites

- Remote PowerShell access or local console access to the affected cluster node(s).

### Step 1: Find the affected nodes

Run this in PowerShell as an administrator on every node in the cluster. It reads the node's Arc agent version and its Arc agent install log, and prints `LOG_LOCKED` on a node that has this issue. This step changes nothing.

```powershell
& {
    $installLog = 'C:\ImageComposition\ArcAgent\arcInstallLog.txt'
    $agentLog = 'C:\ProgramData\AzureConnectedMachineAgent\Log\azcmagent.log'
    $agent = 'C:\Program Files\AzureConnectedMachineAgent\azcmagent.exe'
    $version = $null
    if (Test-Path -LiteralPath $agent) { $version = ("$((Get-Item -LiteralPath $agent).VersionInfo.ProductVersion)" -replace '^(\d+\.\d+).*$', '$1') -as [version] }
    if ($version -and $version -ge [version]'1.62') { 'LOG_OK'; 'Arc agent version {0} is not affected.' -f $version; return }
    if (-not (Test-Path -LiteralPath $installLog)) { 'LOG_OK'; 'There is no Arc agent install log on this node.'; return }
    try {
        $hits = @(Select-String -LiteralPath $installLog -Pattern 'lockdown' -SimpleMatch -ErrorAction Stop)
    } catch {
        'LOG_CHECK_FAILED'
        "Couldn't read the Arc agent install log: $($_.Exception.Message)"
        return
    }
    if ($hits.Count -eq 0) { 'LOG_OK'; 'The Arc agent install log has no lockdown error.'; return }
    if (-not (Test-Path -LiteralPath $agentLog)) { 'LOG_OK'; 'The install log has a lockdown error, but there is no azcmagent.log on this node to move.'; return }
    'LOG_LOCKED'
    'Arc agent version: {0}; lockdown errors in the install log: {1}' -f $(if ($version) { $version } else { 'unknown' }), $hits.Count
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `LOG_LOCKED` | The node has this issue: its Arc agent is older than 1.62, or its version couldn't be read, and its install log has the lockdown error. | Do [Step 2](#step-2-move-the-existing-log-file) on this node. |
| `LOG_OK` | The node doesn't have this issue, or there's no log file to move. | Nothing to do on this node. |
| `LOG_CHECK_FAILED` | The check couldn't read the install log. | Fix the error it prints, for example by running PowerShell as an administrator, and run the check again. |

### Step 2: Move the existing log file

Move the `azcmagent.log` file to a backup location outside of the `C:\ProgramData\AzureConnectedMachineAgent` directory. This allows the Arc agent installer to create a fresh log file without encountering the locking issue.

Run this in PowerShell as an administrator on every node in the cluster. It runs the Step 1 check first and moves the file only on a node where that check finds the issue; on any other node it prints `LOG_OK` and changes nothing.

**Changes:** on a node with this issue, moves the Arc agent's log file to `C:\ArcAgentLogBackup`. The Arc agent creates a new log file the next time it writes one. Workloads are not affected. To undo, move the file back.

```powershell
& {
    $installLog = 'C:\ImageComposition\ArcAgent\arcInstallLog.txt'
    $agentLog = 'C:\ProgramData\AzureConnectedMachineAgent\Log\azcmagent.log'
    $agent = 'C:\Program Files\AzureConnectedMachineAgent\azcmagent.exe'
    $version = $null
    if (Test-Path -LiteralPath $agent) { $version = ("$((Get-Item -LiteralPath $agent).VersionInfo.ProductVersion)" -replace '^(\d+\.\d+).*$', '$1') -as [version] }
    if ($version -and $version -ge [version]'1.62') { 'LOG_OK'; 'Arc agent version {0} is not affected.' -f $version; return }
    if (-not (Test-Path -LiteralPath $installLog)) { 'LOG_OK'; 'There is no Arc agent install log on this node.'; return }
    try {
        $hits = @(Select-String -LiteralPath $installLog -Pattern 'lockdown' -SimpleMatch -ErrorAction Stop)
    } catch {
        'LOG_CHECK_FAILED'
        "Couldn't read the Arc agent install log: $($_.Exception.Message)"
        return
    }
    if ($hits.Count -eq 0) { 'LOG_OK'; 'The Arc agent install log has no lockdown error.'; return }
    if (-not (Test-Path -LiteralPath $agentLog)) { 'LOG_OK'; 'The install log has a lockdown error, but there is no azcmagent.log on this node to move.'; return }
    $backup = 'C:\ArcAgentLogBackup'
    $name = 'azcmagent-{0}.log' -f (Get-Date).ToUniversalTime().ToString('yyyyMMddHHmmss', [Globalization.CultureInfo]::InvariantCulture)
    try {
        New-Item -ItemType Directory -Path $backup -Force -ErrorAction Stop | Out-Null
        Move-Item -LiteralPath $agentLog -Destination (Join-Path $backup $name) -ErrorAction Stop
    } catch {
        'LOG_MOVE_FAILED'
        "Couldn't move the log file: $($_.Exception.Message)"
        return
    }
    if (Test-Path -LiteralPath (Join-Path $backup $name)) { 'LOG_MOVED'; 'Moved to {0}' -f (Join-Path $backup $name) } else { 'LOG_MOVE_UNCONFIRMED' }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `LOG_MOVED` | The file is now in `C:\ArcAgentLogBackup`. The agent may create a new `azcmagent.log` right away, which is expected. | Run this on the remaining nodes, then go to [Step 3](#step-3-retry-the-update). |
| `LOG_OK` | This node doesn't have the issue, or there's no log file to move. Nothing was changed. | Run this on the remaining nodes, then go to [Step 3](#step-3-retry-the-update). |
| `LOG_MOVE_FAILED` | The file couldn't be moved, for example because it's in use. | Stop here and contact Microsoft Support. |
| `LOG_MOVE_UNCONFIRMED` | The move reported no error, but the backup file isn't there. | Stop here and contact Microsoft Support. |
| `LOG_CHECK_FAILED` | The check couldn't read the install log. | Fix the error it prints and run this again. |

### Step 3: Retry the update

**Operator action.** After Step 2 prints `LOG_MOVED` or `LOG_OK` on every node, retry the update from the cluster's **Updates** page in the Azure portal. Done when the update shows as in progress in the Azure portal and passes the Arc agent installation step.

### Step 4: Verify the fix

Check the overall update state. This step changes nothing.

```powershell
Get-SolutionUpdate | Format-Table DisplayName, Version, State -AutoSize
```

The fix worked when **State** is `Installing` or `Installed`, not `InstallationFailed`. **State** shows only the overall update state, not the step the update is on.

While the update is `Installing`, run this to list the steps that are in progress. It follows the pattern in [About update phases](https://learn.microsoft.com/azure/azure-local/update/update-phases-23h2). The Arc agent installation step should finish and drop off the list as the update moves on. This step changes nothing.

```powershell
& {
    $runs = @(Get-SolutionUpdate | Where-Object State -eq 'Installing' | Get-SolutionUpdateRun | Where-Object State -eq 'InProgress')
    if ($runs.Count -eq 0) { 'NO_UPDATE_RUN_IN_PROGRESS'; return }
    $show = {
        param($steps)
        foreach ($step in $steps) {
            if ($step.Status -eq 'InProgress') { '{0}: {1} (started {2} UTC)' -f $step.Name, $step.Description, $step.StartTimeUtc }
            if ($step.Steps) { & $show $step.Steps }
        }
    }
    foreach ($run in $runs) { & $show $run.Progress.Steps }
}
```

`NO_UPDATE_RUN_IN_PROGRESS` means no update is installing right now; check **State** with the first command.

Then run `azcmagent version` on each node. A version of 1.62 or later is expected to include the fix for this issue, so it shouldn't occur again. If `azcmagent version` still reports a version below 1.62, this issue can occur again on the next update; if it does, follow this article again. If the retry in Step 3 fails at the same step again, contact Microsoft Support.

---
