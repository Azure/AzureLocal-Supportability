# Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception. ERROR: (ApplianceResourceScopeLocked)

# Issue Summary

During Azure Local solution updates, the ARB upgrade may fail if the appliance is locked with either a `ReadOnly` or `CanNotDelete` lock. This lock prevents the update process from proceeding, triggering a `ScopeLocked` error during the `UpgradeArbAndExtensions` step.

This behavior is **distinct from previous scope lock errors**, where mitigation required complex extension handling. In the current scenario, the failure is immediate and clearly attributed to the lock, and the mitigation is straightforward: **remove the lock and retry the update**.

The error message returned during failure is:

```text
[UpgradeArbAndExtensions :arcappliance upgrade] Failed with Error C:\Program Files (x86)\Microsoft SDKs\Azure\CLI2\wbin\az.cmd arcappliance upgrade hci --config-file "C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\MocArb\WorkingDirectory\Appliance\hci-appliance.yaml" --only-show-errors returned a non empty error stream [ERROR: (ApplianceResourceScopeLocked) A ReadOnly or CanNotDelete lock exists on Microsoft.ResourceConnector/appliances/contoso-cluster-arcbridge, please refer to documentation on how to remove the lock before proceeding with upgrade. Documentation found here: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources?tabs=json#lock-inheritance]
```

# Issue Validation

To confirm that the failure you're encountering is due to a scope lock on the ARB resource, validate the following:

### Expected Behavior
- The ARB is in a `Running` state.
- The update fails during the `UpgradeArbAndExtensions` step.
- The error message includes `ApplianceResourceScopeLocked` and references a `ReadOnly` or `CanNotDelete` lock.

### Validation via Azure Portal
1. Navigate to the ARB resource in the Azure Portal.
2. Under **Settings**, select **Locks**.
3. Confirm that a lock of type `ReadOnly` or `CanNotDelete` is present.

### Validation via Azure CLI
Run this from a machine signed in to Azure CLI (`az login`) with read access to the subscription that holds the Arc resource bridge. Before you run it, put the subscription ID and the resource group of the Azure Local instance on the first two lines. If that resource group holds more than one resource bridge, also put the name of the one whose upgrade failed on the third line; the error message names it. It lists the resource bridge appliances in that resource group and looks for `ReadOnly` or `CanNotDelete` locks on the resource bridge itself, on its resource group, and on the subscription. A lock on the resource group or subscription is inherited by the resource bridge, and the portal **Locks** page shows it as inherited. The check changes nothing. It prints one result line, then the scope of each lock it found.

```powershell
& {
    $subscription = ''    # subscription ID of the Azure Local instance
    $resourceGroup = ''   # resource group of the Azure Local instance
    $applianceName = ''   # name of the Arc resource bridge whose upgrade failed; needed only when the resource group has more than one
    if (-not $subscription -or -not $resourceGroup) {
        'ARB_LOCK_CHECK_NOT_RUN: put the subscription ID and the resource group on the first two lines of the block, then run it again.'
        return
    }
    $levelFilter = "[?level=='ReadOnly' || level=='CanNotDelete'].{name:name, level:level, id:id}"
    $appliances = @(az resource list --subscription $subscription --resource-group $resourceGroup --resource-type Microsoft.ResourceConnector/appliances --query "[].id" -o json | ConvertFrom-Json | ForEach-Object { $_ })
    if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
    if ($applianceName) {
        $appliances = @($appliances | Where-Object { $_.EndsWith("/appliances/$applianceName", [StringComparison]::OrdinalIgnoreCase) })
    }
    if ($appliances.Count -eq 0) { 'ARB_APPLIANCE_NOT_FOUND'; return }
    if ($appliances.Count -gt 1) {
        'ARB_MULTIPLE_APPLIANCES: the resource group has more than one Arc resource bridge. Put the name of the one whose upgrade failed on the $applianceName line, then run the block again.'
        $appliances | ForEach-Object { ($_ -split '/')[-1] }
        return
    }
    $locks = @()
    foreach ($id in $appliances) {
        $own = "$id/providers/Microsoft.Authorization/locks/"
        $found = @(az lock list --subscription $subscription --resource $id --query $levelFilter -o json | ConvertFrom-Json | ForEach-Object { $_ })
        if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
        $locks += @($found | Where-Object { $_.id.StartsWith($own, [StringComparison]::OrdinalIgnoreCase) } |
            ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'resource bridge' -PassThru })
    }
    $found = @(az lock list --subscription $subscription --resource-group $resourceGroup --query $levelFilter -o json | ConvertFrom-Json | ForEach-Object { $_ })
    if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
    $locks += @($found | Where-Object { $_.id -match '^/subscriptions/[^/]+/resourceGroups/[^/]+/providers/Microsoft\.Authorization/locks/' } |
        ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'resource group' -PassThru })
    $found = @(az lock list --subscription $subscription --query $levelFilter -o json | ConvertFrom-Json | ForEach-Object { $_ })
    if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
    $locks += @($found | Where-Object { $_.id -match '^/subscriptions/[^/]+/providers/Microsoft\.Authorization/locks/' } |
        ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'subscription' -PassThru })
    if ($locks.Count -gt 0) {
        'ARB_SCOPE_LOCK_PRESENT'
        $locks | Format-Table scope, level, name | Out-String
    }
    else { 'ARB_SCOPE_LOCK_ABSENT' }
}
```

