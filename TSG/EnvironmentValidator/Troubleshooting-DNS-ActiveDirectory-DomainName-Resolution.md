# AzStackHci_DNS_ActiveDirectoryDomainName

> **At a glance**
> - **Owner:** the customer's Active Directory or DNS administrator. This is not a Microsoft software defect and not an OEM hardware or firmware issue.
> - **Impact:** Critical. It blocks Azure Local deployment, add-node, and updates until every node can resolve the cluster's Active Directory domain name.
> - **Effort and downtime:** small. A per-node DNS change applies immediately, with no reboot, no cluster drain, and no impact to running VMs or live migration.
> - **Typical time to resolve:** about 15 to 30 minutes per affected node for a DNS-client fix once you have the correct DNS server addresses. Allow longer if the fix is an upstream DNS server change (a conditional forwarder or a domain-controller DNS fix) that must be coordinated with whoever owns that server.
> - **Before you change anything:** do not guess DNS server IP addresses. Get the cluster's intended DNS servers (the ones that resolve your Active Directory domain, normally your domain controllers) from your Active Directory or network administrator first.

## Overview

This Environment Validator check confirms that each Azure Local node can resolve the
cluster's Active Directory (AD) domain name. On every node, for each DNS server
configured on every network adapter that is up, the check resolves the AD domain
FQDN (for example `contoso.local`) and expects at least one A record back. If any
configured DNS server returns no records (or no DNS server is configured at all), the
check fails for that node.

- **Severity:** Critical. It blocks the pre-update health check and the deployment or
  add-node readiness check until the AD domain resolves on every node.
- **When it runs:** pre-deployment readiness, deployment, add-node, the pre-update
  health check, and site-assessment or update validation. In practice you will most
  often see it block a pending Azure Local update or an add-node operation.
- **Only on AD-based clusters:** this check applies only when the cluster uses Active
  Directory. It is skipped when the cluster uses a local or Azure-based identity
  instead of AD, because there is no AD domain to resolve. To tell which mode a cluster
  is in, check a node with `(Get-CimInstance Win32_ComputerSystem).PartOfDomain`: it
  returns `True` (and `.Domain` shows your AD domain) on an AD-based cluster, and
  `False` on a local or Azure-identity cluster where this check does not apply.
- **Reported names:** this check is reported under one of two names,
  `AzStackHci_DNS_ActiveDirectoryDomainName` (the rolled-up, per-cluster result) or
  `AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution` (the per-node, per-DNS-server
  detail result). Both are in use across current builds, so search the health-check
  results for either. They are the same check at two levels of detail: the cause and
  the fix in this guide apply to both.

**Who owns this fix.** This is a customer Active Directory and DNS configuration check.
The owner is the customer's Active Directory or DNS administrator. It is not a Microsoft
software defect, and it is not an OEM hardware or firmware issue, so it does not require
a hardware vendor or a Microsoft product fix. A Microsoft support engineer can guide the
customer through it, but the change itself is made in the customer's DNS infrastructure
or in a node's network configuration. The DNS servers that resolve an AD domain are
normally the domain controllers for that domain. If the DNS or Active Directory owner is
unresponsive, escalate within the customer's IT organization or open a Microsoft support
case for guidance; the change itself must still be made by whoever administers that DNS
or AD infrastructure.

**Where a node's DNS comes from.** A node's DNS servers are set at deployment time from
the deployment configuration's management network settings and applied to the management
network adapter; they are not baked into the OEM factory image. If you are an OEM or
field engineer checking your own imaging process, confirm the image does not pin DNS
servers and leaves them to be set by deployment, so each cluster picks up the customer's
intended DNS (the servers that resolve its AD domain) rather than a stale value carried
over from imaging.

## Requirements

- Administrative (local administrator) access to each Azure Local node, or a remote
  PowerShell session to the nodes.
- The cluster's Active Directory domain FQDN, and the DNS servers that resolve it
  (normally the domain controllers), from the deployment's network configuration.
- Access to, or coordination with, whoever administers those DNS servers, in case an
  upstream server needs a conditional forwarder or a domain-controller DNS fix.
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
(see Option B). Read the newest file and filter to this check (both reported names):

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

