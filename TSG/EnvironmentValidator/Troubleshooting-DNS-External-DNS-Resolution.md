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

The direct DNS checks in this guide find the name themselves: they read the node's
registration cloud from the Azure Connected Machine agent's configuration file
(`%ProgramData%\AzureConnectedMachineAgent\Config\agentconfig.json`, field `cloud`, the
value `azcmagent show` reports as the cloud) and take the name from this table, so a
sovereign cloud is never tested with the commercial Azure name. If the file doesn't name
one of the four clouds above, they print `EXTERNAL_NAME_UNKNOWN` and test nothing.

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

The supported fix depends on whether this machine is already a deployed cluster member.
Run this check on the affected machine first. This step changes nothing:

```powershell
& {
    try {
        $clusterService = Get-Service -Name ClusSvc -ErrorAction Stop
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoServiceFoundForGivenName*') {
            'NODE_NOT_CLUSTER_MEMBER'
        } else {
            "CLUSTER_STATE_UNKNOWN: the cluster service couldn't be read: $($_.Exception.Message)"
        }
        return
    }
    $clusterDatabase = Test-Path -LiteralPath (Join-Path $env:SystemRoot 'Cluster\CLUSDB')
    if ("$($clusterService.StartType)" -eq 'Disabled' -and -not $clusterDatabase) {
        'NODE_NOT_CLUSTER_MEMBER'
        return
    }
    try {
        $nodeNames = @(Get-ClusterNode -ErrorAction Stop | ForEach-Object { "$($_.Name)" })
    }
    catch {
        "CLUSTER_STATE_UNKNOWN: the cluster's node list couldn't be read (cluster service $($clusterService.StartType), $($clusterService.Status)): $($_.Exception.Message)"
        return
    }
    if ($nodeNames -contains $env:COMPUTERNAME) { 'NODE_IS_CLUSTER_MEMBER' } else { 'NODE_NOT_CLUSTER_MEMBER' }
}
```

