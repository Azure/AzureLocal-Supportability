# AzStackHci_Network_Test_StorageAdapterIpConfiguration

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_StorageAdapterIpConfiguration</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>
      <ul style="margin:0; padding-left:1.2em;">
        <li><strong>Update</strong> with storage intent configured in the cluster</li>
      </ul>
    </td>
  </tr>
</table>

## Overview

This environment validator checks before Update that the Storage Adapters are properly configured with valid IP after Azure Local Deployment. For this requirement, **Storage Adapter** refers to the network adapters for the Storage Network Intent.

_This validator only applies to Azure Local update with a Storage Network Intent configured._

### Requirements

After the Storage Network Intent configured in the cluster, each Storage Adapter on every node in the cluster must:

- Have only 1 valid IPv4 address configured on the adapter, or
- If multiple IP addresses are configured on the adapter, they must be in the same subnet

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. It might be shown as a failure on the cloud health check result. Here is an example:

```json
{
  "Name": "AzStackHci_Network_Test_StorageAdapterIpConfiguration",
  "DisplayName": "Test storage adapter IP configuration on node",
  "Tags": {},
  "Title": "Test storage adapter IP configuration on node",
  "Status": "FAILURE",
  "Severity": "CRITICAL",
  "Description": "Test storage adapter IP configuration on node: should have only 1 IPv4 address configured or all IPs should be in the same subnet.",
  "Remediation": "Storage intent adapter(s) should have only 1 IPv4 address configured on each or all IPs on the same adapter should be in the same subnet.
                     You have Storage intent adapter(s) in the system: [ storage1,storage2 ]:
                     Please run below PowerShell cmdlet to check the IP configuration on all the adapter(s):
                         Get-NetIPaddress -InterfaceAlias <INTERFACE_ALIAS> -AddressFamily IPv4 -PrefixOrigin Manual
                     If you find multiple IPs on the storage adapter(s), please remove the extra IPs that you do not need.
                         Remove-NetIPAddress -InterfaceAlias <INTERFACE_ALIAS> -IPAddress <IPADDRESS> -Confirm:False",
  "TargetResourceID": "StorageAdapterIpConfiguration",
  "TargetResourceName": "StorageAdapterIpConfiguration",
  "TargetResourceType": "StorageAdapterIpConfiguration",
  "Timestamp": "/Date(1747080202442)/",
  "AdditionalData": {
    "Detail": "Storage adapter IP configuration check on AZLOC-NODE1
            Passed: Storage adapter [ storage1 ] have one and only one valid IPv4 defined on it.
            !! Expect one valid IPv4 address configured on storage adapter [ storage2 ].
            !! Please run below command to confirm:
            !!     Get-NetIPaddress -InterfaceAlias storage2 -AddressFamily IPv4 -PrefixOrigin Manual",
    "Status": "FAILURE",
    "TimeStamp": "05/12/2025 20:03:22",
    "Resource": "storage1,storage2",
    "Source": "*.*.*.*"
  },
  "HealthCheckSource": "PreUpdate\\Standard\\Medium\\Network\\7720abf7"
}
```

Check the `AdditionalData` field for summary of which Storage Adapters are not configured properly. Then refer to the remediation steps below. You can identify the resource by checking the `Detail` field in `AdditionalData` section.

In this example, the node name is `AZLOC-NODE1` and the problematic adapter name is `storage2`.
Adapter `storage2` on node `AZLOC-NODE1` has 1 issue: It does not have a valid IPv4 address defined on it.

---

### Failure: Expect one valid IPv4 address configured on storage adapter

The Storage Adapter does not have a valid IP address configured on it.

If the user chooses to use AutoIP for storage adapters, there is an issue in Windows that might cause the storage adapter ends up using an APIPA address (from 169.254.0.0/16 subnet). This APIPA address is not a valid configuration for the storage adapters.

If the user chooses to not use AutoIP for storage adapters (but using a customized IP provided during Azure Local deployment time), then it is possible that the IP configured on the adapter is not in Preferred state.

