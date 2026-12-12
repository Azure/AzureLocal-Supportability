# Overview
Update of the Azure Local cluster may fail due to ARB VM goes offline unexpected by the orchestration sequence. The following update error message may be used to identify and match the issue. 

You may also use this TSG to preemptively detect and mitigate the issue before starting an update. 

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
The ARB may go Offline for many reasons, including a known issue related to CAU orchestration. Except when during the actual ARB VM update, we expect the ARB VM resource to usually always be available. 

---

# Validation
Validate that the ARB VM resource is indeed Offline by running the following script:
```powershell
Get-ClusterGroup -Name "*control-plan*"
```
If the resource state is Offline, you may attempt the following mitigation. Otherwise, please contact Microsoft support. 

---

# Mitigation Steps 
The mitigation will simply try to start the ARB VM resource.

```powershell
Get-ClusterGroup -Name "*control-plan*" | Start-ClusterGroup
# Check the resource state again
Get-ClusterGroup -Name "*control-plan*"
```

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
| `FAILED_UPDATE_FOUND` | An update is in a failed state. | Retry that update the same way you started it (the Azure portal or PowerShell). |
| `NO_FAILED_UPDATE` | No update failed. | Don't retry one. Starting the ARB VM resource was the whole fix: confirm that the last command in the previous block shows the resource `Online`. |
| `UPDATE_STATE_UNAVAILABLE` | The update state couldn't be read. | Fix the error it prints and run the check once more. If it prints `UPDATE_STATE_UNAVAILABLE` again, contact Microsoft support. |

---

If the update failure persists after mitigation attempt, please contact Microsoft support.

---
