# Deployment of a new Azure Local cluster fails at CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes because the CloudCommon folder is missing

**Applies to:** the **deployment of a new Azure Local cluster** of version 2411.3 or earlier. It doesn't apply to the **solution upgrade** of an existing cluster that fails with the same error; for that, use [Solution upgrade failed at CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes step](../Upgrade/Known-issue-Solution-upgrade-failed-at-CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes-step.md).

**Severity:** the deployment stops at this step and can't continue until the module is on every machine.

# Symptoms
Azure Local cluster deployment fails with below error message:
```
Type 'CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes' of Role 'BareMetal' raised an exception:\n\nThe specified module 'CloudCommon' was not loaded because no valid module file was found in any module directory.\nat CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes, C:\\CloudDeployment\\Classes\\BareMetal\\BareMetal.psm1: line 557\nat <ScriptBlock>, C:\\CloudDeployment\\ECEngine\\InvokeInterfaceInternal.psm1: line 139\nat Invoke-EceInterfaceInternal, C:\\CloudDeployment\\ECEngine\\InvokeInterfaceInternal.psm1: line 134\
```

This article applies when the error appears while you **deploy a new cluster**. If the same error appears during a **solution upgrade** of an existing cluster, use [Solution upgrade failed at CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes step](../Upgrade/Known-issue-Solution-upgrade-failed-at-CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes-step.md) instead: the error text is the same, but the cause and the way to resume are different.

# Issue Validation
Azure Local Cluster Deployment of 2411.3 (or earlier) fails after the Azure Local AzureEdgeLifecyleManager Extension was installed or updated to Version 30.2503.0.881.