$names = 'AzStackHci_DNS_ActiveDirectoryDomainName','AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution'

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
        Where-Object { $_.Name -in $names -and $_.Status -ne 0 -and $_.Status -ne 'SUCCESS' } |
        Select-Object Name, Severity,
            @{ n = 'Source';      e = { $_.AdditionalData.Source } },
            @{ n = 'Detail';      e = { $_.AdditionalData.Detail } },
            Remediation
}
```

Each row is one failing result, and the `Name` column shows which name your build
reported: an `AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution` row covers one
DNS server on one node, and an `AzStackHci_DNS_ActiveDirectoryDomainName` row lists each
failing node as its own bullet. The `Detail` column is the precise error string, and the `Remediation` column is the check's
own remediation text. For the endpoints Azure Local needs, see the public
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
$names = 'AzStackHci_DNS_ActiveDirectoryDomainName','AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution'
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath $xpath |
    ForEach-Object {
        try { $r = $_.Message | ConvertFrom-Json } catch { return }
        if ($r.Name -in $names -and $r.Status -ne 0 -and $r.Status -ne 'SUCCESS') {
            [pscustomobject]@{
                'TimeCreated (UTC)' = $_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $ic)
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
display name of this check is `Active Directory Domain Name Resolution`. How this check's
failure appears on that tab isn't characterized in this guide (see
[Where this failure appears](#where-this-failure-appears)), so confirm it with Option A,
B or C.

#### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The Option A block prints `Name`, `Severity`, `Source`, `Detail` and `Remediation` for each failing record of this check from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share, and prints no rows when the check passed. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. The health check before a specific update writes to `Updates\HealthCheck\<update name>\` instead (to read it, set `$folder` in the Option A block to the update's `Folder` value, as Option B says), and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check (Option C). |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter on the check name: convert the message from JSON and compare its `Name` with `AzStackHci_DNS_ActiveDirectoryDomainName` or `AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution`, as Option C does, or search the message text for either name in quotes, such as `"AzStackHci_DNS_ActiveDirectoryDomainName"`. The message puts two spaces after `"Name":`, so a search for `"Name": "AzStackHci_DNS_ActiveDirectoryDomainName"` finds nothing. Under `AzStackHci_DNS_ActiveDirectoryDomainName`, each run logs one record for all nodes, with `TargetResourceName` `AllNodes`; under the other name, each record covers one DNS server on one node. The Environment Checker logs a failed result at level Warning with `AdditionalData.Status` `FAILURE`, and a passed one at level Information with `SUCCESS`. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check or `EnvironmentChecker`. The check queries each node's DNS servers for the domain name; it doesn't touch a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport.json` and `.xml`, and a log, `AzStackHciEnvironmentChecker.log`, in the same folder. A run that reaches its last validator step renames them with a `_<yyyyMMdd-HHmmss>` suffix. A run in which this check fails stops before that step, so its files keep the plain names, and the newest renamed files are from an earlier run. Until a run reaches that step, later runs write to the same files: the log keeps every run's lines, each with its time, and the report keeps each check's records from the newest run that ran it, so a renamed set can hold more than one health check. The JSON holds the check's record under `DNS`, with `Name` `AzStackHci_DNS_ActiveDirectoryDomainName`, its `Status` and `AdditionalData.Detail`. The log has a line tagged `[Test-ActiveDirectoryDomainName]` for each node and DNS server, naming the DNS server queried, the node, the attempt and the records returned. |

### 2. What it looks like: example failure signatures

The check emits one of these `Detail` strings per failing DNS server (the IP address,
the AD domain name, the node name, and the record count vary):

```
Queried dns server 10.0.0.10 for contoso.local on AzL-Node-01 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
```

```
No DNS server configured
```

The first signature means the node reached the DNS server at that IP, but the server
returned no A records for the AD domain name `contoso.local` after three attempts. The
second means the node's up adapters have no DNS server configured at all.

A passing node, for contrast, reports a count of one or more and lists the resolved
addresses, for example `Result returned 2 A records: 10.0.0.5, 10.0.0.6, expected at
least 1.`

