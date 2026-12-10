# Workaround for deletion issue affecting Arc VMs running on Azure Local, version 23H2

This TSG covers workaround steps specific to addressing an issue Microsoft has identified where a subset of Arc VMs deleted between Jan 31st, 2025 and Feb 2nd, 2025 were not properly deleted.

**Severity:** Warning. An orphaned VM keeps running and using cluster resources; nothing else on the cluster fails because of it.

# Symptoms

On deleting an Arc VM in the specified time frame (between Jan 31st, 2025 and Feb 2nd, 2025), the Arc VM no longer exists in Azure but continues to run on-premises.

# Issue Validation

The check below finds orphaned Arc VMs from the cluster. Run it on any machine in the cluster, in Windows PowerShell as an administrator. Paste or run the whole block at once.

It lists the VMs that Arc VM management runs on the cluster (the MOC VMs). Each of them carries the Azure resource it belongs to in its tags: `Subscription`, `ResourceGroup` and `ResourceName`. For each VM, the check asks Azure whether that resource still exists. It changes nothing.

It uses Azure CLI, which is installed on Azure Local machines. Azure CLI must be signed in, in the same PowerShell window, with an account that can read the VMs' resource groups. If a VM's resource group might have been deleted too, the account needs to read the subscription (for example, Reader on the subscription): access granted only on a resource group is deleted with it, and Azure then answers `AuthorizationFailed` instead of reporting that the resource group is gone. The check prints which of these it hit; the table after it says what to do.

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
            $roleState = "'$vmName' not found"
            if ($role) { $roleState = "'$($role.Name)' $($role.State) on $($role.OwnerNode)" }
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
    $azIssue = $null
    if ($rows.Count) {
        $azFound = [bool](Get-Command az -ErrorAction SilentlyContinue)
        if ($azFound) { $null = & az account show --only-show-errors -o none 2>&1 }
        if (-not $azFound) {
            $azIssue = 'AZURE_CLI_NOT_FOUND: Azure CLI (az) was not found in this PowerShell session, so no VM was checked in Azure.'
        } elseif ($LASTEXITCODE -ne 0) {
            $azIssue = 'AZURE_CLI_NOT_SIGNED_IN: Azure CLI is not signed in in this PowerShell session, so no VM was checked in Azure.'
        } else {
            foreach ($row in $rows) {
                $id = "/subscriptions/$($row.Subscription)/resourceGroups/$($row.ResourceGroup)/providers/Microsoft.HybridCompute/machines/$($row.Name)/providers/Microsoft.AzureStackHCI/virtualMachineInstances/default"
                $out = @(& az resource show --ids $id --subscription $row.Subscription --query id -o tsv --only-show-errors 2>&1 | ForEach-Object { "$_" })
                $exitCode = $LASTEXITCODE
                $text = ($out -join ' ').Trim()
                if ($exitCode -eq 0 -and $text) {
                    $row.Azure = 'present'
                } elseif ($text -match '\((ResourceNotFound|ParentResourceNotFound|ResourceGroupNotFound)\)') {
                    $row.Azure = 'missing'
                    if ($text -match '\(ResourceGroupNotFound\)') { $row.Detail = 'no longer exists' }
                } elseif ($text -match '\(AuthorizationFailed\)') {
                    $row.Azure = 'denied'
                    $row.Detail = $text.Substring(0, [Math]::Min(300, $text.Length))
                } elseif ($text) {
                    $row.Detail = $text.Substring(0, [Math]::Min(300, $text.Length))
                } else {
                    $row.Detail = "Azure CLI returned no output (exit code $exitCode)"
                }
            }
        }
    }
    $orphans = @($rows | Where-Object { $_.Azure -eq 'missing' })
    $denied = @($rows | Where-Object { $_.Azure -eq 'denied' })
    $unknown = @($rows | Where-Object { $_.Azure -eq 'unknown' })
    foreach ($o in $orphans) {
        $rgNote = ''
        if ($o.Detail) { $rgNote = ", which $($o.Detail)" }
        "ORPHANED_ARC_VM_FOUND: $($o.Name) (resource group $($o.ResourceGroup)$rgNote, subscription $($o.Subscription), cluster role $($o.ClusterRole))"
    }
    if ($azIssue) { $azIssue }
    foreach ($p in $problems) { "ORPHAN_CHECK_INCOMPLETE: $p" }
    foreach ($d in $denied) { "ORPHAN_CHECK_ACCESS_DENIED: $($d.Name) (resource group $($d.ResourceGroup), subscription $($d.Subscription)): $($d.Detail)" }
    if (-not $azIssue) {
        foreach ($u in $unknown) { "ORPHAN_CHECK_INCOMPLETE: could not read $($u.Name) in Azure: $($u.Detail)" }
    }
    if (-not $orphans.Count -and -not $problems.Count -and -not $unknown.Count -and -not $denied.Count -and -not $azIssue) {
        if ($rows.Count) { 'NO_ORPHANED_ARC_VMS' } else { 'NO_ARC_VMS_FOUND_ON_CLUSTER' }
    }
    "Checked $($rows.Count) Arc VM(s) on this cluster."
    if ($rows.Count) { $rows | Format-Table Name, ResourceGroup, ClusterRole, Azure -AutoSize | Out-String -Width 250 }
}
```

| Output | What it means |
| --- | --- |
| `ORPHANED_ARC_VM_FOUND: <name> (resource group <rg>, ..., subscription <id>, cluster role '<role name>' ...)` | The VM runs on the cluster, but its Azure resource doesn't exist. This is the issue this article covers. Note the name, the resource group, the subscription and the cluster role name for the workaround below. If the line says the resource group no longer exists, it was deleted too; step 3 of the workaround checks that. |
| `NO_ORPHANED_ARC_VMS` | Every Arc VM on the cluster still has its Azure resource. This issue isn't present. |
| `NO_ARC_VMS_FOUND_ON_CLUSTER` | The cluster runs no Arc VMs, so nothing was checked. |
| `AZURE_CLI_NOT_SIGNED_IN: <reason>` | No VM was checked in Azure. In the same PowerShell window, run `az login --use-device-code`, finish the sign-in in a browser with an account that can read the VMs' resource groups, and run the check again. Don't read this as "no orphans". |
| `AZURE_CLI_NOT_FOUND: <reason>` | No VM was checked in Azure, because `az` isn't on the PATH of this PowerShell session. Open a new Windows PowerShell window as an administrator and run the check again. If it prints this again, contact Microsoft Support. |
| `ORPHAN_CHECK_ACCESS_DENIED: <name> (resource group <rg>, subscription <id>): <error>` | Azure refused to read that VM's resource, so it wasn't checked. Either the account can't read that resource group, or the resource group was deleted together with the access granted on it. Sign in with an account that can read the subscription (for example, Reader on the subscription), as for `AZURE_CLI_NOT_SIGNED_IN`, and run the check again. Don't read this as "no orphans". If it prints this again for the same VM, contact Microsoft Support. |
| `ORPHAN_CHECK_INCOMPLETE: <reason>` | A query failed or returned nothing, so at least one VM wasn't checked. Fix the reason it gives and run the check again. Don't read this as "no orphans". If it keeps printing the same reason, contact Microsoft Support. |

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

The workaround removes the orphaned VM from the cluster for good. Step 5 attaches a new Azure resource to the VM that still runs on the cluster, the same VM and not a copy, and restarts it. Step 6 then deletes that VM. Use it only for a VM that its owner wants removed. Do the steps for one VM at a time.

1. **Stop here and confirm.** The VM's owner confirms which VM is to be removed, using the name, resource group, subscription and cluster role name the check in [Issue Validation](#issue-validation) printed (record all four now; the later checks need them), and approves its restart and permanent removal. Before you go on, save any data on the VM that is still needed somewhere else, arrange a way to recover it, and schedule a maintenance window for the restart. Done when the owner has approved the removal of that named VM and its data is saved or not needed. If the owner can't confirm, or recovery isn't arranged, stop and contact Microsoft Support.

2. **Operator action.** Sign in to Azure CLI with an account that can read the VM's subscription (for example, Reader on the subscription); a deleted resource group takes the access granted on it with it. On any machine in the cluster, open Windows PowerShell as an administrator and run `az login --use-device-code`. It prints a code; enter it in a web browser on another computer, such as your workstation, and finish the sign-in there. Keep this PowerShell window open for the next steps. Step 3 checks the sign-in: it prints `AZURE_CLI_NOT_SIGNED_IN` or `RESOURCE_GROUP_ACCESS_DENIED` until Azure CLI is signed in with an account that can read the subscription. Done when the check in step 3 prints `RESOURCE_GROUP_PRESENT` or `RESOURCE_GROUP_MISSING`.

3. Check that the VM's resource group still exists in Azure. In the PowerShell window from step 2, set `$subscription` and `$resourceGroup` to the values you recorded in step 1, then paste or run the whole block at once. It changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Continue'
    $subscription = '<subscription ID>'
    $resourceGroup = '<resource group>'
    if (-not $subscription -or -not $resourceGroup -or $subscription -match '^<.*>$' -or $resourceGroup -match '^<.*>$') {
        'RESOURCE_GROUP_CHECK_FAILED: set $subscription and $resourceGroup to the values you recorded in step 1, then run this block again.'
        return
    }
    if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
        'AZURE_CLI_NOT_FOUND: Azure CLI (az) was not found in this PowerShell session.'
        return
    }
    $null = & az account show --only-show-errors -o none 2>&1
    if ($LASTEXITCODE -ne 0) {
        'AZURE_CLI_NOT_SIGNED_IN: Azure CLI is not signed in in this PowerShell session.'
        return
    }
    $out = @(& az group show --name $resourceGroup --subscription $subscription --query name -o tsv --only-show-errors 2>&1 | ForEach-Object { "$_" })
    $exitCode = $LASTEXITCODE
    $text = ($out -join ' ').Trim()
    if ($exitCode -eq 0 -and $text) {
        "RESOURCE_GROUP_PRESENT: $text"
    } elseif ($text -match '\(ResourceGroupNotFound\)') {
        "RESOURCE_GROUP_MISSING: $resourceGroup in subscription $subscription"
    } elseif ($text -match '\(AuthorizationFailed\)') {
        "RESOURCE_GROUP_ACCESS_DENIED: $resourceGroup in subscription $subscription"
    } elseif ($text) {
        "RESOURCE_GROUP_CHECK_FAILED: $($text.Substring(0, [Math]::Min(300, $text.Length)))"
    } else {
        "RESOURCE_GROUP_CHECK_FAILED: Azure CLI returned no output (exit code $exitCode)"
    }
}
```

