# Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception. ERROR: (ApplianceResourceScopeLocked)

# Issue Summary

During Azure Local solution updates, the ARB upgrade may fail if the appliance is locked with either a `ReadOnly` or `CanNotDelete` lock. This lock prevents the update process from proceeding, triggering a `ScopeLocked` error during the `UpgradeArbAndExtensions` step.

This behavior is **distinct from previous scope lock errors**, where mitigation required complex extension handling. In the current scenario, the failure is immediate and clearly attributed to the lock, and the mitigation is straightforward: **remove the lock and retry the update**.

The error message returned during failure is:

```powershell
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
Run this from a machine signed in to Azure CLI (`az login`) with read access to the subscription that holds the Arc resource bridge. It selects that subscription with `az account set`, lists the resource bridge appliances in the cluster's resource group, and looks for `ReadOnly` or `CanNotDelete` locks on the resource bridge, on its resource group, and on the subscription. A lock on the resource group or subscription is inherited by the resource bridge, and the portal **Locks** page shows it as inherited. The check prints one result line, then the scope of each lock it found.

```powershell
$subscription = Read-Host "Subscription ID of the Azure Local instance"
$resourceGroup = Read-Host "Resource group of the Azure Local instance"
az account set --subscription $subscription
$levelFilter = "[?level=='ReadOnly' || level=='CanNotDelete'].{name:name, level:level, id:id}"
$appliances = @(az resource list --resource-group $resourceGroup --resource-type Microsoft.ResourceConnector/appliances --query "[].id" -o json | ConvertFrom-Json)
$locks = @(
    foreach ($id in $appliances) {
        (az lock list --resource $id --query $levelFilter -o json | ConvertFrom-Json) |
            ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'resource bridge' -PassThru }
    }
    (az lock list --resource-group $resourceGroup --query $levelFilter -o json | ConvertFrom-Json) |
        Where-Object { $_.id -match '^/subscriptions/[^/]+/resourceGroups/[^/]+/providers/Microsoft\.Authorization/locks/' } |
        ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'resource group' -PassThru }
    (az lock list --query $levelFilter -o json | ConvertFrom-Json) |
        Where-Object { $_.id -match '^/subscriptions/[^/]+/providers/Microsoft\.Authorization/locks/' } |
        ForEach-Object { $_ | Add-Member -NotePropertyName scope -NotePropertyValue 'subscription' -PassThru }
)
if (-not $appliances) { "ARB_APPLIANCE_NOT_FOUND" } elseif ($locks) {
    "ARB_SCOPE_LOCK_PRESENT"; $locks | Format-Table scope, level, name
} else { "ARB_SCOPE_LOCK_ABSENT" }
```

- `ARB_SCOPE_LOCK_PRESENT`: a `ReadOnly` or `CanNotDelete` lock applies to the resource bridge. The table shows whether it is on the resource bridge, its resource group, or the subscription. This is the issue; go to **Mitigation Details**.
- `ARB_SCOPE_LOCK_ABSENT`: no such lock is on the resource bridge, its resource group, or the subscription. This is not this issue.
- `ARB_APPLIANCE_NOT_FOUND`: no resource bridge was found in that resource group. Check the resource group name.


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
Run this with an account that can delete locks (Owner or User Access Administrator on the scope). It removes only the `ReadOnly` and `CanNotDelete` locks found on the resource bridge itself, then checks again.

If the check found the lock on the resource group or the subscription, the commands below don't remove it. Remove it at that scope, in the portal or with `az lock delete`, if you own that scope, or ask its owner to; re-create it after the update completes. Then run the check under **Validation via Azure CLI** again.

**Changes:** deletes the `ReadOnly` and `CanNotDelete` locks on the Arc resource bridge resource. It does not change the resource bridge itself, other resources, or locks on the resource group or subscription. If your organization requires the lock, re-create it after the update completes.

```powershell
$subscription = Read-Host "Subscription ID of the Azure Local instance"
$resourceGroup = Read-Host "Resource group of the Azure Local instance"
az account set --subscription $subscription
$appliances = az resource list --resource-group $resourceGroup --resource-type Microsoft.ResourceConnector/appliances --query "[].id" -o json | ConvertFrom-Json
foreach ($id in $appliances) {
    $lockIds = az lock list --resource $id --query "[?level=='ReadOnly' || level=='CanNotDelete'].id" -o json | ConvertFrom-Json
    foreach ($lockId in $lockIds) { az lock delete --ids $lockId }
}
$remaining = foreach ($id in $appliances) { az lock list --resource $id --query "[?level=='ReadOnly' || level=='CanNotDelete'].id" -o json | ConvertFrom-Json }
if ($remaining) { "ARB_SCOPE_LOCK_PRESENT" } else { "ARB_SCOPE_LOCK_ABSENT" }
```

#### **2. Retry the update**
After removing the lock, retry the Azure Local solution update using either the Azure Portal or CLI. This will allow the update to proceed past the scope lock validation.