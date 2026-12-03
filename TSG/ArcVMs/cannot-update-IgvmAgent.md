# Symptoms    
When you update your Azure Local instance (for example, to the 2505 release), the update fails with one of the following errors:

```
Could not update IgvmAgent on physical node Exception: Unable to create a new version folder with in 10 tries.
```
```
Could not update IgvmAgent on physical node Exception: Cannot remove item C:\CloudContent\IgvmAgent\_v2\AszIgvmAgent.exe: Access to the path ‘C:\CloudContent\IgvmAgent_v2\AszIgvmAgent.exe’ is denied.
```
Note, in the sample error message, _v2 refers to a version 2, which in practice can be v*, * range between 1 and 10.

IgvmAgent is a pair of Windows services, IGVmAgent and IGVmSystem, that runs on every machine in your Azure Local instance. The update installs a new copy of it on each machine. Until you resolve this issue, the update can't continue.

# Issue Validation
      
Ensure the error message you notice matches one of the above error messages.

Then check the IgvmAgent version folders on each machine. Run this block in an administrator Windows PowerShell console on each machine in your Azure Local instance. Paste the whole block at once. It only reads: it opens files read-only to see whether another process holds them, and changes nothing. Each file is held for an instant without sharing, so don't run it while an IgvmAgent update or the action plan in step 2 is running.

```powershell
& {
    $cap = 10
    $key = 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery'
    try {
        if (-not (Test-Path -LiteralPath $key)) {
            Write-Output "IGVM_AGENT_NOT_INSTALLED: $env:COMPUTERNAME has no IgvmAgent installation record, so there is nothing to check on this machine."
            return
        }
        $rec    = Get-ItemProperty -LiteralPath $key -ErrorAction Stop
        $parent = [string]$rec.IgvmParentPath
        $active = ([string]$rec.IgvmInstallationPath).TrimEnd('\')
        if (-not $parent -or -not (Test-Path -LiteralPath $parent)) {
            Write-Output "IGVM_AGENT_NOT_INSTALLED: $env:COMPUTERNAME has no IgvmAgent folder, so there is nothing to check on this machine."
            return
        }
        $used   = @(1..$cap | ForEach-Object { Join-Path $parent "_v$_" } | Where-Object { Test-Path -LiteralPath $_ })
        $free   = $cap - $used.Count
        $old    = @(Get-ChildItem -LiteralPath $parent -Directory -Force -ErrorAction Stop | Where-Object { $_.FullName.TrimEnd('\') -ne $active })
        $locked = @()
        foreach ($d in $old) {
            foreach ($f in @(Get-ChildItem -LiteralPath $d.FullName -File -Recurse -Force -ErrorAction Stop)) {
                try {
                    $stream = [System.IO.File]::Open($f.FullName, 'Open', 'Read', 'None')
                    $stream.Dispose()
                }
                catch [System.IO.IOException] {
                    $locked += $f.FullName
                }
            }
        }
        $svc   = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='IGVmAgent' OR Name='IGVmSystem'" -ErrorAction Stop)
        $svcOk = ($svc.Count -eq 2) -and ($active -ne '') -and (@($svc | Where-Object { $_.State -ne 'Running' -or $_.PathName -notlike "*$active\*" }).Count -eq 0)
    }
    catch {
        Write-Output "IGVM_CHECK_FAILED: the check could not finish on $env:COMPUTERNAME, so the result is unknown. $($_.Exception.Message)"
        return
    }
    if ($free -le 0) {
        Write-Output "IGVM_VERSION_SLOTS_EXHAUSTED: all $cap version folders (_v1 to _v$cap) exist on $env:COMPUTERNAME. The next IgvmAgent update fails with 'Unable to create a new version folder with in $cap tries.'"
    } elseif ($locked.Count -gt 0) {
        Write-Output "IGVM_OLD_FOLDER_LOCKED: $($locked.Count) file(s) in old version folders on $env:COMPUTERNAME are open in another process, so the update can't remove them. Restarting the machine releases them."
    } elseif (-not $svcOk) {
        Write-Output "IGVM_AGENT_SERVICE_NOT_RUNNING: the IGVmAgent and IGVmSystem services on $env:COMPUTERNAME are missing, stopped, or not running from the current version folder."
    } elseif ($old.Count -gt 0) {
        Write-Output "IGVM_OLD_FOLDERS_PRESENT: $($old.Count) old folder(s) remain on $env:COMPUTERNAME. $free of $cap version folders are still free."
    } else {
        Write-Output "IGVM_AGENT_HEALTHY: $env:COMPUTERNAME runs IgvmAgent from one version folder, $free of $cap version folders are free, and both services are running."
    }
    Write-Output "Current version folder: $active"
    Write-Output "Version folders in use: $($used.Count) of $cap"
    foreach ($d in $old) { Write-Output "Old folder: $($d.FullName)" }
    foreach ($f in $locked) { Write-Output "Open file: $f" }
    foreach ($s in $svc) { Write-Output ("Service {0}: {1}, {2}" -f $s.Name, $s.State, $s.PathName) }
}
```