| Result | Meaning | Next |
| --- | --- | --- |
| `NODE_NOT_CLUSTER_MEMBER` | The machine is being deployed or added and isn't a cluster member yet: the cluster service isn't installed, or it is disabled and the machine has no cluster database (`%SystemRoot%\Cluster\CLUSDB`), or the cluster's node list doesn't include it. | You may set its management adapter's DNS servers to the ones you'll enter in the deployment configuration: run the [Fast read-only check](#fast-read-only-check), then follow [Remediation](#remediation) step 3, the case for a cluster that isn't deployed yet. Step 3 records the current servers first, so that you can undo the change. |
| `NODE_IS_CLUSTER_MEMBER` | The machine is a member of a deployed cluster. | Don't change its DNS servers to different ones: Azure Local doesn't support changing DNS server settings after deployment ([management-adapter readiness guidance](./Networking/Troubleshoot-Network-Test-ManagementAdapterReadiness.md)). Run the [Fast read-only check](#fast-read-only-check), then follow [Remediation](#remediation): step 3 sets a node back to the servers entered at deployment, and step 4 fixes a DNS server the node already uses correctly. |
| `CLUSTER_STATE_UNKNOWN` | The cluster service couldn't be read, or the cluster's node list couldn't be read: for example the service is stopped, or it is disabled on a machine that still has a cluster database. A machine in this state can still be a cluster member. | Change nothing. On another node of the cluster, run `Get-ClusterNode`: if it lists this machine, follow the `NODE_IS_CLUSTER_MEMBER` row. If it doesn't, or there is no other node, contact Microsoft support with this output before you change this machine's DNS servers. |

> **Do not guess DNS server IP addresses.** If you do not have the deployment's intended
> DNS servers, stop and involve the network or DNS owner. Changing the management adapter
> can also interrupt the current remote session, so use local console or out-of-band access,
> or confirm an alternate management path, before applying a node-side change.

### Fast read-only check

Run this check on a node to test, as the validator does, every DNS server configured on an
adapter that is up. It finds the external name for the node's registration cloud (see the
table in the [Overview](#overview)) and asks each server for its A record. This step
changes nothing:

```powershell
& {
    $cloud = ''
    try {
        $agentConfigFile = Join-Path $env:ProgramData 'AzureConnectedMachineAgent\Config\agentconfig.json'
        $cloud = "$((Get-Content -Raw -LiteralPath $agentConfigFile -ErrorAction Stop | ConvertFrom-Json).cloud)"
    }
    catch { }
    $externalName = switch ($cloud) {
        'AzureCloud'        { 'management.azure.com' }
        'AzureUSGovernment' { 'management.usgovcloudapi.net' }
        'AzureChinaCloud'   { 'management.chinacloudapi.cn' }
        'AzureGermanCloud'  { 'management.microsoftazure.de' }
    }
    if (-not $externalName) {
        "EXTERNAL_NAME_UNKNOWN: the Azure Connected Machine agent's configuration reports cloud '$cloud'."
        return
    }
    try {
        $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
        $dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceIndex -in $up } |
            ForEach-Object { $_.ServerAddresses } |
            Where-Object { $_ } |
            Sort-Object -Unique)
    }
    catch {
        "DNS_SERVERS_UNREAD: $($_.Exception.Message)"
        return
    }
    if ($dnsServers.Count -eq 0) {
        'NO_DNS_SERVER_CONFIGURED'
        return
    }
    $rows = @(foreach ($dns in $dnsServers) {
        try {
            $records = @(Resolve-DnsName -Name $externalName -Server $dns -Type A -DnsOnly -ErrorAction Stop |
                Where-Object { $_.Type -eq 'A' })
            [pscustomobject]@{
                DnsServer  = $dns
                Resolution = if ($records.Count -gt 0) { 'A records returned' } else { 'No A records' }
                Detail     = ($records | ForEach-Object IPAddress) -join ', '
            }
        }
        catch {
            [pscustomobject]@{
                DnsServer  = $dns
                Resolution = 'Query failed'
                Detail     = $_.Exception.Message
            }
        }
    })
    $failing = @($rows | Where-Object { $_.Resolution -ne 'A records returned' })
    if ($failing.Count -eq 0) {
        "ALL_SERVERS_RESOLVE: $externalName"
    }
    else {
        "SERVER_NOT_RESOLVING: $(@($failing | ForEach-Object DnsServer) -join ', ')"
    }
    $rows | Format-Table -AutoSize -Wrap | Out-String -Width 200
}
```

| Result | Meaning | Next |
| --- | --- | --- |
| `ALL_SERVERS_RESOLVE` | Every DNS server on the node's up adapters returned at least one A record now. | This node passes. If the health check still shows the failure, run [Verify the fix](#verify-the-fix) on a deployed cluster, or the deployment validation before deployment. |
| `SERVER_NOT_RESOLVING` | The listed servers returned no A record, or the query to them failed. The table shows each server's `Resolution` and `Detail`. | Follow [Remediation](#remediation): step 2 separates a server that answers without the name from a server that can't be queried. |
| `NO_DNS_SERVER_CONFIGURED` | No up adapter has a DNS server, which also fails the check. | Follow [Remediation](#remediation) step 3. |
| `DNS_SERVERS_UNREAD` | The adapters or their DNS servers couldn't be read, so nothing was tested. This isn't evidence that the servers work. | Run the check again in an elevated Windows PowerShell session on the node. If it prints `DNS_SERVERS_UNREAD` again, contact Microsoft support. |
| `EXTERNAL_NAME_UNKNOWN` | The agent's configuration file is missing or doesn't name a registration cloud this check maps to, so nothing was tested. | On a disconnected deployment (cloud `Azure.local` or `AzureStackCloud`) this check doesn't run, so there is nothing to fix. Otherwise run `azcmagent show` and confirm the machine is registered with Azure Arc; if it is and the check still prints `EXTERNAL_NAME_UNKNOWN`, contact Microsoft support. |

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
build: it can be a number such as `0` or a string such as `SUCCESS`. Filter on
`AdditionalData.Status` (`SUCCESS` or `FAILURE`), as the queries in this guide do.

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
  - Queried dns server <DNS server IP> for management.azure.com on AzL-Node-01 (Attempt: 3/3). Result returned 0 A records. Expected at least 1. Error:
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
and only the node that ran the check holds its Event ID 17205 records. Run the block on
one node, as an administrator who can open a remote PowerShell session to every node. It
finds the external name for the cluster's registration cloud as the
[Fast read-only check](#fast-read-only-check) does. This step changes nothing:

```powershell
& {
    $cloud = ''
    try {
        $agentConfigFile = Join-Path $env:ProgramData 'AzureConnectedMachineAgent\Config\agentconfig.json'
        $cloud = "$((Get-Content -Raw -LiteralPath $agentConfigFile -ErrorAction Stop | ConvertFrom-Json).cloud)"
    }
    catch { }
    $externalName = switch ($cloud) {
        'AzureCloud'        { 'management.azure.com' }
        'AzureUSGovernment' { 'management.usgovcloudapi.net' }
        'AzureChinaCloud'   { 'management.chinacloudapi.cn' }
        'AzureGermanCloud'  { 'management.microsoftazure.de' }
    }
    if (-not $externalName) {
        "EXTERNAL_NAME_UNKNOWN: the Azure Connected Machine agent's configuration reports cloud '$cloud'."
        return
    }
    try {
        $clusterNodes = @(Get-ClusterNode -ErrorAction Stop)
    }
    catch {
        "CLUSTER_NODES_UNREAD: $($_.Exception.Message)"
        return
    }
    $probe = {
        param($name)
        $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
        $configured = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceIndex -in $up -and $_.ServerAddresses })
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
    }
    $rows = @()
    $notChecked = @()
    foreach ($clusterNode in $clusterNodes) {
        $node = "$($clusterNode.Name)"
        $reason = ''
        if ("$($clusterNode.State)" -eq 'Down') {
            $reason = 'the cluster reports the node Down'
        }
        else {
            try {
                $nodeRows = @(Invoke-Command -ComputerName $node -ScriptBlock $probe -ArgumentList $externalName -ErrorAction Stop)
                if ($nodeRows.Count -gt 0) { $rows += $nodeRows } else { $reason = 'the node returned no result' }
            }
            catch {
                $reason = $_.Exception.Message
            }
        }
        if ($reason) {
            $notChecked += $node
            $rows += [pscustomobject]@{ PSComputerName = $node; Result = 'NOT_CHECKED'; Adapter = ''; Server = ''; Detail = $reason }
        }
    }
    $failingNodes = @($rows | Where-Object { $_.Result -eq 'FAILING' } | ForEach-Object PSComputerName | Sort-Object -Unique)
    foreach ($node in $notChecked) { "NODE_NOT_CHECKED: $node" }
    if ($failingNodes.Count -gt 0) { "NODES_FAILING: $($failingNodes -join ', ')" }
    if ($failingNodes.Count -eq 0 -and $notChecked.Count -eq 0) { "ALL_NODES_PASS: $externalName" }
    $rows | Sort-Object PSComputerName |
        Format-Table PSComputerName, Result, Adapter, Server, Detail -AutoSize -Wrap |
        Out-String -Width 250
}
```

Each node that answers prints one row for each DNS server on an up adapter. Like the
check, it counts every record a server returns for the A query and tries a server up to
three times, 5 seconds apart, before it reports `FAILING`. A `FAILING` row also shows the
query error, such as a timeout or `DNS name does not exist`, which the check's own
`Detail` leaves out; Remediation step 2 tells the two kinds of failure apart. Like the check, it
tests every node, with or without a proxy: the check skips only when the machine that runs
it has a proxy, and then it skips every node. The first lines are the result:

| Result | Meaning | Next |
| --- | --- | --- |
| `ALL_NODES_PASS` | Every cluster node was checked and resolves the external name through every DNS server on its up adapters now. | If the health-check result still shows the failure, the cause may have cleared since the check ran: run [Verify the fix](#verify-the-fix). |
| `NODES_FAILING` | The listed nodes can't resolve the external name through at least one server (the `FAILING` rows). | Fix those nodes with [Remediation](#remediation). |
| `NODE_NOT_CHECKED` | One line for each node that wasn't checked: the cluster reports it `Down`, it couldn't be reached with remote PowerShell, or its adapters couldn't be read. Its `NOT_CHECKED` row in the table gives the reason. This isn't evidence that the node passes or fails, and `ALL_NODES_PASS` is never printed while any node is unchecked. | Bring a `Down` node back up, or run the [Fast read-only check](#fast-read-only-check) in a session on each listed node. These lines can appear together with `NODES_FAILING`. |
| `CLUSTER_NODES_UNREAD` | The cluster's node list couldn't be read, so no node was checked. | Run the block on a node where the cluster service is running, or run the [Fast read-only check](#fast-read-only-check) on each node. |
| `EXTERNAL_NAME_UNKNOWN` | The agent didn't report a registration cloud this check maps to, so nothing was tested. | See the same row in the [Fast read-only check](#fast-read-only-check) results. |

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
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport.json` and `.xml`, and a log, `AzStackHciEnvironmentChecker.log`, in the same folder. A run that reaches its last validator step renames them with a `_<yyyyMMdd-HHmmss>` suffix. A run in which this check fails stops before that step, so its files keep the plain names, and the newest renamed files are from an earlier run. Until a run reaches that step, later runs write to the same files: the log keeps every run's lines, each with its time, and the report keeps each check's records from the newest run that ran it, so a renamed set can hold more than one health check. The JSON holds the check's record under `DNS`, with its `Name`, `Status` and `AdditionalData.Detail`. The log has a line tagged `[Test-ExternalDnsResolution]` for each node and DNS server, naming the server queried, the external name, the node, the attempt and the records returned. The block in [Search the Environment Checker files](#search-the-environment-checker-files) lists these files and the lines that name the check. |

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
cannot resolve external names. If the node's DNS servers differ from the ones entered at
deployment, or it has none, set them back (step 3). If the node already uses the
deployment's servers, don't replace them: make the configured server resolve the external
name by adding an external-resolving forwarder or correcting its firewall path (step 4).
Before deployment, set the servers you'll enter in the deployment configuration (step 3).
The steps below confirm which server is failing and which path applies, each by the result it prints.

_New to any DNS term used here (A record, forwarder, split-horizon, WinHTTP proxy)? See
the [Glossary](#glossary) at the end of this guide._

### Step 1: List the node's DNS servers

List the DNS servers currently configured on the affected node's up adapters. This
step changes nothing:

```powershell
& {
    $upAliases = @(Get-NetAdapter -ErrorAction Stop |
        Where-Object Status -eq 'Up' |
        Select-Object -ExpandProperty Name)
    Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
        Where-Object { $_.InterfaceAlias -in $upAliases -and $_.ServerAddresses } |
        Select-Object InterfaceAlias, @{ n = 'DnsServers'; e = { $_.ServerAddresses -join ', ' } }
}
```

### Step 2: Separate reachability from name resolution

Separate DNS-server reachability from name resolution. For each DNS server on an up
adapter, the block reports `Tcp53Reachability`, whether a TCP connection to port 53 succeeded (information only),
and `Resolution`, the actual A-record result, which is what this check tests. Do not
treat a server that can't be queried and a server that answers with no A records as the
same failure. The block finds the external name as the
[Fast read-only check](#fast-read-only-check) does. This step changes nothing:

```powershell
& {
    $cloud = ''
    try {
        $agentConfigFile = Join-Path $env:ProgramData 'AzureConnectedMachineAgent\Config\agentconfig.json'
        $cloud = "$((Get-Content -Raw -LiteralPath $agentConfigFile -ErrorAction Stop | ConvertFrom-Json).cloud)"
    }
    catch { }
    $externalName = switch ($cloud) {
        'AzureCloud'        { 'management.azure.com' }
        'AzureUSGovernment' { 'management.usgovcloudapi.net' }
        'AzureChinaCloud'   { 'management.chinacloudapi.cn' }
        'AzureGermanCloud'  { 'management.microsoftazure.de' }
    }
    if (-not $externalName) {
        "EXTERNAL_NAME_UNKNOWN: the Azure Connected Machine agent's configuration reports cloud '$cloud'."
        return
    }
    try {
        $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
        $dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceIndex -in $up } |
            ForEach-Object { $_.ServerAddresses } |
            Where-Object { $_ } |
            Sort-Object -Unique)
    }
    catch {
        "DNS_SERVERS_UNREAD: $($_.Exception.Message)"
        return
    }
    if ($dnsServers.Count -eq 0) {
        'NO_DNS_SERVER_CONFIGURED'
        return
    }
    $rows = @(foreach ($dns in $dnsServers) {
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
            $errorId = $_.FullyQualifiedErrorId
            $code = if ($_.Exception -is [ComponentModel.Win32Exception]) { $_.Exception.NativeErrorCode }
            if ($errorId -like 'DNS_ERROR_RCODE_NAME_ERROR*') {
                $resolution = 'Name does not exist'
                $detail = "The server answered that $externalName does not exist (NXDOMAIN)."
            } elseif ($code -eq 9002 -or $errorId -like '*RCODE_SERVER_FAILURE*') {
                $resolution = 'Server failure'
                $detail = "The server answered SERVFAIL: $($_.Exception.Message)"
            } elseif ($code -eq 9005 -or $errorId -like '*RCODE_REFUSED*') {
                $resolution = 'Refused'
                $detail = "The server answered REFUSED: $($_.Exception.Message)"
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
    })
    $noName = @($rows | Where-Object { $_.Resolution -in 'No A records', 'Name does not exist' })
    $serverError = @($rows | Where-Object { $_.Resolution -in 'Server failure', 'Refused' })
    $queryFailed = @($rows | Where-Object { $_.Resolution -eq 'Query failed' })
    if ($noName.Count -gt 0) { "SERVER_ANSWERS_WITHOUT_NAME: $(@($noName | ForEach-Object DnsServer) -join ', ')" }
    if ($serverError.Count -gt 0) { "SERVER_ANSWERS_WITH_ERROR: $(@($serverError | ForEach-Object DnsServer) -join ', ')" }
    if ($queryFailed.Count -gt 0) { "SERVER_QUERY_FAILED: $(@($queryFailed | ForEach-Object DnsServer) -join ', ')" }
    if ($noName.Count -eq 0 -and $serverError.Count -eq 0 -and $queryFailed.Count -eq 0) { "ALL_SERVERS_RESOLVE: $externalName" }
    $rows | Format-Table -AutoSize -Wrap | Out-String -Width 200
}
```

The first lines are the result. `SERVER_ANSWERS_WITHOUT_NAME`, `SERVER_ANSWERS_WITH_ERROR`,
and `SERVER_QUERY_FAILED` can appear together when different servers fail in different ways:

| Result | Meaning | Next |
| --- | --- | --- |
| `ALL_SERVERS_RESOLVE` | Every server returned A records, whatever `Tcp53Reachability` shows. | This node passes; continue with [Verify the fix](#verify-the-fix) (before deployment, with the deployment validation). |
| `SERVER_ANSWERS_WITHOUT_NAME` | The listed servers answered but returned no A record (`No A records`) or said the name doesn't exist (`Name does not exist`). | Step 3 decides whether the node uses the deployment's servers; if it does, the server's owner traces where the answer comes from and fixes it (step 4). |
| `SERVER_ANSWERS_WITH_ERROR` | The listed servers answered, with an error instead of the name. `Server failure` (SERVFAIL) means the server couldn't complete the lookup through its forwarders or root hints. `Refused` (REFUSED) means the server doesn't allow recursive lookups for the node. The path to the server works. | Step 3 decides whether the node uses the deployment's servers; if it does, the server's owner fixes its forwarders, root hints, or recursion settings (step 4). |
| `SERVER_QUERY_FAILED` | The query to the listed servers failed. This points first to routing, firewall, service availability, or a timeout on the path to that server; it is not evidence that the server answered and returned zero A records. | Go to step 3 first: a stale or wrong DNS server address on the node also times out. If step 3 confirms the node should use that server, have the owner of the path to it check it (step 4, `SERVER_QUERY_FAILED`), then run this step once more. If it still prints `SERVER_QUERY_FAILED` for that server, contact Microsoft support with this output. |
| `NO_DNS_SERVER_CONFIGURED` | No up adapter has a DNS server. | Step 3. |
| `DNS_SERVERS_UNREAD` | The adapters or their DNS servers couldn't be read, so nothing was tested. | Run the step again in an elevated Windows PowerShell session; if it prints `DNS_SERVERS_UNREAD` again, contact Microsoft support. |
| `EXTERNAL_NAME_UNKNOWN` | The agent didn't report a registration cloud this check maps to, so nothing was tested. | See the same row in the [Fast read-only check](#fast-read-only-check) results. |

The name lookup here, like the Environment Checker's check, is sent over UDP port 53. A
server can answer over UDP while a TCP connection to port 53 fails, so `Tcp53Reachability` is
information only; don't change DNS based on that field alone. `Unreachable` with
`A records returned` is healthy for this check; it only means the TCP connection to port 53
didn't succeed, either because something on the path blocks it or because the server doesn't
accept DNS over TCP. Keep both fields in the incident record.

### Step 3: Set the node back to the deployment's DNS servers

Set the node back to the deployment's DNS servers, only if it differs from them.
Compare the management adapter's servers from step 1 with the DNS servers entered when
the cluster was deployed (the healthy nodes use the same ones). Azure Local doesn't
support changing a node's DNS servers after deployment, so set a node back to the
deployment's servers, never to different ones.

Identify the management adapter, the up adapter whose IPv4 address is the node's
management IP. This step changes nothing:

```powershell
Get-NetIPConfiguration -ErrorAction Stop | Where-Object { $_.IPv4Address } |
    Select-Object InterfaceAlias, @{ n = 'IPv4'; e = { $_.IPv4Address.IPAddress -join ', ' } }
```

Before any change, record the current DNS servers of every adapter, including an
adapter that has none, and whether each list was set by hand (`static`) or supplied
automatically (`automatic`). The block saves the record to
`dns-servers-before-change.json` in your profile folder and never overwrites an earlier
record. It changes no network setting:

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
    try {
        $current = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop | ForEach-Object {
            [pscustomobject]@{
                InterfaceAlias  = $_.InterfaceAlias
                ServerAddresses = [string[]]@($_.ServerAddresses | Where-Object { $_ })
                Source          = & $sourceOf $_.InterfaceIndex
            }
        })
    }
    catch {
        "RECORD_NOT_SAVED: $($_.Exception.Message)"
        return
    }
    if ($current.Count -eq 0) {
        'RECORD_NOT_SAVED: no adapter DNS settings were read.'
        return
    }
    if (Test-Path $recordFile) {
        $savedUtc = (Get-Item $recordFile).LastWriteTimeUtc.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
        "RECORD_ALREADY_EXISTS: $recordFile, saved $savedUtc UTC, not overwritten."
    }
    else {
        try {
            ConvertTo-Json -InputObject $current -Depth 3 | Set-Content -Path $recordFile -Encoding UTF8 -ErrorAction Stop
            "RECORD_SAVED: $recordFile"
        }
        catch {
            "RECORD_NOT_SAVED: $($_.Exception.Message)"
            return
        }
    }
    $unknown = @($current | Where-Object { $_.Source -eq 'unknown' } | ForEach-Object InterfaceAlias)
    if ($unknown.Count -gt 0) { "SOURCE_UNKNOWN: $($unknown -join ', ')" }
    $current | Select-Object InterfaceAlias, @{ n = 'ServerAddresses'; e = { $_.ServerAddresses -join ', ' } }, Source |
        Format-Table -AutoSize | Out-String -Width 200
}
```

| Result | Meaning | Next |
| --- | --- | --- |
| `RECORD_SAVED` | The record was saved. | Continue. |
| `RECORD_ALREADY_EXISTS` | A record from an earlier run is kept and wasn't overwritten. | If you have changed nothing since it was saved, keep it: it holds the values to undo. If the compare block already printed `ONE_ADAPTER_CHANGED` for a change made since it was saved, or it is from an earlier fix that is finished, rename that file (for example, add the date and time to its name) and run the block once more; it then prints `RECORD_SAVED`. Keep the renamed files until the fix is confirmed: the first record of a fix is what puts the node back as it was before the fix. |
| `RECORD_NOT_SAVED` | Nothing was recorded. | Don't change anything. Fix the error and run the block once more. If it prints `RECORD_NOT_SAVED` again, don't change the node; contact Microsoft support. |
| `SOURCE_UNKNOWN` | The listed adapters' source couldn't be read, so the undo block can't put them back. This line can appear with any result above. | Don't change a listed adapter. |

Changing the management adapter can interrupt the remote PowerShell session. Use local
console or out-of-band access, or confirm an alternate management path, before applying
the new values.

With the network or DNS owner, decide which case applies, using the step 2 result and
the DNS servers entered at deployment. Change one adapter per record: change an adapter
only after the record block printed `RECORD_SAVED`, or a `RECORD_ALREADY_EXISTS` you kept
because nothing changed since it was saved. More than one case below can apply to a node,
and a case can apply to more than one adapter; make those changes one at a time:

- **The management adapter has no DNS server, or servers that differ from the ones
  entered at deployment.** Setting this node back to the deployment's servers is the
  fix: use the management adapter block below.
- **A failing server from step 2 is on an adapter other than the management adapter,
  and the network owner confirms that it shouldn't be there.** Deployment sets DNS
  servers on the management adapter only: use the other-adapter block below.
- **The management adapter already has the servers entered at deployment, and step 2
  shows one of them failing.** Don't replace it with a different server, and leave the
  node unchanged. Fix that DNS server instead (step 4). If the server itself must be
  replaced, open a Microsoft support case before you change any node.
- **The cluster isn't deployed yet** (the readiness check before deployment). Set the
  servers you'll enter in the deployment configuration with the management adapter
  block below, and afterwards confirm with step 2 and by running the deployment
  validation again, not with [Verify the fix](#verify-the-fix), which applies to a
  deployed cluster.

**Stop here and confirm.** Only in the first or last case: the network or DNS owner gives
you the DNS servers entered at deployment (before deployment, the ones you'll enter in
the deployment configuration). Put them in place of `<dns1>`,`<dns2>` and the management
adapter you identified above in place of `<ManagementAdapter>`. Done when the block
below completes without an error and the compare block after it prints
`ONE_ADAPTER_CHANGED` with the management adapter.

**Changes:** replaces the DNS servers on this node's management adapter. It applies at
once to every name lookup on the node, including Active Directory and cluster name
resolution, with no reboot. Other adapters, running VMs, and the other nodes are not
affected.

```powershell
Set-DnsClientServerAddress -InterfaceAlias '<ManagementAdapter>' -ServerAddresses '<dns1>','<dns2>' -ErrorAction Stop
```

**Stop here and confirm.** Only in the second case: replace `<Adapter>` with the name of
the adapter that holds the server the network owner confirmed shouldn't be there. The
block removes only servers set by hand; a server supplied automatically comes from that
network's DHCP server and must be fixed there. Done when the block below completes
without an error and the compare block after it prints `ONE_ADAPTER_CHANGED` with that
adapter.

**Changes:** removes the DNS servers set by hand on that adapter only, which then uses
servers supplied automatically, if any. It applies immediately, with no reboot. The
undo block below puts the recorded servers back.

```powershell
Get-DnsClientServerAddress -InterfaceAlias '<Adapter>' -AddressFamily IPv4 -ErrorAction Stop |
    Set-DnsClientServerAddress -ResetServerAddresses -ErrorAction Stop
```

Compare every adapter with the record. An adapter recorded as `static` must have the
same source and the same servers in the same order. An adapter recorded as `automatic`
only has to still be automatic, because its servers come from the network. The first
line is the result, and one line per adapter follows. This step changes nothing:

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
    try {
        $record = @(Get-Content -Path $recordFile -Raw -ErrorAction Stop | ConvertFrom-Json)
    }
    catch {
        "RECORD_UNREAD: $($_.Exception.Message)"
        return
    }
    $lines = @(foreach ($r in @($record | ForEach-Object { $_ })) {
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
        [pscustomobject]@{
            State = $state
            Text  = '{0,-8} {1}: recorded {2} [{3}], now {4} [{5}]' -f $state, $r.InterfaceAlias, $r.Source, $was, $src, $is
            Alias = $r.InterfaceAlias
        }
    })
    if ($lines.Count -eq 0) {
        'RECORD_EMPTY: the record lists no adapter, so nothing was compared.'
        return
    }
    $changed = @($lines | Where-Object { $_.State -eq 'CHANGED' })
    $other = @($lines | Where-Object { $_.State -in 'MISSING', 'UNKNOWN' })
    if ($other.Count -eq 0 -and $changed.Count -eq 0) {
        'NO_ADAPTER_CHANGED'
    } elseif ($other.Count -eq 0 -and $changed.Count -eq 1) {
        "ONE_ADAPTER_CHANGED: $($changed[0].Alias)"
    } else {
        "ADAPTERS_DIFFER: $(@($changed + $other | ForEach-Object Alias) -join ', ')"
    }
    $lines | ForEach-Object Text
}
```

| Result | Meaning | Next |
| --- | --- | --- |
| `ONE_ADAPTER_CHANGED` | Only the named adapter differs from the record. | Check that the named adapter is the one you meant to change and that its new DNS servers are the ones you meant to set. If either is not, stop and undo the change as below. If both are, and another adapter still needs a change, rename the record and run the record block once more (see `RECORD_ALREADY_EXISTS` above) before you change it; otherwise confirm the fix with step 2 and [Verify the fix](#verify-the-fix) (before deployment, with step 2 and the deployment validation). If domain or cluster name lookups start to fail, undo the change as below. |
| `NO_ADAPTER_CHANGED` | Every adapter matches the record. | Before a change, this is expected. After a change, the change didn't apply: read the error from the change block. After an undo, the node is back to the newest record. If the fix used more than one record, changes made before that record are still in place; see the note after the undo block. |
| `ADAPTERS_DIFFER` | More than one adapter changed, or an adapter is missing (`MISSING`) or its source can't be read (`UNKNOWN`). | Stop and undo the change as below. |
| `RECORD_EMPTY` | The record file was read but lists no adapter, so nothing was compared. This doesn't confirm a change or an undo. | Don't make another change. If you already changed an adapter, set it by hand to the servers the record block printed before the change, and contact Microsoft support. |
| `RECORD_UNREAD` | The record file couldn't be read, so nothing was compared. | Don't make another change. The block reads `dns-servers-before-change.json` in the profile folder of the account that saved it, so run the block once more as that account. If it prints `RECORD_UNREAD` again, contact Microsoft support. |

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
    try {
        $record = @(Get-Content -Path $recordFile -Raw -ErrorAction Stop | ConvertFrom-Json)
    }
    catch {
        "RECORD_UNREAD: $($_.Exception.Message)"
        return
    }
    $recorded = @($record | ForEach-Object { $_ })
    if ($recorded.Count -eq 0) {
        'RECORD_EMPTY: the record lists no adapter, so nothing was restored.'
        return
    }
    foreach ($r in $recorded) {
        $now = Get-DnsClientServerAddress -InterfaceAlias $r.InterfaceAlias -AddressFamily IPv4 -ErrorAction SilentlyContinue
        if (-not $now) { "NOT_RESTORED: $($r.InterfaceAlias): adapter not found."; continue }
        $src = & $sourceOf $now.InterfaceIndex
        $was = @($r.ServerAddresses | Where-Object { $_ })
        $sameList = (@($now.ServerAddresses | Where-Object { $_ }) -join ',') -eq ($was -join ',')
        if ($r.Source -eq 'unknown' -or $src -eq 'unknown') {
            if ($sameList) { continue }
            "NOT_RESTORED: $($r.InterfaceAlias): source unknown. Recorded: $($r.Source) [$($was -join ', ')]"
            continue
        }
        if ($r.Source -eq $src -and ($src -eq 'automatic' -or $sameList)) { continue }
        try {
            if ($r.Source -eq 'static') {
                $now | Set-DnsClientServerAddress -ServerAddresses $was -ErrorAction Stop
            } else {
                $now | Set-DnsClientServerAddress -ResetServerAddresses -ErrorAction Stop
            }
            "RESTORED: $($r.InterfaceAlias) to $($r.Source) [$($was -join ', ')]"
        }
        catch {
            "NOT_RESTORED: $($r.InterfaceAlias): $($_.Exception.Message)"
        }
    }
}
```

Each adapter it changed prints `RESTORED`, and an adapter it couldn't put back prints
`NOT_RESTORED` with the reason; an adapter that already matched prints nothing.
`RECORD_EMPTY` means the record lists no adapter, so nothing was restored; follow its row
in the compare table above. Then run the compare block again: it must print
`NO_ADAPTER_CHANGED`. If it prints
`ONE_ADAPTER_CHANGED` or `ADAPTERS_DIFFER`, or the undo printed `NOT_RESTORED`, set
that adapter by hand to the recorded servers and contact Microsoft support.

The undo block puts back only the servers in the newest record, `dns-servers-before-change.json`.
If the fix used more than one record (you renamed a record to change another adapter), it doesn't
take back the changes made before that record. To put the node back as it was before the fix,
rename `dns-servers-before-change.json` aside, give the first record of the fix the name
`dns-servers-before-change.json`, and run the undo block and the compare block again. The compare
block must then print `NO_ADAPTER_CHANGED`.

### Step 4: Fix the DNS server or the path to it

**Operator action.** When step 2 printed `SERVER_ANSWERS_WITHOUT_NAME`,
`SERVER_ANSWERS_WITH_ERROR`, or `SERVER_QUERY_FAILED` for a server that step 3
confirmed the node should use, the owner of
that DNS server, or of the firewall between the nodes and it, makes the fix from their own
management machine, on that server or on the network firewall, not on the Azure Local
node. Choose the fix by the result, as below. Done when step 2, run again on each affected
node, prints `ALL_SERVERS_RESOLVE`.

- `SERVER_ANSWERS_WITHOUT_NAME`: the answer can come from a zone the server hosts for
  the external name, such as a split-horizon zone or a private root zone, with no A record
  for it. It can also come from the server's forwarders or conditional forwarders, or
  from its cache, so the answer alone doesn't prove the server hosts such a zone. Trace
  where the answer comes from: check the server's zones, conditional forwarders, and
  forwarders for the name, and clear the server's cache for it before you query again.
  Only when a zone on that server shadows the name, correct or remove that zone, so the
  server resolves the name through a forwarder or conditional forwarder to a resolver that
  can answer external queries. If the answer comes from a forwarder, have that
  resolver's owner fix it there instead.
- `SERVER_ANSWERS_WITH_ERROR`, `Server failure` (SERVFAIL): the server can't complete the
  lookup through its forwarders or root hints. Confirm that its forwarders answer external
  queries and that the server can reach them, or the root servers, through the firewall.
- `SERVER_ANSWERS_WITH_ERROR`, `Refused` (REFUSED): the server doesn't allow recursive
  lookups for the nodes. Allow recursion for the nodes' addresses on that server.
- `SERVER_QUERY_FAILED`: confirm that a firewall or route doesn't block DNS traffic
  from the nodes to the DNS server, and that the DNS service on that server is running.
  UDP port 53 is required; TCP port 53 is used for responses too large for UDP. If the
  path is open and the service runs, check the server's forwarders as well: when they
  don't answer, a server with default settings sends its server failure answer only after
  about 11.5 seconds
  ([Forwarders resolution timeouts](https://learn.microsoft.com/troubleshoot/windows-server/networking/forwarders-resolution-timeouts)),
  and step 2 stops waiting before then, so it shows a timeout instead of `Server failure`.

A server that differs from the ones entered at deployment, or a stale server on another
adapter, is changed on the node as step 3 describes, not here. If step 2 still prints
the same result after the owner's change, give the owner the new step 2 output and the
`Detail` from the health check, and contact Microsoft support if the owner finds nothing
to change.

### Step 5: Record the proxy settings

If the cluster's deployment design routes outbound traffic through a proxy, record each
node's current WinHTTP proxy settings. A proxy changes only whether this check runs: when
the machine that runs it has a proxy (`netsh winhttp show advproxy` reports a `Proxy`
value), the check skips the test for every node and reports success. Run this on each
node. This step changes nothing:

```powershell
& {
    $advproxy = @(netsh winhttp show advproxy 2>&1)
    if ($LASTEXITCODE -ne 0) {
        "ADVPROXY_UNREAD: $($advproxy -join ' ')"
    } elseif (($advproxy -join "`n") -match '"Proxy"\s*:\s*"([^"]+)"') {
        "WINHTTP_PROXY_SET: $($Matches[1])"
    } else {
        'WINHTTP_PROXY_NOT_SET'
    }
    netsh winhttp show proxy
    $advproxy
    $perUser = (Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\CurrentVersion\Internet Settings' -ErrorAction SilentlyContinue).ProxySettingsPerUser
    if ($null -eq $perUser) { 'ProxySettingsPerUser: not set' } else { "ProxySettingsPerUser: $perUser" }
}
```

The first line is the result: `WINHTTP_PROXY_SET` with the proxy, `WINHTTP_PROXY_NOT_SET`,
or `ADVPROXY_UNREAD` when `netsh` couldn't read the setting (then the node's proxy state
is unknown; read the error, run it once more, and if it prints `ADVPROXY_UNREAD` again, read the proxy with `netsh winhttp show advproxy` by hand). Keep the output with your change record.

### Step 6: Don't add a proxy to pass the check

**Stop here and confirm.** A missing proxy does not cause this failure, and adding a
proxy only makes this check skip, so it hides a DNS problem rather than fixing it. Fix
DNS with steps 1 to 4. Don't configure a proxy only to turn this check green, and don't
configure the host proxy by hand: the Azure Local
[proxy requirements](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#proxy-requirements)
say that since Azure Local 2506 the host proxy isn't configured manually, because Arc
registration sets it across WinINET, WinHTTP and the environment variables. The
deployment owner confirms whether the deployment design uses a proxy. Done when the
deployment owner has confirmed whether the design uses a proxy, and, if it does, step 5
prints `WINHTTP_PROXY_SET` on every node.

Only when the design uses a proxy and step 5 printed `WINHTTP_PROXY_NOT_SET` on a node:

- On Azure Local 2610 or later, use `Update-AzureLocalProxy` as described in
  [Update proxy settings](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings).
  It updates the proxy on the machines and Azure Arc resource bridge together.
- On earlier versions, open a Microsoft support case.

### Scope of the changes

Setting a node's DNS client back to the deployment's servers, or before deployment to the
servers you'll enter, changes only that node and applies immediately, and the undo block in
step 3 puts back the servers in the newest record (see step 3 for a fix that used more than one
record). Changing an upstream DNS server or forwarder can
affect every other system that uses the server, so coordinate with its owner. No node
drain or reboot is required for a DNS-client change.

### Pre-deployment environment check

For a deployment that spans multiple sites or clusters, validate the intended DNS-server
list on each pre-deployment host before the deployment starts. This read-only environment
gate catches a site with stale imaging or a different DNS list before the same forwarder
problem is repeated cluster by cluster.

**Stop here and confirm.** The deployment owner gives you the DNS servers that will be
entered in the deployment configuration. Put them in place of `<dns1>` and `<dns2>` in the
block below and run it on each host; it prints `HOST_DNS_MATCHES_INTENDED` when the host's
up adapters use exactly those servers. This step changes nothing:

```powershell
& {
    $intendedDnsServers = @('<dns1>', '<dns2>' | Sort-Object -Unique)
    try {
        $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
        $currentDnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceIndex -in $up } |
            ForEach-Object { $_.ServerAddresses } |
            Where-Object { $_ } |
            Sort-Object -Unique)
    }
    catch {
        "DNS_SERVERS_UNREAD: $($_.Exception.Message)"
        return
    }
    $missing = @($intendedDnsServers | Where-Object { $_ -notin $currentDnsServers })
    $unexpected = @($currentDnsServers | Where-Object { $_ -notin $intendedDnsServers })
    if ($missing.Count -eq 0 -and $unexpected.Count -eq 0) {
        'HOST_DNS_MATCHES_INTENDED'
    } else {
        "HOST_DNS_DIFFERS: missing [$($missing -join ', ')], unexpected [$($unexpected -join ', ')]"
    }
    "Intended: $($intendedDnsServers -join ', ')"
    "Current:  $($currentDnsServers -join ', ')"
}
```

| Result | Meaning | Next |
| --- | --- | --- |
| `HOST_DNS_MATCHES_INTENDED` | The host's up adapters use exactly the intended servers now. | Continue the deployment. This doesn't replace the validator run on each node after deployment. |
| `HOST_DNS_DIFFERS` | The host is missing an intended server or has an unexpected one. | Set the host's management adapter as [Step 3](#step-3-set-the-node-back-to-the-deployments-dns-servers) describes for a cluster that isn't deployed yet, or have the imaging owner remove the pinned value, then run this block once more. If it still prints `HOST_DNS_DIFFERS`, don't start the deployment until the owner has resolved the difference. |
| `DNS_SERVERS_UNREAD` | The adapters couldn't be read, so nothing was compared. | Run the block once more in an elevated Windows PowerShell session. If it prints `DNS_SERVERS_UNREAD` again, contact Microsoft support. |

## Verify the fix

Re-run the system health check and read this check's result from it. Paste or run the
whole block below at once, on any node. It starts the check with
`Invoke-SolutionUpdatePrecheck -SystemHealth`, which returns as soon as the check starts,
so the block then waits: every 30 seconds it reads `Get-SolutionUpdateEnvironment` until
`HealthState` is `Success`, `Warning` or `Failure` with a `HealthCheckDate` later than the
start time, for at most 45 minutes. The check itself takes several minutes, depending on
cluster size. Then the block reads the result file that this run wrote to the `System`
folder on the infrastructure share and prints one verdict for this check:

```powershell
& {
    $ic = [Globalization.CultureInfo]::InvariantCulture
    $names = 'AzStackHci_DNS_ExternalDnsResolution', 'AzStackHci_DNS_Test_External_Hostname_Resolution'
    $current = @(Get-SolutionUpdateEnvironment -ErrorAction Stop)[0]
    if ("$($current.HealthState)" -eq 'InProgress') {
        Write-Output 'ALREADY_RUNNING: a health check is already running, so this block started nothing.'
        return
    }
    $startUtc = (Get-Date).ToUniversalTime()
    Write-Output ('Started (UTC): ' + $startUtc.ToString('yyyy-MM-dd HH:mm:ss', $ic))
    Invoke-SolutionUpdatePrecheck -SystemHealth -ErrorAction Stop | Out-Null
    $finished = $false
    do {
        Start-Sleep -Seconds 30
        $current = @(Get-SolutionUpdateEnvironment -ErrorAction SilentlyContinue)[0]
        $state = "$($current.HealthState)"
        $finished = $state -in 'Success', 'Warning', 'Failure' -and $current.HealthCheckDate.ToUniversalTime() -gt $startUtc
    } until ($finished -or $state -eq 'Error' -or (Get-Date).ToUniversalTime() -gt $startUtc.AddMinutes(45))
    if (-not $finished) {
        Write-Output "NOT_FINISHED: no new result yet. HealthState is '$state'."
        return
    }
    Write-Output ('FINISHED: HealthState {0} at {1} UTC.' -f $state, $current.HealthCheckDate.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $ic))
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
    $latest = $null
    if ($base) {
        $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
            Sort-Object LastWriteTime -Descending | Select-Object -First 1
    }
    if (-not $latest -or $latest.LastWriteTimeUtc -le $startUtc) {
        Write-Output 'NO_RESULT_FILE: this node has no result file written by this health check.'
        return
    }
    $records = @((Get-Content $latest.FullName -Raw | ConvertFrom-Json) | Where-Object { $_.Name -in $names })
    $failed = @($records | Where-Object { $_.AdditionalData.Status -ne 'SUCCESS' })
    if ($records.Count -eq 0) {
        Write-Output 'NO_RECORD: this health check has no record for this check.'
    } elseif ($failed.Count -gt 0) {
        Write-Output "STILL_FAILING: $($failed.Count) failing record(s) for this check."
        foreach ($r in $failed) { Write-Output "  $($r.Name): $($r.AdditionalData.Detail)" }
    } else {
        Write-Output "PASSED: $($records.Count) passing record(s) for this check and no failing one."
    }
}
```

The fix is confirmed only when the block prints `PASSED`. The `HealthState` on the
`FINISHED` line covers every check in the run: `Failure` means at least one Critical check
failed, and `Warning` means only Warning checks failed. Neither shows on its own whether
this check passed, so go by the verdict on the next line.

- `STILL_FAILING` lists the failing records: re-read the new `Detail` text, because the
  failure may have moved to a different DNS server or a different node that needs the
  same fix.
- `NO_RECORD` means this run didn't include the check, so it doesn't show whether the fix
  worked. Run the block once more; if it prints `NO_RECORD` again, contact Microsoft
  support.
- `NO_RESULT_FILE` means the run finished but the block found no result file from it on
  this node. Run the block once more on another node; if it prints `NO_RESULT_FILE` there
  too, contact Microsoft support.
- `ALREADY_RUNNING` means a health check was already running, so the block started
  nothing. Run the block again when `(Get-SolutionUpdateEnvironment).HealthState` is no
  longer `InProgress`. If it is still `InProgress` after an hour, contact Microsoft
  support.
- `NOT_FINISHED` means the check had no new result after 45 minutes. If `HealthState` is
  `InProgress`, the check is still running: don't start another one. Run this block again
  once `(Get-SolutionUpdateEnvironment).HealthState` is no longer `InProgress`; if it is
  still `InProgress` an hour after the `Started (UTC)` time, or the block prints
  `NOT_FINISHED` a second time, contact Microsoft support. If it is `Error`, the health check couldn't run or
  its result couldn't be read: contact Microsoft support. Otherwise the check either ended
  without writing a result or is waiting for another operation on the cluster, such as an
  update that is installing; if no other operation is running, contact Microsoft support.
- If the block stops with an error after the `Started (UTC)` line, the health check didn't
  start. Read the error, and if it names another operation that is running, run the block
  again after that operation finishes.

You can also confirm the underlying resolution directly against every configured DNS
server on each node: run the [Fast read-only check](#fast-read-only-check) block, repeated
here, on each node. Do not use only the node's default resolver, because it can hide a
configured server that still fails. This step changes nothing:

```powershell
& {
    $cloud = ''
    try {
        $agentConfigFile = Join-Path $env:ProgramData 'AzureConnectedMachineAgent\Config\agentconfig.json'
        $cloud = "$((Get-Content -Raw -LiteralPath $agentConfigFile -ErrorAction Stop | ConvertFrom-Json).cloud)"
    }
    catch { }
    $externalName = switch ($cloud) {
        'AzureCloud'        { 'management.azure.com' }
        'AzureUSGovernment' { 'management.usgovcloudapi.net' }
        'AzureChinaCloud'   { 'management.chinacloudapi.cn' }
        'AzureGermanCloud'  { 'management.microsoftazure.de' }
    }
    if (-not $externalName) {
        "EXTERNAL_NAME_UNKNOWN: the Azure Connected Machine agent's configuration reports cloud '$cloud'."
        return
    }
    try {
        $up = @(Get-NetAdapter -ErrorAction Stop | Where-Object Status -eq 'Up' | ForEach-Object ifIndex)
        $dnsServers = @(Get-DnsClientServerAddress -AddressFamily IPv4 -ErrorAction Stop |
            Where-Object { $_.InterfaceIndex -in $up } |
            ForEach-Object { $_.ServerAddresses } |
            Where-Object { $_ } |
            Sort-Object -Unique)
    }
    catch {
        "DNS_SERVERS_UNREAD: $($_.Exception.Message)"
        return
    }
    if ($dnsServers.Count -eq 0) {
        'NO_DNS_SERVER_CONFIGURED'
        return
    }
    $rows = @(foreach ($dns in $dnsServers) {
        try {
            $records = @(Resolve-DnsName -Name $externalName -Server $dns -Type A -DnsOnly -ErrorAction Stop |
                Where-Object { $_.Type -eq 'A' })
            [pscustomobject]@{
                DnsServer  = $dns
                Resolution = if ($records.Count -gt 0) { 'A records returned' } else { 'No A records' }
                Detail     = ($records | ForEach-Object IPAddress) -join ', '
            }
        }
        catch {
            [pscustomobject]@{
                DnsServer  = $dns
                Resolution = 'Query failed'
                Detail     = $_.Exception.Message
            }
        }
    })
    $failing = @($rows | Where-Object { $_.Resolution -ne 'A records returned' })
    if ($failing.Count -eq 0) {
        "ALL_SERVERS_RESOLVE: $externalName"
    }
    else {
        "SERVER_NOT_RESOLVING: $(@($failing | ForEach-Object DnsServer) -join ', ')"
    }
    $rows | Format-Table -AutoSize -Wrap | Out-String -Width 200
}
```

Every node should print `ALL_SERVERS_RESOLVE`. If a node prints `SERVER_NOT_RESOLVING`,
re-read the new `Detail` text: the failure may have moved to a different DNS server or a
different node that needs the same fix. The other results are described in the
[Fast read-only check](#fast-read-only-check) results.

> **Note:** the cluster-wide `HealthCheckResult` file refreshes only when a full health
> check or `Invoke-SolutionUpdatePrecheck -SystemHealth` runs, not on a targeted per-node
> re-test. The per-server block shows only that each server answers now; the fix is
> confirmed only when the health check block above prints `PASSED`.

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
  an IPv4 address. This check asks each configured DNS server for the A record of the
  external name, and passes a server whose response contains any record, including an SOA
  record when the name exists but has no A record. The blocks in this guide that report
  `A records` count only A records, so they report such a server as failing.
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
