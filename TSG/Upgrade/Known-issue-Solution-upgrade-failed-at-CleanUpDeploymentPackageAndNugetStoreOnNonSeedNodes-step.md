# Solution upgrade of an existing cluster fails at CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes because the CloudCommon module is missing

**Applies to:** the **solution upgrade** of an existing Azure Local cluster, the upgrade you install after the cluster's operating system was upgraded to a new version, for example from 22H2. It doesn't apply to the **deployment of a new cluster** that fails with the same error; for that, use [Azure Local deployment failed with missing CloudCommon folder](../Deployment/Azure-Local-deployment-failed-with-missing-CloudCommon-folder.md).

The issue is during solution upgrade, the step to clean up deployment package on other node is failing due to module missing. This TSG will explain how to mitigate the issue and resume upgrade.

**Severity:** the solution upgrade stops at this step and can't continue until the module is on every machine. Running workloads aren't affected.
# Symptoms
This exception message will be thrown during Solution upgrade and can be seen from the Portal.

This article applies when the error appears during a **solution upgrade** of an existing cluster. If the same error appears while you **deploy a new cluster**, use [Azure Local deployment failed with missing CloudCommon folder](../Deployment/Azure-Local-deployment-failed-with-missing-CloudCommon-folder.md) instead: the error text is the same, but the cause and the fix are different.

**Exception**:

`Type 'CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes' of Role 'BareMetal' raised an exception: The specified module 'CloudCommon' was not loaded because no valid module file was found in any module directory. at CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes, C:\CloudDeployment\Classes\BareMetal\BareMetal.psm1: line 557 at <ScriptBlock>, C:\CloudDeployment\ECEngine\InvokeInterfaceInternal.psm1: line 139 at Invoke-EceInterfaceInternal, C:\CloudDeployment\ECEngine\InvokeInterfaceInternal.psm1: line 134 at <ScriptBlock>, <No file>: line 33`

# Issue Validation

Azure Local Solution Upgrade fails with the above exception message.
Verify if the CloudCommon folder exists in C:\Program Files\WindowsPowerShell\Modules\ on non-seed nodes. If it does not exist, apply the below the mitigation. Seed node is typically the first node in the cluster.

Run this read-only check on each machine in the cluster. It looks only at the machine it runs on and changes nothing.

