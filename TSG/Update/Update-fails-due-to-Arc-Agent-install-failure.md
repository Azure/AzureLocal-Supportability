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

Run the following command on the affected node(s) to confirm the installed Arc Agent version:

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

### Step 1: Diagnose the issue

Review the Arc agent install log on each affected node to confirm the lockdown error.

```powershell
Get-Content "C:\ImageComposition\ArcAgent\arcInstallLog.txt" | Select-String -Pattern "lockdown"
```

### Step 2: Move the existing log file

Move the `azcmagent.log` file to a backup location outside of the `C:\ProgramData\AzureConnectedMachineAgent` directory. This allows the Arc agent installer to create a fresh log file without encountering the locking issue. Run this on each affected node.

**Changes:** moves the Arc agent's log file to `C:\ArcAgentLogBackup`. The Arc agent creates a new log file the next time it writes one. Workloads are not affected. To undo, move the file back.

```powershell
& {
    $log = 'C:\ProgramData\AzureConnectedMachineAgent\Log\azcmagent.log'
    $backup = 'C:\ArcAgentLogBackup'
    if (-not (Test-Path -LiteralPath $log)) { 'LOG_NOT_PRESENT'; return }
    New-Item -ItemType Directory -Path $backup -Force | Out-Null
    $name = 'azcmagent-{0}.log' -f (Get-Date).ToUniversalTime().ToString('yyyyMMddHHmmss', [Globalization.CultureInfo]::InvariantCulture)
    Move-Item -LiteralPath $log -Destination (Join-Path $backup $name) -ErrorAction Stop
    if (Test-Path -LiteralPath (Join-Path $backup $name)) { 'LOG_MOVED' } else { 'LOG_MOVE_UNCONFIRMED' }
}
```

`LOG_MOVED` means the file is now in `C:\ArcAgentLogBackup`; the agent may create a new `azcmagent.log` right away, which is expected. `LOG_NOT_PRESENT` means there was no log file to move. If `Move-Item` reports that the file is in use, or the output is `LOG_MOVE_UNCONFIRMED`, stop and contact Microsoft Support.

### Step 3: Retry the update

**Operator action.** After the log file is moved on every affected node, retry the update from the cluster's **Updates** page in the Azure portal. Done when the update shows as in progress in the Azure portal and passes the Arc agent installation step.

### Step 4: Verify the fix

Check the update state. This step changes nothing.

```powershell
Get-SolutionUpdate | Format-Table DisplayName, Version, State -AutoSize
```

The update should no longer stop at the Arc agent installation step. Then run `azcmagent version` on each node: the agent should be at version 1.62 or later, so the issue does not apply again. If the update fails at the same step again, run the step 1 check again and contact Microsoft Support if the lockdown error is still logged.

---