On the rolled-up result (`AzStackHci_DNS_ActiveDirectoryDomainName`), the same failures
are listed one bullet per node, for example:

```
- AzL-Node-01
  - Queried dns server 10.0.0.10 for contoso.local on AzL-Node-01 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
- AzL-Node-02
  - Queried dns server 10.0.0.10 for contoso.local on AzL-Node-02 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
```

The meaning is the same as the per-node signature above; only the per-node bullet
layout differs.

### 3. Identify the affected nodes

The health-check result file is cluster-wide: every node reads the same file from the
cluster shared volume, so the file alone doesn't show which node is failing now. Use
Option A to see the failing result, then run the check's test on every node to see which
nodes fail and against which DNS server. This step changes nothing:

```powershell
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    $adDomain = (Get-CimInstance Win32_ComputerSystem).Domain
    $up = @(Get-NetAdapter | Where-Object Status -eq 'Up' | ForEach-Object InterfaceIndex)
    $configured = @(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceIndex -in $up -and $_.ServerAddresses })
    if (-not $configured) {
        return [pscustomobject]@{ Result = 'FAILING'; Adapter = ''; Server = ''; Detail = 'No DNS server configured on an up adapter' }
    }
    foreach ($a in $configured) {
        foreach ($dns in $a.ServerAddresses) {
            foreach ($name in @($adDomain)) {
                $count = @(Resolve-DnsName -Name $name -Server $dns -Type A -DnsOnly -QuickTimeout -ErrorAction SilentlyContinue).Count
                $result = 'PASS'
                if ($count -eq 0) { $result = 'FAILING' }
                [pscustomobject]@{ Result = $result; Adapter = $a.InterfaceAlias; Server = $dns; Detail = "$name returned $count record(s)" }
            }
        }
    }
} | Sort-Object PSComputerName | Format-Table PSComputerName, Result, Adapter, Server, Detail -AutoSize
```