The first line of the output names the result:

| First line starts with | What it means |
| --- | --- |
| `IGVM_VERSION_SLOTS_EXHAUSTED` | All ten version folders exist on this machine. The update fails with the first error above until the old folders are removed. Follow the mitigation. |
| `IGVM_OLD_FOLDER_LOCKED` | Old version folders hold files that another process has open, so the update can't remove them. Follow the mitigation. |
| `IGVM_AGENT_SERVICE_NOT_RUNNING` | The IgvmAgent services are missing or stopped. A failed IgvmAgent update leaves this state: the machine where the update failed has no IgvmAgent services, and machines it already updated have them stopped. Follow the mitigation. |
| `IGVM_OLD_FOLDERS_PRESENT` | Old version folders remain, but free version folders are left. Not a failure yet; the mitigation removes them. |
| `IGVM_AGENT_HEALTHY` | This machine isn't affected. |
| `IGVM_AGENT_NOT_INSTALLED` | IgvmAgent isn't installed on this machine, so nothing was checked. |
| `IGVM_CHECK_FAILED` | The check couldn't read the folders or services, so the result is unknown. Run the block again in an administrator console. |

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The check above prints `IGVM_VERSION_SLOTS_EXHAUSTED` on the machine where the update failed and `IGVM_AGENT_SERVICE_NOT_RUNNING` on the machines it already updated. On the machine where the action plan ran, `Get-ActionPlanInstance -ActionPlanInstanceId <action plan ID> -EceClient (Create-EceClusterServiceClient)` returns `Status` `Failed`, and its `ProgressAsXml` holds the error text. |
| Azure portal | absent | Not characterized. |
| Windows event logs | not-evident | Scope checked: every Windows event log on every machine, for the minutes the failed update ran. No event holds the error text. The System, Security and `Microsoft-Windows-IGVmAgent/Operational` logs only record the IGVmAgent and IGVmSystem services stopping, being installed again, and starting (for example, provider `Service Control Manager`, Event ID 7036 and 7045), which a successful IgvmAgent update also does. |
| Cluster logs (`Get-ClusterLog`) | not-evident | Scope checked: the failover clustering diagnostic log, which `Get-ClusterLog` renders, on every machine, for the minutes the failed update ran. It has no entry about IgvmAgent, because the IgvmAgent services aren't cluster resources. |
| Windows Failover Cluster Manager | not-evident | Scope checked: every machine, during and after the failed update. All machines stayed up, no role or resource changed state, and no failover clustering warning or error was logged, because the IgvmAgent services aren't cluster roles or resources. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | not-evident | Scope checked: the deployment, update and observability log folders on every machine (`C:\CloudDeployment`, `C:\MASLogs`, `C:\Observability`, `$env:LocalRootFolderPath\MASLogs`) and the cluster shared volumes on the machine that runs the orchestrator. No file written during or after the failed update holds the error text, because the action plan keeps it only in its own record, shown in the PowerShell row. |

# Cause
This occurs because there is an underlying issue with removing certain folders. Each IgvmAgent update removes the old version folders it can, installs the agent into the first free folder from `_v1` to `_v10`, and then removes the previous folder. If a process still holds files in an old folder, that folder stays. When all ten folders exist, the update fails with the first error.

The 2506 release changed the second error so that it's logged as a warning and no longer stops the update. It didn't change the limit of ten version folders, so the first error can still occur on later releases when old version folders can't be removed.

