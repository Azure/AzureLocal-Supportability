During the upgrade of Azure Local 22H2 to 23H2, customers may see that live migrations start failing.  If customers are upgrading via Cluster Aware Updating (CAU), this will result in a failed CAU run as live migrations will eventually start to fail. 

**Severity:** live migrations and the CAU run that drains each machine can fail until the registry value is set and each machine restarted. Virtual machines that already run keep running.

# Symptoms
Live migrations will not complete.  These may hang at a certain percentage, or they may stay queued.  CAU may fail due to the node failing to drain.

# Issue Validation
This issue applies only while a cluster is being upgraded from 22H2 to 23H2, that is, while at least one machine in the cluster still runs the 22H2 operating system (build 20349). On a cluster where every machine already runs 23H2 (build 25398) or later, the `SkipSmallLocalAllocations` value is usually absent, and that's expected: don't add it there.

Run this read-only check on each machine in the cluster. It reads the registry value on the machine it runs on and the operating system build of every machine in the cluster, and changes nothing.

```powershell
& {
    $build = [Environment]::OSVersion.Version.Build
    $value = (Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters' -Name SkipSmallLocalAllocations -ErrorAction SilentlyContinue).SkipSmallLocalAllocations
    $builds = @()
    try {
        $builds = @(Get-ClusterNode -ErrorAction Stop | ForEach-Object { [int]$_.BuildNumber })
    }
    catch {
        Write-Output "LM_CLUSTER_UNAVAILABLE: couldn't read the cluster machines from ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if ($null -ne $value -and [int]$value -eq 0) {
        Write-Output "LM_REGISTRY_VALUE_SET: SkipSmallLocalAllocations is 0 on $env:COMPUTERNAME (build $build)."
    }
    elseif (@($builds | Where-Object { $_ -eq 20349 }).Count -gt 0) {
        Write-Output "LM_REGISTRY_VALUE_NEEDED: at least one machine in the cluster runs 22H2 (build 20349), and SkipSmallLocalAllocations isn't 0 on $env:COMPUTERNAME (build $build)."
    }
    else {
        Write-Output "LM_UPGRADE_NOT_APPLICABLE: no machine in the cluster runs 22H2 (builds: $(($builds | Sort-Object -Unique) -join ', ')), so this article doesn't apply."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `LM_REGISTRY_VALUE_NEEDED` | The cluster is on 22H2 or is being upgraded from it, and this machine doesn't have the value. | Apply the [Mitigation Details](#mitigation-details) on this machine. |
| `LM_REGISTRY_VALUE_SET` | The value is already 0 on this machine. | If you set it but haven't restarted the machine since, restart it as [Step 2](#step-2-apply-the-fix-by-restarting-the-machine-without-interrupting-its-virtual-machines) describes. Otherwise this machine needs no change. |
| `LM_UPGRADE_NOT_APPLICABLE` | No machine runs 22H2, so the cluster isn't in this upgrade. | Don't add the value. If live migrations still fail, contact Microsoft Support. |
| `LM_CLUSTER_UNAVAILABLE` | The cluster machines couldn't be read. | Run the check in an elevated session on a machine in the cluster. If it prints this again, contact Microsoft Support. |

# Cause
This appears to be related to an issue with virtual machines that utilize dynamic memory.  

# Mitigation Details

To fix this issue, the following registry value needs to be set on each node and the node restarted for the change to take effect.

> :ledger: **NOTE**
>
> This registry key should be added to the 22H2 nodes prior to performing the upgrade to avoid this issue.  A reboot is required for the change to take effect.

- Path: HKLM\System\CurrentControlSet\Services\Vid\Parameters.
- Subkey name: SkipSmallLocalAllocations
- Type: REG_DWORD
- Value : 0

## Step 1: Set the registry value

Run this block on the machine. It creates the `Parameters` key only if it doesn't exist (it never replaces the key, so the key's other values and subkeys stay), and then sets `SkipSmallLocalAllocations` to 0, whether the value is missing or has another value. It stops on the first error.

**Changes:** sets one registry value on this machine. It has no effect until the machine restarts.

```powershell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters'
    try {
        if (-not (Test-Path -LiteralPath $key)) {
            New-Item -Path $key -ErrorAction Stop | Out-Null
        }
        New-ItemProperty -LiteralPath $key -Name SkipSmallLocalAllocations -Value 0 -PropertyType DWord -Force -ErrorAction Stop | Out-Null
        $value = (Get-ItemProperty -LiteralPath $key -Name SkipSmallLocalAllocations -ErrorAction Stop).SkipSmallLocalAllocations
        Write-Output "LM_REGISTRY_VALUE_WRITTEN: SkipSmallLocalAllocations is $value on $env:COMPUTERNAME. Restart the machine for it to take effect."
    }
    catch {
        Write-Output "LM_REGISTRY_WRITE_FAILED: ${env:COMPUTERNAME}: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_WRITTEN` | Go to [Step 2](#step-2-apply-the-fix-by-restarting-the-machine-without-interrupting-its-virtual-machines). |
| `LM_REGISTRY_WRITE_FAILED` | Run the block again once in an elevated session. If it prints this again, contact Microsoft Support with the line. |

## Step 2: Apply the fix by restarting the machine without interrupting its virtual machines

Restart one machine at a time, after its virtual machines have moved to other machines. Because live migrations may already be failing, moving them can fail: the block below restarts a machine only when no virtual machine still runs on it, including virtual machines that aren't clustered roles (a drain moves only clustered roles). If it can't read the machine's virtual machines, it doesn't restart the machine.

> [!WARNING]
> Restarting a machine that still runs virtual machines stops those virtual machines. If they don't move, don't restart the machine until the workload owners have planned their shutdown.

**Plan for:** a maintenance window for each machine, and enough capacity on the other machines for its virtual machines.

**Stop here and confirm.** A cluster administrator confirms that this machine can be restarted now and that the other machines can take its virtual machines. They run the block below from another machine in the cluster, with `<machine name>` replaced by the name of the machine to restart, and do the machines one at a time. Done when the block prints `LM_RESTARTED` for that machine.

**Changes:** pauses the machine in the cluster and moves its roles to other machines, restarts it only if no virtual machine still runs on it, then resumes it. If a virtual machine doesn't move, it resumes the machine and restarts nothing.

```powershell
& {
    $machine = '<machine name>'
    if ($machine -like '<*>' -or $machine -eq $env:COMPUTERNAME) {
        Write-Output "LM_RESTART_NOT_RUN: replace <machine name> with the machine to restart, and run the block from another machine in the cluster."
        return
    }
    try {
        Suspend-ClusterNode -Name $machine -Drain -Wait -ErrorAction Stop | Out-Null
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
| `LM_RESTARTED` | Go to [Verify the fix](#verify-the-fix) for this machine. Wait until `Get-StorageJob` shows no running storage job before you restart the next machine. |
| `LM_DRAIN_FAILED` | The machine wasn't restarted and was resumed. The workload owners shut down the virtual machines the line names; then run the block again once. If it prints this result again, contact Microsoft Support. |
| `LM_RESTART_FAILED` | Check that the machine is running and resume it in the cluster (`Resume-ClusterNode`). If it isn't back within 30 minutes, contact Microsoft Support with the line. |
| `LM_RESTART_NOT_RUN` | Fix what the line names and run the block again. |

## Verify the fix

After Step 2 prints `LM_RESTARTED` for a machine, run the check in [Issue Validation](#issue-validation) on that machine again.

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_SET` | The fix is in place on this machine. |
| `LM_REGISTRY_VALUE_NEEDED` | The value wasn't set. Go back to [Step 1](#step-1-set-the-registry-value) once, then do Step 2, and run the check again. If it prints `LM_REGISTRY_VALUE_NEEDED` a second time, contact Microsoft Support. |
| `LM_CLUSTER_UNAVAILABLE` | Run the check in an elevated session. If it prints this again, contact Microsoft Support. |
