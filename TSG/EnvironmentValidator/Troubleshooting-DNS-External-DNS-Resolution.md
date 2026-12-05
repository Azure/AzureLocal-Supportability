<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzStackHci_DNS_ExternalDnsResolution|AzStackHci_DNS_Test_External_Hostname_Resolution"
  }
}
-->

## Table of contents

- [Overview](#overview)
- [Quick fix](#quick-fix-start-here)
- [Requirements](#requirements)
- [Confirm the failure and see where it appears](#confirm-the-failure-and-see-where-it-appears)
- [Remediation](#remediation)
- [Verify the fix](#verify-the-fix)
- [Glossary](#glossary)
- [Source articles](#source-articles)

# Revision History

| Date | Description |
| --- | --- |
| 2026-09-24 | Added connected-cloud target mapping, complete Environment Checker log roots, guarded proxy rollback, and GitHub-compatible metadata. |
| 2026-09-17 | Retrofitted mandatory publication metadata, audience scope, revision history, and source-article layout without changing the technical procedure. |

# AzStackHci_DNS_ExternalDnsResolution

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_DNS_ExternalDnsResolution</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">ArticleType</th>
    <td><code>TSG</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Audience</th>
    <td><code>['Engineering', 'CSS', 'OEM Partners', 'External']</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">AppliesTo.Product</th>
    <td><code>Azure Local</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">AppliesTo.OEM</th>
    <td><code>['All']</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Display name</th>
    <td>External DNS Resolution</td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Invoke-AzStackHciDNSValidation</code> with <code>Test-ExternalDnsResolution</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>DNS (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Critical</strong>: failed external DNS resolution blocks readiness checks for deployment and updates.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Primary owner</th>
    <td>The customer's network or DNS owner applies the node or upstream change. Microsoft support can guide evidence collection and verification; the OEM is involved only when imaging has pinned stale DNS.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Typical effort</th>
    <td>Plan 10-20 minutes per node for read-only evidence and configuration capture. A supported deployment-time node-side correction and revalidation usually takes 15-30 minutes per node, with no reboot or drain. An upstream forwarder or firewall change has a separate, owner-controlled duration; do not promise a completion time until that team accepts the change.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Customer impact</th>
    <td>Local workloads continue to run, but deployment, updates, Arc connectivity, billing, and telemetry can remain impaired until every affected node can resolve the required external name.</td>
  </tr>
</table>

> **At a glance**
> - **Owner and support role:** the customer's network or DNS administrator owns the change. Microsoft support can help interpret the validator output, identify the failing lane, and verify the result. The OEM is involved only when imaging has pinned stale DNS.
> - **Impact:** Critical for readiness. Local VMs and live migration continue, but deployment, updates, Arc connectivity, billing, and telemetry can remain impaired until external DNS works on every affected node.
> - **Effort and downtime:** read-only evidence and configuration capture usually take 10 to 20 minutes per node. A node-side correction and revalidation usually take 15 to 30 minutes per node, with no reboot or cluster drain. An upstream forwarder or firewall change follows the owning team's change process.
> - **Before you change anything:** do not guess DNS server IP addresses. Get the cluster's intended DNS servers from your network or DNS administrator first.

> **Customer-facing framing:** This is an external-DNS path issue that blocks readiness, not a request to rebuild the cluster. Microsoft support can help identify the failing node and DNS server, interpret the evidence, and verify the fresh result. The customer's network or DNS owner applies the node-side or upstream change, with the change scope and rollback recorded before action.

## Overview

This Environment Validator check confirms that each connected Azure Local node can resolve an
external DNS name appropriate for its registration cloud. On every node, for each DNS server configured on every
network adapter that is up, the dedicated DNS validator resolves the source-defined cloud target
and expects at least one A record back. It retries up to three
times before it fails, and it lists each failing node as its own bullet. If any
configured DNS server returns no records (or no DNS server is configured at all), the
check fails for that node.

| Registration cloud | Source-defined external name |
| --- | --- |
| `AzureCloud` | `management.azure.com` |
| `AzureUSGovernment` | `management.usgovcloudapi.net` |
| `AzureChinaCloud` | `management.chinacloudapi.cn` |
| `AzureGermanCloud` | `management.microsoftazure.de` |
| `Azure.local` | This check is excluded because disconnected operation has no public-internet requirement. |

Set `$externalName` to the value for the cluster's registration cloud before running
the direct DNS examples below. Do not use the commercial Azure name for a sovereign
cloud.

- **Severity:** Critical. When this check fails on a node and no proxy is in use, it
  reports a FAILURE for that node and fails the pre-update health check overall.
- **When it runs:** pre-deployment readiness, deployment, add-node, and the pre-update
  health check. In practice you will most often see it block a pending Azure Local
  update.
- **Excluded deployment type:** the validator excludes this check for `Azure.local`
  disconnected deployments.
- **Result names.** This is the dedicated DNS validator that resolves the
  source-defined name for the registration cloud. On current builds the same
  external-DNS test is reported under
  one of two result names, so search the health-check results for either:
  `AzStackHci_DNS_ExternalDnsResolution` or
  `AzStackHci_DNS_Test_External_Hostname_Resolution`.
- These are alternate result-name shapes for the same external-DNS validation path, not
  two failures to add together. Do not use the result name alone as a fixed-release
  detector; use the name present in the fresh payload and keep both filters.
- **Same check, older name.** This validator is the successor of the legacy
  connectivity test `AzStackHci_Connectivity_Test_Dns`, which resolved `microsoft.com`
  instead of `management.azure.com` and reported a single flat `Detail` line rather than
  per-node bullets. The cause and the fix are identical; only the validator name and the
  queried hostname differ.

**Ownership and support role.** This is a customer network and DNS configuration check.
The customer's network or DNS administrator applies the node-side or upstream change.
Microsoft support can guide the customer through the evidence, help distinguish
reachability from resolution, and verify the fresh health result. The OEM is involved only
when the imaging process has pinned stale DNS values.

**Where a node's DNS comes from.** A node's DNS servers are set at deployment time from
the deployment configuration's management network settings and applied to the management
network adapter; they are not baked into the OEM factory image. If you are an OEM or
field engineer checking your own imaging process, confirm the image does not pin DNS
servers and leaves them to be set by deployment, so each cluster picks up the customer's
intended DNS rather than a stale value carried over from imaging.

> **Related guide.** This guide is self-contained for the dedicated external-DNS
> validator: the cloud target, discovery, per-node fan-out, remediation, verification, and a DNS
> glossary are all below. A related guide covers the legacy connectivity DNS test
> `AzStackHci_Connectivity_Test_Dns` (which resolves `microsoft.com`); the root cause and
> fix are the same, so consult it only if you also see that older check. It is a separate,
> in-progress supportability PR, so this guide does not depend on it:
> [Troubleshooting AzStackHci_Connectivity_Test_Dns](./Troubleshooting-Connectivity-Test-Dns.md).

## Quick fix (start here)

First decide whether the node is being deployed or added, or is already a deployed
cluster member. The supported fix differs:

- **Deploying or adding a node:** if the node is not yet a deployed cluster member, you
  may correct its management-adapter DNS client with the documented values.
- **Already-deployed cluster:** do **not** re-point the node's DNS client. Azure Local does
  not support changing DNS server settings post-deployment
  ([management-adapter readiness guidance](./Networking/Troubleshoot-Network-Test-ManagementAdapterReadiness.md)).
  Fix the currently configured DNS server upstream instead, usually by adding an
  external-resolving forwarder or correcting the firewall path, then use
  [Verify the fix](#verify-the-fix).

> **Do not guess DNS server IP addresses.** If you do not have the deployment's intended
> DNS servers, stop and involve the network or DNS owner. Changing the management adapter
> can also interrupt the current remote session, so use local console or out-of-band access,
> or confirm an alternate management path, before applying a node-side change.

**Deployment-time only:** set the cloud-specific target, identify the management adapter by the node's known management
IPv4 address, capture its current DNS values, apply the documented DNS servers, and verify
each configured server directly. Paste or run the whole block at once: it is wrapped in
`& { }` so that a failed management-IP check stops it before `Set-DnsClientServerAddress`
runs.

**Changes:** replaces the IPv4 DNS servers on this node's management adapter only. Other
adapters and other nodes are not changed, and nothing restarts. A wrong value breaks name
resolution on this node until you restore the printed values.

```powershell
& {
    $externalName = '<source-defined-name-from-the-cloud-table>'
    $ManagementIp = '<node-management-ipv4>'
    $mgmt = @(Get-NetIPConfiguration | Where-Object {
        $_.NetAdapter.Status -eq 'Up' -and ($_.IPv4Address.IPAddress -contains $ManagementIp)
    })
    if ($mgmt.Count -ne 1) {
        throw "Expected exactly one up adapter owning $ManagementIp; found $($mgmt.Count). Confirm the management IP and adapter before proceeding."
    }
    $mgmtAlias = $mgmt[0].InterfaceAlias
    "Management adapter: $mgmtAlias"

    $dnsSnapshot = @(Get-DnsClientServerAddress -InterfaceAlias $mgmtAlias -AddressFamily IPv4 |
        Select-Object InterfaceAlias, @{ n = 'ServerAddresses'; e = { @($_.ServerAddresses) } })
    $dnsSnapshot | ConvertTo-Json -Depth 3

    Set-DnsClientServerAddress -InterfaceAlias $mgmtAlias -ServerAddresses '<dns1>','<dns2>'

    foreach ($dns in ((Get-DnsClientServerAddress -InterfaceAlias $mgmtAlias -AddressFamily IPv4).ServerAddresses | Sort-Object -Unique)) {
        try {
            $records = @(Resolve-DnsName -Name $externalName -Server $dns -Type A -DnsOnly -ErrorAction Stop |
                Where-Object { $_.Type -eq 'A' })
            '{0}: {1} A record(s)' -f $dns, $records.Count
        }
        catch {
            '{0}: query failed: {1}' -f $dns, $_.Exception.Message
        }
    }
}
```

If this does not resolve the issue, or the node is already a deployed cluster member,
follow the upstream-server decision tree in [Remediation](#remediation). To restore the
live node configuration, use the `ServerAddresses` values the block printed from
`$dnsSnapshot`, not a blind reset.

### Fast read-only check

If the failure is already known, run these two read-only checks before changing anything.
They list only DNS servers on adapters that are currently up, matching the validator's
scope, and then test each server separately:

```powershell
$upAliases = @(Get-NetAdapter -ErrorAction SilentlyContinue |
    Where-Object Status -eq 'Up' |
    Select-Object -ExpandProperty Name)
Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
    Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
    Select-Object InterfaceAlias, @{ n = 'DnsServers'; e = { $_.ServerAddresses -join ', ' } }
```

```powershell
$externalName = '<source-defined-name-from-the-cloud-table>'
$upAliases = @(Get-NetAdapter -ErrorAction SilentlyContinue |
    Where-Object Status -eq 'Up' |
    Select-Object -ExpandProperty Name)
$dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
    Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
    ForEach-Object { $_.ServerAddresses } |
    Sort-Object -Unique)
foreach ($dns in $dnsServers) {
    try {
        $records = @(Resolve-DnsName -Name $externalName -Server $dns -Type A -DnsOnly -ErrorAction Stop |
            Where-Object { $_.Type -eq 'A' })
        [pscustomobject]@{
            DnsServer = $dns
            Status    = if ($records.Count -gt 0) { 'PASS: A records returned' } else { 'FAILURE: no A records' }
            Records   = ($records | ForEach-Object IPAddress) -join ', '
        }
    }
    catch {
        [pscustomobject]@{
            DnsServer = $dns
            Status    = 'FAILURE: query failed'
            Records   = $_.Exception.Message
        }
    }
}
```

An upstream DNS-server or forwarder change is a shared infrastructure change that can
affect every client of that server, not a beginner action. It belongs with the network or DNS owner,
who should record the prior setting and rollback before changing a server used by other
clients.

## Requirements

- Administrative (local administrator) access to each Azure Local node, or a remote
  PowerShell session to the nodes.
- The list of DNS servers the cluster is supposed to use, from the deployment's network
  configuration.
- Access to, or coordination with, whoever administers those DNS servers, in case an
  upstream server needs a forwarder or an external-resolution fix.
- Console or out-of-band access, or a confirmed alternate management path, before changing
  the management adapter on a node.
- No maintenance window is required for a supported deployment-time node DNS-client change.
  It applies immediately and does not need a reboot or a cluster drain. Upstream DNS
  changes follow the owning team's change process.

## Confirm the failure and see where it appears

The same failure surfaces in several places; they all converge on the same `Detail`
string. The health-check result file is the recommended entry point (below); the Windows
event log (Event ID 17205) shows the same failure and is covered right after it.

Read the newest health-check result file on the cluster's infrastructure share and
filter to this check. The on-box result stores the human-readable status and message
under `AdditionalData`, so project those (the top-level `Status` can be a string or a
number depending on the source, and the top-level `Description` is generic):

```powershell
$base = 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System'
if (-not (Test-Path $base)) {
    # Fallback: walk all ClusterStorage volumes for the HealthCheck folder.
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
}

$latest = $null
if ($base) {
    $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
        Sort-Object LastWriteTime -Descending | Select-Object -First 1
}

if (-not $latest) {
    Write-Warning "No HealthCheck result file found on this node (the folder is missing or no health check has run yet). Read the AzStackHciEnvironmentChecker event log (Event ID 17205) instead, or run this on a different node."
} else {
    Write-Host "Reading: $($latest.FullName)"
    (Get-Content $latest.FullName -Raw | ConvertFrom-Json) |
        Where-Object { $_.Name -like '*ExternalDnsResolution*' -or $_.Name -like '*Test_External_Hostname_Resolution*' } |
        Where-Object { $_.AdditionalData.Status -eq 'FAILURE' } |
        Select-Object Name, Severity,
            @{ n = 'Status'; e = { $_.AdditionalData.Status } },
            @{ n = 'Detail'; e = { $_.AdditionalData.Detail } },
            Remediation
}
```

Each row is one failing result. Under `AzStackHci_DNS_ExternalDnsResolution`, each run
writes one record for all nodes, and its `Detail` lists each failing node as its own
bullet with the DNS server it queried (see the example below). The dedicated validator can
appear as either `AzStackHci_DNS_ExternalDnsResolution` or
`AzStackHci_DNS_Test_External_Hostname_Resolution`, depending on the build and health-check
path, so keep both filters. The human-readable status and message are under
`AdditionalData.Status` and `AdditionalData.Detail`; the top-level `Description` is
generic. The top-level `Status` isn't a reliable filter because its form differs by
source: for example, a string such as `SUCCESS` in the result file, and a number such as
`0` in the Event ID 17205 message. Filter on `AdditionalData.Status` (`SUCCESS` or
`FAILURE`), as the queries in this guide do.

When the shared result file is unavailable, use the runnable Event ID 17205 path on the
node that ran the check. That node holds the records for every node it tested, and the
other nodes may hold none, so no rows on another node doesn't mean that node passed; to
test each node directly, use [Identify every affected node](#identify-every-affected-node).
The event message is JSON, so parse it before filtering and project the same
`AdditionalData` fields:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker `
    -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    ForEach-Object {
        try {
            $r = $_.Message | ConvertFrom-Json
        }
        catch {
            return
        }

        if ($r.Name -like '*ExternalDnsResolution*' -or
            $r.Name -like '*Test_External_Hostname_Resolution*') {
            [pscustomobject]@{
                TimeCreated = $_.TimeCreated
                Name        = $r.Name
                Status      = $r.AdditionalData.Status
                Detail      = $r.AdditionalData.Detail
                Remediation = $r.Remediation
            }
        }
    } |
    Where-Object { $_.Status -eq 'FAILURE' } |
    Sort-Object TimeCreated -Descending |
    Select-Object -First 20
```

The event-log query is an on-node evidence path, not a substitute for a fresh
cluster-wide health check. For the other places the result appears, see
[Where this failure appears](#where-this-failure-appears).

### What it looks like: example failure signature

The dedicated validator lists each failing node as its own bullet and adds an
`(Attempt: n/3)` retry suffix, for example:

```
# Commercial Azure example
- AzL-Node-01
  - Queried dns server 10.0.0.10 for management.azure.com on AzL-Node-01 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
```

This means the node reached the DNS server at that IP, but the server returned no A
records for the cloud-specific external name after three attempts. A `No DNS server configured`
message instead means the node's up adapters have no DNS server configured at all. A
passing node reports a count of one or more and lists the resolved addresses.

> If the machine that runs the check has a WinHTTP proxy (`netsh winhttp show advproxy`
> reports a `Proxy` value), the check skips the whole test, for every node, and reports
> success with a `Detail` of `Skipping DNS resolution test on <machine> because a proxy is
> configured.` That is expected behavior, not a failure. A proxy on any other node doesn't
> skip anything: if the result shows the failure, the check tested every node.

### Identify every affected node

Run the check's test on every node to see which nodes fail and against which DNS server.
The cluster-wide result doesn't show this reliably: the rolled-up result names every node,
and only the node that ran the check holds its Event ID 17205 records. First set
`$externalName` to the source-defined name for the cluster's registration cloud (see the
table in the Overview). This step changes nothing:

```powershell
$externalName = '<source-defined-name-from-the-cloud-table>'
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    $name = $using:externalName
    $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
    $configured = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop | Where-Object { $_.InterfaceIndex -in $up -and $_.ServerAddresses })
    if (-not $configured) {
        return [pscustomobject]@{ Result = 'FAILING'; Adapter = ''; Server = ''; Detail = 'No DNS server configured on an up adapter' }
    }
    foreach ($a in $configured) {
        foreach ($dns in $a.ServerAddresses) {
            $count = 0
            $tries = 0
            $queryError = ''
            while ($tries -lt 3 -and $count -eq 0) {
                $tries++
                $queryErr = $null
                $count = @(Resolve-DnsName -Name $name -Server $dns -Type A -DnsOnly -QuickTimeout -ErrorAction SilentlyContinue -ErrorVariable queryErr).Count
                if ($count -eq 0) {
                    if ($queryErr) { $queryError = $queryErr[0].Exception.Message }
                    if ($tries -lt 3) { Start-Sleep -Seconds 5 }
                }
            }
            $result = 'PASS'
            $detail = "$name returned $count record(s) (attempt $tries of 3)"
            if ($count -eq 0) {
                $result = 'FAILING'
                if ($queryError) { $detail += ": $queryError" }
            }
            [pscustomobject]@{ Result = $result; Adapter = $a.InterfaceAlias; Server = $dns; Detail = $detail }
        }
    }
} | Sort-Object PSComputerName | Format-Table PSComputerName, Result, Adapter, Server, Detail -AutoSize -Wrap
```

Each node prints one row for each DNS server on an up adapter. Like the check, it counts
every record a server returns for the A query and tries a server up to three times,
5 seconds apart, before it reports `FAILING`. A `FAILING` row also shows the query error,
such as a timeout or `DNS name does not exist`, which the check's own `Detail` leaves out;
use it to choose the lane in Remediation step 2. Like the check, it tests every node, with
or without a proxy: the check skips only when the machine that runs it has a proxy, and then
it skips every node. A node with any `FAILING` row can't resolve the external name through that
server and needs the fix in [Remediation](#remediation). A node with only `PASS` rows
resolves it now. A node that prints an error instead of rows was not checked: resolve the
error and run this step again. If every node passes here but the health-check result
still shows the failure, the cause may have cleared since the check ran: re-run it as
described in [Verify the fix](#verify-the-fix).

### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The first block in this section prints `Name`, `Severity`, `Status`, `Detail` and `Remediation` for each failing record of this check from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share, and prints no rows when the check passed. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. A pre-update health check for a specific update writes to `Updates\HealthCheck\<update name>\` instead, and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check (the second block). The block in [Identify every affected node](#identify-every-affected-node) needs no health check: it prints `PASS` or `FAILING` for each node and DNS server. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter on the check name: convert the message from JSON and compare its `Name` with `AzStackHci_DNS_ExternalDnsResolution` or `AzStackHci_DNS_Test_External_Hostname_Resolution`, as the second block does, or search the message text for either name in quotes, such as `"AzStackHci_DNS_ExternalDnsResolution"`. The message puts two spaces after `"Name":`, so a search for `"Name": "AzStackHci_DNS_ExternalDnsResolution"` finds nothing. Under `AzStackHci_DNS_ExternalDnsResolution`, each run logs one record for all nodes, with `TargetResourceName` `AllNodes`. The Environment Checker logs a failed result at level Warning with `AdditionalData.Status` `FAILURE`, and a passed one at level Information with `SUCCESS`. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check or `EnvironmentChecker`. The check queries each node's DNS servers for an external name; it doesn't touch a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport.json` and `.xml`, and a log, `AzStackHciEnvironmentChecker.log`, in the same folder. A run that reaches its last validator step renames them with a `_<yyyyMMdd-HHmmss>` suffix. A run in which this check fails stops before that step, so its files keep the plain names, and the newest renamed files are from an earlier run. The JSON holds the check's record under `DNS`, with its `Name`, `Status` and `AdditionalData.Detail`. The log has a line tagged `[Test-ExternalDnsResolution]` for each node and DNS server, naming the server queried, the external name, the node, the attempt and the records returned. The block in [Search the Environment Checker files](#search-the-environment-checker-files) lists these files and the lines that name the check. |

For the surfaces marked not-evident, don't treat the absence of a matching entry as proof
that the cluster is healthy. Use the PowerShell, event-log or component-log evidence
instead.

### Search the Environment Checker files

To search the Environment Checker's files on a node, run the block below. The Environment
Checker writes them in different roots depending on how the validator was launched.
`%USERPROFILE%\.AzStackHci` is for standalone or manual runs. Deployment validation writes
under `C:\MasLogs`; legacy deployment, add-node or repair, and update paths use
`$env:LocalRootFolderPath\MasLogs`. The block lists all existing roots and searches their
contents for either name of the check. This step changes nothing:

```powershell
$componentLogRoots = @(
    (Join-Path $env:USERPROFILE '.AzStackHci')
    'C:\MasLogs'
)
if ($env:LocalRootFolderPath) {
    $componentLogRoots += Join-Path $env:LocalRootFolderPath 'MasLogs'
}
$componentLogRoots = @($componentLogRoots | Sort-Object -Unique |
    Where-Object { Test-Path $_ })
$componentFiles = @($componentLogRoots | ForEach-Object {
    Get-ChildItem $_ -File -ErrorAction SilentlyContinue |
        Where-Object {
            $_.Name -match 'AzStackHciEnvironmentChecker|AzStackHciEnvironmentReport'
        }
})
if ($componentFiles.Count -eq 0) {
    [pscustomobject]@{
        Status = 'NO FILES'
        Detail = "No Environment Checker component files found under: $($componentLogRoots -join ', ')"
    }
} else {
    $componentFiles | Select-Object FullName, LastWriteTime, Length | Format-Table -AutoSize
    Select-String -Path $componentFiles.FullName `
        -Pattern 'ExternalDnsResolution|Test_External_Hostname_Resolution'
}
```

No match on a node other than the one that ran the health check doesn't mean that node passed.

## Consequences if you do not fix this

This check is Critical. When it fails on a node and no proxy is configured, it reports a
FAILURE for that node and fails the pre-update health check overall. A pending Azure
Local update or a deployment that runs this readiness check will not proceed until
external DNS resolution succeeds on every node, and the cluster's cloud-managed lifecycle
(Arc, updates, billing, telemetry) is impaired until external DNS works, even though
local workloads keep running.

- **Workload plane:** running VMs and live migration continue during the supported
  deployment-time node-side correction; no reboot or cluster drain is required.
- **Management plane:** readiness, updates, Arc connectivity, billing, and telemetry can
  remain impaired until every affected node resolves the required external name.

## Remediation

The check fails when a DNS server configured on a node cannot resolve the cloud-specific
external name. The fix is a customer-side DNS change, either on the node's
DNS-client configuration or on the upstream DNS server. The essential steps are below,
including a per-node fan-out to find every affected node and an option-by-option decision
tree for the fix.

**Most common fix (start here).** The usual cause is a node pointed at a DNS server that
cannot resolve external names, and the **supported** fix depends on whether the cluster is
already deployed. On an **already-deployed** cluster, do not re-point the node's DNS client;
make the currently configured server resolve the external name by adding an
external-resolving forwarder or correcting its firewall path. Only when **deploying or
adding a node** may you re-point that node's management adapter at a DNS server that can
resolve. The numbered steps confirm which server is failing and which path applies.

_New to any DNS term used here (A record, forwarder, split-horizon, WinHTTP proxy)? See
the [Glossary](#glossary) at the end of this guide._

1. List the DNS servers currently configured on the affected node's up adapters:

   ```powershell
   $externalName = '<source-defined-name-from-the-cloud-table>'
   $upAliases = @(Get-NetAdapter |
       Where-Object Status -eq 'Up' |
       Select-Object -ExpandProperty Name)
   Get-DnsClientServerAddress -AddressFamily IPv4 |
       Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
       Select-Object InterfaceAlias, @{ n = 'DnsServers'; e = { $_.ServerAddresses -join ', ' } }
   ```

2. Separate DNS-server reachability from name resolution. The first field is a
   TCP/53 routing or firewall clue; the second field is the actual A-record result.
   Do not treat an unreachable server and a reachable server that returns no A records
   as the same failure:

   ```powershell
   $externalName = '<source-defined-name-from-the-cloud-table>'
   $upAliases = @(Get-NetAdapter |
       Where-Object Status -eq 'Up' |
       Select-Object -ExpandProperty Name)
   $externalName = '<source-defined-name-from-the-cloud-table>'
   $dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 |
       Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
       ForEach-Object { $_.ServerAddresses } |
       Sort-Object -Unique)

   if (-not $dnsServers) {
       'NO DNS SERVER CONFIGURED on an up adapter'
   } else {
       foreach ($dns in $dnsServers) {
           $tcp53Reachability = Test-NetConnection -ComputerName $dns -Port 53 `
               -InformationLevel Quiet -WarningAction SilentlyContinue
           try {
               $records = @(Resolve-DnsName -Name $externalName -Server $dns `
                   -Type A -DnsOnly -ErrorAction Stop | Where-Object { $_.Type -eq 'A' })
               $resolution = if ($records.Count -gt 0) { 'A records returned' } else { 'No A records' }
               $detail = if ($records.Count -gt 0) {
                   ($records | ForEach-Object IPAddress) -join ', '
               }
               else {
                   "The server answered, but returned no A record for $externalName."
               }
           }
           catch {
               if ($_.FullyQualifiedErrorId -like 'DNS_ERROR_RCODE_NAME_ERROR*') {
                   $resolution = 'Name does not exist'
                   $detail = "The server answered that $externalName does not exist (NXDOMAIN)."
               } else {
                   $resolution = 'Query failed'
                   $detail = $_.Exception.Message
               }
           }

           [pscustomobject]@{
               DnsServer          = $dns
               Tcp53Reachability  = if ($tcp53Reachability) { 'Reachable' } else { 'Unreachable' }
               Resolution         = $resolution
               Detail             = $detail
           }
       }
   }
   ```

   Interpret the lanes independently. `Reachable` plus `No A records` or
   `Name does not exist` means the server answered but cannot resolve the required public
   name, so investigate forwarders, conditional forwarders, or split-horizon zones.
   `Unreachable` or `Query failed` points first to routing, firewall, service
   availability, or a timeout. A server can answer DNS over UDP while TCP/53 is blocked,
   so `Tcp53Reachability` is a secondary reachability clue, not proof by itself; do not
   change DNS based on that field alone.

   A correct result is `Reachable` with `A records returned` for each configured server.
   `Unreachable` or `Query failed` means the server path needs investigation first; it
   is not evidence that the server answered and returned zero A records. Keep the
   reachability result and the resolution result in the incident record.

3. Fix the failing DNS server, choosing the option that matches the environment:

   - If the configured server is wrong or stale, and the node is **not yet a deployed
     cluster member** (deploying or adding a node), re-point the node's management adapter
     at a DNS server that can resolve external names. On an already-deployed cluster this
     is unsupported; use the forwarder option below instead. First identify the management
     adapter (the up adapter whose IPv4 address is the node's management IP), so the
     `<ManagementAdapter>` placeholder is concrete:

     ```powershell
     Get-NetIPConfiguration | Where-Object { $_.IPv4Address } |
         Select-Object InterfaceAlias, @{ n = 'IPv4'; e = { $_.IPv4Address.IPAddress -join ', ' } }
     ```

     Capture the current values before changing anything and keep the output with the
     incident record:

     ```powershell
     $upAliases = @(Get-NetAdapter |
         Where-Object Status -eq 'Up' |
         Select-Object -ExpandProperty Name)
     $dnsSnapshot = @(Get-DnsClientServerAddress -AddressFamily IPv4 |
         Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
         Select-Object InterfaceAlias, @{ n = 'ServerAddresses'; e = { @($_.ServerAddresses) } })
     $dnsSnapshot | ConvertTo-Json -Depth 3
     ```

     **Changes:** replaces the IPv4 DNS servers on this node's management adapter only.
     Other adapters and other nodes are not changed, and nothing restarts.

     Changing the management adapter can interrupt the remote PowerShell session. Use
     local console or out-of-band access, or confirm an alternate management path, before
     applying the new values. The correct `<dns1>`,`<dns2>` are your deployment's
     documented management DNS servers, not guessed addresses:

     ```powershell
     Set-DnsClientServerAddress -InterfaceAlias '<ManagementAdapter>' -ServerAddresses '<dns1>','<dns2>'
     ```

     To restore the live configuration, use the recorded values from `$dnsSnapshot`:

     ```powershell
     Set-DnsClientServerAddress -InterfaceAlias '<ManagementAdapter>' -ServerAddresses '<originalDns1>','<originalDns2>'
     ```

     Do not use a blind reset or leave the management adapter without a restorable
     configuration.

   - If the configured server is correct but internal-only, add a forwarder on that DNS
     server to a resolver that can answer external queries. This change is made on the DNS
     server, not on the Azure Local node, so coordinate with whoever owns that server.
   - If the server resolves internal names but returns nothing for the external name, an
     internal-only or split-horizon DNS zone may be shadowing external resolution; add a
     forwarder or otherwise enable external resolution as above.
   - Confirm that DNS traffic on port 53 from the nodes to the DNS servers is not blocked
     by a firewall.

4. If the approved cluster design intentionally routes outbound traffic through a
   WinHTTP proxy, confirm the approved proxy endpoint and bypass list with the platform
   owner before changing any node. A proxy is node-wide system configuration, and this
   check skips the test for every node and reports success when the machine that runs it
   has a proxy (`netsh winhttp show advproxy` reports a `Proxy` value). Do not configure a proxy
   only to turn this check green.

   Capture the current state on every node before applying the approved setting:

   ```powershell
   netsh winhttp show proxy
   ```

   Apply the proxy through the customer's approved Azure Local proxy procedure. After
   the change, verify the proxy can resolve and reach the required cloud endpoints.

   Rollback depends on the captured prior state:

   ```powershell
   # Use only when the captured prior state was Direct access (no proxy server).
   netsh winhttp reset proxy

   # If a proxy was already configured, restore its exact captured server and bypass list.
   netsh winhttp set proxy proxy-server="<captured-proxy>" bypass-list="<captured-bypass-list>"
   ```

   **Changes:** sets the WinHTTP proxy for the whole node, which affects all of its
   platform traffic, including Arc and update operations. It changes only the node where
   you apply it. Require the approved-proxy precondition, retain the captured prior state,
   and confirm rollback before applying the change.

Re-pointing a node's DNS client during deployment or add-node work changes only that
node, applies immediately, and is reversed by restoring the previous servers. On an
already-deployed cluster that path is unsupported, so use the upstream DNS server or
forwarder change instead. That change can affect every other system that uses the server,
so coordinate with its owner. No node drain or reboot is required for a supported
deployment-time DNS-client change.

### Pre-deployment environment check

For a deployment that spans multiple sites or clusters, validate the intended DNS-server
list on each pre-deployment host before the deployment starts. This is a read-only
environment gate: it catches a site with stale imaging or a different DNS list before the
same forwarder problem is repeated cluster by cluster.

```powershell
$intendedDnsServers = @('<dns1>', '<dns2>') | Sort-Object -Unique
$upAliases = @(Get-NetAdapter -ErrorAction SilentlyContinue |
    Where-Object Status -eq 'Up' |
    Select-Object -ExpandProperty Name)
$currentDnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
    Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
    ForEach-Object { $_.ServerAddresses } |
    Sort-Object -Unique)

[pscustomobject]@{
    IntendedDnsServers = $intendedDnsServers -join ', '
    CurrentDnsServers  = $currentDnsServers -join ', '
    MissingFromHost    = @($intendedDnsServers | Where-Object { $_ -notin $currentDnsServers }) -join ', '
    UnexpectedOnHost   = @($currentDnsServers | Where-Object { $_ -notin $intendedDnsServers }) -join ', '
}
```

An empty `MissingFromHost` and `UnexpectedOnHost` value means the host matches the
documented list at this point in time; it does not replace the per-node validator run
after deployment.

## Verify the fix

Re-run the pre-update health check so a fresh result file is written, and fresh Event ID
17205 entries on the node that runs it:

```powershell
Invoke-SolutionUpdatePrecheck -SystemHealth
Get-SolutionUpdateEnvironment | Format-List HealthState, HealthCheckDate
```

Confirm `HealthState` is `Success` (not `Failure`) with a current `HealthCheckDate`, then
re-read the health-check result (the first query in "Confirm the failure and see where it appears" above): the
check should return no failing rows. You can also confirm the underlying resolution
directly against every configured DNS server on each node. Do not use only the node's
default resolver, because it can hide a configured server that still fails:

```powershell
$externalName = '<source-defined-name-from-the-cloud-table>'
$upAliases = @(Get-NetAdapter |
    Where-Object Status -eq 'Up' |
    Select-Object -ExpandProperty Name)
$dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 |
    Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
    ForEach-Object { $_.ServerAddresses } |
    Sort-Object -Unique)

foreach ($dns in $dnsServers) {
    try {
        $records = @(Resolve-DnsName -Name $externalName -Server $dns `
            -Type A -DnsOnly -ErrorAction Stop | Where-Object { $_.Type -eq 'A' })
        [pscustomobject]@{
            DnsServer = $dns
            Status    = if ($records.Count -gt 0) { 'PASS' } else { 'FAILURE: no A records' }
            Records   = ($records | ForEach-Object IPAddress) -join ', '
        }
    }
    catch {
        [pscustomobject]@{
            DnsServer = $dns
            Status    = 'FAILURE: query failed'
            Records   = $_.Exception.Message
        }
    }
}
```

Every configured server should return one or more A records. If failures remain, re-read
the new `Detail` text: the failure may have moved to a different DNS server or a different
node that needs the same fix.

> **Note:** the cluster-wide `HealthCheckResult` file refreshes only when a full health
> check or `Invoke-SolutionUpdatePrecheck -SystemHealth` runs, not on a targeted per-node
> re-test, so confirm the fix on-node with `Resolve-DnsName` rather than waiting for the next
> health check.

### Imaging validation before deployment

DNS is applied from deployment configuration; it is not a required OEM factory-image
value. On a freshly imaged, not-yet-deployed host, capture the current state so an OEM or
deployment owner can prove whether the image already contains a DNS setting:

```powershell
$upAliases = @(Get-NetAdapter -ErrorAction SilentlyContinue |
    Where-Object Status -eq 'Up' |
    Select-Object -ExpandProperty Name)
Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
    Where-Object { $_.InterfaceAlias -in $upAliases } |
    Select-Object InterfaceAlias, ServerAddresses
```

An empty `ServerAddresses` value on the up adapters is evidence that no DNS server is
currently pinned at this pre-deployment checkpoint. A non-empty value must be explained
or cleared by the imaging owner before deployment applies the intended configuration.
This check does not prove the post-deployment DNS state.

## Glossary

Plain-language definitions of the DNS terms used in this guide. Experienced readers can
skip this section.

- **A record:** the basic DNS record that maps a name (such as `management.azure.com`) to
  an IPv4 address. This check passes only when a configured DNS server returns at least one
  A record for the external name.
- **DNS server / resolver:** the server a node asks to turn a name into an address. Each
  node lists one or more on its network adapters; this check tests each one.
- **Forwarder:** a setting on a DNS server that hands off queries it cannot answer itself
  (such as external or public names) to another resolver that can. An internal-only DNS
  server usually needs a forwarder to resolve external names.
- **Conditional forwarder:** a forwarder that applies only to a specific domain, so a
  server can send just some queries (for example external names) to a particular resolver.
- **Split-horizon (split-brain) DNS:** a setup where the same DNS name resolves differently
  for internal versus external clients. An internal-only zone can shadow an external name,
  so the server answers internal lookups but returns nothing for the public name this check
  asks for.
- **WinHTTP proxy:** a system-level outbound proxy configured on a node. When one is set,
  the node routes outbound traffic through it. When the machine that runs this DNS check
  has one, the check skips the test for every node and reports success.

# Source Articles

- [Troubleshooting AzStackHci_Connectivity_Test_Dns](./Troubleshooting-Connectivity-Test-Dns.md)
- [Management adapter readiness guidance](./Networking/Troubleshoot-Network-Test-ManagementAdapterReadiness.md)
