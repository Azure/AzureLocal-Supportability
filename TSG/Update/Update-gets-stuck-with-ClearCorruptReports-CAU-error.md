# Overview
In the course of updating a Azure Local cluster running you may run into the following error: 

`"A parameter cannot be found that matches parameter name 'ClearCorruptReports'"`. 

Note that this error may be encountered while running pre-update health checks (i.e. during `'CauPreHealthCheck'` step) or after the completion of update run while validating the end result (during the `'EvalCauRetryApplicability'` step). 

As long as the error string indicates a failure to find parameter called ClearCorruptReports, this document is applicable.

# Symptoms
While attempting to update your cluster, you may run into this issue and fail with an error message similar to the one described in this documentation. Once you hit this issue, the subsequent retry attempts will all result in the same error and update may get stuck in either of `CauPreHealthCheck` or `EvalCauRetryApplicability` steps since both of these steps will try to use the `Invoke-CauRun ForceRecovery` cmdlet with the `ClearCorruptReports` option and that will keep failing. The error string in either of the cases will be as follows:

- `Type 'CauPreHealthCheck' of Role 'CAU' raised an exception: A parameter cannot be found that matches parameter name 'ClearCorruptReports'. at CauPreHealthCheck, C:\NugetStore\Microsoft.AS.CAU.10.2506.1.2\content\Classes\CAU\CAU.psm1: line 195 at , C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2506.0.989\content\ECEWinService\InvokeInterfaceInternal.psm1: line 163` 

- `Type 'EvalCauRetryApplicability' of Role 'CAU' raised an exception: EvalCauRetryApplicability action plan failure. A parameter cannot be found that matches parameter name 'ClearCorruptReports'. Stack Trace: at EvalCauRetryApplicability, C:\NugetStore\Microsoft.AS.CAU.10.2506.1.2\content\Classes\CAU\CAU.psm1: line 1301 at <ScriptBlock>, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2505.0.953\content\ECEWinService\InvokeInterfaceInternal.psm1: line 157`

# Issue Validation
Any indication about the ClearCorruptReports not being present is enough signal to safely confirm that it is the same issue and the following mitigation can be applied.

To confirm it on a machine, run this read-only check on each machine of the cluster. It starts a new Windows PowerShell process and asks which `Invoke-CauRun` command that new session uses, because the update's Cluster-Aware Updating health check runs `Invoke-CauRun` in a new session too. A check in the window you already have open can show a different answer: once a module is loaded in a session, its commands win over every other module on the machine, so a session that already loaded Cluster-Aware Updating keeps reporting that copy. The check changes nothing.

