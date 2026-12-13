# Overview
An Azure Local update can fail when the Arc resource bridge (ARB) VM is offline. The ARB VM runs as a cluster role whose name contains `control-plane`; while it is offline, the update can't upgrade the resource bridge and stops with one of the errors below. Use the errors to match the issue.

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
Check whether the ARB VM's cluster role is offline. Run this on any machine in the cluster; it changes nothing:
```powershell
Get-ClusterGroup -Name "*control-plan*"
```
If the `State` is `Offline`, this is the issue; continue with **Mitigation Steps**. If it is `Online`, the ARB VM isn't offline and this isn't the issue. If the command prints nothing, the cluster has no ARB VM role with that name, which is also not this issue. In either case, if the update still fails, contact Microsoft support.

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | `Get-ClusterGroup -Name "*control-plan*"`, run on any node, lists the ARB VM's cluster role with `State` `Offline`. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Event Viewer > Applications and Services Logs > Microsoft > Windows > Health-Hci > Operational, Event ID 8710 from the provider `Microsoft-Windows-Health-Hci`: an `HciMetric.ClusterResource.State` record whose `Instance` is the ARB VM's configuration (its name contains `control-plane`) with `CounterValue` 3, which is `Offline`. The event is on the node that owns the role; if you aren't sure which node that is, check each one. |
| Cluster logs using Get-ClusterLog | shown | The cluster log (`Get-ClusterLog`) records the ARB VM's virtual machine resource (its name contains `control-plane`) going `Offline`. `Get-ClusterLog` run on any node collects the cluster log of every node. |
| Windows Failover Cluster Manager | shown | In **Roles**, the role whose name contains `control-plane` shows `Offline`. |
| Windows Admin Center (standalone host) | shown | In **Events**, connected to the node that owns the role (if you aren't sure which node that is, check each one), the System log shows Event ID 233 from `Microsoft-Windows-Hyper-V-VmSwitch` for the removal of the ARB VM's network adapter (its friendly name contains `control-plane`). This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | absent | Not characterized. |

---

# Mitigation Steps 
The mitigation starts the ARB VM's cluster role. Run it on any machine in the cluster.

**Changes:** starts the cluster role whose name contains `control-plane`, which starts the ARB VM. It doesn't change other cluster roles or workload VMs.

```powershell
Get-ClusterGroup -Name "*control-plan*" | Start-ClusterGroup
# Check the resource state again
Get-ClusterGroup -Name "*control-plan*"
```

# Verify the fix
The last command in the previous block lists the role again. The fix worked when its `State` is `Online`. If it's still `Offline` or `Failed`, run the previous block once more; if it still isn't `Online`, contact Microsoft support with that output.

The resource bridge status in Azure can stay `Running` for at least several minutes after the role goes offline, so judge the problem and the fix by the role's `State` on the cluster, not by the status in Azure.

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
| `NO_FAILED_UPDATE` | No update failed. | Don't retry one. Starting the ARB VM resource was the whole fix: confirm that the last command in the previous block shows the resource `Online`. |
| `UPDATE_STATE_UNAVAILABLE` | The update state couldn't be read. | Fix the error it prints and run the check once more. If it prints `UPDATE_STATE_UNAVAILABLE` again, contact Microsoft support. |

---

If the update still fails after the ARB VM's role is `Online`, contact Microsoft support.

---
