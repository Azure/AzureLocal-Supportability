# Azure Local Update Failed when updating from earlier preview versions (Local Identity Deployment, or ADLess Deployment) to 2601 with Error: "Access is denied"

**Severity:** High. On a system that uses local identity, the update to 2601 can't finish until the local administrator credential is back in the ECE service secret store, as described in [Mitigation](#mitigation). It's a software issue in the update: no hardware, driver, firmware, or network change is needed. An administrator who can run PowerShell on a cluster node with a local administrator account can apply the mitigation in a few minutes. Its steps don't restart a node or move a virtual machine. The resumed update might then restart machines, as in any solution update.

# Symptoms
An Update action plan fails with an AgentLifecycleManager error message "Access is denied" during update action plan.
```text
Connecting to remote server Node01 failed with the following error message : Access is denied. For more information, see the about_Remote_Troubleshooting Help topic.  
at New-AgentUpdateTriggerOnNode, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Roles\AgentLifecycleManager\AgentLifecycleManagerUtils.psm1: line 345  
at Update, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Classes\AgentLifecycleManager\AgentLifecycleManager.psm1: line 505  
at UpdateRuntimeAgents, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Classes\AgentLifecycleManager\AgentLifecycleManager.psm1: line 158  
at , C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2510.0.1134\content\ECEWinService\InvokeInterfaceInternal.psm1: line 165  
at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2510.0.1134\content\ECEWinService\InvokeInterfaceInternal.psm1: line 160  
at , : line 50
```

# Issue Validation

Run these read-only commands in an elevated Windows PowerShell session (**Run as administrator**) on any node of the cluster. They don't change anything. This article applies only when both checks match: a generic `Access is denied` error alone doesn't identify this issue.

**Check 1: the system uses local identity.** In the output, `Value` is `2` for local identity with Azure Key Vault, `1` for Active Directory, and `0` for neither. If it isn't `2`, this article doesn't apply.

```powershell
Get-ClusterResource "Cluster Name" | Get-ClusterParameter ADAware
```

Sample output on a system that uses local identity:

```output
Object       Name    Value Type
------       ----    ----- ----
Cluster Name ADAware 2     UInt32
```

**Check 2: the latest attempt of the 2601 update failed with this error.** An action plan is a workflow that the orchestrator runs, such as the update. Each attempt to install an update, including each resume, is an update run with its own action plan. The block finds the 2601 update in the `InstallationFailed` state, takes its latest update run, and checks the `UpdateRuntimeAgents` step of `AgentLifecycleManager` in that run's action plan. It can take several seconds to finish. Paste or run the whole block at once. It prints one `RESULT` line:

- `RESULT: THIS ISSUE`: the latest attempt failed in that step with `Access is denied`.
- `RESULT: NOT THIS ISSUE`: no 2601 update is in the `InstallationFailed` state, or its latest attempt failed for another reason. This article doesn't apply, even if an earlier attempt failed with this error.
- An error instead of a `RESULT` line: a command failed, so the result is unknown. Run the block again in a few minutes, and don't continue until it prints a `RESULT` line.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $failed = @(Get-SolutionUpdate | Where-Object { $_.State -eq 'InstallationFailed' -and "$($_.Version)" -like '12.2601.*' })
    if (-not $failed.Count) {
        Write-Output 'RESULT: NOT THIS ISSUE - no 2601 update is in the InstallationFailed state.'
        return
    }
    $run = $failed | Get-SolutionUpdateRun | Sort-Object TimeStarted | Select-Object -Last 1
    if (-not $run) { throw 'The failed 2601 update has no update run.' }
    $id = ($run.ResourceId -split '/')[-1]
    $plan = Get-ActionPlanInstance -actionPlanInstanceID $id -ErrorAction Stop
    if (-not $plan) { throw "Action plan $id of the latest update run wasn't found." }
    [xml]$progress = $plan.ProgressAsXml
    $pattern = "Type 'UpdateRuntimeAgents' of Role 'AgentLifecycleManager' raised an exception:\s+Connecting to remote server \S+ failed with the following error message : Access is denied"
    $tasks = @($progress.SelectNodes("//Task[@InterfaceType='UpdateRuntimeAgents' and @Status='Error']") | Where-Object { $_.InnerText -match $pattern })
    if ($plan.Status -eq 'Failed' -and $tasks.Count) {
        Write-Output "RESULT: THIS ISSUE - the latest attempt, action plan $id, failed in UpdateRuntimeAgents with Access is denied."
    } else {
        Write-Output "RESULT: NOT THIS ISSUE - the latest attempt, action plan $id, is $($plan.Status), and its UpdateRuntimeAgents step didn't fail with Access is denied."
    }
}
```

If either check doesn't match, see [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2).

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | [Issue Validation](#issue-validation) check 2 prints `RESULT: THIS ISSUE` with the action plan of the latest attempt, and `Get-SolutionUpdate` shows the 2601 update in the `InstallationFailed` state. |
| Azure portal | shown | The failed update appears in the update history of your Azure Local instance and in Azure Update Manager. **View details** shows the error in [Symptoms](#symptoms). After the mitigation, **Try again** resumes the update, as described in [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2#resume-an-update). |
| Windows event logs | absent | Not characterized. |
| Cluster logs (`Get-ClusterLog`) | absent | Not characterized. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | not applicable | Windows Admin Center isn't supported on systems that use local identity with Azure Key Vault. See [Tool compatibility](https://learn.microsoft.com/azure/azure-local/deploy/deployment-local-identity-with-key-vault-overview#tool-compatibility-in-azure-local-environments-configured-with-azure-key-vault). |
| Windows Admin Center in the Azure portal | not applicable | Windows Admin Center isn't supported on systems that use local identity with Azure Key Vault, as described in the same tool compatibility section. |
| Component / tool log files | absent | Not characterized. |

# Cause
User provided local admin credentials are removed in ECE Store to avoid the situation needing to keep stored credential in-sync, given this is a customer owned local admin account. The update process has a step still trying to access this credential from the ECE Store instead of the input parameters from the update process with local admin credentials for day-N operations.

In detail: early in the update, a step replaces the stored local administrator credential with a placeholder. On a system that uses local identity, it does the same in the `DomainAdmin` container of the ECE service secret store, where the orchestrator service keeps the credentials that it uses, encrypted. In 2601, the later `UpdateRuntimeAgents` step of the `AgentLifecycleManager` role still opens a remote PowerShell session to each node with the credential from that container, so the session fails with `Access is denied`. The mitigation puts an active local administrator credential back in the container. From 2602, the step connects without the stored credential when it was replaced, and later updates replace the restored credential with the placeholder again in the same early step.

# Mitigation
This issue is addressed in 2602, if customers can wait and update from earlier version to 2602+. This issue will be resolved.

If customer already started the update to 2601 and would like to complete the update, follow the following steps to add the local admin credential into the ECE Service Secret store after the update failed. After the credential update, the update can be resumed.  This credential should be an active local user credential in "Administrators" Group for every node in the cluster.

**Before you start:**

- Run the commands in an elevated Windows PowerShell session (**Run as administrator**) on a cluster node.
- On a single-machine system, don't continue: contact Microsoft Support. The credential refresh below moves the orchestrator cluster group to another node, and a single-machine system has none. The block below shows how many nodes the cluster has.
- Confirm that the update has stopped. Moving the orchestrator cluster group, the clustered role that runs the orchestrator service, restarts that service, so no action plan can be running. Paste or run the whole block below at once. It lists the updates and the action plans that are still running, and it ends with a `Checked:` line only when every command in it finished without an error. Continue only when the block ends with that line, the 2601 update shows `InstallationFailed`, no action plan is listed, and the cluster has more than one node. If an action plan is listed, wait until it finishes and run the block again. If the block shows an error instead of the `Checked:` line, the result is unknown: don't continue, and run the block again in a few minutes.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $updates = @(Get-SolutionUpdate)
    $running = @(Get-ActionPlanInstances -ErrorAction Stop | Where-Object { $_.Status -notin 'Completed', 'Failed', 'Cancelled' })
    $nodes = @(Get-ClusterNode)
    $updates | Format-Table DisplayName, Version, State -AutoSize
    $running | Format-Table InstanceID, ActionPlanName, Status, StartDateTime -AutoSize
    Write-Output "Checked: $($running.Count) action plan(s) still running, $($nodes.Count) node(s) in the cluster."
}
```

Prerequisite: First check where the Orchestrator Service is and move it to the node you currently login. If you are already on the same node running the service, skip this step.

**Changes:** moves the orchestrator cluster group to the node you're signed in to. The Azure Stack HCI Orchestrator Service stops on its current node and starts on this node. The group contains only this service, so no virtual machine moves or stops.

```powershell
# Check if Orchestrator Group Exists and what node it is running at
Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group"

# Check where you are running
Hostname

# Move the cluster group to this node
Move-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group" -Node (Hostname)
```

The move command waits until the move finishes. It then shows the group `Online`, with this node as `OwnerNode`:

```output
Name                                               OwnerNode State
----                                               --------- -----
Azure Stack HCI Orchestrator Service Cluster Group Node01    Online
```