```powershell
& {
    try {
        $answer = @(powershell.exe -NoProfile -NonInteractive -Command {
            $cmd = Get-Command -Name Invoke-CauRun -ErrorAction Stop
            if ($cmd.Parameters.ContainsKey('ClearCorruptReports')) { 'PRESENT' } else { 'ABSENT' }
            "Invoke-CauRun comes from module $($cmd.ModuleName) $($cmd.Version) in $($cmd.Module.ModuleBase)"
        } 2>&1)
        if ($LASTEXITCODE -ne 0 -or $answer.Count -lt 1 -or @('PRESENT', 'ABSENT') -notcontains "$($answer[0])") {
            Write-Output "CLEAR_CORRUPT_REPORTS_UNAVAILABLE: a new Windows PowerShell session on $env:COMPUTERNAME couldn't inspect Invoke-CauRun: $(@($answer) -join ' ')"
            return
        }
        Write-Output "CLEAR_CORRUPT_REPORTS_$($answer[0]): on $env:COMPUTERNAME. $($answer[1])"
        Write-Output "Operating system build: $([Environment]::OSVersion.Version.Build)"
    }
    catch {
        Write-Output "CLEAR_CORRUPT_REPORTS_UNAVAILABLE: couldn't start a new Windows PowerShell session on ${env:COMPUTERNAME}: $($_.Exception.Message)"
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `CLEAR_CORRUPT_REPORTS_ABSENT` | A new session on this machine uses an `Invoke-CauRun` without the `-ClearCorruptReports` parameter, so a recovery that passes it fails with this error. | This article applies. Go to [Mitigation Details](#mitigation-details). |
| `CLEAR_CORRUPT_REPORTS_PRESENT` | `Invoke-CauRun` on this machine has the parameter. | If every machine prints it, this isn't the cause of the error. Contact Microsoft Support with the full error text. |
| `CLEAR_CORRUPT_REPORTS_UNAVAILABLE` | The check couldn't start a new session or find `Invoke-CauRun`. The line says why. | Fix the cause the line names, for example sign in with an administrator account, and run the check again. If it still prints this, contact Microsoft Support. |

## Where this failure appears

These results were read on a machine whose new Windows PowerShell sessions use an `Invoke-CauRun` without `-ClearCorruptReports`, while that was the case. A missing parameter changes nothing on the machine until the update's Cluster-Aware Updating step runs `Invoke-CauRun -ForceRecovery -ClearCorruptReports`, so most surfaces show the problem only as that step's error, described in [Symptoms](#symptoms).

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the affected machine, the check above prints `CLEAR_CORRUPT_REPORTS_ABSENT` and names the module the new session's `Invoke-CauRun` comes from. A check in a window that already loaded the `ClusterAwareUpdating` module can still report the parameter as present, which is why the check starts a new session. |
| Azure portal | shown | Only after an update fails. Before the update runs, it isn't evident: a system health check of every machine, run while the parameter was missing (`Invoke-SolutionUpdatePrecheck -SystemHealth`, read with `Get-SolutionUpdateEnvironment -FullHealthCheckDetails`), which is what the **Updates** page shows as the readiness check, had no result that names `ClearCorruptReports` or `Invoke-CauRun`, because the health check doesn't run the recovery that uses the parameter. After the update fails at `CauPreHealthCheck` or `EvalCauRetryApplicability`, the **Updates** page shows the update as failed, and its details show the failing step and its failure message, which is the error in [Symptoms](#symptoms). This part is from documented behavior, not observed live ([Identify which step failed](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2#identify-which-step-failed)). On a machine, `Get-SolutionUpdateRun -Update` returns the same update run, and each of its steps has a `Name`, a `Status`, and an `ErrorMessage`. |
| Windows event logs | not-evident | Scope checked: on the affected machine, every event written while the parameter was missing in the Environment Checker, Azure Stack, health, update, deployment, failover clustering, Application, System, and PowerShell logs. None names `ClearCorruptReports`, because a missing parameter writes no event until a command uses it. |
| Cluster logs using Get-ClusterLog | not-evident | Scope checked: `Get-ClusterLog -TimeSpan` for every machine, over the minutes the parameter was missing. No line names `ClearCorruptReports`, because the PowerShell module isn't a cluster resource. |
| Windows Failover Cluster Manager | not-evident | Scope checked: the state of every machine, role, and resource while the parameter was missing, compared with just before. Nothing changed state and no failover clustering warning or error named it, because the module isn't part of any role. |
| Windows Admin Center (standalone host) | not-evident | Scope checked: the data that Windows Admin Center's own tools receive from the affected machine while the parameter was missing: the **Events** tool (Application, System, and AzStackHciEnvironmentChecker logs), the cluster **Updates** tool, and the cluster dashboard **Alerts**. None names `ClearCorruptReports`, because they read event logs, update records, and health faults, and a missing parameter appears in none of them. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | not-evident | From documented behavior, not observed live. Windows Admin Center in the Azure portal gives the same tools as Windows Admin Center on premises, including the **Events** tool and the cluster dashboard ([Manage Azure Local clusters using Windows Admin Center in Azure](https://learn.microsoft.com/windows-server/manage/windows-admin-center/azure/manage-hci-clusters)), and the dashboard shows active cluster health faults as alerts ([Network HUD health faults and events](https://learn.microsoft.com/windows-server/networking/network-hud-overview#network-hud-health-faults-and-events)). An `Invoke-CauRun` without `-ClearCorruptReports` writes no event and raises no health fault, as the rows above show, so these tools don't show it either, on the affected machine, while the parameter is missing. |
| Component / tool log files (on disk) | not-evident | Scope checked: on the affected machine, files written while the parameter was missing under every profile's `.AzStackHci` folder, `C:\CloudDeployment\Logs`, `C:\MASLogs`, and the infrastructure share's `Updates\HealthCheck` folder. None names `ClearCorruptReports`, because nothing writes about the parameter until the update's Cluster-Aware Updating step fails, as shown in [Symptoms](#symptoms). |

# Cause
In ECE CAU action plan, the CauPreHealthCheck and EvalCauRetryApplicability interfaces check if currently there is any state that needs to be cleared. We do this by running `Get-CauRun` cmdlet, and if it returns RunFailed then action plan will try to run the ForceRecovery. We have recently shipped an improvement in this step which utilizes a newly added parameter, ClearCorruptReports for additional cleanup.

However, the parameter ClearCorruptReports is available in the CAU engine only on 24H2+ OS builds, and the fix mentioned above does not check for OS version. So, a system which is running OS version 23H2 or below trying to run the ForceRecovery with ClearCorruptReports option will always hit this error.

# Mitigation Details
The only mitigation is to manually reset the CAU state by running the force recovery in PowerShell. Run every block below in an elevated Windows PowerShell session on a machine of the cluster.

## Step 1: Confirm all the machines are up

This check reads the state of each machine in the cluster and changes nothing.

```powershell
& {
    try {
        $nodes = @(Get-ClusterNode -ErrorAction Stop)
    }
    catch {
        Write-Output "CLUSTER_NODES_UNKNOWN: couldn't read the cluster machines: $($_.Exception.Message)"
        return
    }
    $notUp = @($nodes | Where-Object { "$($_.State)" -ne 'Up' })
    if ($nodes.Count -eq 0) { Write-Output 'CLUSTER_NODES_UNKNOWN: no cluster machine was returned.' }
    elseif ($notUp.Count -eq 0) { Write-Output "CLUSTER_NODES_ALL_UP: all $($nodes.Count) machines are Up." }
    else { Write-Output "CLUSTER_NODES_NOT_ALL_UP: $(@($notUp | ForEach-Object { '{0} is {1}' -f $_.Name, $_.State }) -join '; ')" }
}
```

Continue only when it prints `CLUSTER_NODES_ALL_UP`. For `CLUSTER_NODES_NOT_ALL_UP`, bring the machines it names back up first, then run the check once more. For `CLUSTER_NODES_UNKNOWN`, fix the cause the line names and run it once more. If it still doesn't print `CLUSTER_NODES_ALL_UP`, contact Microsoft Support.

## Step 2: Reset the CAU state

Run this block once. It runs `Invoke-CauRun -ForceRecovery -Force` only on the machine that owns the cluster's `Cluster Group`, so you can run it on any machine: the others print which machine to use and change nothing. It runs the recovery only while `Get-CauRun` reports `RunFailed`, the state that makes the update retry the recovery and fail.

> [!WARNING]
> `Invoke-CauRun -ForceRecovery` overrides the mechanism that keeps two update coordinators from updating the cluster at the same time. Run it only when no update is running on the cluster.

**Changes:** clears the state that the failed Cluster-Aware Updating run left on the cluster. It doesn't install updates, restart machines, or affect running workloads.

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output "CAU_RECOVERY_NOT_RUN: couldn't read which machine owns the Cluster Group: $($_.Exception.Message)"
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output "CAU_RECOVERY_SKIPPED_NOT_OWNER: $owner owns the Cluster Group. Run this step there. Nothing was changed."
        return
    }
    try {
        $run = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output "CAU_RECOVERY_NOT_RUN: couldn't read the CAU run state: $($_.Exception.Message)"
        return
    }
    if ($run.Count -eq 0 -or "$($run[0])" -ne 'RunFailed') {
        Write-Output "CAU_RECOVERY_NOT_NEEDED: Get-CauRun reports $(if ($run.Count) { "$($run[0])" } else { 'nothing' }), not RunFailed. Nothing was changed."
        return
    }
    try {
        Invoke-CauRun -ForceRecovery -Force -ErrorAction Stop | Out-Null
        Write-Output 'CAU_RECOVERY_DONE: ran Invoke-CauRun -ForceRecovery -Force'
    }
    catch {
        Write-Output "CAU_RECOVERY_FAILED: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
| --- | --- |
| `CAU_RECOVERY_DONE` or `CAU_RECOVERY_NOT_NEEDED` | Go to Step 3. |
| `CAU_RECOVERY_SKIPPED_NOT_OWNER` | Run this step on the machine the line names. |
| `CAU_RECOVERY_NOT_RUN` or `CAU_RECOVERY_FAILED` | Fix the cause the line names and run the step again once. If it prints the same result again, contact Microsoft Support with the output. |

## Step 3: Verify the CAU state was reset

This check reads the CAU run state and changes nothing.

```powershell
& {
    try {
        $run = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output "CAU_RUN_STATE_UNKNOWN: couldn't read the CAU run state: $($_.Exception.Message)"
        return
    }
    if ($run.Count -gt 0 -and "$($run[0])" -eq 'RunNotInProgress') { Write-Output 'CAU_RUN_NOT_IN_PROGRESS' }
    else { Write-Output "CAU_RUN_NOT_CLEAR: Get-CauRun reports $(if ($run.Count) { "$($run[0])" } else { 'nothing' })." }
}
```

Continue only when it prints `CAU_RUN_NOT_IN_PROGRESS`. For `CAU_RUN_NOT_CLEAR` or `CAU_RUN_STATE_UNKNOWN`, don't retry the update; contact Microsoft Support with the output.

## Step 4: Retry the update

**Operator action.** The administrator who manages the cluster retries the update that failed with the `ClearCorruptReports` error, from the cluster's **Updates** page in the Azure portal or with `Get-SolutionUpdate | Where-Object State -eq 'InstallationFailed'` in PowerShell, then `Start-SolutionUpdate` on that update only. If more than one update shows `InstallationFailed`, select the one whose failed step's error names `ClearCorruptReports` (in the update's details on the **Updates** page, or in the `ErrorMessage` of the failed step that `Get-SolutionUpdateRun -Update` returns) and leave the others for their own troubleshooting. Done when the update shows **Installing** again and doesn't fail at `CauPreHealthCheck` or `EvalCauRetryApplicability` with the `ClearCorruptReports` error.
