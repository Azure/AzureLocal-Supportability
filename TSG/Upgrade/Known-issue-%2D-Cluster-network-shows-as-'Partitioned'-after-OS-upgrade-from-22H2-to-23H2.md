# Symptoms
After upgrading the Azure Local OS from 22H2 to 23H2, customers may notice a 'Partitioned' network in their environment.

> :ledger: **NOTE**
>
> There are scenarios where networks may show as 'Partitioned' that do not match this scenario where this TSG does not apply and should not be used.  There are also scenarios where the issue described in this article is known to occur outside of the OS upgrade where the mitigation steps in this TSG can be used.  Please evaluate your scenario accordingly, and if you are unsure if these steps apply, please open a support request.  

# Issue Validation
Run `Get-ClusterNetwork` from one of the nodes and view the output.  You may see a network as 'Partitioned'.  

Example:

```
PS C:\> Get-ClusterNetwork

Name                           State Metric             Role
----                           ----- ------             ----
Cluster Network 1        Partitioned  40000          Cluster
storage(Storage_VLAN711)          Up  20401          Cluster
storage(Storage_VLAN712)          Up  20402          Cluster
Unused:Cluster Network 1          Up  70240 ClusterAndClient
```

OR

Browsing the network connections in Failover Cluster Manager, you may see a network as 'Partitioned'.

## Check for this scenario

This read-only check lists every cluster network interface whose adapter is a BMC (Remote NDIS) adapter or the legacy IMDS adapter, in any state, and tells you whether one of them is in a Partitioned network. Run it in an elevated PowerShell session on any cluster node.

