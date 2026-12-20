# Overview
An Azure Local update can fail when the Arc resource bridge (ARB) VM is offline. The ARB VM runs as a cluster role whose name is a long hexadecimal string followed by `-control-plan` and more characters, for example `<hex>-control-plane-0-<suffix>`, or `<hex>-control-plan<5 characters>-<suffix>` where the name is shortened; while it is offline, the update can't upgrade the resource bridge and stops with one of the errors below. Use the errors to match the issue.

You can also use this article before you start an update, to find and fix an offline ARB VM ahead of time.

**Severity:** High while an update is running, because the update can't continue until the ARB VM is online. Outside an update, the resource bridge is unavailable for as long as the VM is offline.

**What is affected:** while the ARB VM is offline, Azure can't manage the cluster's Azure Local VMs and other Arc resources through the resource bridge. Workloads that are already running keep running. Starting the ARB VM's cluster role doesn't restart or move workload VMs, and no hardware action is needed.

**Example error message:**

 (The following example applies to all versions of Azure Local, note the part "[ResourceBridge Status = Offline]")
```
Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception:

[UpgradeArbAndExtensions :VMSS extension upgrade] Get-ArcHciMgmt returned components that are in failure state before upgrading VMSS extension. Failed component status checks [ResourceBridge Status  = Offline]
```
(The following example applies to Update version 2510 and later)
```
Type 'EnsureArbVmResourceState' of Role 'MocArb' raised an exception:
 
A positional parameter cannot be found that accepts argument '...'.
```
---

# Cause
The ARB may go Offline for many reasons, including a known issue related to CAU orchestration. Apart from the short time while the ARB VM itself is being updated, its cluster role is expected to stay online. 

---

# Validation
Check whether the ARB VM's cluster role is offline. Run this on any machine in the cluster; it changes nothing. It selects the resource bridge's role by its name, a long hexadecimal string followed by `-control-plan`, so it finds the role whether its name continues `-control-plane-0-` or is shortened to `-control-plan` and five more characters. It doesn't pick up the control-plane roles of AKS Arc clusters, whose names also contain `control-plane` but start with the AKS cluster's name.
```powershell
& {
    try {
        $roles = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { $_.Name -match '^[0-9a-f]{40,50}-control-plan' })
    }
    catch {
        Write-Output "ARB_ROLE_UNAVAILABLE: Get-ClusterGroup failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    if ($roles.Count -eq 0) {
        Write-Output 'ARB_ROLE_NOT_FOUND: no cluster role matches the resource bridge name pattern.'
        return
    }
    if ($roles.Count -gt 1) {
        Write-Output "ARB_ROLE_AMBIGUOUS: $($roles.Count) cluster roles match the resource bridge name pattern: $(($roles | ForEach-Object { $_.Name }) -join ', ')"
        return
    }
    Write-Output "ARB_ROLE_STATE: $($roles[0].Name) is $($roles[0].State) (owner node $($roles[0].OwnerNode))."
}
```
- `ARB_ROLE_STATE` with `Offline`: this is the issue; continue with **Mitigation Steps**. With `Online`, the ARB VM isn't offline and this isn't the issue.
- `ARB_ROLE_NOT_FOUND`: the cluster has no resource bridge role, which is also not this issue.
- `ARB_ROLE_AMBIGUOUS`: more than one role matches, so the check can't tell which one is the resource bridge. Don't continue with the mitigation; contact Microsoft support with the output.
- `ARB_ROLE_UNAVAILABLE`: the cluster roles couldn't be read. Run the check in an elevated PowerShell session on a machine in the cluster; if it prints `ARB_ROLE_UNAVAILABLE` again, contact Microsoft support with the error it prints.