A failed IgvmAgent update removes the IgvmAgent services on the machine where it failed and leaves them stopped on the machines it already updated, until the mitigation below reinstalls the agent.

# Mitigation Details

If you encounter any of the above errors, perform the following steps to resolve the issue:

1. [Required] Restart Azure Local instance (all the machines in your Azure Local instance). Restart the machines one at a time, as described in [Suspend and resume Azure Local machines for maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance): suspending a machine moves its running VMs to the other machines, and before you restart the next machine, wait until the restarted machine is back up in the cluster and storage repair has finished. A restart releases the files that are held in the old version folders. After the restarts, Azure Local can start a "Check System Update readiness" run; the action plan in step 2 can't start until that run finishes, which can take about 30 minutes.
2. [Optional] Run IGVM Agent update plan.
   - Log in into one of the nodes instances and open a Powershell admin console.
   - Create an ECE Cluster service by running: ```$ececlient = Create-EceClusterServiceClient```
   - Run update action plan for IGVM Agent by running: ```$guid = Invoke-ActionPlanInstance -RolePath IgvmAgentDeployment -ActionType DeployIgvmAgent -EceClient:$ececlient```
   - Monitor the action plan until it succeeds by running: ```Start-MonitoringActionplanInstanceToComplete $guid```
3. [Required] Verify the fix. Run this block in an administrator Windows PowerShell console on each machine. It only reads and changes nothing.

   ```powershell
   & {
       $key = 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery'
       try {
           if (-not (Test-Path -LiteralPath $key)) {
               Write-Output "IGVM_AGENT_NOT_INSTALLED: $env:COMPUTERNAME has no IgvmAgent installation record, so there is nothing to verify on this machine."
               return
           }
           $rec    = Get-ItemProperty -LiteralPath $key -ErrorAction Stop
           $active = ([string]$rec.IgvmInstallationPath).TrimEnd('\')
           $old    = @(Get-ChildItem -LiteralPath ([string]$rec.IgvmParentPath) -Directory -Force -ErrorAction Stop | Where-Object { $_.FullName.TrimEnd('\') -ne $active })
           $svc    = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='IGVmAgent' OR Name='IGVmSystem'" -ErrorAction Stop)
           $good   = @($svc | Where-Object { $_.State -eq 'Running' -and $active -ne '' -and $_.PathName -like "*$active\*" })
       }
       catch {
           Write-Output "IGVM_VERIFY_FAILED: the check could not finish on $env:COMPUTERNAME, so the result is unknown. $($_.Exception.Message)"
           return
       }
       if ($good.Count -eq 2 -and $old.Count -eq 0) {
           Write-Output "IGVM_AGENT_FIXED: $env:COMPUTERNAME runs both IgvmAgent services from $active, and no old version folders remain."
       } else {
           Write-Output "IGVM_AGENT_NOT_FIXED: $env:COMPUTERNAME has $($good.Count) of 2 IgvmAgent services running from the current version folder, and $($old.Count) old version folder(s)."
           foreach ($d in $old) { Write-Output "Old folder: $($d.FullName)" }
           foreach ($s in $svc) { Write-Output ("Service {0}: {1}, {2}" -f $s.Name, $s.State, $s.PathName) }
       }
   }
   ```

   The fix worked when every machine prints `IGVM_AGENT_FIXED` (or `IGVM_AGENT_NOT_INSTALLED` on a machine without IgvmAgent). If a machine prints `IGVM_AGENT_NOT_FIXED` and lists an old folder that's no longer open, run the action plan in step 2 again; a second run removes an old folder that the first run left. If the services still aren't running, run step 2 again before you resume the update.
4. [Required] Resume Azure Local update (repeat steps to update your Azure Local instance).

Alternately, if you're updating to 2505, you can skip 2505 and update your Azure Local instance directly to 2506 or later, which no longer stops on the second error. The first error can still occur on later releases; if it does, use the steps above.

# Escalation

Contact Microsoft support if, after you complete the steps above, the check in Issue Validation still prints `IGVM_VERSION_SLOTS_EXHAUSTED` or `IGVM_OLD_FOLDER_LOCKED` on a machine, or the action plan in step 2 fails again. Include the output of both blocks from every machine and the error message from the action plan.
