# Workaround for deletion issue affecting Arc VMs running on Azure Local, version 23H2

This TSG covers workaround steps specific to addressing an issue Microsoft has identified where a subset of Arc VMs deleted between Jan 31st, 2025 and Feb 2nd, 2025 were not properly deleted.

**Severity:** Warning. An orphaned VM keeps running and using cluster resources; nothing else on the cluster fails because of it.

# Symptoms

On deleting an Arc VM in the specified time frame (between Jan 31st, 2025 and Feb 2nd, 2025), the Arc VM no longer exists in Azure but continues to run on-premises.

# Issue Validation

The check below finds orphaned Arc VMs from the cluster. Run it on any machine in the cluster, in Windows PowerShell as an administrator. Paste or run the whole block at once.

It lists the VMs that Arc VM management runs on the cluster (the MOC VMs). Each of them carries the Azure resource it belongs to in its tags: `Subscription`, `ResourceGroup` and `ResourceName`. For each VM, the check asks Azure whether that resource still exists. It changes nothing.

It uses Azure CLI, which is installed on Azure Local machines. Sign in first with an account that can read the VMs' resource groups. If `az account show` reports that you aren't signed in, run `az login --use-device-code` and finish the sign-in in a browser.

```powershell
& {
    $ErrorActionPreference = 'Continue'
    $rows = @()
    $problems = @()
    $groups = @()
    # Get-MocLocation can return several locations, in any order, so check every one.
    $locations = @()
    try {
        $locations = @(@(Get-MocLocation -ErrorAction Stop) | ForEach-Object { $_ } | ForEach-Object { $_.name } | Where-Object { $_ } | Select-Object -Unique)
    } catch {
        $problems += "could not list the MOC locations: $($_.Exception.Message)"
    }
    if (-not $locations.Count -and -not $problems.Count) { $problems += 'Get-MocLocation returned no locations' }
    foreach ($location in $locations) {
        try {
            $groups += @(@(Get-MocGroup -location $location -ErrorAction Stop) | ForEach-Object { $_ } | ForEach-Object { $_.name } | Where-Object { $_ -and $_ -ne 'management' })
        } catch {
            $problems += "could not list the MOC groups in location ${location}: $($_.Exception.Message)"
        }
    }
    foreach ($group in @($groups | Select-Object -Unique)) {
        try {
            $vms = @(@(Get-MocVirtualMachine -group $group -ErrorAction Stop) | ForEach-Object { $_ } | Where-Object { $_ })
        } catch {
            $problems += "could not list the VMs in MOC group ${group}: $($_.Exception.Message)"
            continue
        }
        foreach ($vm in $vms) {
            $tags = $vm.tags
            if (-not ($tags.Subscription -and $tags.ResourceGroup -and $tags.ResourceName)) { continue }
            $vmName = "$($tags.'VM-Name')"
            if (-not $vmName) { $vmName = "$($tags.ResourceName)" }
            $role = Get-ClusterGroup -Name $vmName -ErrorAction SilentlyContinue
            $roleState = 'not found'
            if ($role) { $roleState = "$($role.State) on $($role.OwnerNode)" }
            $rows += [pscustomobject]@{
                Name          = "$($tags.ResourceName)"
                ResourceGroup = "$($tags.ResourceGroup)"
                Subscription  = "$($tags.Subscription)"
                ClusterRole   = $roleState
                Azure         = 'unknown'
                Detail        = ''
            }
        }
    }
    if ($rows.Count) {
        $null = & az account show --only-show-errors -o none 2>&1
        if ($LASTEXITCODE -ne 0) {
            $problems += 'Azure CLI is not signed in on this machine. Run az login --use-device-code, then run this check again.'
        } else {
            foreach ($row in $rows) {
                $id = "/subscriptions/$($row.Subscription)/resourceGroups/$($row.ResourceGroup)/providers/Microsoft.HybridCompute/machines/$($row.Name)/providers/Microsoft.AzureStackHCI/virtualMachineInstances/default"
                $out = @(& az resource show --ids $id --query id -o tsv --only-show-errors 2>&1 | ForEach-Object { "$_" })
                $text = $out -join ' '
                if ($LASTEXITCODE -eq 0) {
                    $row.Azure = 'present'
                } elseif ($text -match '\((ResourceNotFound|ParentResourceNotFound)\)') {
                    $row.Azure = 'missing'
                } else {
                    $row.Detail = $text.Substring(0, [Math]::Min(300, $text.Length))
                }
            }
        }
    }
    $orphans = @($rows | Where-Object { $_.Azure -eq 'missing' })
    $unknown = @($rows | Where-Object { $_.Azure -eq 'unknown' -and $_.Detail })
    foreach ($o in $orphans) { "ORPHANED_ARC_VM_FOUND: $($o.Name) (resource group $($o.ResourceGroup), subscription $($o.Subscription), cluster role $($o.ClusterRole))" }
    foreach ($p in $problems) { "ORPHAN_CHECK_INCOMPLETE: $p" }
    foreach ($u in $unknown) { "ORPHAN_CHECK_INCOMPLETE: could not read $($u.Name) in Azure: $($u.Detail)" }
    if (-not $orphans.Count -and -not $problems.Count -and -not $unknown.Count) {
        if ($rows.Count) { 'NO_ORPHANED_ARC_VMS' } else { 'NO_ARC_VMS_FOUND_ON_CLUSTER' }
    }
    "Checked $($rows.Count) Arc VM(s) on this cluster."
    if ($rows.Count) { $rows | Format-Table Name, ResourceGroup, ClusterRole, Azure -AutoSize | Out-String -Width 250 }
}
```