Verify if the **CloudCommon** folder exists in ```C:\Program Files\WindowsPowerShell\Modules\``` on non-seed nodes. If it does not exist, apply the below the mitigation.
<br />*"The seed node is usually the first node in the cluster during deployment. All other nodes are non-seed nodes*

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

# Cause
The missing CloudCommon folder on non-seed nodes is causing the deployment error when the latest (30.2503.0.881 AzureEdgeLifecyleManager Extension attempts deployment of 2411.3 (or earlier) builds of Azure Local.

_**Note:** While the AzureEdgeLifecyleManager Extension Version 30.2503.0.881 has been rolled-back (latest version once again is 30.2411.2.789), there are still clusters that will experience this issue and need to perform the manual mitigation list below._

# Mitigation Details

The fix has four parts: copy the CloudCommon folder from the seed node to the machines that don't have it, confirm that every machine has it, unblock the copied files, and then resume the deployment. Run the PowerShell blocks in an elevated Windows PowerShell session. When this step fails, the machines aren't in a domain yet: the deployment joins them in a later step (joining machines to a domain before deployment is supported only from version 2604). So sign in with the deployment's local administrator account, which has the same name and password on every machine.

## Step 1: Fix the other machines by copying the CloudCommon folder from the seed node

The copy works the same way as in the solution upgrade article, with one difference: this step runs in the deployment's first action, before the machines are joined to the domain and before the cluster is created. So the block can't read the other machines from the cluster or reach them with a domain account. You list the other machines by the management IP addresses the deployment uses, and the block asks once for the local administrator account and opens each session with it.

**Operator action.** A person who can sign in to the seed node (or another machine where [Issue Validation](#issue-validation) printed `CLOUDCOMMON_PRESENT`), at its console or with Remote Desktop, with the deployment's local administrator account, opens Windows PowerShell as an administrator on it. In the block, they replace the `<management IP address>` entries with the management IP addresses of the other machines in the deployment, adding or removing entries so there's one for each, and run the block once. When the block asks for a credential, they enter the local administrator account and its password. Step 2 checks this. Done when Step 2 prints `CLOUDCOMMON_PRESENT` on every machine.

The block opens a PowerShell remoting session to each address you list, with the credential you enter. On each machine whose CloudCommon folder is missing or has no module file, it copies `C:\Program Files\WindowsPowerShell\Modules\CloudCommon` to a temporary folder in `C:\Program Files\WindowsPowerShell` first, where only administrators can change files, so the module keeps those permissions when it's moved into place. It checks that every file arrived with the same size, and only then moves it into place, so a copy that fails partway never looks like a module. A folder that exists without a module file is renamed aside, not deleted. It doesn't change a machine whose folder already has a module file, and it removes the sessions when it's done.

**Changes:** creates `C:\Program Files\WindowsPowerShell\Modules\CloudCommon` on each listed machine where it's missing or has no module file, as a copy of the folder on this machine, and renames a folder without a module file to `CloudCommon.incomplete-<date and time>` under `C:\ProgramData`. Machines whose folder has a module file aren't affected. To undo the copy on a machine, remove that folder from it; the deployment then fails again at this step.

```powershell
& {
    # One entry for each other machine in the deployment: its management IP address.
    $listed = @('<management IP address>', '<management IP address>')
    $path = Join-Path $env:ProgramFiles 'WindowsPowerShell\Modules\CloudCommon'
    $sourceFiles = @(Get-ChildItem -LiteralPath $path -Recurse -File -Force -ErrorAction SilentlyContinue)
    if (@($sourceFiles | Where-Object { $_.Extension -in '.psd1', '.psm1' }).Count -eq 0) {
        Write-Output "CLOUDCOMMON_COPY_NOT_RUN: $path on $env:COMPUTERNAME is missing or has no module file. Run this block on a machine that has the module."
        return
    }
    if (@($listed | Where-Object { [string]::IsNullOrWhiteSpace($_) -or $_ -like '<*>' }).Count -gt 0) {
        Write-Output "CLOUDCOMMON_COPY_NOT_RUN: replace each <management IP address> with the management IP address of another machine in the deployment, then run the block."
        return
    }
    $credential = Get-Credential -Message 'Enter the deployment''s local administrator account and password (the same on every machine).'
    if ($null -eq $credential) {
        Write-Output "CLOUDCOMMON_COPY_NOT_RUN: no credential was entered, so nothing was changed."
        return
    }
    $thisMachine = @($env:COMPUTERNAME) + @(Get-NetIPAddress -ErrorAction SilentlyContinue | ForEach-Object { "$($_.IPAddress)" })
    $nodes = @($listed | ForEach-Object { $_.Trim() } | Where-Object { $thisMachine -notcontains $_ } | Sort-Object -Unique)
    $expected = @($sourceFiles | ForEach-Object { '{0}|{1}' -f $_.FullName.Substring($path.Length), $_.Length } | Sort-Object)
    $failed = 0
    $stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMddHHmmss', [Globalization.CultureInfo]::InvariantCulture)
    foreach ($node in $nodes) {
        $session = $null
        try {
            $session = New-PSSession -ComputerName $node -Credential $credential -ErrorAction Stop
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
| `CLOUDCOMMON_COPY_DONE` | Go to [Step 2](#step-2-confirm-every-machine-has-the-module). |
| `CLOUDCOMMON_COPY_INCOMPLETE` | Fix the cause each `CLOUDCOMMON_COPY_FAILED` line names, and run the block again. It skips machines that already have the module. An address that's wrong, or a machine that isn't running, can't be reached. `Access is denied` or a logon failure means the account or password is wrong: enter the deployment's local administrator account. A message about `TrustedHosts` means this machine doesn't trust that address for remoting: check the list with `(Get-Item WSMan:\localhost\Client\TrustedHosts).Value`, and contact Microsoft Support rather than adding addresses to it. If it fails again, contact Microsoft Support. |
| `CLOUDCOMMON_COPY_NOT_RUN` | Run the block on the machine the line describes, or fix the cause it names. |

## Step 2: Confirm every machine has the module

Run this read-only check on each machine in the deployment. It's the same check as in [Issue Validation](#issue-validation) and changes nothing.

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
| `CLOUDCOMMON_PRESENT` on every machine | Go to [Step 3](#step-3-unblock-the-cloudcommon-files). |
| `CLOUDCOMMON_MISSING` on a machine | Go back to [Step 1](#step-1-fix-the-other-machines-by-copying-the-cloudcommon-folder-from-the-seed-node) once. If a machine still prints it after that, contact Microsoft Support. |
| `CLOUDCOMMON_CHECK_UNAVAILABLE` | Run the check again in an elevated session on that machine. If it still prints this, contact Microsoft Support. |

## Step 3: Unblock the CloudCommon files

Run this block on each machine in the deployment. It removes the mark that Windows puts on files that came from another computer, which can stop PowerShell from loading the module.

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
| `CLOUDCOMMON_UNBLOCKED` | When every machine prints it, go to [Step 4](#step-4-retry-the-deployment). |
| `CLOUDCOMMON_MISSING` | The folder is gone from this machine, although Step 2 found it there. Don't retry the deployment. Contact Microsoft Support with the output of Step 2 and of this block. |
| `CLOUDCOMMON_UNBLOCK_FAILED` | Run the block again in an elevated session on that machine. If it fails again, contact Microsoft Support. |

## Step 4: Retry the deployment

**Operator action.** The administrator who started the deployment resumes it in the Azure portal: in the Azure Local instance, go to **Deployments** and select **Resume deployment** (see [Resume deployment](https://learn.microsoft.com/azure/azure-local/deploy/deploy-via-portal#resume-deployment)). This step only starts the deployment again; it doesn't change the CloudCommon folder. Done when the portal shows the deployment in progress again and it doesn't fail at the `CleanUpDeploymentPackageAndNugetStoreOnNonSeedNodes` step with the `CloudCommon` error.