If the group was already on this node, the move changes nothing and shows the same result. If the group isn't `Online` on this node, or a command shows an error, stop and contact Microsoft Support.

Update Credential: This is the command to update the credential and then move the cluster to refresh the credential from store:

**Changes:** writes the user name and password that you enter to the `DomainAdmin` container of the ECE service secret store. The orchestrator uses this store for the whole cluster, not only for this node. The block then moves the orchestrator cluster group to another node, so that the service reads the credential from the store again. No virtual machine moves or stops. The block first checks that the group runs on this node, and changes nothing if it doesn't. When `Get-Credential` prompts, enter the local administrator credential described above. To check that an account is in the `Administrators` group on a node, run `net localgroup Administrators` on that node: the account must be listed.

> [!WARNING]
> This article has no step that removes the credential from the store again. It stays in the `DomainAdmin` container until a later update replaces it with the placeholder in its **Refresh orchestrator credentials** step. If the block prints `RESULT: NOT REFRESHED`, or the update still fails after the retry described at the end of this article, don't remove or change the stored credential yourself: contact Microsoft Support.

Paste or run the whole block at once.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ownerBefore = (Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group").OwnerNode.Name
    if ($ownerBefore -ne (Hostname)) {
        Write-Output "RESULT: STOPPED - the orchestrator cluster group runs on $ownerBefore, not on this node. Nothing was changed."
        return
    }
    Set-ECEServiceSecret -ContainerName DomainAdmin -Credential (get-Credential) -ErrorAction Stop
    try {
        $null = Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group" | Move-ClusterGroup
        $group = Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group"
        $state = "the orchestrator cluster group is $($group.State) on $($group.OwnerNode.Name)"
    } catch {
        $group = $null
        $state = "the move failed: $($_.Exception.Message)"
    }
    if ($group -and $group.OwnerNode.Name -ne $ownerBefore -and "$($group.State)" -eq 'Online') {
        Write-Output "RESULT: REFRESHED - the orchestrator cluster group moved from $ownerBefore to $($group.OwnerNode.Name) and is Online."
    } else {
        Write-Output "RESULT: NOT REFRESHED - the credential was written, but $state (before the move: $ownerBefore). Don't resume the update. Contact Microsoft Support."
    }
}
```

The block prints one `RESULT` line:

- `RESULT: REFRESHED`: the credential was written, and the group moved to another node and is `Online`, so the service reads the new credential. Continue with Resume Solution Update.
- `RESULT: NOT REFRESHED`: the credential was written, but the move failed, or the group didn't move to another node or isn't `Online` there. The service might still use the old credential. Don't resume the update. Contact Microsoft Support.
- `RESULT: STOPPED`: the group doesn't run on this node, so nothing was changed. Run **Before you start** and the Prerequisite block, then this block again.

If the block shows an error instead of a `RESULT` line, the group wasn't moved. For example, if you cancel the prompt, nothing is stored. Don't resume the update: run **Before you start**, the Prerequisite block, and this block again.

Resume Solution Update: Once the credential update completed, the update can be resumed from Azure portal (or manually on the node with the following command).

Resume only after the Update Credential block printed `RESULT: REFRESHED`. Then run the **Before you start** block again to confirm that the update can be resumed: it must end with its `Checked:` line, the 2601 update must show `InstallationFailed`, and no action plan can be running.

**Changes:** resumes the failed update, which continues the installation on every machine in the cluster.

**Plan for:** the rest of the update. Machines might restart during the installation, as in any solution update.

> [!WARNING]
> On a single-machine system, the restarts during the installation cause downtime.

```powershell
Get-SolutionUpdate | where State -eq InstallationFailed | Start-SolutionUpdate
```

`Start-SolutionUpdate` asks you to confirm before it starts: enter `Y`. After that, the update state changes from `InstallationFailed` to `Installing`. To verify the fix, track the update in the Azure portal, or run `Get-SolutionUpdate | Format-Table DisplayName, Version, State -AutoSize` until the update shows `Installed`. Then `Get-SolutionUpdateEnvironment | Format-Table State, CurrentVersion -AutoSize` shows `AppliedSuccessfully` and the new version. For details, see [Update Azure Local by using PowerShell](https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2).

If the update fails again with the same error, run [Issue Validation](#issue-validation) again and confirm that the account you entered is an active local administrator with the same password on every node. Then run **Before you start**, the Prerequisite block, and the Update Credential block again, in that order: the credential refresh moved the orchestrator cluster group away from the node you're signed in to, and the Prerequisite block moves it back. If it still fails, [collect diagnostic logs](https://learn.microsoft.com/azure/azure-local/manage/collect-logs) and contact Microsoft Support. Include the `RESULT` line that Issue Validation check 2 prints.
