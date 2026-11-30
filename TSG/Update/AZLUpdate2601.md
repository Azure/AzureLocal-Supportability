# Azure Local Update Failed when updating from earlier preview versions (Local Identity Deployment, or ADLess Deployment) to 2601 with Error: "Access is denied"

**Severity:** High. On a system that uses local identity, the update to 2601 can't finish until the local administrator credential is back in the ECE service secret store, as described in [Mitigation](#mitigation). It's a software issue in the update: no hardware, driver, firmware, or network change is needed. An administrator who can run PowerShell on a cluster node with a local administrator account can apply the mitigation in a few minutes. Its steps don't restart a node or move a virtual machine. The resumed update might then restart machines, as in any solution update.

# Symptoms
An Update action plan fails with an AgentLifecycleManager error message "Access is denied" during update action plan.
```text
Connecting to remote server Node01 failed with the following error message : Access is denied. For more information, see the about_Remote_Troubleshooting Help topic.  
at New-AgentUpdateTriggerOnNode, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Roles\AgentLifecycleManager\AgentLifecycleManagerUtils.psm1: line 345  
at Update, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Classes\AgentLifecycleManager\AgentLifecycleManager.psm1: line 505  
at UpdateRuntimeAgents, C:\NugetStore\Microsoft.AzureStack.Infrastructure.Orchestration.AgentLifecycleManagerRole.1.25.0.2114\content\Powershell\Classes\AgentLifecycleManager\AgentLifecycleManager.psm1: line 158  
at , C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2510.0.1134\content\ECEWinService\InvokeInterfaceInternal.psm1: line 165  
at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2510.0.1134\content\ECEWinService\InvokeInterfaceInternal.psm1: line 160  
at , : line 50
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

**Check 2: the update failed with this error.** An action plan is a workflow that the orchestrator runs, such as the update. The command lists each failed action plan in which the `UpdateRuntimeAgents` step of `AgentLifecycleManager` failed with `Access is denied`, and it can take several seconds to finish. If it lists nothing, this article doesn't apply.

```powershell
Get-ActionPlanInstances | Where-Object { $_.Status -eq 'Failed' -and $_.ProgressAsXml -match "Type 'UpdateRuntimeAgents' of Role 'AgentLifecycleManager' raised an exception:\s+Connecting to remote server \S+ failed with the following error message : Access is denied" } | Format-Table InstanceID, ActionPlanName, Status, EndDateTime -AutoSize
```

If either check doesn't match, see [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2).

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | [Issue Validation](#issue-validation) lists the failed update action plan, and `Get-SolutionUpdate` shows the 2601 update in the `InstallationFailed` state. |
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
- Confirm that the update has stopped. In the output of the first command below, the 2601 update shows `InstallationFailed`. The second command lists the action plans that are still running, and it must list nothing. Moving the orchestrator cluster group, the clustered role that runs the orchestrator service, restarts that service, so if an action plan is listed, wait until it finishes and run the commands again.

```powershell
Get-SolutionUpdate | Format-Table DisplayName, Version, State -AutoSize
Get-ActionPlanInstances | Where-Object { $_.Status -notin 'Completed', 'Failed', 'Cancelled' } | Format-Table InstanceID, ActionPlanName, Status, StartDateTime -AutoSize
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

**Changes:** writes the user name and password that you enter to the `DomainAdmin` container of the ECE service secret store. The second command moves the orchestrator cluster group to another node, so that the service reads the credential from the store again. No virtual machine moves or stops. When `Get-Credential` prompts, enter the local administrator credential described above. To check that an account is in the `Administrators` group on a node, run `net localgroup Administrators` on that node: the account must be listed.

```powershell
Set-ECEServiceSecret -ContainerName DomainAdmin -Credential (get-Credential)
Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group" | Move-ClusterGroup
```

`Set-ECEServiceSecret` prints nothing when it succeeds, and `Move-ClusterGroup` then shows the group `Online` on another node. If you cancel the prompt, nothing is stored. If `Set-ECEServiceSecret` shows an error, don't resume the update: run this block again. On a single-machine system, there's no other node to move the group to: contact Microsoft Support before you resume the update.

Resume Solution Update: Once the credential update completed, the update can be resumed from Azure portal (or manually on the node with the following command).

Before you resume, confirm that the update can be resumed: run the commands in **Before you start** again. The 2601 update must show `InstallationFailed`, and no action plan can be running. Also confirm that `Get-ClusterGroup -Name "Azure Stack HCI Orchestrator Service Cluster Group"` shows the group `Online`.

**Changes:** resumes the failed update, which continues the installation.

**Plan for:** the rest of the update. Machines might restart during the installation, as in any solution update.

> [!WARNING]
> On a single-machine system, the restarts during the installation cause downtime.

```powershell
Get-SolutionUpdate | where State -eq InstallationFailed | Start-SolutionUpdate
```

After you run it, the update state changes from `InstallationFailed` to `Installing`. To verify the fix, track the update in the Azure portal, or run `Get-SolutionUpdate | Format-Table DisplayName, Version, State -AutoSize` until the update shows `Installed`. Then `Get-SolutionUpdateEnvironment | Format-Table State, CurrentVersion -AutoSize` shows `AppliedSuccessfully` and the new version. For details, see [Update Azure Local by using PowerShell](https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2).

If the update fails again with the same error, run [Issue Validation](#issue-validation) again, confirm that the account you entered is an active local administrator with the same password on every node, and run the Update Credential block again. If it still fails, [collect diagnostic logs](https://learn.microsoft.com/azure/azure-local/manage/collect-logs) and contact Microsoft Support. Include the `InstanceID` that Issue Validation lists.