```powershell
& {
    $path = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
    try {
        $files = @(Get-ChildItem -LiteralPath $path -Recurse -File -Force -ErrorAction Stop)
    }
    catch [System.Management.Automation.ItemNotFoundException] {
        Write-Output "CLOUDCOMMON_MISSING: $path doesn't exist on $env:COMPUTERNAME."
        return
    }
    catch {
        Write-Output "CLOUDCOMMON_CHECK_UNAVAILABLE: couldn't read $path on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if (@($files | Where-Object { $_.Extension -in '.psd1', '.psm1' }).Count -eq 0) {
        Write-Output "CLOUDCOMMON_MISSING: $path on $env:COMPUTERNAME has no module file ($($files.Count) files)."
    }
    else {
        Write-Output "CLOUDCOMMON_PRESENT: $path on $env:COMPUTERNAME has $($files.Count) files."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `CLOUDCOMMON_MISSING` on one or more machines | Those machines don't have the CloudCommon module. | Apply the [Mitigation Details](#mitigation-details). You need at least one machine that prints `CLOUDCOMMON_PRESENT`, usually the seed node, to copy it from. |
| `CLOUDCOMMON_PRESENT` on every machine | The module is on every machine, so this article doesn't explain the failure. | Contact Microsoft Support with the full error text. |
| `CLOUDCOMMON_CHECK_UNAVAILABLE` | The folder couldn't be read. The line says why. | Run the check again in an elevated session. If it still prints this, contact Microsoft Support. |

## Where this failure appears

These results were read while one machine of the cluster had no `CloudCommon` folder in `C:\Program Files\WindowsPowerShell\Modules`, on that machine and on the other machine of the cluster, before any upgrade was started. The `CloudCommon` module provides `Get-ASArtifactPath`, which the update and health check commands use, so a machine without it shows errors that name `Get-ASArtifactPath` even before an upgrade reaches the step in [Symptoms](#symptoms).

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The check in [Issue Validation](#issue-validation) prints `CLOUDCOMMON_MISSING` on the machine without the folder and `CLOUDCOMMON_PRESENT` on the others. During an upgrade, the exception in [Symptoms](#symptoms) names the `CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes` step. |
| Azure portal | shown | A system health check (`Invoke-SolutionUpdatePrecheck -SystemHealth`, read with `Get-SolutionUpdateEnvironment -FullHealthCheckDetails`), which is what the **Updates** page shows as the readiness check, ended with the health state `Failure`. Its critical result for `Test-AzStackHciValidatedRecipe` reads `Environment Validator Exception` with the detail `The term 'Get-ASArtifactPath' is not recognized as the name of a cmdlet, function, script file, or operable program.` A health check run after the folder was copied back ended with `Success`. |
| Windows event logs | shown | On the machine that ran the system health check, the `AzStackHciEnvironmentChecker` log has an error with Event ID 17203 from the provider `AzStackHciEnvironmentChecker/Operational` that reads `The term 'Get-ASArtifactPath' is not recognized as the name of a cmdlet, function, script file, or operable program.`, and an error with Event ID 17201 from the provider `AzStackHciEnvironmentChecker/Telemetry` that starts `Invoke-AzStackHciValidatedRecipeValidation failed.` and has the same text. The machine without the folder wrote no event about it while it was missing. |
| Cluster logs using Get-ClusterLog | not-evident | Scope checked: `Get-ClusterLog -TimeSpan` for every machine, over the minutes the folder was missing and the health check ran. No line names `CloudCommon` or `Get-ASArtifactPath`, because the module isn't a cluster resource. |
| Windows Failover Cluster Manager | not-evident | Scope checked: the state of every machine, role, and resource while the folder was missing, compared with just before. Nothing changed state and no failover clustering warning or error named the module, because a missing PowerShell module doesn't stop any cluster role. |
| Windows Admin Center (standalone host) | shown | The data the cluster **Updates** tool receives from the machine without the folder is an error instead of the update list: `The term 'Get-ASArtifactPath' is not recognized` and `The 'Get-SolutionUpdate' command was found in the module 'Microsoft.AzureStack.Lcm.PowerShell', but the module could not be loaded.` After the folder was copied back, the same tool returned the update list. On the machine without the folder, the **Events** tool showed nothing about it, and the cluster dashboard **Alerts** had no alert about it. On the machine that ran the system health check, the **Events** tool reads the `AzStackHciEnvironmentChecker` log, which has the events in the row above. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | shown | From documented behavior, not observed live. Windows Admin Center in the Azure portal gives the same tools as Windows Admin Center on premises, including the **Events** tool and the cluster dashboard ([Manage Azure Local clusters using Windows Admin Center in Azure](https://learn.microsoft.com/windows-server/manage/windows-admin-center/azure/manage-hci-clusters)). So on the machine that ran the system health check, its **Events** tool shows the `AzStackHciEnvironmentChecker` errors with Event ID 17203 and 17201 described in the Windows event logs row. The cluster **Updates** tool isn't in that article's list of tools, so this article doesn't rely on it there. The dashboard shows active cluster health faults as alerts ([Network HUD health faults and events](https://learn.microsoft.com/windows-server/networking/network-hud-overview#network-hud-health-faults-and-events)), and the missing module raises no health fault, so there is no alert for it. |
| Component / tool log files (on disk) | shown | The system health check result file `C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<date>.json` is on the cluster's infrastructure volume, so every machine can read it at that path. It has the detail `Exception occurred (Test-AzStackHciValidatedRecipe): The term 'Get-ASArtifactPath' is not recognized`. |

# Cause
We have a change in LCM Extension that does not bootstrap the deployment package on each node anymore. Due to this, the cloudcommon module only exist in seednode (first node in the cluster) and does not exist on non-seednode.  

# Mitigation Details

The fix has three parts: copy the CloudCommon folder from a machine that has it to the machines that don't, unblock the copied files, and then resume the solution upgrade. Run the PowerShell blocks in an elevated Windows PowerShell session, signed in with an account that is an administrator on every machine in the cluster, such as the deployment user account.

## Step 1: Copy the CloudCommon folder from the seed node

Run this block once, on a machine where [Issue Validation](#issue-validation) printed `CLOUDCOMMON_PRESENT`, usually the seed node. It opens a PowerShell remoting session to each other machine in the cluster that is Up or Paused. A machine in any other state, such as Down, can't be reached, so the block names it and counts it as not done. On each machine whose CloudCommon folder is missing or has no module file, it copies `C:\Program Files\WindowsPowerShell\Modules\CloudCommon` to a temporary folder in `C:\Program Files\WindowsPowerShell` first, where only administrators can change files, so the module keeps those permissions when it's moved into place. It checks that every file arrived with the same size, and only then moves it into place, so a copy that fails partway never looks like a module. A folder that exists without a module file is renamed aside, not deleted. It doesn't change a machine whose folder already has a module file, and it removes the sessions when it's done.

**Changes:** creates `C:\Program Files\WindowsPowerShell\Modules\CloudCommon` on each machine where it's missing or has no module file, as a copy of the folder on this machine, and renames a folder without a module file to `CloudCommon.incomplete-<date and time>` under `C:\ProgramData`. Machines whose folder has a module file, and running workloads, aren't affected. To undo the copy on a machine, remove that folder from it; the upgrade then fails again at this step.

```powershell
& {
    $path = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
    $sourceFiles = @(Get-ChildItem -LiteralPath $path -Recurse -File -Force -ErrorAction SilentlyContinue)
    if (@($sourceFiles | Where-Object { $_.Extension -in '.psd1', '.psm1' }).Count -eq 0) {
        Write-Output "CLOUDCOMMON_COPY_NOT_RUN: $path on $env:COMPUTERNAME is missing or has no module file. Run this block on a machine that has the module."
        return
    }
    $expected = @($sourceFiles | ForEach-Object { '{0}|{1}' -f $_.FullName.Substring($path.Length), $_.Length } | Sort-Object)
    try {
        $others = @(Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.Name)" -ne $env:COMPUTERNAME })
    }
    catch {
        Write-Output "CLOUDCOMMON_COPY_NOT_RUN: couldn't read the cluster machines: $($_.Exception.Message)"
        return
    }
    $nodes = @($others | Where-Object { "$($_.State)" -in 'Up', 'Paused' } | ForEach-Object { "$($_.Name)" })
    $failed = 0
    foreach ($skipped in @($others | Where-Object { "$($_.State)" -notin 'Up', 'Paused' })) {
        $failed++
        Write-Output "CLOUDCOMMON_COPY_FAILED: $($skipped.Name): the machine is $($skipped.State), so it wasn't reached."
    }
    $stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMddHHmmss', [Globalization.CultureInfo]::InvariantCulture)
    foreach ($node in $nodes) {
        $session = $null
        try {
            $session = New-PSSession -ComputerName $node -ErrorAction Stop
            $state = Invoke-Command -Session $session -ErrorAction Stop -ArgumentList $stamp -ScriptBlock {
                param($Stamp)
                $dest = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
                $hasModule = @(Get-ChildItem -LiteralPath $dest -Recurse -File -Force -ErrorAction SilentlyContinue | Where-Object { $_.Extension -in '.psd1', '.psm1' }).Count -gt 0
                [pscustomobject]@{
                    Dest      = $dest
                    Exists    = Test-Path -LiteralPath $dest
                    HasModule = $hasModule
                    Staging   = Join-Path $env:ProgramFiles "WindowsPowerShell\CloudCommon-copy-$Stamp"
                    Aside     = Join-Path $env:ProgramData "CloudCommon.incomplete-$Stamp"
                }
            }
            if ($state.HasModule) {
                Write-Output "CLOUDCOMMON_ALREADY_PRESENT: $node already has the module in $($state.Dest). Not changed."
                continue
            }
            Copy-Item -LiteralPath $path -Destination $state.Staging -ToSession $session -Recurse -Force -ErrorAction Stop
            $note = Invoke-Command -Session $session -ErrorAction Stop -ArgumentList $state.Staging, $state.Dest, $state.Aside, $expected -ScriptBlock {
                param($Staging, $Dest, $Aside, $Expected)
                $copied = @(Get-ChildItem -LiteralPath $Staging -Recurse -File -Force -ErrorAction Stop | ForEach-Object { '{0}|{1}' -f $_.FullName.Substring($Staging.Length), $_.Length } | Sort-Object)
                if (@(Compare-Object -ReferenceObject $Expected -DifferenceObject $copied).Count -gt 0) {
                    Remove-Item -LiteralPath $Staging -Recurse -Force -ErrorAction SilentlyContinue
                    throw "the copy in $Staging didn't match the source files, so it was removed"
                }
                $moved = ''
                if (Test-Path -LiteralPath $Dest) {
                    Move-Item -LiteralPath $Dest -Destination $Aside -ErrorAction Stop
                    $moved = " The folder that had no module file was renamed to $Aside."
                }
                Move-Item -LiteralPath $Staging -Destination $Dest -ErrorAction Stop
                $moved
            }
            Write-Output "CLOUDCOMMON_COPIED: copied $($expected.Count) files from $env:COMPUTERNAME to $($state.Dest) on $node.$note"
        }
        catch {
            $failed++
            Write-Output "CLOUDCOMMON_COPY_FAILED: ${node}: $($_.Exception.Message)"
        }
        finally {
            if ($session) { Remove-PSSession -Session $session -ErrorAction SilentlyContinue }
        }
    }
    if ($failed -eq 0) { Write-Output "CLOUDCOMMON_COPY_DONE: $($nodes.Count) other machine(s) checked." }
    else { Write-Output "CLOUDCOMMON_COPY_INCOMPLETE: $failed machine(s) failed; the lines above name them and the error." }
}
```

| Result | What to do |
| --- | --- |
| `CLOUDCOMMON_COPY_DONE` | Go to Step 2. |
| `CLOUDCOMMON_COPY_INCOMPLETE` | Fix the cause each `CLOUDCOMMON_COPY_FAILED` line names, for example PowerShell remoting to that machine, or a machine that is Down, and run the block again. It skips machines that already have the module. If it fails again, contact Microsoft Support. |
| `CLOUDCOMMON_COPY_NOT_RUN` | Run the block on the machine the line describes, or fix the cause it names. |

## Step 2: Unblock the CloudCommon files

Run this block on each machine in the cluster. It removes the mark that Windows puts on files that came from another computer, which can stop PowerShell from loading the module.

**Changes:** removes that mark from the files in `C:\Program Files\WindowsPowerShell\Modules\CloudCommon` on this machine. It doesn't change the files' content, and it changes nothing on a machine without the folder.

```powershell
& {
    $path = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
    if (-not (Test-Path -LiteralPath $path -PathType Container)) {
        Write-Output "CLOUDCOMMON_MISSING: $path doesn't exist on $env:COMPUTERNAME. Nothing was changed."
        return
    }
    try {
        Get-ChildItem -LiteralPath $path -Recurse -File -Force -ErrorAction Stop | Unblock-File -ErrorAction Stop
        Write-Output "CLOUDCOMMON_UNBLOCKED: $path on $env:COMPUTERNAME."
    }
    catch {
        Write-Output "CLOUDCOMMON_UNBLOCK_FAILED: ${env:COMPUTERNAME}: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `CLOUDCOMMON_UNBLOCKED` | When every machine prints it, go to [Step 3](#step-3-confirm-every-machine-has-the-module). |
| `CLOUDCOMMON_MISSING` | This machine didn't get the folder. Go back to [Step 1](#step-1-copy-the-cloudcommon-folder-from-the-seed-node) once, then run this block again. If it still prints this result, contact Microsoft Support. |
| `CLOUDCOMMON_UNBLOCK_FAILED` | Run the block again in an elevated session on that machine. If it fails again, contact Microsoft Support. |

## Step 3: Confirm every machine has the module

Run this read-only check on each machine in the cluster. It's the same check as in [Issue Validation](#issue-validation) and changes nothing.

```powershell
& {
    $path = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
    try {
        $files = @(Get-ChildItem -LiteralPath $path -Recurse -File -Force -ErrorAction Stop)
    }
    catch [System.Management.Automation.ItemNotFoundException] {
        Write-Output "CLOUDCOMMON_MISSING: $path doesn't exist on $env:COMPUTERNAME."
        return
    }
    catch {
        Write-Output "CLOUDCOMMON_CHECK_UNAVAILABLE: couldn't read $path on ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if (@($files | Where-Object { $_.Extension -in '.psd1', '.psm1' }).Count -eq 0) {
        Write-Output "CLOUDCOMMON_MISSING: $path on $env:COMPUTERNAME has no module file ($($files.Count) files)."
    }
    else {
        Write-Output "CLOUDCOMMON_PRESENT: $path on $env:COMPUTERNAME has $($files.Count) files."
    }
}
```

| Result | What to do |
| --- | --- |
| `CLOUDCOMMON_PRESENT` on every machine | Go to [Step 4](#step-4-retry-the-solution-upgrade). |
| `CLOUDCOMMON_MISSING` on a machine | Go back to [Step 1](#step-1-copy-the-cloudcommon-folder-from-the-seed-node) once. If a machine still prints it after that, contact Microsoft Support. |
| `CLOUDCOMMON_CHECK_UNAVAILABLE` | Run the check again in an elevated session on that machine. If it still prints this, contact Microsoft Support. |

## Step 4: Retry the solution upgrade

**Operator action.** The administrator who manages the cluster resumes the solution upgrade from the cluster's page in the Azure portal. This step only starts the upgrade again; it doesn't change the CloudCommon folder. Done when the portal shows the upgrade in progress again and it doesn't fail at the `CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes` step with the `CloudCommon` error.