| Output | What to do |
| --- | --- |
| `RESOURCE_GROUP_PRESENT: <rg>` | The resource group exists. Skip step 4 and go to step 5. |
| `RESOURCE_GROUP_MISSING: <rg> ...` | The resource group was deleted too. Go to step 4. |
| `AZURE_CLI_NOT_SIGNED_IN: <reason>` | Nothing was checked. Go back to step 2, and run the block again in the PowerShell window you signed in from. |
| `AZURE_CLI_NOT_FOUND: <reason>` | Nothing was checked, because `az` isn't on the PATH of this PowerShell session. Open a new Windows PowerShell window as an administrator, go back to step 2 in that window, and run the block again there. If it prints this again, contact Microsoft Support. Don't go on until it prints `RESOURCE_GROUP_PRESENT` or `RESOURCE_GROUP_MISSING`. |
| `RESOURCE_GROUP_ACCESS_DENIED: <rg> ...` | Azure refused to read the resource group. The account can't read it, or the resource group was deleted together with the access granted on it. Go back to step 2 and sign in with an account that can read the subscription. |
| `RESOURCE_GROUP_CHECK_FAILED: <reason>` | Nothing was confirmed. Fix the reason it gives (for example, set the values) and run the block again. Don't go on until it prints `RESOURCE_GROUP_PRESENT` or `RESOURCE_GROUP_MISSING`. If the same reason keeps coming back, contact Microsoft Support. |

