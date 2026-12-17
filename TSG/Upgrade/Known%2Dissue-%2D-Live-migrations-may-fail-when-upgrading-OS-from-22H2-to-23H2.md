During the upgrade of Azure Local 22H2 to 23H2, customers may see that live migrations start failing.  If customers are upgrading via Cluster Aware Updating (CAU), this will result in a failed CAU run as live migrations will eventually start to fail. 

**Severity:** live migrations and the CAU run that drains each machine can fail until the registry value is set and each machine restarted. Virtual machines that already run keep running.

# Symptoms
Live migrations will not complete.  These may hang at a certain percentage, or they may stay queued.  CAU may fail due to the node failing to drain.

# Issue Validation
The value matters only on a machine that runs 23H2 (build 25398): only its Hyper-V virtualization driver acts on `SkipSmallLocalAllocations`. A machine that runs 22H2 (build 20349) doesn't read the value, and a machine that runs 24H2 (build 26100) or later already has the fix for the problem it works around, so it doesn't need the value. Each machine is decided by its own build, whatever the other machines in the cluster run: the OS upgrade from 22H2 now goes to 24H2, and a cluster can have machines on different builds while it's upgraded. The driver reads the value only as a `REG_DWORD`, so a value of another type (for example the string that `reg add` creates without `/t`) doesn't count as set.

Run this read-only check on each machine in the cluster. It reads the operating system build and the registry value of the machine it runs on, and changes nothing.

```powershell
& {
    $build = [Environment]::OSVersion.Version.Build
    $set = $false
    $found = 'missing'
    try {
        $key = Get-Item -LiteralPath 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters' -ErrorAction Stop
        if (@($key.GetValueNames()) -contains 'SkipSmallLocalAllocations') {
            $kind = "$($key.GetValueKind('SkipSmallLocalAllocations'))"
            $data = $key.GetValue('SkipSmallLocalAllocations')
            $set = ($kind -eq 'DWord' -and [int64]$data -eq 0)
            $found = "'$data' ($kind)"
        }
    }
    catch [System.Management.Automation.ItemNotFoundException] {
    }
    catch {
        Write-Output "LM_CHECK_UNAVAILABLE: couldn't read the registry on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if ($build -ge 26100) {
        Write-Output "LM_NOT_NEEDED: $env:COMPUTERNAME runs build $build (24H2 or later), which doesn't need SkipSmallLocalAllocations (found: $found)."
    }
    elseif ($set) {
        Write-Output "LM_REGISTRY_VALUE_SET: SkipSmallLocalAllocations is a REG_DWORD 0 on $env:COMPUTERNAME (build $build)."
    }
    elseif ($build -eq 25398) {
        Write-Output "LM_REGISTRY_VALUE_NEEDED: $env:COMPUTERNAME runs 23H2 (build 25398), and SkipSmallLocalAllocations isn't a REG_DWORD 0 (found: $found)."
    }
    elseif ($build -eq 20349) {
        Write-Output "LM_SET_BEFORE_UPGRADE: $env:COMPUTERNAME runs 22H2 (build 20349), and SkipSmallLocalAllocations isn't a REG_DWORD 0 (found: $found)."
    }
    else {
        Write-Output "LM_UPGRADE_NOT_APPLICABLE: $env:COMPUTERNAME runs build $build, which this article doesn't cover."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `LM_REGISTRY_VALUE_NEEDED` | This machine runs 23H2, and the value isn't set. | Apply the [Mitigation Details](#mitigation-details) on this machine: Step 1, then Step 2. |
| `LM_SET_BEFORE_UPGRADE` | This machine runs 22H2. It doesn't read the value yet. | If it will be upgraded to 23H2, set the value now with [Step 1](#step-1-set-the-registry-value), and don't restart it for the value: the upgrade's restart applies it. Run this check again after the machine runs 23H2. If it will be upgraded to 24H2, it doesn't need the value. |
| `LM_REGISTRY_VALUE_SET` | The value is a `REG_DWORD` 0 on this machine. | On a 23H2 machine that you haven't restarted since you set it, restart it as [Step 2](#step-2-apply-the-fix-by-restarting-the-machine-without-interrupting-its-virtual-machines) describes. Otherwise this machine needs no change. |
| `LM_NOT_NEEDED` | This machine runs 24H2 or later, which has the fix. | Don't add the value, and don't restart the machine for it. If live migrations still fail, contact Microsoft Support. |
| `LM_UPGRADE_NOT_APPLICABLE` | This machine runs a build this article doesn't cover. | Don't add the value. If live migrations still fail, contact Microsoft Support. |
| `LM_CHECK_UNAVAILABLE` | The registry couldn't be read. | Run the check in an elevated session. If it prints this again, contact Microsoft Support. |

# Cause
This appears to be related to an issue with virtual machines that utilize dynamic memory.  

# Mitigation Details

To fix this issue, the following registry value needs to be set on each machine that runs 23H2, and the machine restarted for the change to take effect.

> :ledger: **NOTE**
>
> On 22H2 machines that will be upgraded to 23H2, add this registry value before the upgrade to avoid this issue. You don't need to restart a 22H2 machine for it: the 22H2 driver doesn't read it, and the upgrade's restart into 23H2 applies it.

- Path: HKLM\System\CurrentControlSet\Services\Vid\Parameters.
- Subkey name: SkipSmallLocalAllocations
- Type: REG_DWORD
- Value : 0

## Step 1: Set the registry value

Run this block on a machine where the check printed `LM_REGISTRY_VALUE_NEEDED` or `LM_SET_BEFORE_UPGRADE`. It creates the `Parameters` key only if it doesn't exist (it never replaces the key, so the key's other values and subkeys stay), and then sets `SkipSmallLocalAllocations` to a `REG_DWORD` 0, whether the value is missing, has another value, or has another type. It stops on the first error.

**Changes:** sets one registry value on this machine, and prints what the value was before (missing, or its data and type). On a 23H2 machine it has no effect until the machine restarts. On a 22H2 machine it has no effect until the machine runs 23H2. To undo it, remove the value with `Remove-ItemProperty -LiteralPath 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters' -Name SkipSmallLocalAllocations` (or set back the earlier value the block printed), then restart a 23H2 machine as Step 2 describes so the change applies.

