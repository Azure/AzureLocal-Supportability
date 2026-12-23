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

This read-only check lists the Partitioned cluster networks and tells you whether one of them comes from a BMC (Remote NDIS) adapter or the legacy IMDS adapter. Run it in an elevated PowerShell session on any cluster node.

```powershell
& {
    try {
        $partitioned = @(Get-ClusterNetwork -ErrorAction Stop | Where-Object { "$($_.State)" -eq 'Partitioned' })
        $bmcNetworks = @($partitioned | Where-Object {
            @($_ | Get-ClusterNetworkInterface -ErrorAction Stop | Where-Object { "$($_.Adapter)" -imatch 'NDIS|AZSHCI_HOST-IMDS' }).Count -gt 0
        })
    }
    catch {
        Write-Output "PARTITIONED_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if ($bmcNetworks.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_NETWORK_FOUND'
        $bmcNetworks | ForEach-Object { Write-Output "Partitioned network with a BMC or IMDS adapter: $($_.Name)" }
    }
    elseif ($partitioned.Count -gt 0) {
        Write-Output 'PARTITIONED_OTHER_NETWORK_ONLY'
        $partitioned | ForEach-Object { Write-Output "Partitioned network: $($_.Name)" }
    }
    else {
        Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR'
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_FOUND` | A Partitioned network includes a BMC (Remote NDIS) or legacy IMDS adapter. This article applies. | Go to [Mitigation Details](#mitigation-details). |
| `PARTITIONED_OTHER_NETWORK_ONLY` | A network is Partitioned, but none of its adapters is a BMC or IMDS adapter. This article does not apply. | Don't use these steps. Open a support request. |
| `PARTITIONED_BMC_NETWORK_CLEAR` | No cluster network is Partitioned. | No action is needed. |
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
To resolve this issue, update the `ExcludeAdaptersByDescription` registry value to match the `InterfaceDescription` string in the output of `Get-NetAdapter`.  You can use the PowerShell block below to add the adapter's description to the list. It adds a description only when the list doesn't already contain it (an exact match that ignores case), so running it again changes nothing.  Note that this block needs to be run on each cluster node, and a reboot of the node is required for the new value to take effect.

**Changes:** On this node only, adds each matching adapter description to the end of the `ExcludeAdaptersByDescription` value under `HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters`, keeping the value's registry type (if the value is missing, it is created as REG_SZ). Descriptions already in the list, the other entries, and their order stay the same. If no description is missing, nothing is written. The cluster uses the new value only after the node restarts.

```PowerShell
& {
    $key = 'HKLM:\SYSTEM\CurrentControlSet\Services\ClusSvc\Parameters'
    $name = 'ExcludeAdaptersByDescription'
    $adapterMatch = 'NDIS'
    try {
        $descriptions = @(Get-NetAdapter -ErrorAction Stop |
            Where-Object { $_.InterfaceDescription -imatch $adapterMatch } |
            ForEach-Object { ([string]$_.InterfaceDescription).Trim() } |
            Where-Object { $_ } | Select-Object -Unique)
        if ($descriptions.Count -eq 0) {
            Write-Output "EXCLUSION_NO_MATCHING_ADAPTER: no adapter description matches '$adapterMatch'. Nothing was changed."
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
| `EXCLUSION_NO_MATCHING_ADAPTER` | No adapter on this node has a matching description. | Run `Get-NetAdapter` and check the `InterfaceDescription` column. If the BMC adapter is listed under another description, open a support request. |
| `EXCLUSION_UNEXPECTED_VALUE_TYPE` | The value exists but isn't a string value, so the block didn't change it. | Open a support request. |
| `EXCLUSION_UPDATE_FAILED` | The block couldn't read the adapters or write the value. | Make sure the session is elevated, then run the block once more. If it prints `EXCLUSION_UPDATE_FAILED` again, open a support request. |

> :ledger: **NOTE**
>
> There is a second scenario where the legacy IMDS adapter "AZSHCI_HOST-IMDS_DO_NOT_MODIFY" may also cause a partitioned network to appear.  If this occurs, you can use the same block above to also add this adapter to the excluded list by changing `$adapterMatch` from `'NDIS'` to `'AZSHCI_HOST-IMDS'` and running it again.  The block adds each description only once, so if you are seeing both issues, run it once with each value.  You can run both before performing the reboot to minimize downtime.

```
#Example output when the description was missing:

EXCLUSION_ADDED: Remote NDIS Compatible Device #2
ExcludeAdaptersByDescription: Remote NDIS based Device,Remote NDIS Compatible Device,Remote NDIS Compatible Device #2

#Example output when the block runs again:

EXCLUSION_ALREADY_PRESENT: Remote NDIS Compatible Device #2
ExcludeAdaptersByDescription: Remote NDIS based Device,Remote NDIS Compatible Device,Remote NDIS Compatible Device #2
```

## Restart each node to apply the fix

**Changes:** Each node restarts once. The cluster moves the node's workloads to the other nodes while it restarts, and storage resyncs after it comes back. The registry value does not change in this step.

**Plan for:** A maintenance window. Workloads move between nodes, and the cluster has less capacity while one node is down.

> [!WARNING]
> A second node that goes down before the first one is back and its storage has finished resyncing can make the cluster lose quorum or take volumes offline.

**Operator action.** Update the registry value above on every node first. Then sign in to each node at its console or with Remote Desktop and restart the nodes one at a time. For each node, suspend it with `Suspend-ClusterNode -Name <node name> -Drain`, restart it with `Restart-Computer`, and when it is back, resume it with `Resume-ClusterNode -Name <node name> -Failback Immediate`. Before you restart the next node, wait until `Get-StorageJob` shows no running jobs and `Get-VirtualDisk` shows every virtual disk as Healthy. For more information, see [Suspend and resume Azure Local machines for planned maintenance operations](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance). Done when every node has restarted and the check below prints `PARTITIONED_BMC_NETWORK_CLEAR`.

This is the same read-only check as in [Check for this scenario](#check-for-this-scenario). To verify the fix, run it on any cluster node after the last node is back.

```powershell
& {
    try {
        $partitioned = @(Get-ClusterNetwork -ErrorAction Stop | Where-Object { "$($_.State)" -eq 'Partitioned' })
        $bmcNetworks = @($partitioned | Where-Object {
            @($_ | Get-ClusterNetworkInterface -ErrorAction Stop | Where-Object { "$($_.Adapter)" -imatch 'NDIS|AZSHCI_HOST-IMDS' }).Count -gt 0
        })
    }
    catch {
        Write-Output "PARTITIONED_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if ($bmcNetworks.Count -gt 0) {
        Write-Output 'PARTITIONED_BMC_NETWORK_FOUND'
        $bmcNetworks | ForEach-Object { Write-Output "Partitioned network with a BMC or IMDS adapter: $($_.Name)" }
    }
    elseif ($partitioned.Count -gt 0) {
        Write-Output 'PARTITIONED_OTHER_NETWORK_ONLY'
        $partitioned | ForEach-Object { Write-Output "Partitioned network: $($_.Name)" }
    }
    else {
        Write-Output 'PARTITIONED_BMC_NETWORK_CLEAR'
    }
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `PARTITIONED_BMC_NETWORK_CLEAR` | No cluster network is Partitioned. The fix worked. | No further action is needed. |
| `PARTITIONED_BMC_NETWORK_FOUND` | A BMC or IMDS adapter network is still Partitioned. A node may be missing the new registry value, or may not have restarted. | On each node, run `Get-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\Clussvc\Parameters -Name ExcludeAdaptersByDescription` and confirm the value includes the adapter's `InterfaceDescription` from `Get-NetAdapter`. Fix the value and restart any node that needs it, as above. Then run the check once more. If it still prints `PARTITIONED_BMC_NETWORK_FOUND`, open a support request. |
| `PARTITIONED_OTHER_NETWORK_ONLY` | The BMC or IMDS network is no longer Partitioned, but another network is. That network is a different issue. | Open a support request for the remaining network. |
| `PARTITIONED_CHECK_FAILED` | The check could not read the cluster networks. | Make sure the session is elevated and the Cluster service runs on this node, then run the check once more. If it prints `PARTITIONED_CHECK_FAILED` again, open a support request. |
