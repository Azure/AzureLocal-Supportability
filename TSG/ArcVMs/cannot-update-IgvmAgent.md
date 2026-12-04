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

Then check the IgvmAgent version folders on each machine. Run this block in an administrator Windows PowerShell console on each machine in your Azure Local instance. Paste the whole block at once. It changes nothing. For each file in an old version folder it asks Windows only for permission to delete the file, without deleting it, and closes the request at once; that request fails only when another process holds the file open without allowing deletion. It also lists programs running from an old version folder, because a running program can't be deleted either. Either one stops the update from removing the folder. Don't run it while an IgvmAgent update or the action plan in step 2 is running.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $cap = 10
    $key = 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery'
    try {
        try {
            $null = Get-Item -LiteralPath $key
        }
        catch [System.Management.Automation.ItemNotFoundException] {
            Write-Output "IGVM_AGENT_NOT_INSTALLED: $env:COMPUTERNAME has no IgvmAgent installation record."
            return
        }
        $rec    = Get-ItemProperty -LiteralPath $key
        $parent = [string]$rec.IgvmParentPath
        $active = ([string]$rec.IgvmInstallationPath).TrimEnd('\')
        if (-not $parent) {
            Write-Output "IGVM_AGENT_NOT_INSTALLED: the IgvmAgent installation record on $env:COMPUTERNAME names no IgvmAgent folder."
            return
        }
        try {
            $folders = @(Get-ChildItem -LiteralPath $parent -Directory -Force)
        }
        catch [System.Management.Automation.ItemNotFoundException] {
            Write-Output "IGVM_AGENT_NOT_INSTALLED: the IgvmAgent folder $parent doesn't exist on $env:COMPUTERNAME."
            return
        }
        $slots  = @(1..$cap | ForEach-Object { "_v$_" })
        $used   = @($folders | Where-Object { $slots -contains $_.Name })
        $free   = $cap - $used.Count
        $old    = @($folders | Where-Object { $_.FullName.TrimEnd('\') -ne $active })
        $locked = @()
        $procs  = @(Get-CimInstance -ClassName Win32_Process | Where-Object { $_.ExecutablePath })
        foreach ($d in $old) {
            $locked += @($procs | Where-Object { $_.ExecutablePath -like ($d.FullName + '\*') } | ForEach-Object { $_.ExecutablePath })
            foreach ($f in @(Get-ChildItem -LiteralPath $d.FullName -File -Recurse -Force)) {
                try {
                    # Ask only for delete access: this fails only when a process holds the file without allowing deletion.
                    $stream = [System.IO.FileStream]::new($f.FullName, [System.IO.FileMode]::Open, [System.Security.AccessControl.FileSystemRights]::Delete, [System.IO.FileShare]'ReadWrite, Delete', 4096, [System.IO.FileOptions]::None)
                    $stream.Dispose()
                }
                catch [System.IO.IOException] {
                    $ioError = $_.Exception
                    while ($ioError -and -not ($ioError -is [System.IO.IOException])) { $ioError = $ioError.InnerException }
                    # Only a sharing violation (0x80070020) means another process holds the file; rethrow any other I/O error.
                    if ($ioError.HResult -ne -2147024864) { throw }
                    $locked += $f.FullName
                }
            }
        }
        $svc   = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='IGVmAgent' OR Name='IGVmSystem'")
        $svcOk = ($svc.Count -eq 2) -and ($active -ne '') -and (@($svc | Where-Object { $_.State -ne 'Running' -or $_.PathName -notlike "*$active\*" }).Count -eq 0)
    }
    catch {
        Write-Output "IGVM_CHECK_FAILED: the check could not finish on $env:COMPUTERNAME, so the result is unknown. $($_.Exception.Message)"
        return
    }
    if ($locked.Count -gt 0) {
        Write-Output "IGVM_OLD_FOLDER_LOCKED: $($locked.Count) file(s) in old version folders on $env:COMPUTERNAME are in use (a running program, or open in a process that doesn't allow deleting them), so the update can't remove those folders. $($used.Count) of $cap version folders are in use."
    } elseif ($free -le 0) {
        Write-Output "IGVM_VERSION_SLOTS_EXHAUSTED: all $cap version folders (_v1 to _v$cap) exist on $env:COMPUTERNAME, and no process blocks deleting the old ones. The next IgvmAgent update must remove an old folder before it can install."
    } elseif (-not $svcOk) {
        Write-Output "IGVM_AGENT_SERVICE_NOT_RUNNING: the IGVmAgent and IGVmSystem services on $env:COMPUTERNAME are missing, stopped, or not running from the current version folder. $($used.Count) of $cap version folders are in use."
    } elseif ($old.Count -gt 0) {
        Write-Output "IGVM_OLD_FOLDERS_PRESENT: $($old.Count) old folder(s) remain on $env:COMPUTERNAME, and no process blocks deleting them. $free of $cap version folders are still free."
    } else {
        Write-Output "IGVM_AGENT_HEALTHY: $env:COMPUTERNAME runs IgvmAgent from one version folder, $free of $cap version folders are free, and both services are running."
    }
    Write-Output "Current version folder: $active"
    Write-Output "Version folders in use: $($used.Count) of $cap"
    foreach ($d in $old) { Write-Output "Old folder: $($d.FullName)" }
    foreach ($f in $locked) { Write-Output "File held open: $f" }
    foreach ($s in $svc) { Write-Output ("Service {0}: {1}, {2}" -f $s.Name, $s.State, $s.PathName) }
}
```

The first line of the output names the result:

| First line starts with | What it means |
| --- | --- |
| `IGVM_OLD_FOLDER_LOCKED` | Files in old version folders are in use (a running program, or open in a process that doesn't allow deleting them), so the update can't remove those folders; when all ten folders are in use, the update fails with the first error above. Follow the mitigation, including the restart in step 1 for this machine. |
| `IGVM_VERSION_SLOTS_EXHAUSTED` | All ten version folders exist, but no open file or running program blocks deleting the old ones. The next IgvmAgent update tries to remove them first. Skip the restart in step 1 for this machine and run step 2, unless the update or step 2 failed on this machine with the second error (its `Service` lines name a different folder from its `Current version folder` line); then restart it as step 1 says. |
| `IGVM_AGENT_SERVICE_NOT_RUNNING` | The IgvmAgent services are missing or stopped. A failed IgvmAgent update leaves this state. After the first error, the machine where the update failed has no IgvmAgent services, and machines it already updated have them stopped. After the second error, the machine where the update failed has both services installed in a new version folder and stopped: its `Service` lines name a different folder from its `Current version folder` line, which is the folder the update couldn't remove. Follow the mitigation; that machine needs the restart in step 1. |
| `IGVM_OLD_FOLDERS_PRESENT` | Old version folders remain, no process blocks deleting them, and free version folders are left. Not a failure yet; step 2 removes them. |
| `IGVM_AGENT_HEALTHY` | This machine isn't affected. |
| `IGVM_AGENT_NOT_INSTALLED` | This machine has no IgvmAgent installation record or folder, so nothing was checked. IgvmAgent runs on every machine, so this is unexpected on a machine whose update reports the errors above: don't continue; contact Microsoft support. |
| `IGVM_CHECK_FAILED` | The check couldn't read the folders or services, so the result is unknown. Run the block again in an administrator console; if it fails again, contact Microsoft support with its message. |

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | After the first error, the check above prints `IGVM_OLD_FOLDER_LOCKED` on the machine where the update failed while a process still holds the old files (`IGVM_VERSION_SLOTS_EXHAUSTED` once nothing holds them), and `IGVM_AGENT_SERVICE_NOT_RUNNING` on the machines the update already changed. After the second error, it usually prints `IGVM_AGENT_SERVICE_NOT_RUNNING` on the machine where the update failed (`IGVM_VERSION_SLOTS_EXHAUSTED` or `IGVM_OLD_FOLDER_LOCKED` when all ten folders are then in use), with `Service` lines that name a different folder from the `Current version folder` line. On the machine where the action plan ran, `Get-ActionPlanInstance -ActionPlanInstanceId <action plan ID> -EceClient (Create-EceClusterServiceClient)` returns `Status` `Failed`, and its `ProgressAsXml` holds the error text. |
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

A failed IgvmAgent update leaves the IgvmAgent services stopped or missing until the mitigation below reinstalls the agent. After the first error, the machine where the update failed has no IgvmAgent services, and the machines it already updated have them stopped. After the second error, the machine where the update failed has both services installed in the new version folder but stopped, and its installation record still names the folder that couldn't be removed. Windows reports "Access to the path is denied" when it can't delete a file that is mapped into memory, for example a program file that another process has loaded; the check can't detect that, and a restart releases it.

# Mitigation Details

If you encounter any of the above errors, perform the following steps to resolve the issue:

1. [Required on each machine where the check printed `IGVM_OLD_FOLDER_LOCKED`, and on each machine where the update or step 2 failed with the second error] Restart that machine. A restart releases the files held in the old version folders. Restart a machine where the update or step 2 failed with the second error whatever the check prints: on that machine the check's `Service` lines name a different folder from its `Current version folder` line. If you can't tell which machine that was, restart each machine, one at a time. Other machines don't need a restart. If step 2 later fails with the first error, restart the machines where the check prints `IGVM_OLD_FOLDER_LOCKED` or `IGVM_VERSION_SLOTS_EXHAUSTED`, then run step 2 once more. If step 2 fails with the second error, restart the machine where it failed (its `Service` lines name a different folder from its `Current version folder` line), then run step 2 once more. If step 2 still fails after those restarts, see Escalation. After a restart, Azure Local can start a "Check System Update readiness" run; the action plan in step 2 can't start until that run finishes, which can take about 30 minutes.
   - **Instance with two or more machines:** restart the machines one at a time, as described in [Suspend and resume Azure Local machines for maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Suspending a machine moves its running VMs to the other machines. If the suspend fails or a VM can't move, stop: don't restart that machine until you've resolved why the workloads couldn't move. Before you restart the next machine, wait until the restarted machine is back up in the cluster and storage repair has finished.

     **Changes:** restarts the machine; its VMs move to other machines and back. It doesn't change IgvmAgent, its folders, or any setting.

     **Plan for:** less capacity while each machine is suspended and restarts, and the storage repair after each restart.
   - **Single-machine instance:** there's no other machine to move workloads to. Restart only in an approved maintenance window. Shut down the VMs and other workloads gracefully first, and start them again after the machine is back up.

     **Changes:** restarts the only machine; every workload on the instance stops until the machine is back up and you start the workloads again. It doesn't change IgvmAgent, its folders, or any setting.

     **Plan for:** an outage of every workload on the instance for the length of the restart, plus the time to start them again.

     > [!WARNING]
     > On a single-machine instance, this restart makes every workload unavailable until the machine is back up and the workloads are started again.
2. [Required] Run IGVM Agent update plan. A failed IgvmAgent update leaves the IgvmAgent services removed or stopped, and this action plan installs them again on every machine and removes the old version folders it can.
   - Log in into one of the nodes instances and open a Powershell admin console.
   - Create an ECE Cluster service by running: ```$ececlient = Create-EceClusterServiceClient```
   - Run update action plan for IGVM Agent by running: ```$guid = Invoke-ActionPlanInstance -RolePath IgvmAgentDeployment -ActionType DeployIgvmAgent -EceClient:$ececlient```
   - Monitor the action plan until it succeeds by running: ```Start-MonitoringActionplanInstanceToComplete $guid```
3. [Required] Verify the fix. Run this block in an administrator Windows PowerShell console on each machine. It only reads and changes nothing.

   ```powershell
   & {
       $ErrorActionPreference = 'Stop'
       $key = 'HKLM:\SOFTWARE\Microsoft\AszIGVmAgentRecovery'
       try {
           try {
               $null = Get-Item -LiteralPath $key
           }
           catch [System.Management.Automation.ItemNotFoundException] {
               Write-Output "IGVM_AGENT_NOT_INSTALLED: $env:COMPUTERNAME has no IgvmAgent installation record. Don't resume the update; contact Microsoft support."
               return
           }
           $rec    = Get-ItemProperty -LiteralPath $key
           $active = ([string]$rec.IgvmInstallationPath).TrimEnd('\')
           $old    = @(Get-ChildItem -LiteralPath ([string]$rec.IgvmParentPath) -Directory -Force | Where-Object { $_.FullName.TrimEnd('\') -ne $active })
           $svc    = @(Get-CimInstance -ClassName Win32_Service -Filter "Name='IGVmAgent' OR Name='IGVmSystem'")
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

   The fix worked only when every machine in your Azure Local instance prints `IGVM_AGENT_FIXED`. Don't resume the update until it does:
   - If a machine prints `IGVM_AGENT_NOT_FIXED` and lists an old folder, run the check in Issue Validation on that machine. If the folder's files are no longer held open, run the action plan in step 2 again; a second run removes an old folder that the first run left. If they're still in use, or the same old folder is still listed after step 2 has run again, restart that machine as in step 1 (a file Windows has mapped into memory can block the removal without the check seeing it), then run step 2 again. If the same old folder is still listed after that restart and another run of step 2, contact Microsoft support. If the services still aren't running after step 2 has run again, contact Microsoft support.
   - If a machine prints `IGVM_AGENT_NOT_INSTALLED` or `IGVM_VERIFY_FAILED`, stop and contact Microsoft support.
4. [Required] Resume Azure Local update (repeat steps to update your Azure Local instance).

Alternately, if you're updating to 2505, you can skip 2505 and update your Azure Local instance directly to 2506 or later, which no longer stops on the second error. The first error can still occur on later releases; if it does, use the steps above.

# Escalation

Contact Microsoft support if, after you complete the steps above, the check in Issue Validation still prints `IGVM_OLD_FOLDER_LOCKED` or `IGVM_VERSION_SLOTS_EXHAUSTED` on a machine, a machine prints `IGVM_AGENT_NOT_INSTALLED`, the verify step still lists an old folder after that machine's restart and another run of step 2, the services still aren't running after step 2 has run again, or the action plan in step 2 fails again after the restart. Include the output of both blocks from every machine and the error message from the action plan.
