# AzStackHci_Connectivity_Test_Dns

> **At a glance**
> - **Owner:** the customer's network or DNS administrator. This is not a Microsoft software defect and not an OEM hardware or firmware issue.
> - **Impact:** Critical. It blocks Azure Local deployment and updates until external DNS resolution works on every node.
> - **Effort and downtime:** small. A per-node DNS change applies immediately, with no reboot, no cluster drain, and no impact to running VMs or live migration.
> - **Typical time to resolve:** about 15 to 30 minutes per affected node for a DNS-client fix once you have the correct DNS server addresses. Allow longer if the fix is an upstream DNS server change (a forwarder or firewall rule) that must be coordinated with whoever owns that server.
> - **Before you change anything:** do not guess DNS server IP addresses. Get the cluster's intended DNS servers from your network or DNS administrator first.

## Overview

This Environment Validator check confirms that each Azure Local node can resolve an
external (public) DNS name. On every node, for each DNS server configured on every
network adapter that is up, the check resolves the public name `microsoft.com` and
expects at least one A record back. If any configured DNS server returns no records
(or no DNS server is configured at all), the check fails for that node.

- **Severity:** Critical. When this check fails on a node and no proxy is in use,
  the validator stops the remaining connectivity tests for that node, so a single
  DNS failure can also hide other connectivity findings.
- **When it runs:** pre-deployment readiness, deployment, add-node, and the
  pre-update health check. In practice you will most often see it block a pending
  Azure Local update.
- **Newer builds:** on recent Azure Local builds this external-DNS test was moved
  into a dedicated DNS validator and is reported under one of two names,
  `AzStackHci_DNS_ExternalDnsResolution` or
  `AzStackHci_DNS_Test_External_Hostname_Resolution` (both are in use across current
  builds, so search the health-check results for either). The dedicated validator
  resolves `management.azure.com` rather than `microsoft.com` and retries before it
  fails, so its `Detail` adds an `(Attempt: n/3)` suffix and lists each failing node
  as its own bullet. The cause and the fix in this guide are the same; only the
  validator name and the queried hostname differ.

**Who owns this fix.** This is a customer network and DNS configuration check. The
owner is the customer's network or DNS administrator. It is not a Microsoft software
defect, and it is not an OEM hardware or firmware issue, so it does not require a
hardware vendor or a Microsoft product fix. A Microsoft support engineer can guide
the customer through it, but the change itself is made in the customer's DNS
infrastructure or in a node's network configuration.

**Where a node's DNS comes from.** A node's DNS servers are set at deployment time from
the deployment configuration's management network settings and applied to the management
network adapter; they are not baked into the OEM factory image. If you are an OEM or
field engineer checking your own imaging process, confirm the image does not pin DNS
servers and leaves them to be set by deployment, so each cluster picks up the customer's
intended DNS rather than a stale value carried over from imaging.

## Requirements

- Administrative (local administrator) access to each Azure Local node, or a remote
  PowerShell session to the nodes.
- The list of DNS servers the cluster is supposed to use, from the deployment's
  network configuration.
- Access to, or coordination with, whoever administers those DNS servers, in case an
  upstream server needs a forwarder or an external-resolution fix.
- No maintenance window is required. A node DNS-client change applies immediately and
  does not need a reboot or a cluster drain.

## Troubleshooting Steps

### 1. Confirm the failure and see where it appears

The same failure surfaces in several places depending on how it was noticed. Pick the
entry point that matches; they all converge on the same `Detail` string.

#### Option A: Health-check result files on the cluster shared volume (recommended)

Every system health check (the daily one, or one you start with
`Invoke-SolutionUpdatePrecheck -SystemHealth`) writes a JSON result file to the
`Updates\HealthCheck\System` folder on the cluster's infrastructure share. The health
check that runs before a specific update writes to that update's own folder instead
(see Option B). Read the newest file and filter to this check:

```powershell
# 'System' reads the system health check. For a blocked update, set this to the update's Folder value from Option B.
$folder = 'System'
$base = Join-Path 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck' $folder
if (-not (Test-Path $base)) {
    # Fallback: walk all ClusterStorage volumes for the HealthCheck folder.
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName "Shares\SU1_Infrastructure_1\Updates\HealthCheck\$folder" } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
}

$latest = $null
if ($base) {
    $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
        Sort-Object LastWriteTime -Descending | Select-Object -First 1
}

if (-not $latest) {
    Write-Warning "No HealthCheck result file found in the '$folder' folder (the folder is missing or no health check has written to it yet). Use Option C on the machine that ran the health check."
} else {
    Write-Host "Reading: $($latest.FullName) (written $($latest.LastWriteTimeUtc.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC)"
    (Get-Content $latest.FullName -Raw | ConvertFrom-Json) |
        Where-Object {
            $_.Name -in @('AzStackHci_Connectivity_Test_Dns', 'AzStackHci_DNS_ExternalDnsResolution',
                          'AzStackHci_DNS_Test_External_Hostname_Resolution') -and
            $_.Status -ne 0 -and $_.Status -ne 'SUCCESS'
        } |
        Select-Object Name, Severity,
            @{ n = 'Source';      e = { $_.AdditionalData.Source } },
            @{ n = 'Detail';      e = { $_.AdditionalData.Detail } },
            Remediation
}
```