#### Verification and Remediation Steps

##### If you are using AutoIP for your storage adapters

Steps 1 and 2 only read the configuration. Run them before you change anything.

1. Check if each storage adapter on this machine has a valid IP. The script finds the storage adapters from the storage intent, so you do not need to type their names. On a converged intent the IP is on the `vSMB(<intent name>#<adapter name>)` adapter; on a storage-only intent it is on the physical adapter.
   ```powershell
   & {
       $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet })
       if ($intents.Count -eq 0) {
           Write-Output "NO_STORAGE_INTENT: no network intent on this machine carries storage"
       }
       foreach ($intent in $intents) {
           # NetAdapterNamesAsList can be a list or one comma-separated string.
           foreach ($nic in @(@($intent.NetAdapterNamesAsList) | ForEach-Object { "$_" -split ',' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })) {
               $alias = if ($intent.IsOnlyStorage) { $nic } else { "vSMB($($intent.IntentName)#$nic)" }
               $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue)
               $valid = @($ips | Where-Object { $_.IPAddress -notlike '169.254.*' -and $_.AddressState -eq 'Preferred' })
               if ($valid.Count -eq 0) {
                   Write-Output "NO_VALID_IP: $alias has no valid IPv4 address: $(@($ips.IPAddress) -join ', ')"
               } else {
                   Write-Output "VALID_IP: $alias has $(@($valid.IPAddress) -join ', ')"
               }
           }
       }
   }
   ```
   An adapter with only a `169.254.x.x` (APIPA) address, or no address, prints `NO_VALID_IP`. `NO_STORAGE_INTENT` means the script found no storage intent; check the intents with `Get-NetIntent`. You can also verify this by running `ipconfig /all` to check the result. Like below:
   ```
   Ethernet adapter storage1:

        Connection-specific DNS Suffix  . :
        Description . . . . . . . . . . . : Intel(R) Ethernet 25G 2P E810-XXV Adapter
        Physical Address. . . . . . . . . : 00-AB-01-CD-02-EE
        DHCP Enabled. . . . . . . . . . . : No
        Autoconfiguration Enabled . . . . : Yes
        Link-local IPv6 Address . . . . . : fe80::14f1:76bb:7de:a3%11(Preferred)
        Autoconfiguration IPv4 Address. . : 10.71.1.20(Preferred)
        Subnet Mask . . . . . . . . . . . : 255.255.0.0
        Default Gateway . . . . . . . . . :
        NetBIOS over Tcpip. . . . . . . . : Enabled

    Ethernet adapter storage2:

        Connection-specific DNS Suffix  . :
        Description . . . . . . . . . . . : Intel(R) Ethernet 25G 2P E810-XXV Adapter #2
        Physical Address. . . . . . . . . : 00-AB-01-CD-02-EF
        DHCP Enabled. . . . . . . . . . . : No
        Autoconfiguration Enabled . . . . : Yes
        Link-local IPv6 Address . . . . . : fe80::c57d:73ab:7807:c842%5(Preferred)
        Autoconfiguration IPv4 Address. . : 169.254.247.194(Preferred)
        Subnet Mask . . . . . . . . . . . : 255.255.0.0
        Default Gateway . . . . . . . . . :
        NetBIOS over Tcpip. . . . . . . . : Enabled
   ```

2. Check Windows event log from provider `Microsoft-Windows-Networking-NetworkAtc` to see if there is any event that contains message saying IP address ".255" is used, like "IPAddress 10.71.2.255 is assigned to network adapter storage2"
   ```powershell
   Get-WinEvent -ProviderName "Microsoft-Windows-Networking-NetworkAtc" | Where-Object { $_.Message -like "*.255*"} | Format-List Id, Message
   ```
   You might find event(s) like the one below in the output:
   ```
   Id             : 52
   Message        : Network ATC made the following configuration changes when provisioning intent (INTENTNAME)
                    IPAddress 10.71.2.255 assigned to network adapter storage2
   ```

   This indicates that NetworkATC is trying to allocate IP `.255` (which is not a valid IP in subnet `10.71.2.0/24`) to storage adapter `storage2`.

