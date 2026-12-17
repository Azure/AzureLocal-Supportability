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

Do this only for a machine that runs 23H2. The blocks below restart one machine at a time, after its virtual machines have moved to other machines and storage has finished its resync. Because live migrations may already be failing, moving them can fail: the restart block restarts a machine only when no virtual machine still runs on it, including virtual machines that aren't clustered roles (a drain moves only clustered roles). If it can't read the machine's virtual machines, it doesn't restart the machine.

The step has five blocks, and each one finishes within a few minutes. The first checks storage and starts the drain. The other four check the drain, restart the machine, check that it's back, and check that storage has finished its resync. Each check prints a "still running" result while it waits, and the tables say how many times to run it again. The blocks keep the machine's name and progress in the registry key `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix` on the machine you run them from, which only administrators can change, and the storage check removes that key at the end.

> [!WARNING]
> Restarting a machine that still runs virtual machines stops those virtual machines. If they don't move, don't restart the machine until the workload owners have planned their shutdown.

**Plan for:** a maintenance window for each machine, and enough capacity on the other machines for its virtual machines.

### 2.1 Start the drain

**Stop here and confirm.** A cluster administrator confirms that this machine can be restarted now and that the other machines can take its virtual machines. They run the blocks below from another machine in the cluster, with `<machine name>` in the first block replaced by the name of the machine to restart (its name, its FQDN, or any name the cluster resolves to it), and do the machines one at a time. Done when the storage check in 2.5 prints `LM_STORAGE_HEALTHY` for that machine.