If the role isn't `Offline` and the update still fails, contact Microsoft support.

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The check under **Validation**, run on any node, prints `ARB_ROLE_STATE` with the ARB VM's cluster role `Offline`. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Event Viewer > Applications and Services Logs > Microsoft > Windows > Health-Hci > Operational, Event ID 8710 from the provider `Microsoft-Windows-Health-Hci`: an `HciMetric.ClusterResource.State` record whose `Instance` is the ARB VM's configuration (its name is a long hexadecimal string followed by `-control-plan`) with `CounterValue` 3, which is `Offline`. The event is on the node that owns the role; if you aren't sure which node that is, check each one. |
| Cluster logs using Get-ClusterLog | shown | The cluster log (`Get-ClusterLog`) records the ARB VM's virtual machine resource (its name is a long hexadecimal string followed by `-control-plan`) going `Offline`. `Get-ClusterLog` run on any node collects the cluster log of every node. |
| Windows Failover Cluster Manager | shown | In **Roles**, the resource bridge's role (a long hexadecimal name followed by `-control-plan`) shows `Offline`. |
| Windows Admin Center (standalone host) | shown | In **Events**, connected to the node that owns the role (if you aren't sure which node that is, check each one), the System log shows Event ID 233 from `Microsoft-Windows-Hyper-V-VmSwitch` for the removal of the ARB VM's network adapter (its friendly name contains `control-plane`; on a cluster that also runs AKS Arc, AKS control-plane VMs match too, so compare it with the resource bridge's role name in Failover Cluster Manager). This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | absent | Not characterized. |

---

# Mitigation Steps 
The mitigation starts the ARB VM's cluster role. Run it on any machine in the cluster.

**Changes:** starts the one cluster role whose name matches the resource bridge pattern (a long hexadecimal string followed by `-control-plan`), which starts the ARB VM. If no role or more than one role matches, it starts nothing. It doesn't change other cluster roles or workload VMs.

```powershell
& {
    try {
        $roles = @(Get-ClusterGroup -ErrorAction Stop | Where-Object { $_.Name -match '^[0-9a-f]{40,50}-control-plan' })
    }
    catch {
        Write-Output "ARB_ROLE_UNAVAILABLE: Get-ClusterGroup failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    if ($roles.Count -ne 1) {
        Write-Output "ARB_ROLE_NOT_STARTED: $($roles.Count) cluster role(s) match the resource bridge name pattern, so nothing was started. Matches: $(($roles | ForEach-Object { $_.Name }) -join ', ')"
        return
    }
    $name = $roles[0].Name
    try {
        Start-ClusterGroup -Name $name -ErrorAction Stop | Out-Null
    }
    catch {
        Write-Output "ARB_ROLE_START_ERROR: Start-ClusterGroup failed for $name. Error: $($_.Exception.Message)"
    }
    # Check the resource state again
    Write-Output "ARB_ROLE_STATE: $name is $((Get-ClusterGroup -Name $name).State)."
}
```

# Verify the fix
The last line of the previous block, `ARB_ROLE_STATE`, shows the resource bridge role's state again. The fix worked when its state is `Online`. If it's still `Offline` or `Failed`, run the previous block once more; if it still isn't `Online`, contact Microsoft support with that output. If the block prints `ARB_ROLE_NOT_STARTED`, it started nothing: with 0 matches this isn't the issue, and with more than one match contact Microsoft support with the list it prints. If it prints `ARB_ROLE_UNAVAILABLE`, run it in an elevated PowerShell session on a machine in the cluster.

The resource bridge status in Azure can stay `Running` for at least several minutes after the role goes offline, so judge the problem and the fix by the role's state on the cluster, not by the status in Azure.

# Retry the update only if an update failed
The ARB VM resource can go offline when no update is running. Retry an update only if one actually failed; otherwise there is nothing to retry. This read-only check lists updates in a failed state. Run it on one machine in the cluster.

```powershell
& {
    $updates = $null
    try {
        $updates = @(Get-SolutionUpdate -ErrorAction Stop)
    }
    catch {
        Write-Output "UPDATE_STATE_UNAVAILABLE: Get-SolutionUpdate failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    $failed = @($updates | Where-Object { "$($_.State)" -like '*Failed' })
    if ($failed.Count -gt 0) {
        Write-Output "FAILED_UPDATE_FOUND: $($failed.Count) update(s) in a failed state."
        foreach ($u in $failed) { Write-Output "  $($u.DisplayName) | $($u.State) | $($u.ResourceId)" }
    }
    else {
        Write-Output "NO_FAILED_UPDATE: no update is in a failed state."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `FAILED_UPDATE_FOUND` | An update is in a failed state. | If its state is `HealthCheckFailed`, fix the failed health checks first (see [Troubleshoot health check failures](https://learn.microsoft.com/azure/azure-local/manage/troubleshoot-health-check-failures?pivots=management-tool-powershell)). Then retry that update the same way you started it (the Azure portal or PowerShell). |
| `NO_FAILED_UPDATE` | No update failed. | Don't retry one. Starting the ARB VM resource was the whole fix: confirm that the `ARB_ROLE_STATE` line from the mitigation block shows the role `Online`. |
| `UPDATE_STATE_UNAVAILABLE` | The update state couldn't be read. | Fix the error it prints and run the check once more. If it prints `UPDATE_STATE_UNAVAILABLE` again, contact Microsoft support. |

---

If the update still fails after the ARB VM's role is `Online`, contact Microsoft support.

---