3. If you found the above event 52, you could run below to mitigate:

   ```powershell
   Remove-Netintent -Name <StorageIntentName>
   Add-NetIntent -Wait -Name <StorageIntentName> <Other parameters...>
   ```

    NOTE: Please make sure you are using right parameters while trying to run `Add-NetIntent`, like `-StorageVlan`, `-AdapterName`, `-AdapterRssPropertyOverrides`, etc. Check [Add-NetIntent](https://learn.microsoft.com/en-us/powershell/module/networkatc/add-netintent) for detailed information on how to run this command.

4. After `Add-NetIntent` finished, run `ipconfig /all` and make sure that the storage adapter is getting valid IP address configured on it.

   If the storage adapter still has APIPA IP configured on it, you might want to try step 3 above again.

### Failure: Expect all IP address on storage adapter [ ADAPTER NAME ] to be in same subnet.

The Storage Adapter has multiple IP addresses configured on the adapter, but those IP addresses are not in the same subnet. This is not supported.


#### Remediation Steps

1. Please check what storage adapter the system is using:
    ```powershell
    Get-NetAdapter | ft InterfaceAlias, Status, LinkSpeed
    ```
    * For separate storage configuration, it should be physical adapter(s);
    * For converged storage configuration, it should be adapter(s) with name "vSMB(CONVERGED_INTENTNAME#pNICNAME)" (like "vSMB(mgmtcomputestorage#storage1)", "vSMB(mgmtcomputestorage#storage2)", etc.).

    Will use `<STORAGE Adapter Name>` in below to refer the storage adapters.
2. Check the current IPs of the storage adapters. Run this check on __each node__. It finds the storage adapters of this node from the storage intent, so you do not need to type their names, and it changes nothing:
   ```powershell
   & {
       $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet })
       if ($intents.Count -eq 0) {
           Write-Output 'NO_STORAGE_INTENT'
           return
       }
       $lines = @()
       $failed = $false
       $noIp = $false
       $mismatch = $false
       foreach ($intent in $intents) {
           # NetAdapterNamesAsList can be a list or one comma-separated string.
           $nics = @(@($intent.NetAdapterNamesAsList) | ForEach-Object { "$_" -split ',' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
           if ($nics.Count -eq 0) {
               $failed = $true
               $lines += "  intent $($intent.IntentName): lists no adapters"
               continue
           }
           foreach ($nic in $nics) {
               # A converged intent (storage with management or compute) carries the storage IP on vSMB(<intent>#<adapter>);
               # a storage-only intent carries it on the adapter itself. The required adapter must exist.
               if ($intent.IsManagementIntentSet -or $intent.IsComputeIntentSet) {
                   $alias = "vSMB($($intent.IntentName)#$nic)"
               } else {
                   $alias = $nic
               }
               try {
                   $null = Get-NetAdapter -Name $alias -ErrorAction Stop
                   # Count only static (Manual) addresses, as the validator does.
                   $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction Stop |
                       Where-Object { "$($_.PrefixOrigin)" -eq 'Manual' })
               } catch {
                   if ("$($_.CategoryInfo.Category)" -eq 'ObjectNotFound' -and $_.Exception.Message -like '*MSFT_NetIPAddress*') {
                       $ips = @()
                   } else {
                       $failed = $true
                       $lines += "  ${alias}: couldn't be read: $($_.Exception.Message)"
                       continue
                   }
               }
               # At least one address must be usable (Preferred); all of them count for the subnet check.
               if (@($ips | Where-Object { "$($_.AddressState)" -eq 'Preferred' }).Count -eq 0) { $noIp = $true }
               $subnets = @($ips | ForEach-Object {
                   $bits = -join (([Net.IPAddress]::Parse($_.IPAddress)).GetAddressBytes() | ForEach-Object { [Convert]::ToString($_, 2).PadLeft(8, '0') })
                   "$($bits.Substring(0, $_.PrefixLength))/$($_.PrefixLength)"
               } | Sort-Object -Unique)
               if ($subnets.Count -gt 1) { $mismatch = $true }
               $lines += "  ${alias}: $(@($ips | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength) ($($_.AddressState))" }) -join ', ')"
           }
       }
       if ($failed) { Write-Output 'STORAGE_ADAPTER_CHECK_FAILED' }
       elseif ($mismatch) { Write-Output 'STORAGE_SUBNET_MISMATCH_REMAINS' }
       elseif ($noIp) { Write-Output 'STORAGE_ADAPTER_NO_VALID_IP' }
       else { Write-Output 'STORAGE_ADAPTER_SUBNET_OK' }
       $lines | ForEach-Object { Write-Output $_ }
   }
   ```
   It prints one result, then one line for each storage adapter with its addresses:

   | Result | What it means |
   |---|---|
   | `STORAGE_ADAPTER_SUBNET_OK` | Every storage adapter of the storage intent exists, has at least one `Preferred` static IPv4 address, and has all its static addresses in one subnet. |
   | `STORAGE_SUBNET_MISMATCH_REMAINS` | At least one storage adapter has addresses in more than one subnet. |
   | `STORAGE_ADAPTER_NO_VALID_IP` | At least one storage adapter has no `Preferred` static IPv4 address; the lines show each static address and its state. `Duplicate` means another device on the network uses the address, so change one of them. `Tentative` means Windows is still checking the address; run the check again in a minute. With no static address (for example only a `169.254.x.x` or a DHCP address), see [If you are using AutoIP for your storage adapters](#if-you-are-using-autoip-for-your-storage-adapters). |
   | `STORAGE_ADAPTER_CHECK_FAILED` | A required storage adapter is missing or couldn't be read (on a converged intent, the `vSMB(<intent name>#<adapter name>)` adapter), or the intent lists no adapters, so nothing is proven. The lines after it say which. |
   | `NO_STORAGE_INTENT` | No network intent on this node carries storage. Check the intents with `Get-NetIntent`. |

3. **Stop here and confirm.** Before you remove any address, the administrator who manages the deployment finds, for each storage adapter on each node, the storage IP address and prefix length that the deployment configured. Look in the storage network settings used to deploy the instance (for example the storage adapter IP entries of the deployment template). If storage IPs were assigned automatically, the intended address is the one in the storage subnet of that adapter's storage VLAN. Do not choose an address only because step 2 lists it. Done when the intended address of every storage adapter is written down. If you can't confirm it, stop: don't remove any address and don't retry the intent. Contact Microsoft Support with the step 2 output.

   Fill in `$Confirmed` with every storage adapter of this node and its confirmed address and prefix length, then run this read-only check on the node. It finds the node's storage adapters from the storage intent, as step 2 does, so an adapter left out of `$Confirmed` is reported. It prints `STORAGE_ADAPTER_CONFIRMED_OK` only when every storage adapter is listed and has its confirmed address, with the confirmed prefix length, in the `Preferred` state, and no other static address that is outside the confirmed subnet or has a different prefix length. Otherwise it prints `STORAGE_ADAPTER_NOT_CONFIRMED` and a line that says why. When the confirmed address is in place, it lists each other static address that is outside the confirmed subnet, or inside it with a different prefix length, as one to remove; it never lists the confirmed address:

   ```powershell
   $Confirmed = @{
       '<storage adapter name>' = '<IP address>/<prefix length>'
   }
   & {
       $lines = @()
       $ok = $true
       function Get-Bits([string]$Address) {
           -join (([Net.IPAddress]::Parse($Address)).GetAddressBytes() | ForEach-Object { [Convert]::ToString($_, 2).PadLeft(8, '0') })
       }
       # Find this node's storage adapters from the storage intent, as step 2 does, so none can be left out.
       try {
           $intents = @(Get-NetIntent -ErrorAction Stop | Where-Object { $_.IsStorageIntentSet })
       } catch {
           Write-Output 'STORAGE_ADAPTER_NOT_CONFIRMED'
           Write-Output "  the storage intent couldn't be read: $($_.Exception.Message)"
           return
       }
       $aliases = @()
       foreach ($intent in $intents) {
           $nics = @(@($intent.NetAdapterNamesAsList) | ForEach-Object { "$_" -split ',' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
           foreach ($nic in $nics) {
               if ($intent.IsManagementIntentSet -or $intent.IsComputeIntentSet) { $aliases += "vSMB($($intent.IntentName)#$nic)" } else { $aliases += $nic }
           }
       }
       if ($aliases.Count -eq 0) {
           Write-Output 'STORAGE_ADAPTER_NOT_CONFIRMED'
           Write-Output '  no storage adapter was found in the storage intent'
           return
       }
       foreach ($key in @($Confirmed.Keys)) {
           if (@($aliases | Where-Object { $_ -eq "$key" }).Count -eq 0) {
               $ok = $false
               $lines += "  ${key}: not a storage adapter of the storage intent on this node"
           }
       }
       foreach ($alias in $aliases) {
           if (-not $Confirmed.ContainsKey($alias)) {
               $ok = $false
               $lines += "  ${alias}: no confirmed address was entered for this storage adapter"
               continue
           }
           $want = "$($Confirmed[$alias])"
           $parts = @($want -split '/')
           $wantIp = $null
           if ($parts.Count -ne 2 -or -not [Net.IPAddress]::TryParse($parts[0], [ref]$wantIp) -or $parts[1] -notmatch '^\d{1,2}$' -or [int]$parts[1] -gt 32) {
               $ok = $false
               $lines += "  ${alias}: '$want' is not an address and prefix length"
               continue
           }
           $prefix = [int]$parts[1]
           try {
               $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction Stop |
                   Where-Object { "$($_.PrefixOrigin)" -eq 'Manual' })
           } catch {
               if ("$($_.CategoryInfo.Category)" -eq 'ObjectNotFound' -and $_.Exception.Message -like '*MSFT_NetIPAddress*') {
                   $ips = @()
               } else {
                   $ok = $false
                   $lines += "  ${alias}: couldn't be read: $($_.Exception.Message)"
                   continue
               }
           }
           $wantBits = (Get-Bits $parts[0]).Substring(0, $prefix)
           $lines += "  ${alias}: confirmed $want; static: $(@($ips | ForEach-Object { "$($_.IPAddress)/$($_.PrefixLength) ($($_.AddressState))" }) -join ', ')"
           $self = @($ips | Where-Object { "$($_.IPAddress)" -eq $parts[0] })
           if ($self.Count -eq 0) {
               $ok = $false
               $lines += "    the confirmed address is not on this adapter"
           } elseif ([int]$self[0].PrefixLength -ne $prefix) {
               $ok = $false
               $lines += "    the confirmed address has prefix length $($self[0].PrefixLength), not $prefix"
           } elseif ("$($self[0].AddressState)" -ne 'Preferred') {
               $ok = $false
               $lines += "    the confirmed address is $($self[0].AddressState), not Preferred"
           }
           # List removals only when the confirmed address is in place, and never the confirmed address itself.
           if ($self.Count -eq 0 -or [int]$self[0].PrefixLength -ne $prefix) { continue }
           $ips | Where-Object { "$($_.IPAddress)" -ne $parts[0] } | ForEach-Object {
               if ((Get-Bits $_.IPAddress).Substring(0, $prefix) -ne $wantBits) {
                   $ok = $false
                   $lines += "    outside the confirmed subnet, remove: $($_.IPAddress)"
               } elseif ([int]$_.PrefixLength -ne $prefix) {
                   $ok = $false
                   $lines += "    prefix length $($_.PrefixLength), not $prefix, remove: $($_.IPAddress)"
               }
           }
       }
       if ($ok) { Write-Output 'STORAGE_ADAPTER_CONFIRMED_OK' } else { Write-Output 'STORAGE_ADAPTER_NOT_CONFIRMED' }
       $lines | ForEach-Object { Write-Output $_ }
   }
   ```

   | Result | What to do |
   |---|---|
   | `STORAGE_ADAPTER_CONFIRMED_OK` on every node | Go to step 4. |
   | `STORAGE_ADAPTER_NOT_CONFIRMED`, and every line under the adapter summaries is a `remove:` line | Remove each listed address with the command below, then run this check once more. |
   | `STORAGE_ADAPTER_NOT_CONFIRMED` with any other line under the adapter summaries | An adapter is missing from `$Confirmed` or isn't a storage adapter, or the confirmed address is missing, has a different prefix length, or isn't `Preferred`. If an adapter was left out or mistyped, add or correct it in `$Confirmed` and run the check again, once. Otherwise, or if it still prints this line, don't remove anything and don't run step 4; contact Microsoft Support with the output. |
   | `STORAGE_ADAPTER_NOT_CONFIRMED` again after you removed the listed addresses | Don't remove anything else and don't run step 4; contact Microsoft Support with the output. |

   Remove only an address the check lists. Never remove the confirmed address.

   > [!WARNING]
   > Storage traffic (SMB to the other nodes) that uses the address you remove stops. The confirmed address stays in place, so storage traffic normally continues over it, but a connection that used only the removed address can drop.

   **Plan for:** a time of low storage load, and one removal at a time, on one node at a time.

   Before you remove anything, record the static IPv4 settings of every adapter on this node, so you can restore them the same way. This read-only check lists each static address with its prefix length, its state, the store that keeps it (`ActiveAndPersistent` survives a restart, `ActiveOnly` doesn't), and its `SkipAsSource` setting. For an address in both stores, it compares the two stores' settings and stops if they differ. It also lists the cluster's own static addresses (the internal `169.254.x.x` address and, on one node, the cluster IP address); only the storage adapter lines matter for the rollback. Keep its output:

   ```powershell
   & {
       # Records every static IPv4 address on this node and the store that keeps it, so a removal can be undone the same way.
       try {
           $active = @(Get-NetIPAddress -AddressFamily IPv4 -PolicyStore ActiveStore -ErrorAction Stop | Where-Object { "$($_.PrefixOrigin)" -eq 'Manual' })
           try {
               $persistent = @(Get-NetIPAddress -AddressFamily IPv4 -PolicyStore PersistentStore -ErrorAction Stop)
           } catch {
               if ("$($_.CategoryInfo.Category)" -eq 'ObjectNotFound' -and $_.Exception.Message -like '*MSFT_NetIPAddress*') { $persistent = @() } else { throw }
           }
       } catch {
           Write-Output "IP_RECORD_FAILED: $($_.Exception.Message)"
           return
       }
       if ($active.Count -eq 0) {
           Write-Output 'IP_RECORD_FAILED: no static IPv4 address was found on this node'
           return
       }
       $lines = @()
       $differ = @()
       foreach ($a in $active) {
           $p = @($persistent | Where-Object { "$($_.InterfaceAlias)" -eq "$($a.InterfaceAlias)" -and "$($_.IPAddress)" -eq "$($a.IPAddress)" })
           $store = 'ActiveOnly'
           if ($p.Count -gt 0) {
               $store = 'ActiveAndPersistent'
               # A rollback restores one prefix length and one SkipAsSource value in both stores, so they must match.
               if ([int]$p[0].PrefixLength -ne [int]$a.PrefixLength -or [bool]$p[0].SkipAsSource -ne [bool]$a.SkipAsSource) {
                   $differ += ('{0}: {1} is /{2} SkipAsSource {3} in the active store, /{4} SkipAsSource {5} in the persistent store' -f $a.InterfaceAlias, $a.IPAddress, $a.PrefixLength, $a.SkipAsSource, $p[0].PrefixLength, $p[0].SkipAsSource)
               }
           }
           $lines += ('{0}: {1}/{2} ({3}), store {4}, SkipAsSource {5}' -f $a.InterfaceAlias, $a.IPAddress, $a.PrefixLength, $a.AddressState, $store, $a.SkipAsSource)
       }
       if ($differ.Count -gt 0) {
           Write-Output 'IP_RECORD_STORES_DIFFER'
           $differ | ForEach-Object { Write-Output $_ }
           return
       }
       Write-Output 'IP_RECORD_OK'
       $lines | ForEach-Object { Write-Output $_ }
   }
   ```

   | Result | What to do |
   |---|---|
   | `IP_RECORD_OK` | Keep the output, then remove the first listed address as below. |
   | `IP_RECORD_STORES_DIFFER` | An address has a different prefix length or `SkipAsSource` setting in its active and persistent stores, so a rollback couldn't restore both exactly. Don't remove any address and don't run step 4. Contact Microsoft Support with the output. |
   | `IP_RECORD_FAILED` | Don't remove any address and don't run step 4. Run the check once more; if it prints `IP_RECORD_FAILED` again, contact Microsoft Support with the output. |

   **Changes:** Removes the one IPv4 address you name from the one storage adapter you name, on this node only.

   ```powershell
   Remove-NetIPAddress -InterfaceAlias "<storage adapter name>" -AddressFamily IPv4 -IPAddress "<IP address to remove>" -Confirm:$false
   ```

   After each removal, run this read-only check on the node. It prints `STORAGE_CONNECTIVITY_OK` only when every cluster node is `Up`, every Cluster Shared Volume is `Online`, no volume is in block redirected mode or unavailable on any node (block redirection means a node lost its direct path to the disks), and no physical disk has lost communication. If a query fails or returns nothing, it prints `STORAGE_CONNECTIVITY_UNKNOWN`, because nothing is proven:

   ```powershell
   & {
       try {
           $nodes = @(Get-ClusterNode -ErrorAction Stop)
           $volumes = @(Get-ClusterSharedVolume -ErrorAction Stop)
           $states = @(Get-ClusterSharedVolumeState -ErrorAction Stop)
           $disks = @(Get-PhysicalDisk -ErrorAction Stop)
       } catch {
           Write-Output "STORAGE_CONNECTIVITY_UNKNOWN: $($_.Exception.Message)"
           return
       }
       if ($nodes.Count -eq 0 -or $volumes.Count -eq 0 -or $states.Count -eq 0 -or $disks.Count -eq 0) {
           Write-Output 'STORAGE_CONNECTIVITY_UNKNOWN: a query returned nothing, so storage connectivity is not proven'
           return
       }
       $lost = @($disks | Where-Object { @($_.OperationalStatus) -contains 'Lost Communication' })
       $notUp = @($nodes | Where-Object { "$($_.State)" -ne 'Up' })
       $notOnline = @($volumes | Where-Object { "$($_.State)" -ne 'Online' })
       # A volume in block redirected mode, or unavailable, on a node has lost that node's direct path to its disks.
       $redirected = @($states | Where-Object { @('BlockRedirected', 'Unavailable') -contains "$($_.StateInfo)" -or "$($_.BlockRedirectedIOReason)" -ne 'NotBlockRedirected' })
       if ($notUp.Count + $notOnline.Count + $redirected.Count + $lost.Count -eq 0) {
           Write-Output 'STORAGE_CONNECTIVITY_OK'
           return
       }
       Write-Output 'STORAGE_CONNECTIVITY_DEGRADED'
       foreach ($n in $notUp) { Write-Output ("node: {0} is {1}" -f $n.Name, $n.State) }
       foreach ($v in $notOnline) { Write-Output ("volume: {0} is {1}" -f $v.Name, $v.State) }
       foreach ($r in $redirected) { Write-Output ("volume: {0} on node {1} is {2} ({3})" -f $r.Name, $r.Node, $r.StateInfo, $r.BlockRedirectedIOReason) }
       foreach ($d in $lost) { Write-Output ("disk: {0} has lost communication" -f $d.FriendlyName) }
   }
   ```

   | Result | What to do |
   |---|---|
   | `STORAGE_CONNECTIVITY_OK` | Remove the next listed address, if any, then run the step 3 check once more. |
   | `STORAGE_CONNECTIVITY_DEGRADED` | Stop: don't remove any other address and don't run step 4. Restore the address you removed as below, then run this check again. If it doesn't print `STORAGE_CONNECTIVITY_OK`, contact Microsoft Support with both outputs and the settings you recorded. |
   | `STORAGE_CONNECTIVITY_UNKNOWN` | Stop: don't remove any other address and don't run step 4. Run the check once more. If it prints `STORAGE_CONNECTIVITY_UNKNOWN` again, restore the address you removed as below and contact Microsoft Support with the output. |

   To restore a removed address (rollback):

   **Changes:** Adds back the one IPv4 address you removed, with its recorded prefix length, store and `SkipAsSource` setting, to the one storage adapter you name, on this node only.

   Fill in the values from the line that the record printed for the address, then run the block. An `ActiveOnly` address is restored in the active store only, so it doesn't become persistent; an `ActiveAndPersistent` address is restored in both stores.

   ```powershell
   $Alias = "<storage adapter name>"
   $Address = "<IP address you removed>"
   $PrefixLength = "<recorded prefix length>"
   $Store = "<recorded store: ActiveAndPersistent or ActiveOnly>"
   $SkipAsSource = "<recorded SkipAsSource: True or False>"
   $restore = @{ InterfaceAlias = $Alias; IPAddress = $Address; PrefixLength = [int]$PrefixLength; SkipAsSource = ($SkipAsSource -eq 'True') }
   if ($Store -eq 'ActiveOnly') { $restore.PolicyStore = 'ActiveStore' }
   New-NetIPAddress @restore
   ```

4. Run below script to make sure the storage intent is back to healthy state. This needs to be run only once on __one node of the cluster__:
    ```powershell
    [System.String] $currentCluster = (Get-Cluster).Name
    [System.String[]] $allNodes = (Get-ClusterNode).Name
    $storageIntent = Get-NetIntent | Where-Object {$_.IsStorageIntentSet -eq $true}

    foreach ($nodeToCheck in $allNodes) {
        Set-NetIntentRetryState -ClusterName $currentCluster -Name $storageIntent.IntentName -NodeName $nodeToCheck -Wait
    }
    ```

5. Now run the step 3 check again on each node, with the same `$Confirmed` values. Step 2 alone isn't enough here: it accepts any `Preferred` address, while the step 3 check proves the confirmed address and prefix length.

   | Result | What to do |
   |---|---|
   | `STORAGE_ADAPTER_CONFIRMED_OK` on every node | The storage adapters are fixed. |
   | `STORAGE_ADAPTER_NOT_CONFIRMED` with a `remove:` line on any node | After the intent retry, a storage adapter has a static address that is outside the confirmed subnet, or inside it with a different prefix length. The `remove:` line says which. The check can't tell when or why it appeared. Don't remove any address again and don't retry the intent again. Run the AutoIP check below, then contact Microsoft Support with the step 2 output, the step 3 output and the AutoIP line. |
   | `STORAGE_ADAPTER_NOT_CONFIRMED` with any other line on any node | After the retry, a confirmed address is missing, has a different prefix length, or isn't `Preferred`. Don't remove any address and don't retry the intent again. Contact Microsoft Support with the step 2 output and the step 3 output. |

   This read-only check shows whether the storage intent generates storage IP addresses automatically (AutoIP). Run it on __one node of the cluster__:

   ```powershell
   $storageIntent = Get-NetIntent | Where-Object {$_.IsStorageIntentSet -eq $true}
   Write-Host "### AutoIP? [ $($storageIntent.IPOverride.EnableAutomaticIPGeneration) ] ###"
   ```

   With AutoIP on, it prints `### AutoIP? [  ] ###` (the setting is empty, which means the default, on) or `### AutoIP? [ true ] ###`. With AutoIP on, Network ATC assigns the storage addresses itself, so support needs this line to find where an address outside the confirmed subnet, or with a different prefix length, comes from.