```powershell
& {
    try {
        $networks = @(Get-ClusterNetwork -ErrorAction Stop)
        $bmcInterfaces = @(Get-ClusterNetworkInterface -ErrorAction Stop | Where-Object { "$($_.Adapter) $($_.Name)" -imatch 'NDIS|AZSHCI_HOST-IMDS' })
    }
    catch {
        Write-Output "PARTITIONED_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    $networkState = @{}
    foreach ($n in $networks) { $networkState["$($n.Name)"] = "$($n.State)" }
    $partitionedBmc = @($bmcInterfaces | Where-Object { $networkState["$($_.Network)"] -eq 'Partitioned' -or "$($_.State)" -eq 'Unreachable' })
    $partitionedAny = @($networks | Where-Object { "$($_.State)" -eq 'Partitioned' })
    if ($partitionedBmc.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_NETWORK_FOUND'
    }
    elseif ($bmcInterfaces.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_INTERFACE_REMAINS'
    }
    elseif ($partitionedAny.Count -gt 0) {
        Write-Output 'PARTITIONED_OTHER_NETWORK_ONLY'
        $partitionedAny | ForEach-Object { Write-Output "Partitioned network: $($_.Name)" }
    }
    else {
        Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR'
    }
    foreach ($i in $bmcInterfaces) {
        Write-Output ('Interface on a BMC or IMDS adapter: node {0}, network {1} ({2}), adapter {3}, interface {4}' -f $i.Node, $i.Network, $networkState["$($i.Network)"], $i.Adapter, $i.State)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_FOUND` | A cluster network that uses a BMC (Remote NDIS) or legacy IMDS adapter is Partitioned, or one of its interfaces is Unreachable. This article applies. | Go to [Mitigation Details](#mitigation-details). |
| `PARTITIONED_BMC_INTERFACE_REMAINS` | The cluster still uses a BMC or IMDS adapter, but its network isn't Partitioned now (for example, it is Down, or only one node uses it). The lines after the marker name each node. | Go to [Mitigation Details](#mitigation-details): the value is missing on at least one node, or the Cluster service hasn't restarted on every node since the value was fixed. |
| `PARTITIONED_OTHER_NETWORK_ONLY` | A network is Partitioned, but no cluster network interface uses a BMC or IMDS adapter. This article does not apply. | Don't use these steps. Open a support request. |
| `PARTITIONED_BMC_NETWORK_CLEAR` | No cluster network interface uses a BMC or IMDS adapter, and no network is Partitioned. | No action is needed. |
| `PARTITIONED_CHECK_FAILED` | The check could not read the cluster networks. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `PARTITIONED_CHECK_FAILED` again, open a support request. |

# Cause
The issue is caused by a change in the InterfaceDescription of the BMC adapter.  

The BMC adapter is excluded from the cluster by using the `ExcludeAdaptersByDescription` REG_SZ registry value.  This value is located under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters` and which is created by default.

When the OS is upgraded, the InterfaceDescription changes appending `#2` to the end of the description string.  This causes the value expected by the registry to no longer match and further causes the cluster to now include the network as a cluster network.  

Example:

```PowerShell
PS C:\> Get-ClusterNetwork | Where-Object {$_.State -eq "Partitioned"} | fl * #This command shows the partitioned network.


Address           :
AddressMask       :
AutoMetric        : True
Cluster           : hcicluster
Description       :
Id                : 00000000-0000-0000-0000-000000000001
Ipv4Addresses     : {}
Ipv4PrefixLengths : {}
Ipv6Addresses     : {2001:db8:0:de11::}
Ipv6PrefixLengths : {64}
Metric            : 40000
Name              : Cluster Network 1
Role              : Cluster
State             : Partitioned

PS C:\> Get-ClusterNetwork | Where-Object {$_.State -eq "Partitioned"} | Get-ClusterNetworkInterface | fl * #This command shows the adapter name that is associated with the partitioned network.


Adapter       : Remote NDIS Compatible Device #2
AdapterId     : 00000000-0000-0000-0000-000000000002
Address       :
Cluster       : hcicluster
Description   :
DhcpEnabled   : 1
Id            : 00000000-0000-0000-0000-000000000003
Ipv4Addresses : {}
Ipv6Addresses : {2001:db8:0:de11:8412:5aa4:b420:9ed9}
Name          : hcihost01 - Ethernet
Network       : Cluster Network 1
Node          : hcihost01
State         : Unreachable

Adapter       : Remote NDIS Compatible Device #2
AdapterId     : 00000000-0000-0000-0000-000000000004
Address       :
Cluster       : hcicluster
Description   :
DhcpEnabled   : 1
Id            : 00000000-0000-0000-0000-000000000005
Ipv4Addresses : {}
Ipv6Addresses : {2001:db8:0:de11:4c94:1268:7602:c29b}
Name          : hcihost02 - Ethernet
Network       : Cluster Network 1
Node          : hcihost02
State         : Unreachable

PS C:\> Get-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\Clussvc\Parameters -Name ExcludeAdaptersByDescription #This command shows the currently configured values.


ExcludeAdaptersByDescription : Remote NDIS based Device,Remote NDIS Compatible Device
PSPath                       : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Clussvc\Parameters
PSParentPath                 : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Clussvc
PSChildName                  : Parameters
PSDrive                      : HKLM
PSProvider                   : Microsoft.PowerShell.Core\Registry
```

# Mitigation Details
To resolve this issue, update the `ExcludeAdaptersByDescription` registry value to match the `InterfaceDescription` string in the output of `Get-NetAdapter`.  You can use the PowerShell block below to add the adapter's description to the list. It adds a description only when the list doesn't already contain it (an exact match that ignores case), so running it again changes nothing.  Note that this block needs to be run on each cluster node. The Cluster service reads the value only when it starts, so the new value takes effect on a node when its Cluster service restarts (restarting the node also works). The next section says how to do that one node at a time.

**Changes:** On this node only, adds each matching adapter description to the end of the `ExcludeAdaptersByDescription` value under `HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters`, keeping the value's registry type (if the value is missing, it is created as REG_SZ). Descriptions already in the list, the other entries, and their order stay the same. If no description is missing, nothing is written. The cluster uses the new value only after the Cluster service restarts on the node.

**To undo:** Before you run the block on a node, save the output of `Get-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters -Name ExcludeAdaptersByDescription` on that node. If it says that the property doesn't exist, the value was missing. To undo the change, set the value back to the saved text with `Set-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters -Name ExcludeAdaptersByDescription -Value '<saved value>'`, or remove a value that was missing before with `Remove-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters -Name ExcludeAdaptersByDescription`. Then restart each node as in the next section.

```PowerShell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters'
    $name = 'ExcludeAdaptersByDescription'
    $adapterMatch = 'NDIS'
    try {
        $descriptions = @(Get-NetAdapter -ErrorAction Stop |
            Where-Object { "$($_.InterfaceDescription) $($_.Name)" -imatch $adapterMatch } |
            ForEach-Object { ([string]$_.InterfaceDescription).Trim() } |
            Where-Object { $_ } | Select-Object -Unique)
        if ($descriptions.Count -eq 0) {
            Write-Output "EXCLUSION_NO_MATCHING_ADAPTER: no adapter name or description matches '$adapterMatch'. Nothing was changed."
            return
        }
        $item = Get-Item -LiteralPath $key -ErrorAction Stop
        $kind = [Microsoft.Win32.RegistryValueKind]::String
        $current = ''
        if (@($item.GetValueNames()) -icontains $name) {
            $kind = $item.GetValueKind($name)
            if ($kind -ne [Microsoft.Win32.RegistryValueKind]::String -and $kind -ne [Microsoft.Win32.RegistryValueKind]::ExpandString) {
                Write-Output "EXCLUSION_UNEXPECTED_VALUE_TYPE: $name is $kind, not REG_SZ. Nothing was changed."
                return
            }
            $current = [string]$item.GetValue($name, '', [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames)
        }
        $listed = @($current -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        $added = @()
        $present = @()
        foreach ($d in $descriptions) {
            $known = @($listed + $added | Where-Object { [string]::Equals($_, $d, [StringComparison]::OrdinalIgnoreCase) })
            if ($known.Count -gt 0) { $present += $d } else { $added += $d }
        }
        if ($added.Count -gt 0) {
            $newValue = (@($current.TrimEnd(',')) + $added | Where-Object { $_ }) -join ','
            Set-ItemProperty -LiteralPath $key -Name $name -Value $newValue -Type $kind -ErrorAction Stop
        }
        foreach ($d in $present) { Write-Output "EXCLUSION_ALREADY_PRESENT: $d" }
        foreach ($d in $added) { Write-Output "EXCLUSION_ADDED: $d" }
        $after = (Get-Item -LiteralPath $key -ErrorAction Stop).GetValue($name, '', [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames)
        Write-Output ('{0}: {1}' -f $name, $after)
    }
    catch {
        Write-Output "EXCLUSION_UPDATE_FAILED: $($_.Exception.Message)"
    }
}
```

| The block prints | What it means | What to do |
| --- | --- | --- |
| `EXCLUSION_ADDED` | The description was added to the list on this node. | Run the block on the next node. When every node is done, go to [Restart each node to apply the fix](#restart-each-node-to-apply-the-fix). |
| `EXCLUSION_ALREADY_PRESENT` | The list on this node already contains the description. Nothing was changed for it. | The same as for `EXCLUSION_ADDED`. |
| `EXCLUSION_NO_MATCHING_ADAPTER` | No adapter on this node has a matching name or description. | Run `Get-NetAdapter` and check the `Name` and `InterfaceDescription` columns. If the BMC or IMDS adapter is listed under another name and description, open a support request. |
| `EXCLUSION_UNEXPECTED_VALUE_TYPE` | The value exists but isn't a string value, so the block didn't change it. | Open a support request. |
| `EXCLUSION_UPDATE_FAILED` | The block couldn't read the adapters or write the value. | Make sure the session is elevated, then run the block once more. If it prints `EXCLUSION_UPDATE_FAILED` again, open a support request. |

> :ledger: **NOTE**
>
> There is a second scenario where the legacy IMDS adapter "AZSHCI_HOST-IMDS_DO_NOT_MODIFY" may also cause a partitioned network to appear.  If this occurs, you can use the same block above to also add this adapter to the excluded list by changing `$adapterMatch` from `'NDIS'` to `'AZSHCI_HOST-IMDS'` and running it again. `AZSHCI_HOST-IMDS` is usually in the adapter's name (for example `vEthernet (AZSHCI_HOST-IMDS_DO_NOT_MODIFY)`), not in its description, so the block finds the adapter by its name or its description and always adds the adapter's description, which is what the cluster compares.  The block adds each description only once, so if you are seeing both issues, run it once with each value.  You can run both before you restart the Cluster service, to minimize downtime.

```
#Example output when the description was missing:

EXCLUSION_ADDED: Remote NDIS Compatible Device #2
ExcludeAdaptersByDescription: Remote NDIS based Device,Remote NDIS Compatible Device,Remote NDIS Compatible Device #2

#Example output when the block runs again:

EXCLUSION_ALREADY_PRESENT: Remote NDIS Compatible Device #2
ExcludeAdaptersByDescription: Remote NDIS based Device,Remote NDIS Compatible Device,Remote NDIS Compatible Device #2
```

## Restart each node to apply the fix

**Changes:** On each node in turn, the node is drained (its roles and workloads move to other nodes), its Cluster service restarts once (or the node restarts), and it is resumed. Storage resyncs after each node comes back. Roles and Cluster Shared Volumes (CSVs) don't move back to their earlier owners by themselves. The registry value does not change in this step.

**Plan for:** A maintenance window. Workloads move between nodes, and the cluster has less capacity while one node is drained. Draining a node that owns every role can take about 5 minutes, and storage can take a few more minutes to resync after each node.

> [!WARNING]
> A second node that goes down before the first one is back and its storage has finished resyncing can make the cluster lose quorum or take volumes offline.

### Restart one node

Update the registry value above on every node first. The nodes then get their restart one at a time, starting with the node that owns the fewest roles. `Get-ClusterGroup | Group-Object OwnerNode | Select-Object Name, Count` lists how many roles each node owns; a node that isn't listed owns none. Run the check below before the first node too, and follow its table: a node restarts only after the check prints `STORAGE_SETTLED`.

**Operator action.** Sign in to a node at its console or with Remote Desktop, and restart one node: suspend it with `Suspend-ClusterNode -Name <node name> -Drain -Wait` (if this command reports an error, don't restart the node: resume it with `Resume-ClusterNode -Name <node name>` and open a support request). On a cluster that runs Azure Local VMs, then sign in to another node that is Up and remove the drained node from the Azure Local VM configuration there with `Remove-MocPhysicalNode -NodeName <node name>`, so that no new VM is placed on it (the command refuses to remove the node it runs on). On the drained node, restart its Cluster service with `Restart-Service -Name ClusSvc -Force` on that node (or restart the node), wait until `Get-ClusterNode -Name <node name>` shows the node as Up or Paused, then resume it with `Resume-ClusterNode -Name <node name>`. If you removed the node from the Azure Local VM configuration, add it back from the other node that is Up with `New-MocPhysicalNode -NodeName <node name>` (the command doesn't work on the node it adds, or while that node is Paused). For more information, including how to confirm each Azure Local VM configuration step, see [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Done when the check below prints `STORAGE_SETTLED`.

This read-only check returns at once. It confirms that every node is Up, every virtual disk is Healthy, and no storage job is running.

```powershell
& {
    try {
        $notUp = @(Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.State)" -ne 'Up' })
        $disks = @(Get-VirtualDisk -ErrorAction Stop)
        $notHealthy = @($disks | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' })
        $running = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.JobState)" -ne 'Completed' })
    }
    catch {
        Write-Output "STORAGE_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if ($disks.Count -eq 0) {
        Write-Output 'STORAGE_CHECK_FAILED: no virtual disk is visible from this node'
        return
    }
    if ($notUp.Count -eq 0 -and $notHealthy.Count -eq 0 -and $running.Count -eq 0) {
        Write-Output 'STORAGE_SETTLED'
        return
    }
    if (@($notUp | Where-Object { "$($_.State)" -eq 'Paused' }).Count -gt 0) {
        Write-Output 'STORAGE_NODE_PAUSED'
    }
    else {
        Write-Output 'STORAGE_STILL_SETTLING'
    }
    $notUp | ForEach-Object { Write-Output "Node not Up: $($_.Name) ($($_.State))" }
    $notHealthy | ForEach-Object { Write-Output "Virtual disk not Healthy: $($_.FriendlyName) ($($_.HealthStatus), $($_.OperationalStatus))" }
    $running | ForEach-Object { Write-Output "Storage job running: $($_.Name) ($($_.JobState), $($_.PercentComplete)%)" }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `STORAGE_SETTLED` | Every node is Up, every virtual disk is Healthy, and no storage job is running. | Go to the operator action in [Restart one node](#restart-one-node) for the next node that still needs a restart: a node that hasn't had one yet, or a node that [Check whether more nodes need a restart](#check-whether-more-nodes-need-a-restart) sent back for one more. When no node needs a restart, go to [Check whether more nodes need a restart](#check-whether-more-nodes-need-a-restart). |
| `STORAGE_NODE_PAUSED` | A node is still Paused. The lines after the marker name it. | Resume the node that you drained in this procedure with `Resume-ClusterNode` and its name, then run the check again. Leave a node that you didn't drain paused, and don't restart another node until whoever paused it resumes it. |
| `STORAGE_STILL_SETTLING` | A node isn't Up yet, a virtual disk isn't Healthy, or a storage job is running. The lines after the marker say which. | Wait one minute and run the check again. Don't restart another node until it prints `STORAGE_SETTLED`. On a large or busy cluster, a storage job can take longer than 10 minutes: keep waiting while its percentage rises. If the lines after the marker don't change for 10 runs in a row, open a support request. |
| `STORAGE_CHECK_FAILED` | The check could not read the cluster or the storage, or it found no virtual disk, so it can't confirm that storage has settled. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `STORAGE_CHECK_FAILED` again, open a support request. |

### Check whether more nodes need a restart

This is the same read-only check as in [Check for this scenario](#check-for-this-scenario). Run it on any cluster node after every node has had its restart and storage has settled, to verify the fix. The fix is complete only when it prints `PARTITIONED_BMC_NETWORK_CLEAR`: while one node still uses the old value, the BMC network can show as Down instead of Partitioned.

```powershell
& {
    try {
        $networks = @(Get-ClusterNetwork -ErrorAction Stop)
        $bmcInterfaces = @(Get-ClusterNetworkInterface -ErrorAction Stop | Where-Object { "$($_.Adapter) $($_.Name)" -imatch 'NDIS|AZSHCI_HOST-IMDS' })
    }
    catch {
        Write-Output "PARTITIONED_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    $networkState = @{}
    foreach ($n in $networks) { $networkState["$($n.Name)"] = "$($n.State)" }
    $partitionedBmc = @($bmcInterfaces | Where-Object { $networkState["$($_.Network)"] -eq 'Partitioned' -or "$($_.State)" -eq 'Unreachable' })
    $partitionedAny = @($networks | Where-Object { "$($_.State)" -eq 'Partitioned' })
    if ($partitionedBmc.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_NETWORK_FOUND'
    }
    elseif ($bmcInterfaces.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_INTERFACE_REMAINS'
    }
    elseif ($partitionedAny.Count -gt 0) {
        Write-Output 'PARTITIONED_OTHER_NETWORK_ONLY'
        $partitionedAny | ForEach-Object { Write-Output "Partitioned network: $($_.Name)" }
    }
    else {
        Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR'
    }
    foreach ($i in $bmcInterfaces) {
        Write-Output ('Interface on a BMC or IMDS adapter: node {0}, network {1} ({2}), adapter {3}, interface {4}' -f $i.Node, $i.Network, $networkState["$($i.Network)"], $i.Adapter, $i.State)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_CLEAR` | No cluster network interface uses a BMC or IMDS adapter, and no network is Partitioned. The fix worked. | No further action is needed. Roles and CSVs stay where the drains moved them. To return them to their earlier owners, move VM roles with `Move-ClusterVirtualMachineRole` (it uses live migration, so the VMs keep running), other roles with `Move-ClusterGroup`, and CSVs with `Move-ClusterSharedVolume`. |
| `PARTITIONED_BMC_INTERFACE_REMAINS` | A node still uses its BMC or IMDS adapter as a cluster network interface, but the network isn't Partitioned (for example, it is Down while the restarts are partway done). The lines after the marker name each such node. | Go back to [Restart one node](#restart-one-node) for each named node that you haven't restarted yet. A named node that you already restarted needs the block in [Mitigation Details](#mitigation-details) on it again (it prints `EXCLUSION_ADDED` when its value was missing), and then one more restart. Open a support request for a node that the check still names after that. |
| `PARTITIONED_BMC_NETWORK_FOUND` | A cluster network that uses a BMC or IMDS adapter is still Partitioned, or one of its interfaces is Unreachable. The lines after the marker name each node. | The same as for `PARTITIONED_BMC_INTERFACE_REMAINS`. |
| `PARTITIONED_OTHER_NETWORK_ONLY` | No cluster network interface uses a BMC or IMDS adapter any more, but another network is Partitioned. That network is a different issue. | Open a support request for the remaining network. |
| `PARTITIONED_CHECK_FAILED` | The check could not read the cluster networks. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `PARTITIONED_CHECK_FAILED` again, open a support request. |
