<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local", "Storage Spaces Direct"],
  "detector": {
    "type": "command",
    "signal": "Get-CimInstance -Namespace root/microsoft/windows/storage -ClassName MSFT_StoragePool returns no non-primordial pool, or times out, while the clustered Storage Pool resource is Online"
  }
}
-->

# Troubleshoot: storage management commands return no storage objects while the cluster pool is Online (smphost stall)

## Table of contents

- [Article metadata](#article-metadata)
- [Executive triage summary](#executive-triage-summary)
- [Symptoms and scope](#symptoms-and-scope)
- [Terms used on this page](#terms-used-on-this-page)
- [Preconditions and stop gates](#preconditions-and-stop-gates)
- [Diagnosis](#diagnosis)
- [Contributing factors and evidence](#contributing-factors-and-evidence)
- [Mitigation](#mitigation)
- [Rollback](#rollback)
- [Verification](#verification)
- [Escalation and evidence package](#escalation-and-evidence-package)
- [Prevention and monitoring](#prevention-and-monitoring)
- [Detector metadata](#detector-metadata)
- [Related documentation](#related-documentation)

## Article metadata

| Field | Value |
| --- | --- |
| Component | Storage (Storage Spaces Direct management) |
| Applicable products | Azure Local with Storage Spaces Direct |
| Supported versions | Affected releases are not characterized. The steps use inbox Windows Server storage and failover clustering commands. |
| Audience | Customer IT administrator, Microsoft Customer Support Services (CSS) engineer |
| Applicable scenarios | Steady state, update readiness, monitoring and health collection |
| Severity | Medium. Storage management on the affected machine stops working. The pool, the volumes, and VM storage stay online. |
| Customer impact | Tools that query storage (health collection, monitoring agents, update readiness checks, `Get-StoragePool`) fail or hang on the affected machine. |
| Primary owner | Customer IT; Microsoft CSS when the condition comes back or the data-path check finds stalls |
| Execution surface | on-device |
| Impact summary | The fix restarts one management service on one machine. No maintenance window is needed. |

## Executive triage summary

| Question | Answer |
| --- | --- |
| What is broken? | On one machine, the storage management API returns no pools, virtual disks, or storage subsystems, or its queries time out. The cluster still shows the pool and every Cluster Shared Volume (CSV) Online. |
| Who should act? | The cluster administrator, from an elevated PowerShell session on the affected machine. This is a storage management issue, not a network issue. |
| Fastest safe next action | [Step 1](#step-1-compare-the-cluster-pool-with-the-storage-management-view): run the read-only comparison check on every machine. |
| Estimated duration | 10 minutes to diagnose, 5 minutes to mitigate |
| Effect on workloads | None expected. The fix restarts a management service; it does not take the pool, volumes, or VMs offline. |
| Escalate immediately if | [Step 2](#step-2-check-for-storage-data-path-stalls) prints `DATAPATH_STALLS_RECENT` (don't restart smphost), the clustered pool is not Online, or the condition returns after the fix. Also escalate `DATAPATH_STALLS_PAST`, after the fix. Also escalate if the machine left active cluster membership (Failover Clustering Event ID 1135). |

## Symptoms and scope

| Prompt | Details |
| --- | --- |
| Exact error text | `No MSFT_StoragePool objects found with property 'IsPrimordial' equal to 'False'.` from `Get-StoragePool -IsPrimordial $false`, or a CIM query that ends with `Timed out` |
| Affected resources | One machine at a time. Other machines in the same cluster can return the pool normally. |
| Customer or workload impact | Health collection and monitoring agents that query storage fail or hang on the affected machine. |
| Explicitly not affected | The clustered Storage Pool resource, the CSVs, the cluster nodes, and VM storage I/O stayed Online while the condition was present. |

**Common error messages:**

```text
Get-StoragePool : No MSFT_StoragePool objects found with property 'IsPrimordial' equal to 'False'.  Verify the value of the property and retry.
```

```text
A timeout (30000 milliseconds) was reached while waiting for a transaction response from the smphost service.
The following service has repeatedly stopped responding to service control requests: Microsoft Storage Spaces SMP
Service 'Microsoft Storage Spaces SMP (smphost)' cannot be stopped due to the following error: Cannot stop smphost service on computer '.'.
```

**Observable behaviors:**

- `Get-StoragePool -IsPrimordial $false`, `Get-VirtualDisk`, and `Get-StorageSubSystem` return nothing on the affected machine, or they hang.
- A CIM query of the class `MSFT_StoragePool` in `root/microsoft/windows/storage` returns 0 objects, or times out.
- At the same time, `Get-ClusterNode` shows every machine `Up`, the clustered pool resource (for example `Cluster Pool 1`) is `Online`, and every CSV is `Online`.
- The `smphost` service shows `Running`.
- `Update-StorageProviderCache -DiscoveryLevel Full` on its own doesn't bring the objects back.

## Terms used on this page

| Term | Plain-language definition | Why the reader needs it |
| --- | --- | --- |
| Primordial pool | The built-in pool Windows creates for every disk that isn't in a pool yet. It always exists, so the check counts only pools that are not primordial. | A machine that returns only the primordial pool is affected. |
| CIM | The interface PowerShell uses to read Windows management classes such as `MSFT_StoragePool` (`Get-CimInstance`) | Step 1 reads the storage pool through CIM with a 60-second limit. |
| Storage management API (SM-API) | The Windows storage management layer behind `Get-StoragePool`, `Get-VirtualDisk`, and the `MSFT_*` CIM classes in `root/microsoft/windows/storage` | This is the view that goes empty or hangs. |
| smphost | The **Microsoft Storage Spaces SMP** service (`svchost.exe -k smphost`). It hosts the Storage Spaces management provider that answers SM-API queries for pools and virtual disks. It is a management service; it does not carry storage I/O. | The fix restarts it. |
| Clustered Storage Pool resource | The failover cluster resource (type `Storage Pool`, usually named `Cluster Pool 1`) that keeps the Storage Spaces Direct pool online | If it is not Online, the problem is different and this guide does not apply. |
| CSV | Cluster Shared Volume, the volumes VMs run from | Confirms that storage itself is online. |
| Storage data-path stall | Storage I/O that takes longer than 30 seconds to complete, logged by Hyper-V as Event ID 9 or 302 | A stall is a separate, more serious problem. Restarting smphost doesn't fix it. |

## Preconditions and stop gates

| Gate | Pre-check | Expected result or output | Stop condition | Owner |
| --- | --- | --- | --- | --- |
| Permissions | Open PowerShell with **Run as administrator** on the affected machine. | The session is elevated. | You can't open an elevated session on the machine. | Customer IT |
| Cluster health | [Step 1](#step-1-compare-the-cluster-pool-with-the-storage-management-view), and the gate at the start of [Step 3](#step-3-restart-the-smphost-service-on-the-affected-machine) | `SMAPI_VIEW_EMPTY` or `SMAPI_QUERY_FAILED` on the affected machine; every node `Up`, every clustered pool resource and every CSV `Online` | `CLUSTER_POOL_NOT_ONLINE`, `CLUSTER_NOT_READY` or `CLUSTER_STATE_UNKNOWN`: the cluster or pool itself has a problem. Don't restart smphost. | Cluster admin |
| Storage data path | [Step 2](#step-2-check-for-storage-data-path-stalls) on every machine | `DATAPATH_STALLS_NONE`, or `DATAPATH_STALLS_PAST` (stalls only more than 30 minutes ago) | `DATAPATH_STALLS_RECENT` or `DATAPATH_CHECK_INCOMPLETE`: don't run Step 3; escalate. After `DATAPATH_STALLS_PAST`, Step 3 may run, and you also escalate the past stalls. | Cluster admin, Microsoft CSS |
| Other operations | Confirm that no solution update, add-node, or repair operation is running on the cluster. | Nothing is running. | An operation is running: wait until it ends. | Cluster admin |

## Diagnosis

Run every check from an elevated PowerShell session. Run Step 1 on each machine of the cluster, in a session on that machine (for example Remote Desktop or a remote PowerShell session to it); each machine checks only itself.

### Step 1: Compare the cluster pool with the storage management view

This check changes nothing. It reads the clustered pool resource state from the Cluster service, then asks the storage management API on this machine for the pool. The storage query stops after 60 seconds.

```powershell
& {
    $ns = 'root/microsoft/windows/storage'
    try {
        $poolResources = @(Get-ClusterResource -ErrorAction Stop | Where-Object { [string]$_.ResourceType -eq 'Storage Pool' })
    } catch {
        'CLUSTER_STATE_UNKNOWN'
        'Could not read the cluster resources: ' + $_.Exception.Message
        return
    }
    $online = @($poolResources | Where-Object { [string]$_.State -eq 'Online' })
    if ($online.Count -eq 0) {
        'CLUSTER_POOL_NOT_ONLINE'
        'No clustered storage pool resource is Online, so this guide does not apply.'
        return
    }
    $started = Get-Date
    try {
        $pools = @(Get-CimInstance -Namespace $ns -ClassName MSFT_StoragePool -OperationTimeoutSec 60 -ErrorAction Stop | Where-Object { -not $_.IsPrimordial })
    } catch {
        'SMAPI_QUERY_FAILED'
        'The storage pool query failed after ' + [int]((Get-Date) - $started).TotalSeconds + ' seconds: ' + $_.Exception.Message
        $pools = $null
    }
    if ($null -ne $pools) {
        if ($pools.Count -eq 0) { 'SMAPI_VIEW_EMPTY' } else { 'SMAPI_VIEW_OK' }
        'Storage pools (not primordial) returned on this machine: ' + $pools.Count
    }
    'Clustered storage pool resources Online: ' + (($online | ForEach-Object { [string]$_.Name }) -join ', ')
    $svc = Get-CimInstance -ClassName Win32_Service -Filter 'Name=''smphost'''
    'smphost service: ' + $svc.State + ', process ID ' + $svc.ProcessId
}
```

The first line is the result:

| Result | What it means | What to do |
| --- | --- | --- |
| `SMAPI_VIEW_OK` | This machine's storage management view matches the cluster. | This machine is not affected. Run the check on the other machines. |
| `SMAPI_VIEW_EMPTY` | The pool is Online in the cluster, but this machine's storage management API returns no pool. | Go to [Step 2](#step-2-check-for-storage-data-path-stalls). |
| `SMAPI_QUERY_FAILED` | The storage management query on this machine failed or timed out. | Go to [Step 2](#step-2-check-for-storage-data-path-stalls). |
| `CLUSTER_POOL_NOT_ONLINE` | No clustered pool resource is Online. | This guide doesn't apply. Go to [Escalation](#escalation-and-evidence-package). |
| `CLUSTER_STATE_UNKNOWN` | The check couldn't read the cluster. | This is not evidence that the cluster is healthy. Go to [Escalation](#escalation-and-evidence-package). |

Example output on an affected machine:

```text
SMAPI_VIEW_EMPTY
Storage pools (not primordial) returned on this machine: 0
Clustered storage pool resources Online: Cluster Pool 1
smphost service: Running, process ID <process ID>
```

The same machine, checked with the individual commands. The cluster shows the pool and the CSVs Online, the storage management API returns nothing, and smphost is Running:

```text
PS> Get-StoragePool -IsPrimordial $false
Get-StoragePool : No MSFT_StoragePool objects found with property 'IsPrimordial' equal to 'False'.  Verify the value of the property and retry.

PS> Get-VirtualDisk
PS> @(Get-CimInstance -Namespace root/microsoft/windows/storage -ClassName MSFT_StoragePool).Count
0
PS> Get-CimInstance -Namespace root/microsoft/windows/storage -ClassName MSFT_StorageSubSystem
PS> Get-ClusterResource | Where-Object ResourceType -eq 'Storage Pool'

Name           State  OwnerGroup     ResourceType
----           -----  ----------     ------------
Cluster Pool 1 Online <machine-name> Storage Pool

PS> (Get-ClusterSharedVolume | Where-Object State -eq 'Online').Count
3
PS> Get-Service smphost, vds, spaceport | Select-Object Name, Status, StartType

Name      Status  StartType
----      ------  ---------
smphost   Running    Manual
vds       Stopped    Manual
spaceport Running      Boot
```

`vds` (Virtual Disk) is a manual-start service that is normally stopped. It is not part of this condition.

### Step 2: Check for storage data-path stalls

An empty or hung storage management view has been seen at the same time as storage I/O stalls on a CSV. The smphost condition can last after the stalls end. This check looks for those stalls on this machine over the last 24 hours, and separately over the last 30 minutes. It also pairs each VM critical-error pause (Event ID 18524) with the resume event (Event ID 18526) for the same VM ID, at any age: a VM whose newest event is a pause is still paused, so the stall is ongoing however old the pause is. When `Get-VM` on this machine shows that VM in a state other than Paused (for example, it was turned off), the pause counts as ended. It reads each log only if the log is enabled, and it changes nothing. Run it on every machine of the cluster.

```powershell
& {
    $windowMs = 86400000
    $recentSince = (Get-Date).ToUniversalTime().AddMinutes(-30)
    $checks = @(
        @{ Log = 'Microsoft-Windows-Hyper-V-StorageVSP-Admin'; Ids = @(9, 302); StallIds = @(9, 302); Pair = $false },
        @{ Log = 'Microsoft-Windows-Hyper-V-Worker-Admin'; Ids = @(18524, 18526); StallIds = @(18524); Pair = $true }
    )
    $getPaused = {
        param($pauseEvents)
        $inv = [Globalization.CultureInfo]::InvariantCulture
        foreach ($g in ($pauseEvents | Group-Object { [string]$_.Properties[1].Value })) {
            $last = @($g.Group | Sort-Object TimeCreated, RecordId -Descending)[0]
            if ($last.Id -ne 18524) { continue }
            $state = $null
            try { $state = [string](Get-VM -Id $g.Name -ErrorAction Stop).State } catch { $state = $null }
            if ($state -and $state -ne 'Paused') { continue }
            'VM ' + [string]$last.Properties[0].Value + ' (ID ' + $g.Name + ') was paused for a critical error at ' +
                $last.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $inv) +
                ' UTC and has no later resume event (Event ID 18526); ' +
                $(if ($state) { 'its state is Paused.' } else { 'its state could not be read on this machine.' })
        }
    }
    $found = 0
    $recent = 0
    $paused = @()
    $incomplete = @()
    $lines = @()
    foreach ($c in $checks) {
        try {
            $logInfo = Get-WinEvent -ListLog $c.Log -ErrorAction Stop
        } catch {
            $incomplete += $c.Log + ': ' + $_.Exception.Message
            continue
        }
        if (-not $logInfo.IsEnabled) {
            $incomplete += $c.Log + ': the log is disabled, so it records no events. This check does not enable it.'
            continue
        }
        $idFilter = ($c.Ids | ForEach-Object { 'EventID=' + $_ }) -join ' or '
        $xpath = '*[System[(' + $idFilter + ') and TimeCreated[timediff(@SystemTime) <= ' + $windowMs + ']]]'
        try {
            $events = @(Get-WinEvent -LogName $c.Log -FilterXPath $xpath -ErrorAction Stop)
        } catch {
            if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') {
                $events = @()
            } else {
                $incomplete += $c.Log + ': ' + $_.Exception.Message
                continue
            }
        }
        if ($c.Pair) {
            try {
                $pauseEvents = @(Get-WinEvent -LogName $c.Log -FilterXPath '*[System[(EventID=18524 or EventID=18526)]]' -ErrorAction Stop)
            } catch {
                if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') {
                    $pauseEvents = @()
                } else {
                    $incomplete += $c.Log + ': ' + $_.Exception.Message
                    continue
                }
            }
            $paused += @(& $getPaused $pauseEvents)
        }
        $stalls = @($events | Where-Object { $c.StallIds -contains $_.Id })
        $found += $stalls.Count
        $recent += @($stalls | Where-Object { $_.TimeCreated.ToUniversalTime() -ge $recentSince }).Count
        foreach ($g in ($events | Group-Object Id)) {
            $newest = $g.Group | Sort-Object TimeCreated -Descending | Select-Object -First 1
            $oldest = $g.Group | Sort-Object TimeCreated | Select-Object -First 1
            $fmt = 'yyyy-MM-dd HH:mm:ss'
            $inv = [Globalization.CultureInfo]::InvariantCulture
            $text = ([string]$newest.Message) -replace '\s+', ' '
            $lines += $c.Log + ' Event ID ' + $g.Name + ': ' + $g.Count + ' events, first ' +
                $oldest.TimeCreated.ToUniversalTime().ToString($fmt, $inv) + ' UTC, last ' +
                $newest.TimeCreated.ToUniversalTime().ToString($fmt, $inv) + ' UTC. Newest: ' +
                $text.Substring(0, [Math]::Min(200, $text.Length))
        }
    }
    if ($recent -gt 0 -or $paused.Count -gt 0) { 'DATAPATH_STALLS_RECENT' }
    elseif ($incomplete.Count -gt 0) { 'DATAPATH_CHECK_INCOMPLETE' }
    elseif ($found -gt 0) { 'DATAPATH_STALLS_PAST' }
    else { 'DATAPATH_STALLS_NONE' }
    'Stall events in the last 30 minutes: ' + $recent + '; in the last 24 hours: ' + $found + '; VMs still paused: ' + $paused.Count
    $paused
    $lines
    $incomplete
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `DATAPATH_STALLS_RECENT` | Hyper-V logged I/O that took more than 30 seconds (Event ID 9 or 302) or paused a VM for a critical error (Event ID 18524) in the last 30 minutes, or a VM paused for a critical error at any time has no later resume event (Event ID 18526) and is not shown in another state on this machine. The output names each such VM. The I/O events name the virtual disk file, not a physical drive. | Storage I/O is stalling now or recently. Don't run Step 3. Go to [Escalation](#escalation-and-evidence-package) with this output. |
| `DATAPATH_CHECK_INCOMPLETE` | A log is disabled or couldn't be read, so stalls can't be ruled out. The output names the log. This check doesn't enable a log. | Don't run Step 3. Go to [Escalation](#escalation-and-evidence-package). |
| `DATAPATH_STALLS_PAST` | Stall events exist in the last 24 hours, but none in the last 30 minutes, and every VM paused for a critical error was resumed. | Go to [Mitigation](#mitigation). The smphost condition can outlast the stalls, and the restart can still clear it. Also go to [Escalation](#escalation-and-evidence-package) for the past stalls: the restart doesn't fix them. |
| `DATAPATH_STALLS_NONE` | No storage I/O stall or VM critical-error pause was logged on this machine in the last 24 hours. Event ID 18526 (VM resumed) alone doesn't count. | Go to [Mitigation](#mitigation). |

#### If Step 2 found stalls: check whether Arc Resource Bridge is offline

When Step 2 printed `DATAPATH_STALLS_RECENT` or `DATAPATH_STALLS_PAST`, also check whether Arc Resource Bridge reports offline. Storage stalls on the infrastructure volume can take the resource bridge offline. This block changes nothing; run it on one machine of the cluster.

```powershell
& {
    try {
        $faults = @(Get-HealthFault -ErrorAction Stop | Where-Object { [string]$_.FaultType -like '*ARBStatusUnhealthy*' })
    } catch {
        'ARB_HEALTH_UNKNOWN'
        'Could not read the health faults: ' + $_.Exception.Message
        return
    }
    if ($faults.Count -gt 0) {
        'ARB_OFFLINE_FAULT_PRESENT'
        $faults | ForEach-Object { [string]$_.FaultType + ': ' + [string]$_.Reason }
    } else {
        'ARB_OFFLINE_FAULT_NONE'
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `ARB_OFFLINE_FAULT_PRESENT` | A health fault whose type contains `ARBStatusUnhealthy` is active: Arc Resource Bridge reports offline. | Don't recreate or redeploy the resource bridge yourself. Fix the storage stalls first, and contact Microsoft Support: on Azure Local, recovering Arc Resource Bridge with Arc VM workloads is a support-guided procedure (see [Arc resource bridge recovery procedure](https://learn.microsoft.com/azure/azure-arc/resource-bridge/maintenance#recovery-procedure)). Include this output in the case. |
| `ARB_OFFLINE_FAULT_NONE` | No resource bridge offline fault is active. | Continue with the result of Step 2. |
| `ARB_HEALTH_UNKNOWN` | The health faults couldn't be read. | Include this output when you go to [Escalation](#escalation-and-evidence-package). |

### Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the affected machine, Step 1 prints `SMAPI_VIEW_EMPTY` or `SMAPI_QUERY_FAILED`. `Get-StoragePool -IsPrimordial $false` returns `No MSFT_StoragePool objects found with property 'IsPrimordial' equal to 'False'.` or hangs, while `Get-ClusterResource` shows the `Storage Pool` resource Online. Other machines of the cluster can return the pool normally. |
| Azure portal | not-evident | No signal: the portal shows no alert, health change or failed operation for this condition, because the cluster resources stay Online and no Azure operation fails. Scope checked: the Azure Local instance as a whole (all machines, while one machine had the condition): its **Overview** (Alerts 0 at every level, **Health status** `---`, no storage banner, **Azure connection** Connected) and **Activity log** (routine entries only), during a stall that had been active for 14 minutes and over the 6 hours before. The instance syncs with Azure about once an hour, so a stall that lasts past a sync was not checked. |
| Windows event logs | shown | When smphost stops responding, the **System** log on the affected machine has **Service Control Manager** Event ID **7011** ("A timeout (30000 milliseconds) was reached while waiting for a transaction response from the smphost service.") every 30 seconds, then Event ID **7046** ("The following service has repeatedly stopped responding to service control requests: Microsoft Storage Spaces SMP"). When the provider starts again, **Microsoft-Windows-StorageManagement/Operational** has Event ID **2023** ("Successfully initialized the Storage Management Provider."). A related storage data-path stall shows in **Microsoft-Windows-Hyper-V-StorageVSP-Admin** Event ID **9** or **302** ("An IO took more than 30000 ms to complete") and **Microsoft-Windows-Hyper-V-Worker-Admin** Event ID **18524** / **18526**. When the stall lasts more than 10 minutes, **Microsoft-Windows-FailoverClustering/Operational** on the affected machine also has Event ID **5268** ("Too many ClusterMrr API requests are outstanding on this node.") and **5269** ("ClusterMrr API request handler timed out on this node." with `Component: CLUSTER_MRR_COMPONENT_SPACES`). If the stall lasts more than about 20 minutes, the **System** log can also have **Microsoft-Windows-FailoverClustering** Event ID **1135** (a node removed from active cluster membership). |
| Cluster logs using Get-ClusterLog | shown | When the stall lasts more than 10 minutes, the cluster log of the affected machine (run `Get-ClusterLog -Node $env:COMPUTERNAME` on it; it writes a new `Cluster.log` under `C:\Windows\Cluster\Reports`) has `[STM] ProcessMessageWorker: message stm/ClusterMrr for CLUSTER_MRR_COMPONENT_SPACES timed out after 600 seconds, sending empty reply` and `[UserModeMonitor-Timeout] Health Monitoring Failure: The component stm/ClusterMrr has not reported progress in the last 600000 milliseconds.` Before 10 minutes it has no entry for the stall. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | shown | Connect to the affected machine. **Events** shows the **System** log entry from **Service Control Manager**, Event ID **7011**: "A timeout (30000 milliseconds) was reached while waiting for a transaction response from the smphost service." This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | not-evident | No file under `%USERPROFILE%\.AzStackHci`, `C:\MASLogs`, or the infrastructure share's `Updates\HealthCheck` folder was written while the condition was present, because the storage management provider reports to the **Microsoft-Windows-StorageManagement/Operational** event log, not to a log file. Scope checked: those folders on the affected machine, while the condition was present. |

Windows Admin Center in the Azure portal isn't available on a default deployment: the instance's **Windows Admin Center** page shows only **Set up**.

## Contributing factors and evidence

| Evidence label | Contributing factor or observation | Source | Why it matters |
| --- | --- | --- | --- |
| CONFIRMED | On one machine, `MSFT_StoragePool` returned 0 objects while the clustered pool resource and every CSV were Online and smphost was Running. | Step 1 and `Get-ClusterResource` on the affected machines | This is the signature this guide detects. |
| CONFIRMED | `Update-StorageProviderCache -DiscoveryLevel Full` alone did not bring the objects back. | The same machines | The cache refresh is part of the fix, not the fix on its own. |
| CONFIRMED | `Restart-Service smphost` reported "cannot be stopped". Right after it, with a full cache refresh, the machine returned its subsystems, pool, and virtual disks again. | The same machines | This is why the mitigation restarts smphost, then refreshes the cache, then checks the process ID. |
| CONFIRMED | When smphost stops responding, the Service Control Manager logs Event ID 7011 every 30 seconds and Event ID 7046. Restarting it then prints the same "cannot be stopped" text, and the service comes back in a new process. | System log and the mitigation output | This is how to tell from the event log that smphost stopped responding. |
| CONFIRMED | When the stall lasts more than 10 minutes, the cluster log and the FailoverClustering/Operational log record that the cluster's Storage Spaces request handler (`CLUSTER_MRR_COMPONENT_SPACES`) timed out after 600 seconds and sent an empty reply. | Cluster log and Event IDs 5268 and 5269 on the affected machine | A long stall is visible to the Cluster service. Fix it promptly. |
| CONFIRMED | A stall of about 24 minutes led the cluster to remove the machine from active membership about 21 minutes in (Event ID 1135 from Failover Clustering in the System log). One volume was briefly Detached, then recovered. | System log and `Get-VirtualDisk` on the cluster | A long stall affects the cluster, not only management. Act promptly. |
| CONFIRMED | On one cluster, the empty view began in the same minute as storage I/O stalls on a CSV: Hyper-V StorageVSP Event IDs 9 and 302 ("An IO took more than 30000 ms to complete") and VM critical-error pauses (Event ID 18524). | Hyper-V event logs on the cluster | A data-path stall can be present at the same time, and needs its own investigation. |
| INFERRED | The storage management provider hosted by smphost on that machine stopped answering. | The fix that worked restarts only smphost. | It explains why the cluster stays Online: the Cluster service does not depend on smphost. |
| UNVERIFIABLE | Whether the cluster's empty reply after the 600-second timeout explains the empty view (0 objects) rather than a hang. | No source links the two. | Both forms are detected the same way and fixed the same way. |
| UNVERIFIABLE | Why smphost stopped answering, and whether the data-path stall and the smphost stall share a cause. | No source shows the provider's internal state. | Smphost is not shown to cause the stalls, and restarting it is not shown to fix them. Escalate when stalls are present. |

**Disproving check:** if Step 1 prints `SMAPI_VIEW_OK`, or `CLUSTER_POOL_NOT_ONLINE`, this guide doesn't apply.

## Mitigation

> [!WARNING]
> Act promptly. A stall that lasts more than about 20 minutes can lead the cluster to remove the machine from active membership (Failover Clustering Event ID 1135), and volumes can briefly detach.

Run the mitigation only when Step 1 printed `SMAPI_VIEW_EMPTY` or `SMAPI_QUERY_FAILED` on this machine, Step 2 printed `DATAPATH_STALLS_NONE` or `DATAPATH_STALLS_PAST`, and the preconditions are met. Run it on one affected machine at a time.

### Step 3: Restart the smphost service on the affected machine

**Changes:** restarts the Microsoft Storage Spaces SMP (smphost) service on this machine only, then refreshes the storage provider cache. The step first checks that every node is Up and every clustered pool resource and CSV is Online, that no storage stall was logged on this machine in the last 30 minutes and no VM paused for a critical error is still paused, and that it can read the smphost service and its process. It stops without a change if any of these checks fails, or if another service shares the smphost process. Storage management commands running on this machine at that moment fail. The pool, the virtual disks, the CSVs, and VM storage I/O are not changed.

**Plan for:** storage-management operations on this machine (management tools, monitoring agents, and scripts that query storage) fail during the restart. Wait until they finish, and run them again after the restart. VM storage I/O isn't affected, so no VM drain is needed.

The block finishes within about four minutes: each wait in it has a time limit. When smphost has stopped responding, `Restart-Service` reports that the service "cannot be stopped"; the Service Control Manager then replaces the service process, and the block confirms that by comparing the process ID.

```powershell
& {
    try {
        $nodes = @(Get-ClusterNode -ErrorAction Stop)
        $pools = @(Get-ClusterResource -ErrorAction Stop | Where-Object { [string]$_.ResourceType -eq 'Storage Pool' })
        $csvs = @(Get-ClusterSharedVolume -ErrorAction Stop)
    } catch {
        'CLUSTER_STATE_UNKNOWN'
        'Could not read the cluster state: ' + $_.Exception.Message + ' Nothing was changed.'
        return
    }
    $notReady = @()
    $notReady += @($nodes | Where-Object { [string]$_.State -ne 'Up' } | ForEach-Object { 'node ' + $_.Name + ' is ' + $_.State })
    $notReady += @($pools | Where-Object { [string]$_.State -ne 'Online' } | ForEach-Object { 'pool resource ' + $_.Name + ' is ' + $_.State })
    $notReady += @($csvs | Where-Object { [string]$_.State -ne 'Online' } | ForEach-Object { 'CSV ' + $_.Name + ' is ' + $_.State })
    if ($pools.Count -eq 0) { $notReady += 'no clustered Storage Pool resource was found' }
    if ($notReady.Count -gt 0) {
        'CLUSTER_NOT_READY'
        'Not every node is Up and every pool resource and CSV Online: ' + ($notReady -join '; ') + '. Nothing was changed.'
        return
    }
    $getPaused = {
        param($pauseEvents)
        $inv = [Globalization.CultureInfo]::InvariantCulture
        foreach ($g in ($pauseEvents | Group-Object { [string]$_.Properties[1].Value })) {
            $last = @($g.Group | Sort-Object TimeCreated, RecordId -Descending)[0]
            if ($last.Id -ne 18524) { continue }
            $state = $null
            try { $state = [string](Get-VM -Id $g.Name -ErrorAction Stop).State } catch { $state = $null }
            if ($state -and $state -ne 'Paused') { continue }
            'VM ' + [string]$last.Properties[0].Value + ' (ID ' + $g.Name + ') was paused for a critical error at ' +
                $last.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $inv) +
                ' UTC and has no later resume event (Event ID 18526); ' +
                $(if ($state) { 'its state is Paused.' } else { 'its state could not be read on this machine.' })
        }
    }
    $recentSince = (Get-Date).ToUniversalTime().AddMinutes(-30)
    $stallLogs = @(
        @{ Log = 'Microsoft-Windows-Hyper-V-StorageVSP-Admin'; XPath = '*[System[(EventID=9 or EventID=302) and TimeCreated[timediff(@SystemTime) <= 1800000]]]'; Pair = $false },
        @{ Log = 'Microsoft-Windows-Hyper-V-Worker-Admin'; XPath = '*[System[(EventID=18524 or EventID=18526)]]'; Pair = $true }
    )
    foreach ($l in $stallLogs) {
        $events = @()
        try {
            if (-not (Get-WinEvent -ListLog $l.Log -ErrorAction Stop).IsEnabled) { throw ($l.Log + ' is disabled, so it records no events.') }
            $events = @(Get-WinEvent -LogName $l.Log -FilterXPath $l.XPath -ErrorAction Stop)
        } catch {
            if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
                'DATAPATH_CHECK_INCOMPLETE'
                'Could not read ' + $l.Log + ': ' + $_.Exception.Message + ' Nothing was changed.'
                return
            }
        }
        $why = @()
        if ($l.Pair) {
            $why += @($events | Where-Object { $_.Id -eq 18524 -and $_.TimeCreated.ToUniversalTime() -ge $recentSince } | Select-Object -First 1 |
                ForEach-Object { $l.Log + ' logged a VM critical-error pause (Event ID 18524) in the last 30 minutes.' })
            $why += @(& $getPaused $events)
        } elseif ($events.Count -gt 0) {
            $why += $l.Log + ' logged a storage stall in the last 30 minutes.'
        }
        if ($why.Count -gt 0) {
            'DATAPATH_STALLS_RECENT'
            $why
            'Nothing was changed.'
            return
        }
    }
    $filter = 'Name=''smphost'''
    try {
        $before = Get-CimInstance -ClassName Win32_Service -Filter $filter -ErrorAction Stop
        if ($null -eq $before) { throw 'The smphost service was not found.' }
        $oldId = [int]$before.ProcessId
        $hosted = @()
        if ($oldId -ne 0) {
            $hosted = @(Get-CimInstance -ClassName Win32_Service -Filter ('ProcessId=' + $oldId) -ErrorAction Stop | ForEach-Object { [string]$_.Name })
        }
    } catch {
        'SMPHOST_STATE_UNKNOWN'
        'Could not read the smphost service or its process: ' + $_.Exception.Message + ' Nothing was changed.'
        return
    }
    if ($oldId -eq 0) {
        'SMPHOST_NOT_RUNNING'
        'smphost is ' + $before.State + ' and has no process. Nothing was changed.'
        return
    }
    if ($hosted.Count -ne 1 -or $hosted[0] -ne 'smphost') {
        'SMPHOST_SHARED_PROCESS'
        'Process ' + $oldId + ' hosts: ' + ($hosted -join ', ') + '. Nothing was changed.'
        return
    }
    $job = Start-Job -ScriptBlock { Restart-Service -Name smphost -ErrorAction Stop -WarningAction SilentlyContinue }
    $stopNote = 'Restart-Service finished.'
    if (Wait-Job -Job $job -Timeout 60) {
        try { Receive-Job -Job $job -ErrorAction Stop | Out-Null } catch { $stopNote = 'Restart-Service reported: ' + $_.Exception.Message }
    } else {
        Stop-Job -Job $job
        $stopNote = 'Restart-Service did not finish in 60 seconds.'
    }
    Remove-Job -Job $job -Force
    try {
        $sc = Get-Service -Name smphost -ErrorAction Stop
        if ([string]$sc.Status -ne 'Running') {
            if ([string]$sc.Status -eq 'Stopped') { $sc.Start() }
            $sc.WaitForStatus('Running', [TimeSpan]::FromSeconds(30))
        }
    } catch {
        'SMPHOST_START_FAILED'
        'smphost did not reach Running within 30 seconds: ' + $_.Exception.Message
        $stopNote
        return
    }
    $job = Start-Job -ScriptBlock { Update-StorageProviderCache -DiscoveryLevel Full -ErrorAction Stop }
    $refreshed = $false
    $refreshNote = 'Storage provider cache refresh finished.'
    if (Wait-Job -Job $job -Timeout 150) {
        try {
            Receive-Job -Job $job -ErrorAction Stop | Out-Null
            if ([string]$job.State -eq 'Completed') { $refreshed = $true } else { $refreshNote = 'Storage provider cache refresh ended in state ' + $job.State + '.' }
        } catch {
            $refreshNote = 'Storage provider cache refresh failed: ' + $_.Exception.Message
        }
    } else {
        Stop-Job -Job $job
        $refreshNote = 'Storage provider cache refresh did not finish in 150 seconds.'
    }
    Remove-Job -Job $job -Force
    try { $after = Get-CimInstance -ClassName Win32_Service -Filter $filter -ErrorAction Stop } catch { $after = $null }
    if ($null -ne $after -and [string]$after.State -eq 'Running' -and [int]$after.ProcessId -ne $oldId) { 'SMPHOST_RESTARTED' } else { 'SMPHOST_NOT_RESTARTED' }
    $stopNote
    $refreshNote
    'smphost before: process ID ' + $oldId
    if ($null -ne $after) { 'smphost now: ' + $after.State + ', process ID ' + $after.ProcessId } else { 'smphost now: could not be read' }
    'Storage provider cache refreshed: ' + $refreshed
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `SMPHOST_RESTARTED` | smphost runs in a new process. A "cannot be stopped" message on the next line is expected when the service had stopped responding. The output also says whether the cache refresh completed, with its error text if it didn't. | Go to [Verification](#verification). |
| `SMPHOST_NOT_RESTARTED` | smphost is not Running in a new process. | Don't end the process yourself. Go to [Rollback](#rollback), then [Escalation](#escalation-and-evidence-package). |
| `CLUSTER_NOT_READY` | A node is not Up, or a clustered pool resource or CSV is not Online. The output names it. Nothing was changed. | Don't restart smphost. Go to [Escalation](#escalation-and-evidence-package). |
| `CLUSTER_STATE_UNKNOWN` | The step couldn't read the cluster state. Nothing was changed. | Go to [Escalation](#escalation-and-evidence-package). |
| `SMPHOST_STATE_UNKNOWN` | The step couldn't read the smphost service or its process. Nothing was changed. | Go to [Escalation](#escalation-and-evidence-package). |
| `SMPHOST_NOT_RUNNING` | smphost has no process. Nothing was changed. | Go to [Rollback](#rollback) to start it, then run [Step 1](#step-1-compare-the-cluster-pool-with-the-storage-management-view) once more. If it doesn't print `SMAPI_VIEW_OK`, go to [Escalation](#escalation-and-evidence-package). |
| `DATAPATH_STALLS_RECENT` | A storage stall was logged on this machine in the last 30 minutes, or a VM paused for a critical error has no later resume event. The output names the log or the VM. Nothing was changed. | Don't restart smphost. Go to [Escalation](#escalation-and-evidence-package). |
| `DATAPATH_CHECK_INCOMPLETE` | A stall log is disabled or couldn't be read. Nothing was changed. | Go to [Escalation](#escalation-and-evidence-package). |
| `SMPHOST_START_FAILED` | smphost didn't reach Running within 30 seconds after the restart attempt. The output keeps the error. | Go to [Rollback](#rollback), then [Escalation](#escalation-and-evidence-package). |
| `SMPHOST_SHARED_PROCESS` | Another service shares the smphost process on this machine. Nothing was changed. | Don't end the process. Go to [Escalation](#escalation-and-evidence-package). |

## Rollback

The restart doesn't change configuration, so there is nothing to undo. If smphost isn't Running after Step 3, start it. It is a manual-start service that storage management also starts on demand.

| Mitigation step | Trigger to roll back | Rollback action | Expected rollback output | Verification after rollback |
| --- | --- | --- | --- | --- |
| Step 3 | Step 3 printed `SMPHOST_NOT_RESTARTED`, `SMPHOST_START_FAILED` or `SMPHOST_NOT_RUNNING` | Start the service with the block below. It waits at most 30 seconds. | `SMPHOST_RUNNING`. `SMPHOST_START_FAILED` keeps the error: go to [Escalation](#escalation-and-evidence-package). | Run Step 1 once more. If it doesn't print `SMAPI_VIEW_OK`, go to [Escalation](#escalation-and-evidence-package). |

**Changes:** starts the smphost service on this machine if it is stopped. Nothing else changes.

```powershell
& {
    try {
        $sc = Get-Service -Name smphost -ErrorAction Stop
        if ([string]$sc.Status -eq 'Stopped') { $sc.Start() }
        if ([string]$sc.Status -ne 'Running') { $sc.WaitForStatus('Running', [TimeSpan]::FromSeconds(30)) }
        $sc.Refresh()
        'SMPHOST_RUNNING'
        'smphost status: ' + $sc.Status
    } catch {
        'SMPHOST_START_FAILED'
        'smphost did not reach Running within 30 seconds: ' + $_.Exception.Message
    }
}
```

## Verification

Run [Step 1](#step-1-compare-the-cluster-pool-with-the-storage-management-view) once more on the machine you fixed. If it doesn't print `SMAPI_VIEW_OK`, go to [Escalation](#escalation-and-evidence-package).

| Verification target | Command or surface | Expected success criteria | If it does not pass |
| --- | --- | --- | --- |
| Original detector | Step 1 | `SMAPI_VIEW_OK` | Don't run Step 3 again. Go to [Escalation](#escalation-and-evidence-package). |
| Storage objects | The block below (`Get-StorageSubSystem`, `Get-StoragePool -IsPrimordial $false`, `Get-VirtualDisk`) | `STORAGE_OBJECTS_OK`, and the same counts as on the other machines of the cluster | `STORAGE_OBJECTS_MISSING`, `STORAGE_OBJECTS_FAILED` (keeps the error) or `STORAGE_OBJECTS_TIMEOUT`: don't run Step 3 again. Go to [Escalation](#escalation-and-evidence-package). |
| Cluster health | `Get-ClusterNode`, `Get-ClusterResource`, `Get-ClusterSharedVolume` | Every machine `Up`; the pool resource and every CSV `Online` | Go to [Escalation](#escalation-and-evidence-package). |
| Event logs | **Microsoft-Windows-StorageManagement/Operational** | Event ID 2023 ("Successfully initialized the Storage Management Provider.") after the restart, and no new Service Control Manager 7011 for smphost in the System log | Go to [Escalation](#escalation-and-evidence-package). |

This block changes nothing. It counts the storage objects this machine returns, and stops waiting after 120 seconds:

```powershell
& {
    $job = Start-Job -ScriptBlock {
        [pscustomobject]@{
            Subsystems = @(Get-StorageSubSystem -ErrorAction Stop).Count
            Pools      = @(Get-StoragePool -IsPrimordial $false -ErrorAction Stop).Count
            Disks      = @(Get-VirtualDisk -ErrorAction Stop).Count
        }
    }
    if (Wait-Job -Job $job -Timeout 120) {
        try {
            $r = Receive-Job -Job $job -ErrorAction Stop
            if ([string]$job.State -eq 'Completed' -and $r.Subsystems -ge 1 -and $r.Pools -ge 1 -and $r.Disks -ge 1) { 'STORAGE_OBJECTS_OK' } else { 'STORAGE_OBJECTS_MISSING' }
            'Subsystems: ' + $r.Subsystems
            'Pools (not primordial): ' + $r.Pools
            'Virtual disks: ' + $r.Disks
        } catch {
            'STORAGE_OBJECTS_FAILED'
            'A storage query failed: ' + $_.Exception.Message
        }
    } else {
        Stop-Job -Job $job
        'STORAGE_OBJECTS_TIMEOUT'
        'The storage queries did not finish in 120 seconds.'
    }
    Remove-Job -Job $job -Force
}
```

Then run the tool that failed (health collection, the monitoring agent, or the update readiness check) once more, and confirm it completes. If it still fails or hangs, go to [Escalation](#escalation-and-evidence-package).

## Escalation and evidence package

Escalate to Microsoft Support when any of these is true:

- Step 2 printed `DATAPATH_STALLS_RECENT` or `DATAPATH_CHECK_INCOMPLETE`. Don't restart smphost first.
- Step 2 printed `DATAPATH_STALLS_PAST`. Escalate after the fix: storage I/O stalls need their own investigation, and restarting smphost doesn't fix them.
- Step 1 still prints `SMAPI_VIEW_EMPTY` or `SMAPI_QUERY_FAILED` after Step 3.
- The condition returns on the same machine within 24 hours.
- The machine left active cluster membership (Failover Clustering Event ID 1135 in the System log) or a volume was Detached while the condition was present.
- Step 1 printed `CLUSTER_POOL_NOT_ONLINE` or `CLUSTER_STATE_UNKNOWN`.
- Step 3 printed `SMPHOST_SHARED_PROCESS` or `SMPHOST_NOT_RESTARTED`.
- Step 2 found stalls and Arc Resource Bridge reports offline (`ARB_OFFLINE_FAULT_PRESENT`). Don't recreate or redeploy the resource bridge yourself: on Azure Local, recovering it with Arc VM workloads is a support-guided procedure. Fix the storage stalls first, and include the output of the resource bridge check.

| Escalation target | Escalate when | Evidence to include |
| --- | --- | --- |
| Microsoft CSS | Any condition above | The output of Steps 1, 2, and 3 from every machine, the time the condition started, and a support log collection (see [Troubleshooting storage with the Support Diagnostics Tool](./Troubleshooting-Storage-With-Support-Diagnostics-Tool.md)) |
| OEM vendor | Step 2 found I/O stalls and the support investigation points to a drive, controller, or firmware | Model, firmware and driver versions, and the Step 2 output |

This block changes nothing. It prints the related events from the last 24 hours on this machine, with times in UTC, for the support case:

```powershell
& {
    $fmt = 'yyyy-MM-dd HH:mm:ss'
    $inv = [Globalization.CultureInfo]::InvariantCulture
    $queries = @(
        @{ Log = 'System'; XPath = "*[System[Provider[@Name='Service Control Manager'] and (EventID=7011 or EventID=7031 or EventID=7034 or EventID=7046) and TimeCreated[timediff(@SystemTime) <= 86400000]]]" },
        @{ Log = 'System'; XPath = "*[System[Provider[@Name='Microsoft-Windows-FailoverClustering'] and (EventID=1135) and TimeCreated[timediff(@SystemTime) <= 86400000]]]" },
        @{ Log = 'Microsoft-Windows-StorageManagement/Operational'; XPath = '*[System[(EventID=2023) and TimeCreated[timediff(@SystemTime) <= 86400000]]]' }
    )
    foreach ($q in $queries) {
        try {
            $events = @(Get-WinEvent -LogName $q.Log -FilterXPath $q.XPath -MaxEvents 200 -ErrorAction Stop)
        } catch {
            if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() } else { $q.Log + ': not read: ' + $_.Exception.Message; continue }
        }
        $q.Log + ': ' + $events.Count + ' events'
        foreach ($e in $events) {
            $text = ([string]$e.Message) -replace '\s+', ' '
            '  ' + $e.TimeCreated.ToUniversalTime().ToString($fmt, $inv) + ' UTC  ' + $e.Id + '  ' + $text.Substring(0, [Math]::Min(160, $text.Length))
        }
    }
}
```

Before sharing externally, remove secrets, tokens, and unnecessary personal data.

## Prevention and monitoring

- Alert on Service Control Manager Event ID 7011 or 7046 for smphost in the System log, and on FailoverClustering/Operational Event ID 5269 with `CLUSTER_MRR_COMPONENT_SPACES`.
- Alert on Hyper-V StorageVSP Event IDs 9 and 302 and Hyper-V Worker Event ID 18524.
- Monitoring that queries storage should use a timeout, so a stalled provider doesn't hang the agent.

## Detector metadata

| Field | Value |
| --- | --- |
| Detector type | command |
| Detector signal | The Step 1 check: `MSFT_StoragePool` in `root/microsoft/windows/storage` returns no non-primordial pool, or times out, while the clustered `Storage Pool` resource is Online |

## Related documentation

- [Troubleshoot Storage Spaces and Storage Spaces Direct health and operational states](https://learn.microsoft.com/windows-server/storage/storage-spaces/storage-spaces-states)
- [Troubleshooting storage with the Support Diagnostics Tool](./Troubleshooting-Storage-With-Support-Diagnostics-Tool.md)
- [Update-StorageProviderCache](https://learn.microsoft.com/powershell/module/storage/update-storageprovidercache)