The blocks in this guide match the legacy name and both newer names (see "Newer
builds" in the overview), and the `Name` column shows which one your build emitted.
Each row is one failing result: a legacy row covers one DNS server on one node, and a
newer row lists each failing node as its own bullet. The `Detail` column is the
precise error string, and the `Remediation` column is the check's own remediation text.
For the endpoints Azure Local needs, see the public
[Azure Local network requirements](https://learn.microsoft.com/azure/azure-local/concepts/firewall-requirements)
documentation.

#### Option B: `Get-SolutionUpdate` (is an update being blocked?)

If the failure was noticed because a pending update will not start, this is the
fastest confirmation:

```powershell
Get-SolutionUpdate |
    Select-Object @{ n = 'Folder'; e = { ($_.ResourceId -split '/')[-1] } },
        DisplayName, Version, State, HealthState,
        @{ n = 'HealthCheckDate (UTC)'; e = { if ($_.HealthCheckDate -gt [datetime]::MinValue) { $_.HealthCheckDate.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture) } } } |
    Format-Table -AutoSize
```

An empty `HealthCheckDate (UTC)` means no health check has run for that update.
`HealthState = Failure` with a recent `HealthCheckDate` means the newest health check
for that update failed. That check is either the update's own health check, whose
results are in a folder named after the update's `Folder` value, or a system health
check that ran with that update's packages, whose results are in `System`. To see which
check failed, run the Option A block twice, once with `$folder` set to the update's
`Folder` value (for example `$folder = '<Folder value>'`) and once with
`$folder = 'System'`, and use the result whose file was written at, or a few minutes before, the
update's `HealthCheckDate`. Both times are in UTC. Each run also writes a second result
file, and `HealthCheckDate` is the time of whichever was written last. If neither file
matches, use Option C on the machine that ran the health check, with its `$untilUtc` set
to the update's `HealthCheckDate` by replacing that line as the block's comment shows, and read only the rows
logged in the minutes up to that time: Option C lists failures from every run in its
window, newest first, with `TimeCreated (UTC)`.

#### Option C: Windows event log (when the result files are missing)

The same data is written to the Windows event log, but only on the machine that ran the
health check: the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group**
role (**ECE Windows Service Cluster Group** on older clusters; see
[Where this failure appears](#where-this-failure-appears)). Run this there.
On any other node, no matching events doesn't mean the check passed. In Event Viewer,
open `Applications and Services Logs` then `AzStackHciEnvironmentChecker` and filter
for Event ID 17205, or from PowerShell:

```powershell
# Reads the last 7 days. To read the days up to an update's HealthCheckDate (UTC) from
# Option B, replace the '$untilUtc = (Get-Date)...' line with a line like this one:
# $untilUtc = [datetime]::ParseExact('2026-12-01 09:30:00', 'yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture, 'AssumeUniversal, AdjustToUniversal')
$untilUtc = (Get-Date).ToUniversalTime()
$sinceUtc = $untilUtc.AddDays(-7)
$ic = [Globalization.CultureInfo]::InvariantCulture
$xpath = "*[System[EventID=17205 and TimeCreated[@SystemTime>='$($sinceUtc.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', $ic))' and @SystemTime<='$($untilUtc.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', $ic))']]]"
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath $xpath |
    ForEach-Object {
        try { $r = $_.Message | ConvertFrom-Json } catch { return }
        if ($r.Name -in @('AzStackHci_Connectivity_Test_Dns', 'AzStackHci_DNS_ExternalDnsResolution',
                        'AzStackHci_DNS_Test_External_Hostname_Resolution') -and
            $r.Status -ne 0 -and $r.Status -ne 'SUCCESS') {
            [pscustomobject]@{
                'TimeCreated (UTC)' = $_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $ic)
                Name                = $r.Name
                Source              = $r.AdditionalData.Source
                Detail              = $r.AdditionalData.Detail
            }
        }
    } | Sort-Object 'TimeCreated (UTC)' -Descending | Select-Object -First 20
```

No rows, or the message `No events were found that match the specified selection
criteria`, means no failing record was logged in that window. It doesn't mean the check
passed: the window may hold no health check run.

#### Option D: Azure portal

In the Azure portal, open the Azure Local cluster, then the **Updates** tab. The
display name of this check is `Test DNS`. How this check's failure appears on that
tab isn't characterized in this guide (see
[Where this failure appears](#where-this-failure-appears)), so confirm it with Option A,
B or C.

#### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The Option A block prints `Name`, `Severity`, `Source`, `Detail` and `Remediation` for each failing record of this check from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share, and prints no rows when the check passed. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. The health check before a specific update writes to `Updates\HealthCheck\<update name>\` instead (to read it, set `$folder` in the Option A block to the update's `Folder` value, as Option B says), and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check (Option C). |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter the JSON message on the `Name` values in Option C: `AzStackHci_Connectivity_Test_Dns` on builds that use the legacy name, `AzStackHci_DNS_ExternalDnsResolution` or `AzStackHci_DNS_Test_External_Hostname_Resolution` on newer ones. Under `AzStackHci_DNS_ExternalDnsResolution`, each run logs one record for all nodes, with `TargetResourceName` `AllNodes`. The Environment Checker logs a failed result at level Warning with `AdditionalData.Status` `FAILURE`, and a passed one at level Information with `SUCCESS`. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check or `EnvironmentChecker`. The check queries each node's DNS servers for an external name; it doesn't touch a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport.json` and `.xml`, and a log, `AzStackHciEnvironmentChecker.log`, in the same folder. A run that reaches its last validator step renames them with a `_<yyyyMMdd-HHmmss>` suffix. A run in which this check fails stops before that step, so its files keep the plain names, and the newest renamed files are from an earlier run. Until a run reaches that step, later runs write to the same files: the log keeps every run's lines, each with its time, and the report keeps each check's records from the newest run that ran it, so a renamed set can hold more than one health check. On builds that use the newer check names, the JSON holds the check's record under `DNS`, with its `Name`, `Status` and `AdditionalData.Detail`. The log has a line tagged `[Test-ExternalDnsResolution]` for each node and DNS server, naming the server queried, the external name, the node, the attempt and the records returned. |

### 2. What it looks like: example failure signatures

The check emits one of these `Detail` strings per failing DNS server (the IP address,
the node name, and the record count vary):

```
Queried dns server 10.0.0.10 for microsoft.com on AzL-Node-01. Result returned 0 A records. Expected at least 1.
```

```
No DNS server configured
```

The first signature means the node reached the DNS server at that IP, but the server
returned no A records for the external name `microsoft.com`. The second means the
node's up adapters have no DNS server configured at all.

A passing node, for contrast, reports a count of one or more and lists the resolved
addresses, for example `Result returned 1 A records: <address>, expected at least 1.`

> A proxy can make the check skip DNS and report success, with a `Detail` of
> `Skipping DNS resolution test on <machine> because a proxy is configured.` That is
> expected behavior, not a failure. The check reads only the advanced WinHTTP proxy
> (`netsh winhttp show advproxy` reports a `Proxy` value); a proxy set only with
> `netsh winhttp set proxy` doesn't make it skip. What it skips depends on the result name:
>
> - `AzStackHci_DNS_ExternalDnsResolution` and
>   `AzStackHci_DNS_Test_External_Hostname_Resolution`: the check reads the proxy once,
>   on the machine that runs it. If that machine has one, it skips the test for every
>   node. A proxy on any other node doesn't skip anything, so if the result shows the
>   failure, the check tested every node.
> - `AzStackHci_Connectivity_Test_Dns` (older builds): the check reads each node's own
>   proxy and skips only a node that has one; that node reports success. A node whose
>   `netsh winhttp show advproxy` reports a `Proxy` value was not tested by the check.

On builds that use the dedicated DNS validator (see "Newer builds" in the overview),
the same failure reads slightly differently: it resolves `management.azure.com`,
retries up to three times, and lists each failing node as its own bullet, for example:

```
- AzL-Node-01
  - Queried dns server 10.0.0.10 for management.azure.com on AzL-Node-01 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
```

The meaning is the same as the first signature above (the server was reached but
returned no A records); only the queried hostname, the `(Attempt: n/3)` suffix, and
the per-node bullet layout differ.

### 3. Identify the affected nodes

The health-check result file is cluster-wide: every node reads the same file from the
cluster shared volume, so the file alone doesn't show which node is failing now. Use
Option A to see the failing result, then run the check's test on every node to see which
nodes fail and against which DNS server. First set `$externalName` to the name in the
failing `Detail`. On builds that use the dedicated DNS validator it depends on the
cluster's registration cloud: `management.azure.com` for Azure public cloud,
`management.usgovcloudapi.net` for Azure Government, and `management.chinacloudapi.cn`
for Azure China. The legacy check queries `microsoft.com`. This step changes nothing:

```powershell
$externalName = 'management.azure.com'
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    $name = $using:externalName
    $up = @(Get-NetAdapter | Where-Object Status -eq 'Up' | ForEach-Object InterfaceIndex)
    $configured = @(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceIndex -in $up -and $_.ServerAddresses })
    if (-not $configured) {
        return [pscustomobject]@{ Result = 'FAILING'; Adapter = ''; Server = ''; Detail = 'No DNS server configured on an up adapter' }
    }
    foreach ($a in $configured) {
        foreach ($dns in $a.ServerAddresses) {
            $count = @(Resolve-DnsName -Name $name -Server $dns -Type A -DnsOnly -QuickTimeout -ErrorAction SilentlyContinue).Count
            $result = 'PASS'
            if ($count -eq 0) { $result = 'FAILING' }
            [pscustomobject]@{ Result = $result; Adapter = $a.InterfaceAlias; Server = $dns; Detail = "$name returned $count record(s)" }
        }
    }
} | Sort-Object PSComputerName | Format-Table PSComputerName, Result, Adapter, Server, Detail -AutoSize
```

Each node prints one row for each DNS server on an up adapter. Like the check, it counts
every record a server returns for the A query. It tests every node, with or without a
proxy. For the `AzStackHci_DNS_*` result names that matches the check, which skips only
when the machine that runs it has an advanced WinHTTP proxy, and then skips every node.
For `AzStackHci_Connectivity_Test_Dns` (older builds), the check skipped any node whose
own `netsh winhttp show advproxy` reports a `Proxy` value (see step 2): that node's rows
here are not this failure, so don't change its DNS for this check. A node with any
`FAILING` row can't resolve external names through that server and needs the fix in
Step 5 (Remediation). A node with only `PASS` rows resolves it now. A server that
doesn't answer shows as `FAILING`. A node that can't be reached prints a remoting error
instead of rows and was not checked: resolve the error and run this step again. If
every node passes here but the health-check result still shows the failure, the cause
may have cleared since the check ran: re-run it as described in
[Verification](#6-verification-prove-the-failure-cleared).

### 4. Consequences if you do not fix this

This check is Critical. When it fails on a node and no proxy is configured, the
validator stops the remaining connectivity tests for that node, so one DNS failure
can mask other connectivity problems and fails the pre-update health check overall.
Concretely:

- A pending Azure Local update or a deployment that runs this readiness check will not
  proceed until external DNS resolution succeeds on every node.
- External name resolution is required for the cluster to reach Azure for Arc,
  updates, billing, and telemetry. The cluster keeps running local workloads, but its
  cloud-managed lifecycle is impaired until external DNS works.

### 5. Remediation

The check fails when a DNS server configured on a node cannot resolve the external
name `microsoft.com`. The fix is a customer-side DNS change, either on the node's
DNS-client configuration or on the upstream DNS server. Work through this on each node
identified in Step 3.

**Most common fix (start here).** The usual cause is a node pointed at a DNS server that
cannot resolve external names. If the node's DNS servers differ from the ones entered at
deployment, set them back (items 3 and 4 below). If the node already uses the
deployment's servers, add an external-resolving forwarder on the failing server (item 5
below). The numbered steps confirm which of these applies; most failures are resolved
by one of the two.

_New to any DNS term used below (A record, forwarder, split-horizon, WinHTTP proxy)? See
the [Glossary](#glossary) at the end of this guide._

1. List the DNS servers currently configured on each adapter of the node, including an
   adapter that has none:

   ```powershell
   Get-DnsClientServerAddress -AddressFamily IPv4 |
       Select-Object InterfaceAlias, @{ n = 'DnsServers'; e = { $_.ServerAddresses -join ', ' } }
   ```

   Then identify which adapter is the management adapter. It is the up adapter whose IPv4
   address is the node's management IP; match that IP to an `InterfaceAlias` here:

   ```powershell
   Get-NetIPConfiguration | Where-Object { $_.IPv4Address } |
       Select-Object InterfaceAlias, @{ n = 'IPv4'; e = { $_.IPv4Address.IPAddress -join ', ' } }
   ```

2. Test each DNS server on each up adapter the same way the validator does, resolving
   the external name directly against that server. Set `$externalName` to the name in the
   failing `Detail`, as in Step 3. Like the check, the block counts every record a server
   returns for the A query, so a server that answers with only an SOA record (a name that
   exists but has no A record) passes. A name that doesn't exist returns nothing and fails.
   This step changes nothing:

   ```powershell
   $externalName = 'management.azure.com'
   $up = @(Get-NetAdapter | Where-Object Status -eq 'Up' | ForEach-Object InterfaceIndex)
   foreach ($a in @(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceIndex -in $up -and $_.ServerAddresses })) {
       foreach ($dns in $a.ServerAddresses) {
           $count = @(Resolve-DnsName -Name $externalName -Server $dns -Type A -DnsOnly -QuickTimeout -ErrorAction SilentlyContinue).Count
           '{0} | {1} | {2}: {3} record(s)' -f $a.InterfaceAlias, $dns, $externalName, ([int]$count)
       }
   }
   ```

   A server reporting `0 record(s)` is the failing one: the node reaches it, but it
   cannot resolve external names. The first column shows which adapter it is set on. If
   the block prints nothing, no up adapter has a DNS server (the
   `No DNS server configured` signature).

3. **Stop here and confirm** which case applies before you change anything. Compare the
   management adapter's servers with the DNS servers entered when the cluster was
   deployed (the healthy nodes use the same ones). The Azure Local
   [DNS server considerations](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#dns-server-considerations)
   state that every node must use the same DNS servers and that changing the DNS servers
   after deployment isn't supported.

   - **The management adapter has no DNS server, or servers that differ from the ones
     entered at deployment.** Setting this node back to the deployment's servers is the
     fix. Continue with item 4.
   - **The failing server from item 2 is on an adapter other than the management
     adapter.** Deployment sets DNS servers on the management adapter only, so find out
     with the network owner why that server is there. If it should not be, continue with
     item 4 on that adapter.
   - **The management adapter already has the servers entered at deployment, and item 2
     shows one of them failing.** Don't replace it with a different server, and leave the
     node unchanged. Fix that DNS server instead (item 5). If the server itself must be
     replaced, open a Microsoft support case before you change any node.
   - **The cluster isn't deployed yet** (the readiness check before deployment). Set the
     servers you'll enter in the deployment configuration. Continue with item 4.

4. Change the node's DNS servers only in a case item 3 sends here. First record the
   current DNS servers of every adapter, including an adapter that has none, and whether
   each list was set by hand (`static`) or supplied automatically (`automatic`). The block
   saves the record to `dns-servers-before-change.json` in your profile folder and never
   overwrites an earlier record, so run it before the change. It changes no network
   setting:

   ```powershell
   & {
       $recordFile = Join-Path $env:USERPROFILE 'dns-servers-before-change.json'
       $sourceOf = {
           param($ifIndex)
           $guid = (Get-NetAdapter -InterfaceIndex $ifIndex -ErrorAction SilentlyContinue).InterfaceGuid
           if (-not $guid) { return 'unknown' }
           try {
               $p = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$guid" -ErrorAction Stop
           } catch { return 'unknown' }
           if ($p.NameServer) { 'static' } else { 'automatic' }
       }
       $current = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop | ForEach-Object {
           [pscustomobject]@{
               InterfaceAlias  = $_.InterfaceAlias
               ServerAddresses = [string[]]@($_.ServerAddresses | Where-Object { $_ })
               Source          = & $sourceOf $_.InterfaceIndex
           }
       })
       if (-not $current) { throw 'No adapter DNS settings were read, so nothing was recorded.' }
       $current | Select-Object InterfaceAlias, @{ n = 'ServerAddresses'; e = { $_.ServerAddresses -join ', ' } }, Source |
           Format-Table -AutoSize
       if (Test-Path $recordFile) {
           Write-Warning "A record saved $((Get-Item $recordFile).LastWriteTime) already exists at $recordFile and was not overwritten."
       } else {
           ConvertTo-Json -InputObject $current -Depth 3 | Set-Content -Path $recordFile -Encoding UTF8 -ErrorAction Stop
           Write-Host "Recorded to $recordFile"
       }
   }
   ```

   Expect one row per adapter, with `static` or `automatic` in `Source`. If an adapter you
   plan to change shows `unknown`, stop: the undo block can't put it back. If the block
   prints an error instead of `Recorded to`, the record was not saved, so don't change
   anything. If it warns that a record already exists, check the time it was saved: keep it
   if it is from before this change, because it holds the values to undo. If it is from an
   earlier change that is finished, rename that file (for example, add the date to its
   name) and run the block again.

   Then set the deployment's servers on the management adapter. Replace
   `<ManagementAdapter>` with the adapter you identified in item 1, and `<dns1>`,`<dns2>`
   with the DNS servers entered at deployment.

   **Changes:** replaces the DNS servers on this node's management adapter. It applies at
   once to every name lookup on the node, including Active Directory and cluster name
   resolution, with no reboot. Other adapters, running VMs, and the other nodes are not
   affected.

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias '<ManagementAdapter>' -ServerAddresses '<dns1>','<dns2>'
   ```

   To remove a stale server from another adapter instead (item 3), run the block below
   with `<Adapter>` replaced by that adapter's name. It removes only servers set by hand; a
   server supplied automatically comes from that network's DHCP server and must be fixed
   there.

   **Changes:** removes the DNS servers set by hand on that adapter only, which then uses
   servers supplied automatically, if any. It applies immediately, with no reboot. The
   undo block below puts the recorded servers back.

   ```powershell
   Get-DnsClientServerAddress -InterfaceAlias '<Adapter>' -AddressFamily IPv4 |
       Set-DnsClientServerAddress -ResetServerAddresses
   ```

   Compare every adapter with the record. An adapter recorded as `static` must have the
   same source and the same servers in the same order. An adapter recorded as `automatic`
   only has to still be automatic, because its servers come from the network. This step
   changes nothing:

   ```powershell
   & {
       $recordFile = Join-Path $env:USERPROFILE 'dns-servers-before-change.json'
       $sourceOf = {
           param($ifIndex)
           $guid = (Get-NetAdapter -InterfaceIndex $ifIndex -ErrorAction SilentlyContinue).InterfaceGuid
           if (-not $guid) { return 'unknown' }
           try {
               $p = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$guid" -ErrorAction Stop
           } catch { return 'unknown' }
           if ($p.NameServer) { 'static' } else { 'automatic' }
       }
       $record = Get-Content -Path $recordFile -Raw -ErrorAction Stop | ConvertFrom-Json
       foreach ($r in $record) {
           $now = Get-DnsClientServerAddress -InterfaceAlias $r.InterfaceAlias -AddressFamily IPv4 -ErrorAction SilentlyContinue
           $was = @($r.ServerAddresses | Where-Object { $_ }) -join ', '
           $is = ''
           $src = 'unknown'
           if ($now) {
               $is = @($now.ServerAddresses | Where-Object { $_ }) -join ', '
               $src = & $sourceOf $now.InterfaceIndex
           }
           if (-not $now) {
               $state = 'MISSING'
           } elseif ($r.Source -eq 'unknown' -or $src -eq 'unknown') {
               $state = 'UNKNOWN'
               if ($was -eq $is) { $state = 'SAME' }
           } elseif ($r.Source -ne $src -or ($src -eq 'static' -and $was -ne $is)) {
               $state = 'CHANGED'
           } else {
               $state = 'SAME'
           }
           '{0,-8} {1}: recorded {2} [{3}], now {4} [{5}]' -f $state, $r.InterfaceAlias, $r.Source, $was, $src, $is
       }
   }
   ```

   After the change, expect `CHANGED` only for the adapter you changed, with the new
   servers, and `SAME` for every other adapter. If another adapter shows `CHANGED` or
   `MISSING` or `UNKNOWN`, or if domain or cluster name lookups start to fail, stop and undo the change
   as below. Otherwise, confirm the fix with item 2 and
   [Verification](#6-verification-prove-the-failure-cleared).

   To undo the change, put back the recorded servers. An adapter recorded as `static`
   gets its recorded list back. An adapter recorded as `automatic` (including one that had
   no DNS server) gets its static list removed, so it uses automatic servers again. The
   block changes only the IPv4 DNS servers, which is what the record holds.

   **Changes:** puts back the recorded DNS servers on each adapter of this node whose list
   differs from the record. Adapters that match the record are not touched. It applies
   immediately, with no reboot.

   ```powershell
   & {
       $recordFile = Join-Path $env:USERPROFILE 'dns-servers-before-change.json'
       $sourceOf = {
           param($ifIndex)
           $guid = (Get-NetAdapter -InterfaceIndex $ifIndex -ErrorAction SilentlyContinue).InterfaceGuid
           if (-not $guid) { return 'unknown' }
           try {
               $p = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$guid" -ErrorAction Stop
           } catch { return 'unknown' }
           if ($p.NameServer) { 'static' } else { 'automatic' }
       }
       $record = Get-Content -Path $recordFile -Raw -ErrorAction Stop | ConvertFrom-Json
       foreach ($r in $record) {
           $now = Get-DnsClientServerAddress -InterfaceAlias $r.InterfaceAlias -AddressFamily IPv4 -ErrorAction SilentlyContinue
           if (-not $now) { Write-Warning "$($r.InterfaceAlias): adapter not found, not restored."; continue }
           $src = & $sourceOf $now.InterfaceIndex
           $was = @($r.ServerAddresses | Where-Object { $_ })
           $sameList = (@($now.ServerAddresses | Where-Object { $_ }) -join ',') -eq ($was -join ',')
           if ($r.Source -eq 'unknown' -or $src -eq 'unknown') {
               if ($sameList) { continue }
               Write-Warning "$($r.InterfaceAlias): source unknown, not restored. Recorded: $($r.Source) [$($was -join ', ')]"
               continue
           }
           if ($r.Source -eq $src -and ($src -eq 'automatic' -or $sameList)) { continue }
           if ($r.Source -eq 'static') {
               $now | Set-DnsClientServerAddress -ServerAddresses $was -ErrorAction Stop
           } else {
               $now | Set-DnsClientServerAddress -ResetServerAddresses -ErrorAction Stop
           }
           "Restored $($r.InterfaceAlias) to $($r.Source) [$($was -join ', ')]"
       }
   }
   ```

   Then run the compare block again. Every adapter must show `SAME`. If one still shows
   `CHANGED` or `UNKNOWN`, set it by hand to the recorded servers and contact support.

5. Fix the failing DNS server, choosing the option that matches the environment:

   - If the configured server differs from the ones entered at deployment, or is a stale
     server on another adapter, change the node as items 3 and 4 describe.
   - If the configured server is correct but internal-only, add a forwarder on that
     DNS server to a resolver that can answer external queries, or otherwise enable
     external resolution on it. This change is made on the DNS server, not on the
     Azure Local node, so coordinate with whoever owns that server.
   - If the server resolves internal names but returns nothing for the external name,
     an internal-only or split-horizon DNS zone may be shadowing external resolution;
     add a forwarder or otherwise enable external resolution as above.
   - Confirm that DNS traffic on port 53 from the nodes to the DNS servers is not
     blocked by a firewall.

6. If the cluster's deployment design routes outbound traffic through a proxy, record the
   node's current WinHTTP proxy settings. A proxy changes only whether this check runs on a
   node (see step 2), and the check reads only the advanced WinHTTP proxy. This step
   changes nothing:

   ```powershell
   netsh winhttp show proxy
   netsh winhttp show advproxy
   $perUser = (Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\Internet Settings' -ErrorAction SilentlyContinue).ProxySettingsPerUser
   if ($null -eq $perUser) { 'ProxySettingsPerUser: not set' } else { "ProxySettingsPerUser: $perUser" }
   ```

   Keep the output with your change record.

7. **Stop here and confirm.** A missing proxy does not cause this failure, and adding a
   proxy only makes this check skip, so it hides a DNS problem rather than fixing it. Fix
   DNS with items 2 to 5. Don't configure the host proxy by hand: the Azure Local
   [proxy requirements](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#proxy-requirements)
   say that since Azure Local 2506 the host proxy isn't configured manually, because Arc
   registration sets it across WinINET, WinHTTP and the environment variables. If the
   deployment design has a proxy that item 6 shows is missing on this node:

   - On Azure Local 2610 or later, use `Update-AzureLocalProxy` as described in
     [Update proxy settings](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings).
     It updates the proxy on the machines and Azure Arc resource bridge together.
   - On earlier versions, open a Microsoft support case.

Setting a node's DNS client back to the deployment's servers is per-node and immediate,
and the undo block in item 4 puts the recorded servers back. Changing an upstream DNS
server can affect other systems that use it, so coordinate with its owner. No node drain
or reboot is required for DNS-client changes.

### 6. Verification: prove the failure cleared

Re-run the system health check. This writes a fresh result file to the `System`
folder on the cluster shared volume and fresh Event ID 17205 entries on the machine
that runs it. First run `(Get-SolutionUpdateEnvironment).HealthState`. If it prints
`InProgress`, a health check is already running and may have tested DNS before your
fix: wait until it prints something else. If it still prints `InProgress` after an
hour, contact Microsoft support. Then run these lines in the same PowerShell session:

```powershell
$before = (Get-SolutionUpdateEnvironment).HealthCheckDate
'Started (UTC): ' + (Get-Date).ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
Invoke-SolutionUpdatePrecheck -SystemHealth
```

The command returns as soon as the check starts; the check itself typically takes
several minutes depending on cluster size. In the same PowerShell session, it has
finished when `(Get-SolutionUpdateEnvironment).HealthCheckDate -gt $before` returns
`True` and `(Get-SolutionUpdateEnvironment).HealthState` is no longer `InProgress`. If
`HealthState` is no longer `InProgress` but `HealthCheckDate` still isn't later than
`$before` after about 30 minutes, the check either ended without writing results or is
still waiting for another operation on the cluster, such as an update that is
installing, to finish. If no other operation is running, run these lines again; if the
same thing happens, contact Microsoft support. If `HealthState` still prints `InProgress`
an hour after the `Started (UTC)` time, contact Microsoft support. When the check has
finished, run the
block below in the same or a new PowerShell session. It reads the newest result file in
the `System` folder and prints the time that file was written in UTC, which should be
after the `Started (UTC)` time. Don't use Option A or Option C here: they list only failing records,
so a run that didn't include this check prints nothing either.

```powershell
& {
    $names = 'AzStackHci_Connectivity_Test_Dns', 'AzStackHci_DNS_ExternalDnsResolution', 'AzStackHci_DNS_Test_External_Hostname_Resolution'
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
    $latest = $null
    if ($base) {
        $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
            Sort-Object LastWriteTime -Descending | Select-Object -First 1
    }
    if (-not $latest) {
        Write-Output 'NO_RESULT_FILE: no system health check result file was found from this node.'
        return
    }
    $written = $latest.LastWriteTimeUtc.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
    $records = @((Get-Content $latest.FullName -Raw | ConvertFrom-Json) | Where-Object { $_.Name -in $names })
    $failed = @($records | Where-Object { $_.Status -ne 0 -and $_.Status -ne 'SUCCESS' })
    if ($records.Count -eq 0) {
        Write-Output "NO_RECORD: the result file written $written UTC has no record for this check."
    } elseif ($failed.Count -gt 0) {
        Write-Output "STILL_FAILING: the result file written $written UTC has $($failed.Count) failing record(s) for this check."
        foreach ($r in $failed) { Write-Output "  $($r.Name): $($r.AdditionalData.Detail)" }
    } else {
        Write-Output "PASSED: the result file written $written UTC has $($records.Count) passing record(s) for this check and no failing one."
    }
}
```

The fix is confirmed only when the block prints `PASSED` for a file written after the
`Started (UTC)` time. If the file is older, this run wrote no result file: treat it like
`NO_RECORD`. `STILL_FAILING` lists the
failing records: re-read the new `Detail` text, because the failure may have moved to a
different DNS server or a different node that needs the same fix. `NO_RECORD` means this
run didn't include the check, so it doesn't show whether the fix worked: check the node's
resolver with `Resolve-DnsName` below, and run the block once more after the next daily health check.
If it still prints `NO_RECORD`, contact Microsoft support. `NO_RESULT_FILE` means no
result file was found from this node: if the `System` folder is missing here, run the
block on another node; otherwise no system health check has written a result yet.

Run Option B again too: if this system
health check ran with a blocked update's packages, Option B now shows its result for
that update; otherwise that update's result changes only when its own health check runs
again. You can also check each node's resolver directly:

```powershell
Resolve-DnsName -Name microsoft.com -Type A
```

A result containing one or more A records shows only that this node's resolver answers for that
name now; it doesn't show that every DNS server the check tests answers.

> **Note:** the cluster-wide `HealthCheckResult` file refreshes only when a full health
> check or `Invoke-SolutionUpdatePrecheck -SystemHealth` runs, not on a targeted per-node
> re-test. `Resolve-DnsName` shows only that the node's resolver answers now; the fix is
> confirmed only when the result-file block earlier in this step prints `PASSED`.

## Glossary

Plain-language definitions of the DNS terms used in this guide. Experienced readers can
skip this section; it is here so the steps above stay short.

- **A record:** the basic DNS record that maps a name (such as `microsoft.com`) to an
  IPv4 address. This check asks each configured DNS server for the A record of the
  external name, and passes a server whose response contains any record, including an SOA
  record when the name exists but has no A record.
- **DNS server / resolver:** the server a node asks to turn a name into an address. Each
  node lists one or more on its network adapters; this check tests each one.
- **Forwarder:** a setting on a DNS server that hands off queries it cannot answer itself
  (such as external or public names) to another resolver that can. An internal-only DNS
  server usually needs a forwarder to resolve external names.
- **Conditional forwarder:** a forwarder that applies only to a specific domain, so a
  server can send just some queries (for example external names) to a particular
  resolver.
- **Split-horizon (split-brain) DNS:** a setup where the same DNS name resolves
  differently for internal versus external clients. An internal-only zone can shadow an
  external name, so the server answers internal lookups but returns nothing for the
  public name this check asks for.
- **WinHTTP proxy:** a system-level outbound proxy configured on a node. When one is set,
  the node routes outbound traffic through it. This check reads only the advanced WinHTTP
  proxy (`netsh winhttp show advproxy` reports a `Proxy` value). For the `AzStackHci_DNS_*`
  result names, a proxy on the machine that runs the check skips the test for every node.
  For `AzStackHci_Connectivity_Test_Dns`, it skips only the node that has it. A skipped
  test reports success.