- `ARB_SCOPE_LOCK_PRESENT`: a `ReadOnly` or `CanNotDelete` lock applies to the resource bridge. The table shows whether it is on the resource bridge, its resource group, or the subscription. This is the issue; go to **Mitigation Details**.
- `ARB_SCOPE_LOCK_ABSENT`: no such lock is on the resource bridge, its resource group, or the subscription. This is not this issue.
- `ARB_APPLIANCE_NOT_FOUND`: no resource bridge was found in that resource group. Check the resource group name.
- `ARB_LOCK_CHECK_UNAVAILABLE`: an Azure CLI call failed (not signed in, a wrong subscription ID, or no read access). Fix the error that `az` printed and run the block again.
- `ARB_LOCK_CHECK_NOT_RUN`: the subscription ID or the resource group is empty. Fill in both and run the block again.
- `ARB_MULTIPLE_APPLIANCES`: the resource group holds more than one resource bridge, listed under this line. Put the name of the one whose upgrade failed (it's in the error message) on the `$applianceName` line and run the block again.


# Cause

The failure occurs due to a scope lock applied to the ARB resource in Azure. Specifically, if a `ReadOnly` or `CanNotDelete` lock exists on the ARB, the update process is blocked during the `UpgradeArbAndExtensions` step. The ARB upgrade implementation includes a pre-check that immediately halts the update and surfaces a clear error message (`ApplianceResourceScopeLocked`). This behavior is intentional and designed to prevent partial updates or inconsistent states when locked resources cannot be modified. The lock must be removed before the update can proceed successfully.


# Mitigation Details

To resolve this issue, any lock on the ARB resource must be removed. Once the lock is cleared, the update process can be retried and will proceed successfully.

#### **1. Remove Lock via Azure Portal**
1. Navigate to the ARB resource in the Azure Portal.
2. Under **Settings**, select **Locks**.
3. Identify any `ReadOnly` or `CanNotDelete` locks.
4. To remove a lock, click the delete (trash) icon next to the lock, or select the lock and click **Delete** at the top of the page.


#### **Or remove the lock via Azure CLI**
Run this with an account that can delete locks (Owner or User Access Administrator on the scope). Fill in the first lines the same way as for the check. It removes only the `ReadOnly` and `CanNotDelete` locks that are on the resource bridge resource itself, then checks again.

If the check found the lock on the resource group or the subscription, the commands below don't remove it. Remove it at that scope, in the portal or with `az lock delete`, if you own that scope, or ask its owner to; re-create it after the update completes. Then run the check under **Validation via Azure CLI** again.

**Changes (resource group or subscription lock):** removing a lock at that scope also removes its protection from every other resource in that resource group or subscription until you re-create it. Agree it with the scope's owner first.

**Changes:** deletes the `ReadOnly` and `CanNotDelete` locks on the Arc resource bridge resource. It does not change the resource bridge itself, other resources, or locks on the resource group or subscription. If your organization requires the lock, re-create it after the update completes.

```powershell
& {
    $subscription = ''    # subscription ID of the Azure Local instance
    $resourceGroup = ''   # resource group of the Azure Local instance
    $applianceName = ''   # name of the Arc resource bridge whose upgrade failed; needed only when the resource group has more than one
    if (-not $subscription -or -not $resourceGroup) {
        'ARB_LOCK_CHECK_NOT_RUN: put the subscription ID and the resource group on the first two lines of the block, then run it again.'
        return
    }
    $levelFilter = "[?level=='ReadOnly' || level=='CanNotDelete'].id"
    $appliances = @(az resource list --subscription $subscription --resource-group $resourceGroup --resource-type Microsoft.ResourceConnector/appliances --query "[].id" -o json | ConvertFrom-Json | ForEach-Object { $_ })
    if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
    if ($applianceName) {
        $appliances = @($appliances | Where-Object { $_.EndsWith("/appliances/$applianceName", [StringComparison]::OrdinalIgnoreCase) })
    }
    if ($appliances.Count -eq 0) { 'ARB_APPLIANCE_NOT_FOUND'; return }
    if ($appliances.Count -gt 1) {
        'ARB_MULTIPLE_APPLIANCES: the resource group has more than one Arc resource bridge. Put the name of the one whose upgrade failed on the $applianceName line, then run the block again.'
        $appliances | ForEach-Object { ($_ -split '/')[-1] }
        return
    }
    foreach ($id in $appliances) {
        $own = "$id/providers/Microsoft.Authorization/locks/"
        $lockIds = @(az lock list --subscription $subscription --resource $id --query $levelFilter -o json | ConvertFrom-Json | ForEach-Object { $_ } |
            Where-Object { $_.StartsWith($own, [StringComparison]::OrdinalIgnoreCase) })
        if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
        foreach ($lockId in $lockIds) {
            "Deleting $lockId"
            az lock delete --subscription $subscription --ids $lockId
            if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_DELETE_FAILED'; return }
        }
    }
    $remaining = @()
    foreach ($id in $appliances) {
        $own = "$id/providers/Microsoft.Authorization/locks/"
        $remaining += @(az lock list --subscription $subscription --resource $id --query $levelFilter -o json | ConvertFrom-Json | ForEach-Object { $_ } |
            Where-Object { $_.StartsWith($own, [StringComparison]::OrdinalIgnoreCase) })
        if ($LASTEXITCODE -ne 0) { 'ARB_LOCK_CHECK_UNAVAILABLE'; return }
    }
    if ($remaining.Count -gt 0) { 'ARB_RESOURCE_LOCK_REMAINS' } else { 'ARB_RESOURCE_LOCK_REMOVED' }
}
```

- `ARB_RESOURCE_LOCK_REMOVED`: no `ReadOnly` or `CanNotDelete` lock is left on the resource bridge resource. Run the check under **Validation via Azure CLI** again: when it prints `ARB_SCOPE_LOCK_ABSENT`, retry the update.
- `ARB_RESOURCE_LOCK_REMAINS` or `ARB_LOCK_DELETE_FAILED`: a lock on the resource bridge couldn't be deleted. Check that your account can delete locks on it, fix the error that `az` printed, and run the block again.
- `ARB_LOCK_CHECK_UNAVAILABLE`: an Azure CLI call failed (not signed in, a wrong subscription ID, or no read access). Fix the error that `az` printed and run the block again.
- `ARB_APPLIANCE_NOT_FOUND`, `ARB_LOCK_CHECK_NOT_RUN` or `ARB_MULTIPLE_APPLIANCES`: as in **Validation via Azure CLI**.

#### **2. Retry the update**
After removing the lock, retry the Azure Local solution update using either the Azure Portal or CLI. This will allow the update to proceed past the scope lock validation.