| Output | What it means |
| --- | --- |
| `ORPHANED_ARC_VM_FOUND: <name> (resource group <rg>, ...)` | The VM runs on the cluster, but its Azure resource doesn't exist. This is the issue this article covers. Note the name and the resource group for the workaround below. |
| `NO_ORPHANED_ARC_VMS` | Every Arc VM on the cluster still has its Azure resource. This issue isn't present. |
| `NO_ARC_VMS_FOUND_ON_CLUSTER` | The cluster runs no Arc VMs, so nothing was checked. |
| `ORPHAN_CHECK_INCOMPLETE: <reason>` | A query failed, so at least one VM wasn't checked. Fix the reason it gives (for example, sign in to Azure CLI) and run the check again. Don't read this as "no orphans". |

The check reads the cluster-wide list of VMs, so one machine is enough. The resource group on the cluster can be in lowercase; resource group names aren't case-sensitive in Azure.

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On any machine in the cluster, the check above prints `ORPHANED_ARC_VM_FOUND: <name>` for each orphaned VM. `Get-MocVirtualMachine -group <group>` lists the VM, and its `Subscription`, `ResourceGroup` and `ResourceName` tags name an Azure resource that no longer exists. |
| Azure portal | not-evident | The portal can't show that the VM still runs, because it lists Arc VMs from their Azure resources and an orphaned VM has none. While the VM ran on a machine in the cluster, an Azure Resource Graph query for Arc VMs in its resource group, the data the portal's VM lists read, returned no row for it. After the workaround recreated the resource, the same query returned it. |
| Windows event logs | not-evident | While the VM was orphaned, on the machine that ran it, no event in the Hyper-V VMMS, worker and compute logs, `Microsoft-Windows-FailoverClustering/Operational`, Application, System or the `Microsoft-AzureStack-*` logs named the VM. The delete never reached the cluster, so nothing on the cluster logged it. |
| Cluster logs (`Get-ClusterLog`) | not-evident | For the same period, the cluster log of the machine that ran the VM shows the VM's resource reporting `IsAlive: true` every minute, the same as a VM that still has its Azure resource. No line records a delete, because the delete never reached the cluster. |
| Windows Failover Cluster Manager | not-evident | **Roles** shows the VM as a running virtual machine role with its resources Online, the same as after the workaround recreated its Azure resource. Failover Cluster Manager can't show that the Azure resource is gone, because the cluster still runs the VM normally. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | not-evident | On the machine that ran the VM, the Arc VM management (MOC) node agent log, `wssdagent.log` (typically in `C:\ProgramData\wssdagent\log`), names the VM only for its own create and state notifications. While the VM was orphaned, no delete request for it arrived. |

# Cause

A misconfiguration on one of the cloud components prevented Arc VM delete operations from flowing down to the Arc resource bridge.

> [!NOTE]
> This issue is not tied to any specific software releases for Azure Local.

# Mitigation Details

Microsoft resolved this issue via an emergency fix on February 2nd, 2025. All Arc VM deletions initiated after this date are expected to function as intended without further intervention.

## Workaround steps to clean up orphaned Arc VMs

1. **Operator action.** In the Azure portal, recreate the Arc VM using the same values as the original orphaned VM for the below parameters. This needs an account that can create Arc VMs in that resource group. Done when the portal shows that the VM was created.

    - Resource group
    - VM name
    - VM image
    - Admin credentials

    ***When recreating the Arc VM, ensure to uncheck guest management for the Arc VM and do not attach any NICs or disks.***

    The check in [Issue Validation](#issue-validation) prints the VM name and the resource group of each orphaned VM. It reads them from the VM's own tags on the cluster, so it also works for VMs created with Azure CLI. The resource group's **Deployments** list doesn't show VMs created with Azure CLI, so don't rely on it to find the resource group.

    Use the same image as the original VM. Recreating with a different image hasn't been verified. Because the VM still exists on the cluster, the recreate takes over that same VM instead of building a new one, and restarts it.

1. **Operator action.** Once the Arc VM is successfully created, delete the newly created Arc VM from the Azure portal. Done when the portal no longer lists the VM.

    Executing the above steps will ensure that the impacted Arc VM is fully cleaned up from the on-premises environment.

1. Verify the cleanup with the check in [Issue Validation](#issue-validation). It should now print `NO_ORPHANED_ARC_VMS` or `NO_ARC_VMS_FOUND_ON_CLUSTER`, and no `ORPHANED_ARC_VM_FOUND` line.

If you require further assistance, contact Microsoft Support.