**Changes:** pauses the machine in the cluster and starts moving its roles to other machines, and records the machine's name in `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix`. It changes nothing unless the machine is `Up` (not already paused), and nothing while a storage job is running or a virtual disk isn't Healthy and OK.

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
    $state = 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix'
    $saved = Get-ItemProperty -LiteralPath $state -ErrorAction SilentlyContinue
    $current = "$($saved.Machine)"
    if ($current -and ($current -ne $machine -or $saved.RestartAt)) {
        $next = if ($saved.Resumed) { 'the storage check in 2.5' } elseif ($saved.RestartAt) { 'the restart check in 2.4' } else { 'the drain check in 2.2' }
        Write-Output "LM_RESTART_NOT_RUN: the restart of $current isn't finished. Run $next first."
        return
    }
    try {
        $jobs = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.JobState)" -ne 'Completed' })
        $disks = @(Get-VirtualDisk -ErrorAction Stop | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' -or (@($_.OperationalStatus) -join ',') -ne 'OK' })
    }
    catch {
        Write-Output "LM_RESTART_NOT_RUN: couldn't read the storage state: $($_.Exception.Message)"
        return
    }
    if ("$($node.State)" -ne 'Up') {
        Write-Output "LM_RESTART_NOT_RUN: $machine is $($node.State), not Up, so nothing was changed. Finish or undo the other maintenance on it first."
        return
    }
    if ($jobs.Count -gt 0 -or $disks.Count -gt 0) {
        Write-Output "LM_STORAGE_NOT_READY: $($jobs.Count) storage job(s) aren't finished and $($disks.Count) virtual disk(s) aren't Healthy and OK, so nothing was changed."
        return
    }
    $attempted = $false
    try {
        $count = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { "$($_.OwnerNode)" -eq $machine }).Count
        $null = New-Item -Path $state -Force -ErrorAction Stop
        $null = New-ItemProperty -LiteralPath $state -Name Machine -Value $machine -PropertyType String -Force -ErrorAction Stop
        $null = New-ItemProperty -LiteralPath $state -Name DrainCount -Value "$count" -PropertyType String -Force -ErrorAction Stop
        $null = New-ItemProperty -LiteralPath $state -Name DrainSince -Value (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture) -PropertyType String -Force -ErrorAction Stop
        $attempted = $true
        Suspend-ClusterNode -Name $machine -Drain -ErrorAction Stop | Out-Null
    }
    catch {
        if ($attempted) { Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null }
        Remove-Item -LiteralPath $state -Recurse -Force -ErrorAction SilentlyContinue
        Write-Output "LM_DRAIN_FAILED: ${machine}: $($_.Exception.Message)"
        return
    }
    Write-Output "LM_DRAIN_STARTED: $machine is paused, and its $count role(s) are moving to other machines."
}
```

| Result | What to do |
| --- | --- |
| `LM_DRAIN_STARTED` | Go to [2.2 Check the drain](#22-check-the-drain). |
| `LM_STORAGE_NOT_READY` | Nothing was changed. Run the storage check in [2.5](#25-check-storage) as its table says, up to 15 times, until it prints `LM_STORAGE_HEALTHY`; then run this block once more. If the storage check doesn't print `LM_STORAGE_HEALTHY` within those runs, contact Microsoft Support. |
| `LM_DRAIN_FAILED` | The machine wasn't restarted and was resumed. Contact Microsoft Support with the line. |
| `LM_RESTART_NOT_RUN` | Fix what the line names and run the block once more. If it prints this result again, contact Microsoft Support. |

### 2.2 Check the drain

This check waits up to 4 minutes for the drain to finish. It prints `LM_DRAIN_STUCK` by itself when no role has moved off the machine for 60 minutes. The cluster usually ends such a drain sooner, after 20 to 40 minutes with no role moved, and then this check prints `LM_DRAIN_FAILED` and resumes the machine; a live migration that didn't finish can keep running after that.

**Changes:** records the number of roles left and when it last changed in `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix`. When the drain ends with a status other than `Completed`, it resumes the machine and removes that key. It changes nothing else.

```powershell
& {
    $state = 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix'
    $saved = Get-ItemProperty -LiteralPath $state -ErrorAction SilentlyContinue
    if (-not $saved -or -not $saved.Machine -or -not $saved.DrainSince) {
        Write-Output "LM_RESTART_NOT_RUN: no drain is recorded on $env:COMPUTERNAME. Start with 2.1."
        return
    }
    $machine = "$($saved.Machine)"
    if ($saved.RestartAt) {
        Write-Output "LM_RESTART_NOT_RUN: a restart of $machine is recorded, so its drain is over. Run the restart check in 2.4."
        return
    }
    try {
        $deadline = (Get-Date).AddMinutes(4)
        do {
            $drain = "$((Get-ClusterNode -Name $machine -ErrorAction Stop).DrainStatus)"
            if ($drain -ne 'InProgress') { break }
            Start-Sleep -Seconds 15
        } while ((Get-Date) -lt $deadline)
        $count = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { "$($_.OwnerNode)" -eq $machine }).Count
    }
    catch {
        Write-Output "LM_DRAIN_UNAVAILABLE: couldn't read the drain of ${machine}: $($_.Exception.Message)"
        return
    }
    if ($drain -eq 'InProgress') {
        $now = (Get-Date).ToUniversalTime()
        $idle = 0
        if ("$count" -eq "$($saved.DrainCount)") {
            $since = [datetime]::Parse("$($saved.DrainSince)", [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
            $idle = [math]::Floor(($now - $since).TotalMinutes)
        }
        else {
            Set-ItemProperty -LiteralPath $state -Name DrainCount -Value "$count"
            Set-ItemProperty -LiteralPath $state -Name DrainSince -Value $now.ToString('o', [Globalization.CultureInfo]::InvariantCulture)
        }
        if ($idle -ge 60) {
            Write-Output "LM_DRAIN_STUCK: no role moved off $machine for $idle minutes and $count are left, so it wasn't restarted. It stays paused."
            return
        }
        Write-Output "LM_DRAIN_STILL_RUNNING: $count role(s) are still on $machine. No role has moved for $idle minute(s)."
        return
    }
    if ($drain -ne 'Completed') {
        Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null
        Remove-Item -LiteralPath $state -Recurse -Force -ErrorAction SilentlyContinue
        Write-Output "LM_DRAIN_FAILED: the drain of $machine ended with the status $drain. The machine was resumed and wasn't restarted."
        return
    }
    Write-Output "LM_DRAIN_DONE: the drain of $machine finished and $count role(s) are left on it."
}
```

| Result | What to do |
| --- | --- |
| `LM_DRAIN_DONE` | Go to [2.3 Restart the machine](#23-restart-the-machine). |
| `LM_DRAIN_STILL_RUNNING` | Run this check again. It prints `LM_DRAIN_STUCK` by itself once no role has moved for 60 minutes, which takes at most 15 runs in a row. If it still prints `LM_DRAIN_STILL_RUNNING` after 45 runs (about 3 hours), the drain is moving too slowly: don't restart the machine, and contact Microsoft Support with the line. |
| `LM_DRAIN_STUCK` | A live migration is stuck, so the machine wasn't restarted and stays paused. Don't restart it. Contact Microsoft Support with the line. |
| `LM_DRAIN_FAILED` | The machine wasn't restarted and was resumed. Contact Microsoft Support with the line. |
| `LM_DRAIN_UNAVAILABLE` | Run this check once more. If it prints this result again, contact Microsoft Support. |
| `LM_RESTART_NOT_RUN` | Do what the line names: start with [2.1](#21-start-the-drain), or run the restart check in [2.4](#24-check-the-restart). |

### 2.3 Restart the machine

**Changes:** restarts the machine only when its drain finished and no virtual machine still runs on it. If a virtual machine still runs on it, it resumes the machine and restarts nothing.

```powershell
& {
    $state = 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix'
    $saved = Get-ItemProperty -LiteralPath $state -ErrorAction SilentlyContinue
    $machine = "$($saved.Machine)"
    if (-not $machine) {
        Write-Output "LM_RESTART_NOT_RUN: no drain is recorded on $env:COMPUTERNAME. Start with 2.1."
        return
    }
    if ($saved.RestartAt) {
        Write-Output "LM_RESTART_NOT_RUN: a restart of $machine is already recorded. Run the restart check in 2.4."
        return
    }
    try {
        $drain = "$((Get-ClusterNode -Name $machine -ErrorAction Stop).DrainStatus)"
        if ($drain -ne 'Completed') {
            Write-Output "LM_RESTART_NOT_RUN: the drain of $machine is $drain, not Completed. Run the check in 2.2 until it reports that the drain is done."
            return
        }
        $left = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { "$($_.OwnerNode)" -eq $machine -and "$($_.GroupType)" -eq 'VirtualMachine' -and "$($_.State)" -ne 'Offline' })
        $running = @(Invoke-Command -ComputerName $machine -ErrorAction Stop -ScriptBlock { @(Get-VM -ErrorAction Stop | Where-Object { "$($_.State)" -notin 'Off', 'Saved' } | ForEach-Object { "$($_.Name)" }) })
        $left += @($running | Where-Object { @($left | ForEach-Object { "$($_.Name)" }) -notcontains "$_" } | ForEach-Object { [pscustomobject]@{ Name = "$_" } })
    }
    catch {
        Write-Output "LM_DRAIN_FAILED: ${machine}: $($_.Exception.Message)"
        Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null
        Remove-Item -LiteralPath $state -Recurse -Force -ErrorAction SilentlyContinue
        return
    }
    if ($left.Count -gt 0) {
        Resume-ClusterNode -Name $machine -ErrorAction SilentlyContinue | Out-Null
        Remove-Item -LiteralPath $state -Recurse -Force -ErrorAction SilentlyContinue
        Write-Output "LM_DRAIN_FAILED: $($left.Count) virtual machine(s) still run on ${machine}, so it wasn't restarted: $(($left | ForEach-Object { $_.Name }) -join ', ')"
        return
    }
    try {
        $null = New-ItemProperty -LiteralPath $state -Name RestartAt -Value (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture) -PropertyType String -Force -ErrorAction Stop
    }
    catch {
        Write-Output "LM_RESTART_FAILED: the restart of $machine couldn't be recorded, so it wasn't restarted: $($_.Exception.Message)"
        return
    }
    try {
        Restart-Computer -ComputerName $machine -Force -ErrorAction Stop
        Write-Output "LM_RESTART_STARTED: $machine is restarting."
    }
    catch {
        # A forced restart of another machine can return an error while that machine restarts.
        Write-Output "LM_RESTART_CALL_FAILED: the restart call for $machine returned an error, and the machine may be restarting anyway. Run the restart check in 2.4. Error: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `LM_RESTART_STARTED` | Go to [2.4 Check the restart](#24-check-the-restart). |
| `LM_DRAIN_FAILED` | The machine wasn't restarted and was resumed. The workload owners shut down the virtual machines the line names; then start again with [2.1](#21-start-the-drain), once. If it prints this result again, contact Microsoft Support. |
| `LM_RESTART_CALL_FAILED` | Go to [2.4 Check the restart](#24-check-the-restart). It tells whether the machine restarted. |
| `LM_RESTART_FAILED` | The restart couldn't be recorded, so the block didn't restart the machine, and it stays paused. Resume it in the cluster with `Resume-ClusterNode` and the machine's name, and contact Microsoft Support with the line. |
| `LM_RESTART_NOT_RUN` | Do what the line names. |

### 2.4 Check the restart

This check waits up to 3 minutes for the machine to come back after the restart, and then resumes it in the cluster. It compares the time the machine last started with the time the restart was recorded, so it also tells when the machine didn't restart.

**Changes:** resumes the machine in the cluster once it's back, and records that in `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix`. If the machine still runs 15 minutes after the restart was recorded and hasn't restarted, it resumes the machine and removes `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix`.

```powershell
& {
    $state = 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix'
    $saved = Get-ItemProperty -LiteralPath $state -ErrorAction SilentlyContinue
    if (-not $saved -or -not $saved.Machine -or -not $saved.RestartAt) {
        Write-Output "LM_RESTART_NOT_RUN: no restart is recorded on $env:COMPUTERNAME. Start with 2.1."
        return
    }
    $machine = "$($saved.Machine)"
    $since = [datetime]::Parse("$($saved.RestartAt)", [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
    $back = $false
    $boot = $null
    $nodeState = 'unknown'
    $options = New-PSSessionOption -OpenTimeout 20000 -OperationTimeout 30000
    $deadline = (Get-Date).AddMinutes(3)
    do {
        $boot = $null
        try {
            $nodeState = "$(@(Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.Name)" -eq $machine })[0].State)"
            $boot = Invoke-Command -ComputerName $machine -SessionOption $options -ErrorAction Stop -ScriptBlock { (Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction Stop).LastBootUpTime.ToUniversalTime() }
            $back = ($boot -gt $since) -and ($nodeState -in 'Up', 'Paused')
        }
        catch {
            $back = $false
        }
        if ($back) { break }
        Start-Sleep -Seconds 15
    } while ((Get-Date) -lt $deadline)
    if (-not $back) {
        $minutes = ((Get-Date).ToUniversalTime() - $since).TotalMinutes
        if ($boot -and $boot -le $since -and $nodeState -in 'Up', 'Paused' -and $minutes -ge 15) {
            $resumed = 'It was resumed in the cluster'
            try { Resume-ClusterNode -Name $machine -ErrorAction Stop | Out-Null }
            catch { $resumed = "It couldn't be resumed in the cluster ($($_.Exception.Message))" }
            Remove-Item -LiteralPath $state -Recurse -Force -ErrorAction SilentlyContinue
            Write-Output "LM_RESTART_NOT_HAPPENED: $machine didn't restart: it last started at $($boot.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC, before the restart was recorded at $($since.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC. $resumed, and the record of its restart was removed."
            return
        }
        Write-Output "LM_RESTART_STILL_RUNNING: $machine isn't back yet (cluster state $nodeState)."
        return
    }
    try {
        Resume-ClusterNode -Name $machine -ErrorAction Stop | Out-Null
        $null = New-ItemProperty -LiteralPath $state -Name Resumed -Value (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture) -PropertyType String -Force -ErrorAction Stop
    }
    catch {
        Write-Output "LM_RESTART_FAILED: $machine is back, but it couldn't be resumed: $($_.Exception.Message)"
        return
    }
    Write-Output "LM_RESTARTED: $machine restarted and was resumed in the cluster."
}
```

| Result | What to do |
| --- | --- |
| `LM_RESTARTED` | Go to [2.5 Check storage](#25-check-storage). |
| `LM_RESTART_NOT_HAPPENED` | The machine didn't restart, so it doesn't have the fix yet. Contact Microsoft Support with the line before you restart another machine. |
| `LM_RESTART_STILL_RUNNING` | Run this check again, up to 9 more times (about 30 minutes in all). If it still prints this result after that, check the machine at its console or through its baseboard management controller (BMC), and contact Microsoft Support with the line. |
| `LM_RESTART_FAILED` | Check that the machine is running and resume it in the cluster with `Resume-ClusterNode` and the machine's name. If it isn't back within 30 minutes, contact Microsoft Support with the line. |
| `LM_RESTART_NOT_RUN` | Do what the line names: start with [2.1](#21-start-the-drain), or run the restart check in [2.4](#24-check-the-restart). |

### 2.5 Check storage

This check changes nothing in the cluster. It waits up to 4 minutes until every storage job has finished and every virtual disk is Healthy with OperationalStatus OK. No running job alone isn't enough, because the repair job may not have started yet. When storage is healthy, it removes `HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix`, unless a recorded restart hasn't been resumed yet; then it says to run the restart check in 2.4.

```powershell
& {
    $healthy = $false
    $deadline = (Get-Date).AddMinutes(4)
    try {
        do {
            $jobs = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.JobState)" -ne 'Completed' })
            $disks = @(Get-VirtualDisk -ErrorAction Stop | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' -or (@($_.OperationalStatus) -join ',') -ne 'OK' })
            $healthy = ($jobs.Count -eq 0 -and $disks.Count -eq 0)
            if ($healthy) { break }
            Start-Sleep -Seconds 15
        } while ((Get-Date) -lt $deadline)
    }
    catch {
        Write-Output "LM_STORAGE_UNAVAILABLE: couldn't read the storage state: $($_.Exception.Message)"
        return
    }
    if (-not $healthy) {
        Write-Output "LM_STORAGE_RESYNC_RUNNING: $($jobs.Count) storage job(s) aren't finished and $($disks.Count) virtual disk(s) aren't Healthy and OK."
        return
    }
    Write-Output "LM_STORAGE_HEALTHY: every storage job has finished and every virtual disk is Healthy and OK."
    $saved = Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix' -ErrorAction SilentlyContinue
    if ($saved.RestartAt -and -not $saved.Resumed) {
        Write-Output "The restart of $($saved.Machine) isn't finished. Run the restart check in 2.4."
        return
    }
    Remove-Item -LiteralPath 'HKLM:\SOFTWARE\AzureLocal-LiveMigrationFix' -Recurse -Force -ErrorAction SilentlyContinue
}
```

| Result | What to do |
| --- | --- |
| `LM_STORAGE_HEALTHY` | Go to [Verify the fix](#verify-the-fix) for this machine. Then do the next machine, starting with [2.1](#21-start-the-drain). |
| `LM_STORAGE_RESYNC_RUNNING` | Run this check again, up to 14 more times (about 60 minutes in all). If it still prints this result after that, don't restart another machine, and contact Microsoft Support with the line. |
| `LM_STORAGE_UNAVAILABLE` | Run this check once more. If it prints this result again, contact Microsoft Support. |

## Verify the fix

After the storage check in Step 2 prints `LM_STORAGE_HEALTHY` for a machine, run the check in [Issue Validation](#issue-validation) on that machine again.

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_SET` | The fix is in place on this machine. |
| `LM_REGISTRY_VALUE_NEEDED` | The value wasn't set. Go back to [Step 1](#step-1-set-the-registry-value) once, then do Step 2, and run the check again. If it prints `LM_REGISTRY_VALUE_NEEDED` a second time, contact Microsoft Support. |
| `LM_CHECK_UNAVAILABLE` | Run the check in an elevated session. If it prints this again, contact Microsoft Support. |