4. **Operator action.** Do this step only if step 3 printed `RESOURCE_GROUP_MISSING`. In the Azure portal, create the resource group again, with the same name, in the same subscription and region. This needs an account that can create resource groups in that subscription (for example, Contributor on the subscription). If the VM's image was in that resource group, it was deleted with it: add the same image to the resource group again, or stop here and contact Microsoft Support. Step 3 checks this: run its block again. Done when the check in step 3, run again, prints `RESOURCE_GROUP_PRESENT`; then go to step 5.

    **Changes:** Creates an empty resource group in the subscription. If you add the image again, Azure Local downloads it to a storage path on the cluster, which uses space on the volume that holds that storage path. The orphaned VM doesn't change.

5. **Operator action.** In the Azure portal, recreate the Arc VM using the same values as the original orphaned VM for the below parameters. This needs an account that can create Arc VMs in that resource group. Then run the check below; go to step 6 only when it prints `ARC_VM_RESOURCE_PRESENT`.

    - Resource group
    - VM name
    - VM image
    - Admin credentials

    ***When recreating the Arc VM, ensure to uncheck guest management for the Arc VM and do not attach any NICs or disks.***

    **Changes:** Creates the VM's Azure resource again and attaches it to the VM that still runs on the cluster. The VM restarts. Nothing else on the cluster changes.

    **Plan for:** A restart of that VM, so whatever runs on it stops for the restart. Do this in the maintenance window from step 1.

    > [!WARNING]
    > Because the VM still exists on the cluster, the recreate takes over that same VM instead of building a new one, and restarts it.

    The check in [Issue Validation](#issue-validation) prints the VM name and the resource group of each orphaned VM. It reads them from the VM's own tags on the cluster, so it also works for VMs created with Azure CLI. The resource group's **Deployments** list doesn't show VMs created with Azure CLI, so don't rely on it to find the resource group.

    Use the same image as the original VM. Recreating with a different image hasn't been verified.

    In the PowerShell window from step 2, set `$subscription`, `$resourceGroup` and `$vmName` to the values you recorded in step 1, then paste or run the whole block at once. It reads the recreated VM's Azure resource and changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Continue'
    $subscription = '<subscription ID>'
    $resourceGroup = '<resource group>'
    $vmName = '<VM name>'
    if (-not $subscription -or -not $resourceGroup -or -not $vmName -or $subscription -match '^<.*>$' -or $resourceGroup -match '^<.*>$' -or $vmName -match '^<.*>$') {
        'ARC_VM_CHECK_FAILED: set $subscription, $resourceGroup and $vmName to the values you recorded in step 1, then run this block again.'
        return
    }
    if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
        'AZURE_CLI_NOT_FOUND: Azure CLI (az) was not found in this PowerShell session.'
        return
    }
    $null = & az account show --only-show-errors -o none 2>&1
    if ($LASTEXITCODE -ne 0) {
        'AZURE_CLI_NOT_SIGNED_IN: Azure CLI is not signed in in this PowerShell session.'
        return
    }
    $id = "/subscriptions/$subscription/resourceGroups/$resourceGroup/providers/Microsoft.HybridCompute/machines/$vmName/providers/Microsoft.AzureStackHCI/virtualMachineInstances/default"
    $out = @(& az resource show --ids $id --subscription $subscription --query properties.provisioningState -o tsv --only-show-errors 2>&1 | ForEach-Object { "$_" })
    $exitCode = $LASTEXITCODE
    $text = ($out -join ' ').Trim()
    if ($exitCode -eq 0 -and $text -eq 'Succeeded') {
        "ARC_VM_RESOURCE_PRESENT: $vmName"
    } elseif ($exitCode -eq 0 -and $text -in @('Failed', 'Canceled')) {
        "ARC_VM_RESOURCE_FAILED: $vmName (provisioning state $text)"
    } elseif ($exitCode -eq 0 -and $text) {
        "ARC_VM_RESOURCE_NOT_READY: $vmName (provisioning state $text)"
    } elseif ($text -match '\((ResourceNotFound|ParentResourceNotFound|ResourceGroupNotFound)\)') {
        "ARC_VM_RESOURCE_MISSING: $vmName"
    } elseif ($text -match '\(AuthorizationFailed\)') {
        "ARC_VM_ACCESS_DENIED: $vmName"
    } elseif ($text) {
        "ARC_VM_CHECK_FAILED: $($text.Substring(0, [Math]::Min(300, $text.Length)))"
    } else {
        "ARC_VM_CHECK_FAILED: Azure CLI returned no output (exit code $exitCode)"
    }
}
```

| Output | What to do |
| --- | --- |
| `ARC_VM_RESOURCE_PRESENT: <name>` | The recreate finished. Go to step 6. |
| `ARC_VM_RESOURCE_NOT_READY: <name> (provisioning state <state>)` | The recreate is still running. Wait a few minutes and run the block again. If it still prints this after 30 minutes, contact Microsoft Support and don't go on to step 6. |
| `ARC_VM_RESOURCE_MISSING: <name>` | The recreate hasn't created the resource. If the portal is still creating it, wait a few minutes and run the block again. If the portal reports that the deployment failed, or it still prints this after 30 minutes, contact Microsoft Support and don't go on to step 6. |
| `ARC_VM_RESOURCE_FAILED: <name> (provisioning state <state>)` | The recreate failed. Stop and contact Microsoft Support. Don't go on to step 6. |
| `AZURE_CLI_NOT_FOUND: <reason>` | Nothing was checked, because `az` isn't on the PATH of this PowerShell session. Open a new Windows PowerShell window as an administrator, go back to step 2 in that window, and run the block again there. If it prints this again, contact Microsoft Support. Don't go on to step 6 until it prints `ARC_VM_RESOURCE_PRESENT`. |
| `AZURE_CLI_NOT_SIGNED_IN: <reason>` or `ARC_VM_ACCESS_DENIED: <name>` | Nothing was checked. Go back to step 2, sign in with an account that can read the VM's resource group, and run the block again in that PowerShell window. Don't go on to step 6 until it prints `ARC_VM_RESOURCE_PRESENT`. If it prints `ARC_VM_ACCESS_DENIED` again, contact Microsoft Support and don't go on to step 6. |
| `ARC_VM_CHECK_FAILED: <reason>` | Nothing was confirmed. Fix the reason it gives (for example, set the values) and run the block again. Don't go on to step 6 until it prints `ARC_VM_RESOURCE_PRESENT`. If the same reason keeps coming back, contact Microsoft Support. |

6. **Operator action.** Delete the Arc VM you recreated in step 5 from the Azure portal. Then run the check below; the cleanup is done when it prints `CLEANUP_COMPLETE` for the VM.

    > [!WARNING]
    > This deletes the original VM, not a copy. After step 5, the Azure resource you delete is attached to the VM that was orphaned on the cluster, so deleting it removes that VM from the cluster. This can't be undone. Go ahead only for the VM the owner approved in step 1, after its data is saved.

    **Changes:** Deletes the VM's Azure resource and removes the VM and its cluster role from the cluster.

    On any machine in the cluster, in Windows PowerShell as an administrator, set `$cleanedUp` in the block below to the VM's name and cluster role name, as you recorded them in step 1, then paste or run the whole block at once. It checks that the VM is gone from the cluster's MOC VM list and from its cluster roles, under both names, and changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Continue'
    # One entry per VM you deleted in step 6 of the workaround: its name and its cluster role name,
    # as the check in Issue Validation printed them before the delete.
    $cleanedUp = @(
        @{ Name = '<VM name>'; ClusterRole = '<cluster role name>' }
    )
    $cleanedUp = @($cleanedUp | Where-Object { $_ })
    $unset = @($cleanedUp | Where-Object { -not "$($_.Name)" -or -not "$($_.ClusterRole)" -or "$($_.Name)" -match '^<.*>$' -or "$($_.ClusterRole)" -match '^<.*>$' })
    if (-not $cleanedUp.Count -or $unset.Count) {
        'CLEANUP_CHECK_INCOMPLETE: set $cleanedUp to the name and cluster role name of each VM you deleted, then run this block again.'
        return
    }
    $problems = @()
    $mocVms = @()
    $locations = @()
    try {
        $locations = @(@(Get-MocLocation -ErrorAction Stop) | ForEach-Object { $_ } | ForEach-Object { $_.name } | Where-Object { $_ } | Select-Object -Unique)
    } catch {
        $problems += "could not list the MOC locations: $($_.Exception.Message)"
    }
    if (-not $locations.Count -and -not $problems.Count) { $problems += 'Get-MocLocation returned no locations' }
    foreach ($location in $locations) {
        $groups = @()
        try {
            $groups = @(@(Get-MocGroup -location $location -ErrorAction Stop) | ForEach-Object { $_ } | ForEach-Object { $_.name } | Where-Object { $_ })
        } catch {
            $problems += "could not list the MOC groups in location ${location}: $($_.Exception.Message)"
        }
        foreach ($group in $groups) {
            try {
                $mocVms += @(@(Get-MocVirtualMachine -group $group -ErrorAction Stop) | ForEach-Object { $_ } | Where-Object { $_ } | ForEach-Object {
                    [pscustomobject]@{ Group = $group; Name = "$($_.tags.ResourceName)"; VmName = "$($_.tags.'VM-Name')" }
                })
            } catch {
                $problems += "could not list the VMs in MOC group ${group}: $($_.Exception.Message)"
            }
        }
    }
    $roles = @()
    try {
        $roles = @(Get-ClusterGroup -ErrorAction Stop)
    } catch {
        $problems += "could not list the cluster roles: $($_.Exception.Message)"
    }
    if ($problems.Count) {
        foreach ($p in $problems) { "CLEANUP_CHECK_INCOMPLETE: $p" }
        return
    }
    foreach ($vm in $cleanedUp) {
        $ids = @(@("$($vm.Name)", "$($vm.ClusterRole)") | Select-Object -Unique)
        $name = "$($vm.Name) (cluster role '$($vm.ClusterRole)')"
        $inMoc = @($mocVms | Where-Object { $ids -contains $_.Name -or $ids -contains $_.VmName })
        $role = @($roles | Where-Object { $ids -contains $_.Name })
        if ($inMoc.Count -or $role.Count) {
            $where = @()
            foreach ($m in $inMoc) { $where += "in MOC group $($m.Group)" }
            foreach ($r in $role) { $where += "cluster role $($r.State) on $($r.OwnerNode)" }
            "CLEANUP_NOT_COMPLETE: $name ($($where -join '; '))"
        } else {
            "CLEANUP_COMPLETE: $name"
        }
    }
}
```