```powershell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters'
    try {
        $before = 'missing'
        if (Test-Path -LiteralPath $key) {
            $old = Get-Item -LiteralPath $key -ErrorAction Stop
            if (@($old.GetValueNames()) -contains 'SkipSmallLocalAllocations') {
                $before = "'$($old.GetValue('SkipSmallLocalAllocations'))' ($($old.GetValueKind('SkipSmallLocalAllocations')))"
            }
        }
        if (-not (Test-Path -LiteralPath $key)) {
            New-Item -Path $key -ErrorAction Stop | Out-Null
        }
        New-ItemProperty -LiteralPath $key -Name SkipSmallLocalAllocations -Value 0 -PropertyType DWord -Force -ErrorAction Stop | Out-Null
        $item = Get-Item -LiteralPath $key -ErrorAction Stop
        $kind = "$($item.GetValueKind('SkipSmallLocalAllocations'))"
        $value = $item.GetValue('SkipSmallLocalAllocations')
        if ($kind -ne 'DWord' -or [int64]$value -ne 0) { throw "SkipSmallLocalAllocations reads back as '$value' ($kind)" }
        Write-Output "LM_REGISTRY_VALUE_WRITTEN: SkipSmallLocalAllocations is a REG_DWORD 0 on $env:COMPUTERNAME (build $([Environment]::OSVersion.Version.Build)). Before, it was: $before."
    }
    catch {
        Write-Output "LM_REGISTRY_WRITE_FAILED: ${env:COMPUTERNAME}: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_WRITTEN` | On a 23H2 machine (build 25398), go to [Step 2](#step-2-apply-the-fix-by-restarting-the-machine-without-interrupting-its-virtual-machines). On a 22H2 machine (build 20349), don't restart it for the value: continue the upgrade, and run the check in [Issue Validation](#issue-validation) again after the machine runs 23H2. |
| `LM_REGISTRY_WRITE_FAILED` | Run the block again once in an elevated session. If it prints this again, contact Microsoft Support with the line. |

## Step 2: Apply the fix by restarting the machine without interrupting its virtual machines

Do this only for a machine that runs 23H2. Restart one machine at a time, after its virtual machines have moved to other machines and storage has finished its resync. Because live migrations may already be failing, moving them can fail: the block below restarts a machine only when no virtual machine still runs on it, including virtual machines that aren't clustered roles (a drain moves only clustered roles). If it can't read the machine's virtual machines, it doesn't restart the machine. Before it changes anything, it checks that every storage job has finished and every virtual disk is Healthy and OK, and it stops with `LM_DRAIN_STUCK` when no role has moved off the machine for 60 minutes.

> [!WARNING]
> Restarting a machine that still runs virtual machines stops those virtual machines. If they don't move, don't restart the machine until the workload owners have planned their shutdown.

**Plan for:** a maintenance window for each machine, and enough capacity on the other machines for its virtual machines.

**Stop here and confirm.** A cluster administrator confirms that this machine can be restarted now and that the other machines can take its virtual machines. They run the block below from another machine in the cluster, with `<machine name>` replaced by the name of the machine to restart (its name, its FQDN, or any name the cluster resolves to it), and do the machines one at a time. Done when the block prints `LM_RESTARTED` for that machine.

**Changes:** pauses the machine in the cluster and moves its roles to other machines, restarts it only if no virtual machine still runs on it, then resumes it. If a virtual machine doesn't move, it resumes the machine and restarts nothing. If no role moves off the machine for 60 minutes, it restarts nothing and leaves the machine paused. It changes nothing while a storage job is running or a virtual disk isn't Healthy and OK.

```powershell
& {
    $machine = '<machine name>'
    if ($machine -like '<*>') {
        Write-Output "LM_RESTART_NOT_RUN: replace <machine name> with the machine to restart, and run the block from another machine in the cluster."
        return
    }
    try {
        $node = Get-ClusterNode -Name $machine -ErrorAction Stop
        $self = Get-ClusterNode -Name $env:COMPUTERNAME -ErrorAction Stop
    }
    catch {
        Write-Output "LM_RESTART_NOT_RUN: $machine isn't a machine in this cluster, or the cluster couldn't be read: $($_.Exception.Message)"
        return
    }
    if ("$($node.Id)" -eq "$($self.Id)") {
        Write-Output "LM_RESTART_NOT_RUN: $machine is this machine. Run the block from another machine in the cluster."
        return
    }
    $machine = "$($node.Name)"
    try {
        $jobs = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.JobState)" -ne 'Completed' })
        $disks = @(Get-VirtualDisk -ErrorAction Stop | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' -or (@($_.OperationalStatus) -join ',') -ne 'OK' })
    }
    catch {
        Write-Output "LM_RESTART_NOT_RUN: couldn't read the storage state: $($_.Exception.Message)"
        return
    }
    if ($jobs.Count -gt 0 -or $disks.Count -gt 0) {
        Write-Output "LM_STORAGE_NOT_READY: $($jobs.Count) storage job(s) aren't finished and $($disks.Count) virtual disk(s) aren't Healthy and OK, so nothing was changed."
        return
    }
    try {
        Suspend-ClusterNode -Name $machine -Drain -ErrorAction Stop | Out-Null
        $count = -1
        do {
            Start-Sleep -Seconds 15
            $drain = "$((Get-ClusterNode -Name $machine -ErrorAction Stop).DrainStatus)"
            $now = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { "$($_.OwnerNode)" -eq $machine }).Count
            if ($now -ne $count) { $count = $now; $deadline = (Get-Date).AddMinutes(60) }
        } while ($drain -eq 'InProgress' -and (Get-Date) -lt $deadline)
        if ($drain -eq 'InProgress') {
            Write-Output "LM_DRAIN_STUCK: no role moved off $machine for 60 minutes and $count are left, so it wasn't restarted. It stays paused."
            return
        }
        if ($drain -ne 'Completed') { throw "the drain ended with the status $drain" }
        $left = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { "$($_.OwnerNode)" -eq $machine -and "$($_.GroupType)" -eq 'VirtualMachine' -and "$($_.State)" -ne 'Offline' })
        $running = @(Invoke-Command -ComputerName $machine -ErrorAction Stop -ScriptBlock { @(Get-VM -ErrorAction Stop | Where-Object { "$($_.State)" -notin 'Off', 'Saved' } | ForEach-Object { "$($_.Name)" }) })
        $left += @($running | Where-Object { @($left | ForEach-Object { "$($_.Name)" }) -notcontains "$_" } | ForEach-Object { [pscustomobject]@{ Name = "$_" } })
    }
    catch {
        Write-Output "LM_DRAIN_FAILED: ${machine}: $($_.Exception.Message)"
        Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null
        return
    }
    if ($left.Count -gt 0) {
        Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null
        Write-Output "LM_DRAIN_FAILED: $($left.Count) virtual machine(s) still run on ${machine}, so it wasn't restarted: $(($left | ForEach-Object { $_.Name }) -join ', ')"
        return
    }
    try {
        Restart-Computer -ComputerName $machine -Force -Wait -For PowerShell -Timeout 1800 -ErrorAction Stop
        Resume-ClusterNode -Name $machine -ErrorAction Stop | Out-Null
        Write-Output "LM_RESTARTED: $machine restarted and was resumed in the cluster."
    }
    catch {
        Write-Output "LM_RESTART_FAILED: ${machine}: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `LM_RESTARTED` | Go to [Verify the fix](#verify-the-fix) for this machine. Before you restart the next machine, wait until every storage job has finished and every virtual disk is Healthy and OK: `Get-StorageJob` shows no job that isn't `Completed`, and `Get-VirtualDisk` shows every disk with `HealthStatus` `Healthy` and `OperationalStatus` `OK`. No running job alone isn't enough, because the repair job may not have started yet. The block checks both before it changes anything. |
| `LM_DRAIN_FAILED` | The machine wasn't restarted and was resumed. The workload owners shut down the virtual machines the line names; then run the block again once. If it prints this result again, contact Microsoft Support. |
| `LM_RESTART_FAILED` | Check that the machine is running and resume it in the cluster (`Resume-ClusterNode`). If it isn't back within 30 minutes, contact Microsoft Support with the line. |
| `LM_DRAIN_STUCK` | A live migration is stuck, so the machine wasn't restarted and stays paused. Don't restart it. Contact Microsoft Support with the line. |
| `LM_STORAGE_NOT_READY` | Nothing was changed. Wait until every storage job has finished and every virtual disk is Healthy and OK, then run the block again. If a disk stays unhealthy with no storage job running, contact Microsoft Support. |
| `LM_RESTART_NOT_RUN` | Fix what the line names and run the block again. |

## Verify the fix

After Step 2 prints `LM_RESTARTED` for a machine, run the check in [Issue Validation](#issue-validation) on that machine again.

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_SET` | The fix is in place on this machine. |
| `LM_REGISTRY_VALUE_NEEDED` | The value wasn't set. Go back to [Step 1](#step-1-set-the-registry-value) once, then do Step 2, and run the check again. If it prints `LM_REGISTRY_VALUE_NEEDED` a second time, contact Microsoft Support. |
| `LM_CHECK_UNAVAILABLE` | Run the check in an elevated session. If it prints this again, contact Microsoft Support. |