Each node prints one row for each DNS server on an up adapter. Like the check, it counts
every record a server returns for the A query, so a server that answers with only an SOA
record (a name that exists but has no A record) passes. A name that doesn't exist returns
nothing and fails. `PASS` means the check accepts that server; it doesn't prove that the name
has an A record. This step runs on a deployed cluster; before deployment, use Remediation
step 2 on each machine.
A node with any `FAILING` row can't resolve the AD domain name through that server and needs
the fix in Step 5 (Remediation). A node with only `PASS` rows resolves it now. A server
that doesn't answer shows as `FAILING`. A node that can't be reached prints a remoting
error instead of rows and was not checked: resolve the error and run this step again. If
every node passes here but the health-check result still shows the failure, the cause
may have cleared since the check ran: re-run it as described in
[Verification](#6-verification-prove-the-failure-cleared).

### 4. Consequences if you do not fix this

This check is Critical. It fails the pre-update health check overall, and:

- A pending Azure Local update, an add-node operation, or a deployment that runs this
  readiness check will not proceed until the AD domain name resolves on every node.
- Resolving the Active Directory domain name is required for nodes to locate domain
  controllers for authentication, cluster identity, and AD-integrated operations. While
  the cluster keeps running local workloads, AD-dependent operations and its
  cloud-managed lifecycle are impaired until AD DNS resolution works.

### 5. Remediation

The check fails when a DNS server configured on a node cannot resolve the cluster's
Active Directory domain name. The fix is a customer-side DNS change, either on the
node's DNS-client configuration or on the upstream DNS server. Work through this on
each node identified in Step 3.

**Most common fix (start here).** The usual cause is a node pointed at a DNS server that
does not host or forward the Active Directory domain zone (for example a node left on an
external-only resolver, or on the wrong server). If the node's DNS servers differ from
the ones entered at deployment, set them back (step 3 below). If the node already uses the
deployment's servers, fix the DNS server, for example with a conditional forwarder for the
AD domain (step 4 below). The numbered steps confirm which of these applies; most failures
are resolved by one of the two.

_New to any DNS term used below (A record, forwarder, conditional forwarder,
split-horizon)? See the [Glossary](#glossary) at the end of this guide._

1. Determine the AD domain name to resolve, and list the DNS servers currently
   configured on the node. On a machine that isn't joined to the domain yet (before
   deployment), `Domain` is the workgroup name; the name to resolve is then the AD domain
   name entered in the deployment configuration:

   ```powershell
   "AD domain: " + (Get-CimInstance Win32_ComputerSystem).Domain
   Get-DnsClientServerAddress -AddressFamily IPv4 |
       Where-Object ServerAddresses |
       Select-Object InterfaceAlias, @{ n = 'DnsServers'; e = { $_.ServerAddresses -join ', ' } }
   ```

2. Test each DNS server on each up adapter the same way the validator does, resolving
   the AD domain name directly against that server. On a machine that is joined to the domain,
   the block uses its domain. On a machine that isn't joined yet, replace
   `<AD domain FQDN>` with the AD domain name entered in the deployment configuration,
   which is the name the deployment check resolves. Paste or run the block at once; it
   stops if the placeholder is still there:

   ```powershell
   & {
       $cs = Get-CimInstance Win32_ComputerSystem
       $adDomain = $cs.Domain
       if (-not $cs.PartOfDomain) { $adDomain = '<AD domain FQDN>' }
       if ($adDomain -match '^<') { throw 'Replace <AD domain FQDN> with the AD domain name from the deployment configuration.' }
       $up = @(Get-NetAdapter | Where-Object Status -eq 'Up' | ForEach-Object InterfaceIndex)
       $servers = @(@(Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object { $_.InterfaceIndex -in $up }).ServerAddresses | Where-Object { $_ })
       if (-not $servers) { 'No DNS server configured on an up adapter' }
       foreach ($dns in ($servers | Sort-Object -Unique)) {
           $count = @(Resolve-DnsName -Name $adDomain -Server $dns -Type A -DnsOnly -QuickTimeout -ErrorAction SilentlyContinue).Count
           '{0}: {1} record(s) for {2}' -f $dns, ([int]$count), $adDomain
       }
   }
   ```

   Like the check, the block counts every record a server returns for the A query, so a
   server that answers with only an SOA record (a name that exists but has no A record)
   passes. A server reporting `0 record(s)` is the failing one: the node reaches it, but it cannot resolve the AD domain name. If
   the block prints `No DNS server configured on an up adapter`, the node has the
   `No DNS server configured` signature; continue with step 3.

3. Set the node back to the deployment's DNS servers, only if it differs from them.
   Compare the servers from step 1 with the DNS servers entered when the cluster was
   deployed (normally your domain controllers; the healthy nodes use the same ones).

   **Stop here and confirm** which case applies before you change anything:

   - **The management adapter has no DNS server (the `No DNS server configured`
     signature), or servers that differ from the ones entered at deployment.** Setting
     this node back to the deployment's servers is the fix. Continue with this step.
   - **The failing server from step 2 is on an adapter other than the management
     adapter.** Deployment sets DNS servers on the management adapter only, so find out
     with the network owner why that server is there. If it should not be, continue with
     this step and remove it from that adapter.
   - **The node already uses the servers entered at deployment, and step 2 shows one of
     them failing.** Don't replace it with a different server. The Azure Local
     [deployment prerequisites](https://learn.microsoft.com/azure/azure-local/deploy/deployment-prerequisites)
     state that after deployment, the DNS servers used by the nodes and the Arc Resource
     Bridge can't be changed. Fix that DNS server instead (step 4). If the server itself
     must be replaced, open a Microsoft support case before you change any node.
   - **The cluster isn't deployed yet** (the readiness check before deployment). Set the
     servers you'll enter in the deployment configuration. Continue with this step, and
     afterwards confirm with step 2 (with the AD domain name from the deployment
     configuration) and by running the deployment validation again, not with
     Verification, which applies to a deployed cluster.

   Identify the management adapter, so the placeholders below are concrete. It is the up
   adapter whose IPv4 address is the node's management IP; match that IP to an
   `InterfaceAlias` here:

   ```powershell
   Get-NetIPConfiguration | Where-Object { $_.IPv4Address } |
       Select-Object InterfaceAlias, @{ n = 'IPv4'; e = { $_.IPv4Address.IPAddress -join ', ' } }
   ```

   Record the current DNS servers of every adapter, including an adapter that has none,
   and whether each list was set by hand (`static`) or supplied automatically
   (`automatic`). The block saves the record to `dns-servers-before-change.json` in your
   profile folder and never overwrites an earlier record, so run it before the change. It
   changes no network setting:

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

   Then set the deployment's servers on the management adapter. `<dns1>`,`<dns2>` are the
   DNS servers entered at deployment.

   **Changes:** replaces the DNS server list on this node's management adapter. It applies
   immediately, with no reboot. Other adapters, running VMs, and the other nodes are not
   affected.

   ```powershell
   Set-DnsClientServerAddress -InterfaceAlias '<ManagementAdapter>' -ServerAddresses '<dns1>','<dns2>'
   ```

   To remove a stale server from another adapter instead (the second case above), run the block below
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
   `MISSING` or `UNKNOWN`, or if domain or cluster name lookups start to fail, stop and undo
   the change as below. Otherwise, confirm the fix with step 2 and
   [Verification](#6-verification-prove-the-failure-cleared) (before deployment, with
   step 2 and the deployment validation).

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

4. Fix the failing DNS server, choosing the option that matches the environment:

   - If the configured server differs from the ones entered at deployment, set the node
     back to the deployment's servers (step 3).
   - If the configured server is correct but does not host the AD domain zone, add a
     conditional forwarder for the AD domain on that server, pointing at a domain
     controller (or otherwise enable AD domain resolution on it). This change is made on
     the DNS server, not on the Azure Local node, so coordinate with whoever owns that
     server.
   - If the configured server is a domain controller but still returns nothing, confirm
     the DC's DNS service is healthy and that the AD domain zone is present and loaded on
     it. A split-horizon or stale zone can shadow the expected records.
   - Confirm that DNS traffic on port 53 from the nodes to the DNS servers is not blocked
     by a firewall.

Setting a node's DNS client back to the deployment's servers is per-node and immediate,
and the undo block in step 3 puts the recorded servers back. Changing an upstream DNS
server or domain controller can affect other systems that use it, so coordinate with its
owner. No node drain or reboot is required for DNS-client changes.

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
    $names = 'AzStackHci_DNS_ActiveDirectoryDomainName','AzStackHci_DNS_Test_ActiveDirectory_DomainName_Resolution'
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
Resolve-DnsName -Name (Get-CimInstance Win32_ComputerSystem).Domain -Type A
```

A result containing one or more A records shows only that this node's resolver answers for
the domain name now; it doesn't show that every DNS server the check tests answers.

> **Note:** the cluster-wide `HealthCheckResult` file refreshes only when a full health
> check or `Invoke-SolutionUpdatePrecheck -SystemHealth` runs, not on a targeted per-node
> re-test. `Resolve-DnsName` shows only that the node's resolver answers now; the fix is
> confirmed only when the result-file block earlier in this step prints `PASSED`.

## Glossary

Plain-language definitions of the DNS terms used in this guide. Experienced readers can
skip this section; it is here so the steps above stay short.

- **A record:** the basic DNS record that maps a name (such as `contoso.local`) to an
  IPv4 address. This check asks each configured DNS server for the A record of the
  Active Directory domain name, and passes a server whose response contains any record,
  including an SOA record when the name exists but has no A record.
- **DNS server / resolver:** the server a node asks to turn a name into an address. Each
  node lists one or more on its network adapters; this check tests each one.
- **Active Directory DNS zone / domain controller:** the DNS zone that holds the records
  for an AD domain (such as `contoso.local`). It is normally hosted on the domain
  controllers, which is why the DNS servers that resolve an AD domain are usually the
  domain controllers.
- **Forwarder:** a setting on a DNS server that hands off queries it cannot answer itself
  to another resolver that can.
- **Conditional forwarder:** a forwarder that applies only to a specific domain, so a
  server can send just the queries for the AD domain to a domain controller that hosts
  that zone. This is the usual way to make a non-AD DNS server resolve the AD domain.
- **Split-horizon (split-brain) DNS:** a setup where the same DNS name resolves
  differently for internal versus external clients. A stale or shadowing zone can cause a
  server to return nothing for the AD domain name this check asks for.
