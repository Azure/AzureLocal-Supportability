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

This read-only check lists every cluster network interface whose adapter is a BMC (Remote NDIS) adapter or the legacy IMDS adapter, in any state, and every Partitioned network. It tells you whether a BMC or IMDS network is Partitioned, and whether another network is Partitioned too. Run it in an elevated PowerShell session on any cluster node.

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
    $bmcNetworks = @($bmcInterfaces | ForEach-Object { "$($_.Network)" } | Select-Object -Unique)
    $partitionedBmc = @($bmcInterfaces | Where-Object { $networkState["$($_.Network)"] -eq 'Partitioned' -or "$($_.State)" -eq 'Unreachable' })
    # A Partitioned network with no BMC or IMDS interface is a separate issue that this article doesn't fix.
    $otherPartitioned = @($networks | Where-Object { "$($_.State)" -eq 'Partitioned' -and $bmcNetworks -notcontains "$($_.Name)" })
    if ($partitionedBmc.Count -gt 0 -and $otherPartitioned.Count -gt 0) { Write-Output 'PARTITIONED_BMC_AND_OTHER_NETWORK_FOUND' }
    elseif ($partitionedBmc.Count -gt 0) { Write-Output 'PARTITIONED_BMC_NETWORK_FOUND' }
    elseif ($otherPartitioned.Count -gt 0) { Write-Output 'PARTITIONED_OTHER_NETWORK_FOUND' }
    elseif ($bmcInterfaces.Count -gt 0) { Write-Output 'PARTITIONED_BMC_INTERFACE_REMAINS' }
    else { Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR' }
    foreach ($n in $otherPartitioned) { Write-Output "Partitioned network without a BMC or IMDS interface: $($n.Name)" }
    foreach ($i in $bmcInterfaces) {
        Write-Output ('Interface on a BMC or IMDS adapter: node {0}, network {1} ({2}), adapter {3}, interface {4}' -f $i.Node, $i.Network, $networkState["$($i.Network)"], $i.Adapter, $i.State)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_FOUND` | A cluster network that uses a BMC (Remote NDIS) or legacy IMDS adapter is Partitioned, or one of its interfaces is Unreachable. No other network is Partitioned. This article applies. | Go to [Mitigation Details](#mitigation-details). |
| `PARTITIONED_BMC_AND_OTHER_NETWORK_FOUND` | A BMC or IMDS network is Partitioned or one of its interfaces is Unreachable, and a network without a BMC or IMDS interface is Partitioned. The lines after the marker name it. This article fixes only the BMC or IMDS network, and its restarts aren't safe while another network is Partitioned. | Don't use these steps. Open a support request, and include the output of the check. |
| `PARTITIONED_OTHER_NETWORK_FOUND` | A network without a BMC or IMDS interface is Partitioned, and no BMC or IMDS network is. The lines after the marker name it. This article does not apply. | Don't use these steps. Open a support request. |
| `PARTITIONED_BMC_INTERFACE_REMAINS` | No network is Partitioned, but the cluster still uses a BMC or IMDS adapter (for example, its network is Down, or only one node uses it). The lines after the marker name each node. | No network is Partitioned, so this result alone doesn't call for the fix. When you are partway through the fix, use [Verify the fix](#verify-the-fix) instead. |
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

**Changes:** On this node only, adds each matching adapter description to the end of the `ExcludeAdaptersByDescription` value under `HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters`, keeping the value's registry type (if the value is missing, it is created as REG_SZ). Descriptions already in the list, the other entries, and their order stay the same. If no description is missing, nothing is written. The first run also saves the value as it was (whether it existed, its type, and its exact unexpanded text) as one value, `Saved`, in the registry key `HKLM:\SOFTWARE\AzureLocalSupportability\ClusSvcExclusionBaseline` (only administrators can write it), so a save is either complete or absent. A later run doesn't overwrite it, and the block changes nothing without a complete saved value. [Undo the change](#undo-the-change) restores the value from it. The cluster uses the new value only after the Cluster service restarts on the node.

```PowerShell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters'
    $name = 'ExcludeAdaptersByDescription'
    $adapterMatch = 'NDIS'
    # The value as it was before the first run, in a key only administrators can write. A later run doesn't overwrite it.
    $baselineKey = 'HKLM:\SOFTWARE\AzureLocalSupportability\ClusSvcExclusionBaseline'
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
        $exists = @($item.GetValueNames()) -icontains $name
        $kind = [Microsoft.Win32.RegistryValueKind]::String
        $current = ''
        if ($exists) {
            $kind = $item.GetValueKind($name)
            if ($kind -ne [Microsoft.Win32.RegistryValueKind]::String -and $kind -ne [Microsoft.Win32.RegistryValueKind]::ExpandString) {
                Write-Output "EXCLUSION_UNEXPECTED_VALUE_TYPE: $name is $kind, not REG_SZ. Nothing was changed."
                return
            }
            $current = [string]$item.GetValue($name, $null, [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames)
        }
        # Save the value as it was in one registry value, so a save is either complete or absent.
        # Keep a saved value that exists already: it holds the value before the first run.
        if (-not (Test-Path -LiteralPath $baselineKey)) {
            $parentKey = Split-Path -Path $baselineKey -Parent
            if (-not (Test-Path -LiteralPath $parentKey)) {
                try { $null = New-Item -Path $parentKey -ErrorAction Stop }
                catch { if (-not (Test-Path -LiteralPath $parentKey)) { throw } }
            }
            try { $null = New-Item -Path $baselineKey -ErrorAction Stop }
            catch { if (-not (Test-Path -LiteralPath $baselineKey)) { throw } }
        }
        if (@((Get-Item -LiteralPath $baselineKey -ErrorAction Stop).GetValueNames()) -notcontains 'Saved') {
            try {
                $null = New-ItemProperty -LiteralPath $baselineKey -Name 'Saved' -Value @("Exists=$([int]$exists)", "Kind=$kind", "Value=$current") -PropertyType MultiString -ErrorAction Stop
            }
            catch {
                # Another run saved it first. Keep that copy.
                if (@((Get-Item -LiteralPath $baselineKey -ErrorAction Stop).GetValueNames()) -notcontains 'Saved') { throw }
            }
        }
        # The undo needs a complete saved value, so don't change anything without one.
        $saved = Get-Item -LiteralPath $baselineKey -ErrorAction Stop
        $entries = @()
        if ($saved.GetValueKind('Saved') -eq [Microsoft.Win32.RegistryValueKind]::MultiString) { $entries = @($saved.GetValue('Saved')) }
        if ($entries.Count -ne 3 -or $entries[0] -notmatch '^Exists=[01]$' -or $entries[1] -notmatch '^Kind=(String|ExpandString)$' -or -not $entries[2].StartsWith('Value=')) {
            Write-Output "EXCLUSION_UPDATE_FAILED: the value saved before the fix in $baselineKey is incomplete. Nothing was changed."
            return
        }
        # Read the value again, because another run can change it while this run saves the baseline.
        $item = Get-Item -LiteralPath $key -ErrorAction Stop
        if (@($item.GetValueNames()) -icontains $name) {
            $kind = $item.GetValueKind($name)
            if ($kind -ne [Microsoft.Win32.RegistryValueKind]::String -and $kind -ne [Microsoft.Win32.RegistryValueKind]::ExpandString) {
                Write-Output "EXCLUSION_UNEXPECTED_VALUE_TYPE: $name is $kind, not REG_SZ. Nothing was changed."
                return
            }
            $current = [string]$item.GetValue($name, $null, [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames)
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
        # Read the value back. Report success only when it has the same type and lists every description.
        $check = Get-Item -LiteralPath $key -ErrorAction Stop
        $afterKind = $check.GetValueKind($name)
        $after = [string]$check.GetValue($name, $null, [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames)
        $afterList = @($after -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        $notStored = @($descriptions | Where-Object { $d = $_; @($afterList | Where-Object { [string]::Equals($_, $d, [StringComparison]::OrdinalIgnoreCase) }).Count -eq 0 })
        if ($afterKind -ne $kind -or $notStored.Count -gt 0) {
            Write-Output "EXCLUSION_UPDATE_FAILED: the value read back is $afterKind '$after', not the expected list"
            return
        }
        foreach ($d in $present) { Write-Output "EXCLUSION_ALREADY_PRESENT: $d" }
        foreach ($d in $added) { Write-Output "EXCLUSION_ADDED: $d" }
        Write-Output ('{0}: {1}' -f $name, $after)
    }
    catch {
        Write-Output "EXCLUSION_UPDATE_FAILED: $($_.Exception.Message)"
    }
}
```

| The block prints | What it means | What to do |
| --- | --- | --- |
| `EXCLUSION_ADDED` | The description was added to the list on this node, and the value read back lists it. | Run the block on the next node. When every node is done, go to [Restart each node to apply the fix](#restart-each-node-to-apply-the-fix). |
| `EXCLUSION_ALREADY_PRESENT` | The list on this node already contains the description, and the value read back lists it. Nothing was changed for it. | The same as for `EXCLUSION_ADDED`. |
| `EXCLUSION_NO_MATCHING_ADAPTER` | No adapter on this node has a matching name or description. | Run `Get-NetAdapter` and check the `Name` and `InterfaceDescription` columns. If the BMC or IMDS adapter is listed under another name and description, open a support request. |
| `EXCLUSION_UNEXPECTED_VALUE_TYPE` | The value exists but isn't a string value, so the block didn't change it. | Open a support request. |
| `EXCLUSION_UPDATE_FAILED` | The block couldn't read the adapters, save the value before the fix, write the value, or confirm the value it read back, or a value saved earlier is incomplete. Don't restart this node. | Make sure the session is elevated and that no other session is running this block on the node, then run the block once more. If it prints `EXCLUSION_UPDATE_FAILED` again, open a support request. |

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

**Changes:** On each node in turn, the node is drained (its roles and workloads move to other nodes), its Cluster service restarts once, and it is resumed. On a cluster that runs Azure Local VMs, the node also leaves the Azure Local VM configuration while it is drained, so that no new VM is placed on it, and is added back after it is resumed. Storage resyncs after each node comes back. Roles and Cluster Shared Volumes (CSVs) don't move back to their earlier owners by themselves. The registry value does not change in this step.

**Plan for:** A maintenance window. Workloads move between nodes, and the cluster has less capacity while one node is drained. Draining a node that owns every role can take about 5 minutes, and storage can take a few more minutes to resync after each node.

> [!WARNING]
> A second node that goes down before the first one is back and its storage has finished resyncing can make the cluster lose quorum or take volumes offline.

### Restart one node

Before the first node, every node must have its new value: the value from the registry block above for the fix, or the restored value from [Undo the change](#undo-the-change) for an undo. During an undo, don't run the registry block again. The nodes then get their restart one at a time, starting with the node that owns the fewest roles. The readiness check in [Resume the node](#resume-the-node) lists how many roles each node owns. Run it and the placement check after it before the first node too, and follow their tables: a node restarts only after the readiness check prints `STORAGE_SETTLED` and the placement check prints `VM_PLACEMENT_OK` or `VM_PLACEMENT_NOT_USED`. For more information on each step, see [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance).

**Operator action.** Sign in to the node at its console or with Remote Desktop, and drain it with `Suspend-ClusterNode -Name <node name> -Drain -Wait`. On a cluster that runs Azure Local VMs, then sign in to another node that is Up, remove the drained node from the Azure Local VM configuration there with `Remove-MocPhysicalNode -NodeName <node name>` (the command refuses to remove the node it runs on), and confirm that `(Get-MocNode -Location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).Name -contains '<node name>'` returns `False` with no error. If it shows an error, don't continue: resume the node as in [Resume the node](#resume-the-node), and open a support request. Done when the check below, run on the drained node, prints `NODE_DRAINED`.

```powershell
& {
    # Run this on the drained node. It confirms that the node is Paused and that its drain finished.
    try {
        $n = Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.Name)" -eq $env:COMPUTERNAME }
    }
    catch {
        Write-Output "NODE_DRAIN_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if (-not $n) { Write-Output "NODE_DRAIN_CHECK_FAILED: $env:COMPUTERNAME isn't a node of this cluster"; return }
    if ("$($n.State)" -eq 'Paused' -and "$($n.DrainStatus)" -eq 'Completed') { Write-Output "NODE_DRAINED: $($n.Name) is Paused and its drain completed" }
    elseif ("$($n.DrainStatus)" -eq 'Failed') { Write-Output "NODE_DRAIN_FAILED: $($n.Name) is $($n.State), drain $($n.DrainStatus)" }
    else { Write-Output "NODE_DRAIN_NOT_COMPLETE: $($n.Name) is $($n.State), drain $($n.DrainStatus)" }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `NODE_DRAINED` | The node is Paused, and its drain moved every role off it. | Go to [Restart the Cluster service on the drained node](#restart-the-cluster-service-on-the-drained-node). |
| `NODE_DRAIN_NOT_COMPLETE` | The drain hasn't finished yet, or the node isn't Paused. | Wait one minute and run the check again, up to 10 times. If it still doesn't print `NODE_DRAINED`, don't restart the node: go to [Resume the node](#resume-the-node), and open a support request. |
| `NODE_DRAIN_FAILED` | A role couldn't move off the node. | Don't restart the node. Go to [Resume the node](#resume-the-node), and open a support request. |
| `NODE_DRAIN_CHECK_FAILED` | The check couldn't read the cluster nodes, or this computer isn't a node of the cluster. | Make sure you run it on the drained node in an elevated session, then run it once more. If it prints `NODE_DRAIN_CHECK_FAILED` again, open a support request. |

### Restart the Cluster service on the drained node

**Changes:** Restarts the Cluster service on this node only, and waits up to 4 minutes for the node to rejoin the cluster. The node stays drained.

Run this block on the drained node.

```powershell
& {
    # Run this on the drained node. It restarts the Cluster service and confirms that it started again and that the node rejoined.
    $node = $env:COMPUTERNAME
    try {
        $state = "$((Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.Name)" -eq $node }).State)"
        if ($state -ne 'Paused') {
            Write-Output "CLUSSVC_NODE_NOT_DRAINED: node $node is $state, not Paused. Nothing was restarted."
            return
        }
        $before = (Get-Process -Name clussvc -ErrorAction Stop).Id
        Restart-Service -Name ClusSvc -Force -ErrorAction Stop
        $after = (Get-Process -Name clussvc -ErrorAction Stop).Id
    }
    catch {
        Write-Output "CLUSSVC_RESTART_FAILED: $($_.Exception.Message)"
        return
    }
    if ($after -eq $before) {
        Write-Output 'CLUSSVC_RESTART_FAILED: no new Cluster service process started'
        return
    }
    # A drained node rejoins as Paused. Wait up to 4 minutes.
    $deadline = (Get-Date).AddMinutes(4)
    do {
        Start-Sleep -Seconds 10
        try { $state = "$((Get-ClusterNode -ErrorAction Stop | Where-Object { "$($_.Name)" -eq $node }).State)" } catch { $state = 'Unknown' }
    } while (@('Up', 'Paused') -notcontains $state -and (Get-Date) -lt $deadline)
    if (@('Up', 'Paused') -contains $state) { Write-Output "CLUSSVC_RESTARTED: node $node rejoined the cluster as $state" }
    else { Write-Output "CLUSSVC_NOT_REJOINED: node $node is $state" }
}
```

| The block prints | What it means | What to do |
| --- | --- | --- |
| `CLUSSVC_RESTARTED` | A new Cluster service process started, and the node rejoined the cluster. | Go to [Resume the node](#resume-the-node). |
| `CLUSSVC_NODE_NOT_DRAINED` | The node isn't Paused, so it wasn't drained. Nothing was restarted. | Go back to the operator action in [Restart one node](#restart-one-node). |
| `CLUSSVC_RESTART_FAILED` | The Cluster service couldn't be restarted, or no new process started. | Don't restart another node. Go to [Resume the node](#resume-the-node), and open a support request. |
| `CLUSSVC_NOT_REJOINED` | The Cluster service restarted, but the node didn't rejoin within 4 minutes. | Don't restart another node. Wait 5 minutes, then run the readiness check in [Resume the node](#resume-the-node) and follow its table. It prints `STORAGE_NODE_PAUSED` once the node is back. |

### Resume the node

**Operator action.** Sign in to the drained node at its console or with Remote Desktop, and resume it with `Resume-ClusterNode -Name <node name>`. If you removed it from the Azure Local VM configuration, sign in to another node that is Up, add it back there with `New-MocPhysicalNode -NodeName <node name>` (the command doesn't work on the node it adds, or while that node is Paused), and confirm that `(Get-MocNode -Location (Get-MocConfig -ErrorAction Stop).cloudLocation -ErrorAction Stop).Name -contains '<node name>'` returns `True` with no error. Done when the readiness check below prints `STORAGE_SETTLED` and the placement check after it prints `VM_PLACEMENT_OK` or `VM_PLACEMENT_NOT_USED`.

This read-only readiness check returns at once. It confirms that the cluster has another node to drain to, that its witness (if it has one) is Online, that every node is Up, that every virtual disk and storage pool is Healthy, and that no storage job is running. It also lists how many roles each node owns.

```powershell
& {
    try {
        $nodes = @(Get-ClusterNode -ErrorAction Stop)
        $witness = (Get-ClusterQuorum -ErrorAction Stop).QuorumResource
        $disks = @(Get-VirtualDisk -ErrorAction Stop)
        $notHealthy = @($disks | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' })
        $poolsNotHealthy = @(Get-StoragePool -IsPrimordial $false -ErrorAction Stop | Where-Object { "$($_.HealthStatus)" -ne 'Healthy' })
        $running = @(Get-StorageJob -ErrorAction Stop | Where-Object { "$($_.JobState)" -ne 'Completed' })
        $groups = @(Get-ClusterGroup -ErrorAction Stop)
    }
    catch {
        Write-Output "STORAGE_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if ($disks.Count -eq 0) {
        Write-Output 'STORAGE_CHECK_FAILED: no virtual disk is visible from this node'
        return
    }
    if ($nodes.Count -lt 2) {
        Write-Output 'CLUSTER_SINGLE_NODE'
        return
    }
    if ($witness -and "$($witness.State)" -ne 'Online') {
        Write-Output "CLUSTER_WITNESS_NOT_ONLINE: $($witness.Name) is $($witness.State)"
        return
    }
    if (-not $witness -and $nodes.Count -eq 2) {
        Write-Output 'CLUSTER_WITNESS_MISSING'
        return
    }
    $notUp = @($nodes | Where-Object { "$($_.State)" -ne 'Up' })
    $settling = $notUp.Count + $notHealthy.Count + $poolsNotHealthy.Count + $running.Count
    if ($settling -eq 0) { Write-Output 'STORAGE_SETTLED' }
    elseif (@($notUp | Where-Object { "$($_.State)" -eq 'Paused' }).Count -gt 0) { Write-Output 'STORAGE_NODE_PAUSED' }
    else { Write-Output 'STORAGE_STILL_SETTLING' }
    $notUp | ForEach-Object { Write-Output "Node not Up: $($_.Name) ($($_.State))" }
    $notHealthy | ForEach-Object { Write-Output "Virtual disk not Healthy: $($_.FriendlyName) ($($_.HealthStatus), $($_.OperationalStatus))" }
    $poolsNotHealthy | ForEach-Object { Write-Output "Storage pool not Healthy: $($_.FriendlyName) ($($_.HealthStatus), $($_.OperationalStatus))" }
    $running | ForEach-Object { Write-Output "Storage job running: $($_.Name) ($($_.JobState), $($_.PercentComplete)%)" }
    # The node that owns the fewest roles is the next one to restart.
    foreach ($n in $nodes) { Write-Output ('Roles owned by {0}: {1}' -f $n.Name, @($groups | Where-Object { "$($_.OwnerNode)" -eq "$($n.Name)" }).Count) }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `STORAGE_SETTLED` | Every node is Up, every virtual disk and storage pool is Healthy, and no storage job is running. | Run the placement check below. |
| `STORAGE_NODE_PAUSED` | A node is still Paused. The lines after the marker name it. | Go to the operator action in [Resume the node](#resume-the-node) for the node that you drained in this procedure, then run the check again. Leave a node that you didn't drain paused, and don't restart another node until whoever paused it resumes it. |
| `STORAGE_STILL_SETTLING` | A node isn't Up yet, a virtual disk or storage pool isn't Healthy, or a storage job is running. The lines after the marker say which. | Wait one minute and run the check again. Don't restart another node until it prints `STORAGE_SETTLED`. On a large or busy cluster, a storage job can take longer than 10 minutes: keep waiting while its percentage rises. If the lines after the marker don't change for 10 runs in a row, open a support request. |
| `CLUSTER_SINGLE_NODE` | The cluster has only one node, so there is no other node to drain to. | Don't use this rolling restart. Open a support request. |
| `CLUSTER_WITNESS_NOT_ONLINE` | The cluster witness isn't Online, so a node that goes down can cost the cluster its quorum. | Don't restart a node. Bring the witness back Online, then run the check again. If you can't, open a support request. |
| `CLUSTER_WITNESS_MISSING` | The cluster has two nodes and no witness, so one node going down can cost the cluster its quorum. | Don't restart a node. Open a support request. |
| `STORAGE_CHECK_FAILED` | The check could not read the cluster or the storage, or it found no virtual disk, so it can't confirm that it is safe to continue. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `STORAGE_CHECK_FAILED` again, open a support request. |

This read-only placement check confirms that, on a cluster that runs Azure Local VMs, every node is in the Azure Local VM configuration, so new VMs can be placed on it.

```powershell
& {
    # On a cluster that runs Azure Local VMs, every node must be in the Azure Local VM configuration.
    try {
        $nodes = @(Get-ClusterNode -ErrorAction Stop)
        # Positive evidence: the Azure Local VM cloud agent is a Generic Service cluster resource for the wssdcloudagent service,
        # and every node that hosts Azure Local VMs runs the wssdagent service.
        $cloudAgent = @(Get-ClusterResource -ErrorAction Stop | Where-Object { "$($_.ResourceType)" -eq 'Generic Service' } |
            Where-Object { "$(($_ | Get-ClusterParameter -Name ServiceName -ErrorAction Stop).Value)" -eq 'wssdcloudagent' })
        $agent = @(Get-Service -ErrorAction Stop | Where-Object { "$($_.Name)" -eq 'wssdagent' })
    }
    catch {
        Write-Output "VM_PLACEMENT_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    $command = Get-Command -Name Get-MocNode -ErrorAction SilentlyContinue
    if ($cloudAgent.Count -eq 0 -and $agent.Count -eq 0 -and -not $command) {
        Write-Output 'VM_PLACEMENT_NOT_USED: the cluster has no Azure Local VM cloud agent, and this node has no Azure Local VM agent service or commands'
        return
    }
    if (-not $command) {
        Write-Output 'VM_PLACEMENT_CHECK_FAILED: the cluster uses Azure Local VMs, but this node has no Azure Local VM configuration commands'
        return
    }
    try {
        $location = (Get-MocConfig -ErrorAction Stop).cloudLocation
        # Get-MocNode can return all nodes as one array object, so read the Name property of the whole result.
        $mocNodes = @((Get-MocNode -Location $location -ErrorAction Stop).Name | ForEach-Object { "$_" })
    }
    catch {
        Write-Output "VM_PLACEMENT_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    $missing = @($nodes | Where-Object { $mocNodes -notcontains "$($_.Name)" })
    if ($missing.Count -eq 0) { Write-Output 'VM_PLACEMENT_OK' }
    else { Write-Output 'VM_PLACEMENT_MISSING' }
    $missing | ForEach-Object { Write-Output "Node not in the Azure Local VM configuration: $($_.Name)" }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `VM_PLACEMENT_OK` | Every node is in the Azure Local VM configuration. | Go to the operator action in [Restart one node](#restart-one-node) for the next node that still needs a restart: a node that hasn't had one yet, or a node that [Verify the fix](#verify-the-fix) sent back for one more. When no node needs a restart, go to [Verify the fix](#verify-the-fix). After an undo, go to [Finish the undo](#finish-the-undo) instead. |
| `VM_PLACEMENT_NOT_USED` | The cluster has no Azure Local VM cloud agent resource, and this node has neither the Azure Local VM agent service nor the Azure Local VM configuration commands, so the cluster doesn't run Azure Local VMs. | The same as for `VM_PLACEMENT_OK`. |
| `VM_PLACEMENT_MISSING` | A node isn't in the Azure Local VM configuration. The lines after the marker name it. | Go to the operator action in [Resume the node](#resume-the-node) and add the named node back, then run this check again. If it names the node again, open a support request. |
| `VM_PLACEMENT_CHECK_FAILED` | The check couldn't read the cluster resources, the services or the Azure Local VM configuration, or the cluster uses Azure Local VMs but this node has no commands to read the configuration. | Run the check once more. If it prints `VM_PLACEMENT_CHECK_FAILED` again, open a support request. |

### Verify the fix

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
    $bmcNetworks = @($bmcInterfaces | ForEach-Object { "$($_.Network)" } | Select-Object -Unique)
    $partitionedBmc = @($bmcInterfaces | Where-Object { $networkState["$($_.Network)"] -eq 'Partitioned' -or "$($_.State)" -eq 'Unreachable' })
    # A Partitioned network with no BMC or IMDS interface is a separate issue that this article doesn't fix.
    $otherPartitioned = @($networks | Where-Object { "$($_.State)" -eq 'Partitioned' -and $bmcNetworks -notcontains "$($_.Name)" })
    if ($partitionedBmc.Count -gt 0 -and $otherPartitioned.Count -gt 0) { Write-Output 'PARTITIONED_BMC_AND_OTHER_NETWORK_FOUND' }
    elseif ($partitionedBmc.Count -gt 0) { Write-Output 'PARTITIONED_BMC_NETWORK_FOUND' }
    elseif ($otherPartitioned.Count -gt 0) { Write-Output 'PARTITIONED_OTHER_NETWORK_FOUND' }
    elseif ($bmcInterfaces.Count -gt 0) { Write-Output 'PARTITIONED_BMC_INTERFACE_REMAINS' }
    else { Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR' }
    foreach ($n in $otherPartitioned) { Write-Output "Partitioned network without a BMC or IMDS interface: $($n.Name)" }
    foreach ($i in $bmcInterfaces) {
        Write-Output ('Interface on a BMC or IMDS adapter: node {0}, network {1} ({2}), adapter {3}, interface {4}' -f $i.Node, $i.Network, $networkState["$($i.Network)"], $i.Adapter, $i.State)
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_CLEAR` | No cluster network interface uses a BMC or IMDS adapter, and no network is Partitioned. The fix worked. | No further action is needed. Roles and CSVs stay where the drains moved them. To return them to their earlier owners, move VM roles with `Move-ClusterVirtualMachineRole` (it uses live migration, so the VMs keep running), other roles with `Move-ClusterGroup`, and CSVs with `Move-ClusterSharedVolume`. |
| `PARTITIONED_BMC_INTERFACE_REMAINS` | A node still uses its BMC or IMDS adapter as a cluster network interface, but no network is Partitioned (for example, its network is Down while the restarts are partway done). The lines after the marker name each such node. | Go back to [Restart one node](#restart-one-node) for each named node that you haven't restarted yet. A named node that you already restarted needs the block in [Mitigation Details](#mitigation-details) on it again (it prints `EXCLUSION_ADDED` when its value was missing), and then one more restart. Open a support request for a node that the check still names after that. |
| `PARTITIONED_BMC_NETWORK_FOUND` | A cluster network that uses a BMC or IMDS adapter is still Partitioned, or one of its interfaces is Unreachable. The lines after the marker name each node. | The same as for `PARTITIONED_BMC_INTERFACE_REMAINS`. |
| `PARTITIONED_BMC_AND_OTHER_NETWORK_FOUND` | A BMC or IMDS network is still Partitioned or one of its interfaces is Unreachable, and a network without a BMC or IMDS interface is Partitioned. The lines after the marker name it. | Don't restart another node. Open a support request, and include the output of the check. |
| `PARTITIONED_OTHER_NETWORK_FOUND` | No BMC or IMDS network is Partitioned, but a network without a BMC or IMDS interface is. That network is a different issue. The lines after the marker name it. | Don't restart another node. Open a support request for that network. |
| `PARTITIONED_CHECK_FAILED` | The check could not read the cluster networks. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `PARTITIONED_CHECK_FAILED` again, open a support request. |

## Undo the change

Use this only to take the fix back out, for example when support asks you to.

**Changes:** On this node only, sets `ExcludeAdaptersByDescription` back to the value saved in `HKLM:\SOFTWARE\AzureLocalSupportability\ClusSvcExclusionBaseline` before the fix: the same type and the exact unexpanded text, or no value if it didn't exist. The cluster uses the restored value only after the Cluster service restarts on the node.

**Plan for:** The same rolling restart as for the fix. After it, the original issue is expected to return.

```powershell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters'
    $name = 'ExcludeAdaptersByDescription'
    $baselineKey = 'HKLM:\SOFTWARE\AzureLocalSupportability\ClusSvcExclusionBaseline'
    try {
        if (-not (Test-Path -LiteralPath $baselineKey)) {
            Write-Output "EXCLUSION_UNDO_NO_BASELINE: $baselineKey doesn't exist. Nothing was changed."
            return
        }
        $saved = Get-Item -LiteralPath $baselineKey -ErrorAction Stop
        $entries = @()
        if (@($saved.GetValueNames()) -contains 'Saved' -and $saved.GetValueKind('Saved') -eq [Microsoft.Win32.RegistryValueKind]::MultiString) { $entries = @($saved.GetValue('Saved')) }
        if ($entries.Count -ne 3 -or $entries[0] -notmatch '^Exists=[01]$' -or $entries[1] -notmatch '^Kind=(String|ExpandString)$' -or -not $entries[2].StartsWith('Value=')) {
            Write-Output 'EXCLUSION_UNDO_FAILED: the saved value is incomplete or has an unexpected type. Nothing was changed.'
            return
        }
        $before = [pscustomobject]@{
            Exists = ($entries[0] -eq 'Exists=1')
            Kind   = $entries[1].Substring(5)
            Value  = $entries[2].Substring(6)
        }
        $existsNow = @((Get-Item -LiteralPath $key -ErrorAction Stop).GetValueNames()) -icontains $name
        if ($before.Exists) {
            Set-ItemProperty -LiteralPath $key -Name $name -Value ([string]$before.Value) -Type ([Microsoft.Win32.RegistryValueKind]$before.Kind) -ErrorAction Stop
        }
        elseif ($existsNow) {
            Remove-ItemProperty -LiteralPath $key -Name $name -ErrorAction Stop
        }
        # Read the value back and compare it with the saved one: whether it exists, its type, and its exact text.
        $item = Get-Item -LiteralPath $key -ErrorAction Stop
        $existsAfter = @($item.GetValueNames()) -icontains $name
        if ($before.Exists) {
            $restored = $existsAfter -and ("$($item.GetValueKind($name))" -eq $before.Kind) -and ([string]$item.GetValue($name, $null, [Microsoft.Win32.RegistryValueOptions]::DoNotExpandEnvironmentNames) -ceq [string]$before.Value)
        }
        else {
            $restored = -not $existsAfter
        }
        if ($restored) { Write-Output "EXCLUSION_UNDO_RESTORED: $name is back to its value before the fix (exists: $($before.Exists))" }
        else { Write-Output "EXCLUSION_UNDO_FAILED: the value read back doesn't match the saved one" }
    }
    catch {
        Write-Output "EXCLUSION_UNDO_FAILED: $($_.Exception.Message)"
    }
}
```

| The block prints | What it means | What to do |
| --- | --- | --- |
| `EXCLUSION_UNDO_RESTORED` | The value read back matches the saved one. | Run the block on the next node. When every node prints this, go to [Restart one node](#restart-one-node) and restart each node the same way as for the fix. |
| `EXCLUSION_UNDO_NO_BASELINE` | This node has no saved value, so the block changed nothing. | Don't change the value by hand. Open a support request. |
| `EXCLUSION_UNDO_FAILED` | The saved value is incomplete or has an unexpected type, the block couldn't restore the value, or the value read back doesn't match the saved one. | Don't restart this node. Run the block once more. If it prints `EXCLUSION_UNDO_FAILED` again, open a support request. |

### Finish the undo

The undo is done when every node has had its restart, the readiness check prints `STORAGE_SETTLED`, and the placement check prints `VM_PLACEMENT_OK` or `VM_PLACEMENT_NOT_USED`. Don't run [Verify the fix](#verify-the-fix) after an undo: the Partitioned network is expected to come back, and that check would send you back to the fix. Open a support request for the original issue, and include the output of [Check for this scenario](#check-for-this-scenario).