| Output | What to do |
| --- | --- |
| `CLEANUP_COMPLETE: <name> (cluster role '<role name>')` | The VM is gone from the cluster. Go to [Verify the workaround](#verify-the-workaround). |
| `CLEANUP_NOT_COMPLETE: <name> (...)` | The VM is still on the cluster; the delete can take a few minutes to reach it. Wait five minutes and run the block again. If it still prints this after 30 minutes, contact Microsoft Support. |
| `CLEANUP_CHECK_INCOMPLETE: <reason>` | A query failed or the names weren't set, so nothing was confirmed. Fix the reason it gives and run the block again. If the same reason keeps coming back, contact Microsoft Support. |

Executing the above steps will ensure that the impacted Arc VM is fully cleaned up from the on-premises environment.

### Roll back a resource group recreated in step 4

The resource group and image you created in step 4 stay in Azure after step 6, which deletes only the VM. That's expected, and they can stay. If you stop the workaround after step 4 and want to remove them, use this section, and only when both are true:

- You created the resource group in step 4, so it held nothing of the VM's before.
- You haven't started step 5. Once the recreate in step 5 has started, the resource group can hold the Azure resource attached to the original VM, and deleting the group deletes that VM from the cluster.

**Stop here and confirm.** The person who ran step 4 confirms that both conditions above are true and that the resource group should be removed. If step 5 has started, or you aren't sure who created the resource group or what's in it, don't delete anything; contact Microsoft Support. The check below then confirms what the resource group holds: go on only when it prints `ROLLBACK_SAFE`.

In the PowerShell window from step 2, set `$subscription` and `$resourceGroup` to the values you recorded in step 1, then paste or run the whole block at once. It changes nothing.

```powershell
& {
    $ErrorActionPreference = 'Continue'
    $subscription = '<subscription ID>'
    $resourceGroup = '<resource group>'
    if (-not $subscription -or -not $resourceGroup -or $subscription -match '^<.*>$' -or $resourceGroup -match '^<.*>$') {
        'ROLLBACK_CHECK_FAILED: set $subscription and $resourceGroup to the values you recorded in step 1, then run this block again.'
        return
    }
    if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
        'AZURE_CLI_NOT_FOUND: Azure CLI (az) was not found in this PowerShell session.'
        return
    }
    $null = & az account show --only-show-errors -o none 2>&1
    if ($LASTEXITCODE -ne 0) {
        'AZURE_CLI_NOT_SIGNED_IN: Azure CLI is not signed in in this PowerShell session.'
        return
    }
    $out = @(& az resource list --resource-group $resourceGroup --subscription $subscription --query '[].type' -o tsv --only-show-errors 2>&1 | ForEach-Object { "$_" })
    $exitCode = $LASTEXITCODE
    $text = ($out -join ' ').Trim()
    if ($exitCode -ne 0) {
        if ($text) { "ROLLBACK_CHECK_FAILED: $($text.Substring(0, [Math]::Min(300, $text.Length)))" } else { "ROLLBACK_CHECK_FAILED: Azure CLI failed with no output (exit code $exitCode)" }
        return
    }
    $types = @($out | ForEach-Object { $_.Trim() } | Where-Object { $_ })
    $other = @($types | Where-Object { $_ -notmatch '^Microsoft\.AzureStackHCI/(galleryImages|marketplaceGalleryImages)$' } | Select-Object -Unique)
    if ($other.Count) {
        "ROLLBACK_NOT_SAFE: $resourceGroup holds $($other -join ', ')"
    } else {
        "ROLLBACK_SAFE: $resourceGroup holds $($types.Count) image resource(s) and nothing else"
    }
}
```

| Output | What to do |
| --- | --- |
| `ROLLBACK_SAFE: <rg> ...` | The resource group holds only images, or nothing. If both conditions above are true, you can delete it as described below. |
| `ROLLBACK_NOT_SAFE: <rg> holds <types>` | The resource group holds more than the images from step 4, such as a machine resource from step 5. Don't delete it. Contact Microsoft Support. |
| `AZURE_CLI_NOT_SIGNED_IN: <reason>` | Nothing was checked. Go back to step 2, and run the block again in the PowerShell window you signed in from. |
| `AZURE_CLI_NOT_FOUND: <reason>` | Nothing was checked. Open a new Windows PowerShell window as an administrator, go back to step 2 in that window, and run the block again there. If it prints this again, contact Microsoft Support. |
| `ROLLBACK_CHECK_FAILED: <reason>` | Nothing was confirmed, so don't delete anything. Fix the reason it gives and run the block again. If the same reason keeps coming back, contact Microsoft Support. |

**Changes:** Deletes the resource group and any image you added in step 4. If you added the image again, Azure Local also deletes it from the storage path on the cluster, which frees that space. The orphaned VM doesn't change; it keeps running, as before step 4.

> [!WARNING]
> Deleting a resource group deletes everything in it, and this can't be undone. It's safe only right after the check printed `ROLLBACK_SAFE`, and only before step 5 has started.

**Operator action.** Only after the check above printed `ROLLBACK_SAFE`, delete the resource group in the Azure portal. This needs an account that can delete resource groups in that subscription. Step 3 checks this: run its block again. Done when the check in step 3, run again, prints `RESOURCE_GROUP_MISSING`; the rollback is then complete. While it prints `RESOURCE_GROUP_PRESENT`, the delete hasn't finished or has failed: don't go on to step 5. Wait five minutes and run it again. If it still prints `RESOURCE_GROUP_PRESENT` after 30 minutes, or the portal reports that the delete failed, contact Microsoft Support.

## Verify the workaround

When step 6 printed `CLEANUP_COMPLETE` for every VM you removed, run the check in [Issue Validation](#issue-validation) again. It changes nothing.

| Output | What it means |
| --- | --- |
| `NO_ORPHANED_ARC_VMS` or `NO_ARC_VMS_FOUND_ON_CLUSTER`, with no other marker line | No orphaned Arc VM is left on the cluster. The workaround is complete. |
| `ORPHANED_ARC_VM_FOUND: <name> ...` | That VM is still orphaned. If it's one you already removed, contact Microsoft Support. Otherwise, do the workaround steps for it, starting at step 1. |
| `AZURE_CLI_NOT_SIGNED_IN`, `AZURE_CLI_NOT_FOUND`, `ORPHAN_CHECK_ACCESS_DENIED` or `ORPHAN_CHECK_INCOMPLETE` | The check didn't read every VM, so nothing is confirmed. Do what the table in [Issue Validation](#issue-validation) says for that line, and run the check again. |

If you require further assistance, contact Microsoft Support.
