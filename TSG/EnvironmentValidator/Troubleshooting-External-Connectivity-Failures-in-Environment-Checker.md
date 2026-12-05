<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "Invoke-AzStackHciConnectivityValidation external endpoint failure"
  }
}
-->

## Table of contents

- [Revision History](#revision-history)
- [Overview](#azstackhci_connectivity_externalconnectivityfailures)
- [Quick fix](#quick-fix)
- [What the validator checks](#what-the-validator-checks)
- [Symptoms](#symptoms)
- [Terms](#terms)
- [Confirm the failure and see where it appears](#confirm-the-failure-and-see-where-it-appears)
- [Collect results from every node](#collect-results-from-every-node)
- [Classify the failure](#classify-the-failure)
- [Examples of failing targets](#examples-of-failing-targets)
- [Mitigation](#mitigation)
- [Verify the fix](#verify-the-fix)
- [Escalation and handoff](#escalation-and-handoff)
- [Prevention](#prevention)
- [Source articles](#source-articles)

# Revision History

| Date | Version | Summary |
| --- | --- | --- |
| 2026-09-30 | 3.0 | Modernized the public article and added emitted-target examples for common failure families. |
| 2026-09-17 | 2.0 | Added current diagnosis, verification, and evidence collection guidance. |

# AzStackHci_Connectivity_ExternalConnectivityFailures

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>External connectivity failures in Environment Checker</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Invoke-AzStackHciConnectivityValidation</code>, including the <code>ValidateConnectivity</code> fabric action</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>Environment Validator / Environment Checker connectivity</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable scenarios</th>
    <td>Deployment, update, scale out, upgrade, and standalone readiness validation</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Set by each target</strong>: most targets are Critical, and some, including some mandatory targets, are Warning or Informational. A failed Critical target keeps the affected deployment, update, scale-out, or upgrade readiness action blocked. For an update, a failed Warning target also blocks it unless the warnings are bypassed, for example with <code>Start-SolutionUpdate -IgnoreWarnings</code>.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Primary owner</th>
    <td>The customer's network, firewall, proxy, or security administrator owns access-control changes. Microsoft support can interpret evidence and identify product-target drift. This is not normally an OEM hardware or firmware issue.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Typical effort</th>
    <td>Allow 15 to 30 minutes to collect evidence from all nodes. Network remediation time depends on the customer's change process.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Customer impact</th>
    <td>Existing local VMs normally continue running, but deployment, updates, Arc services, billing, telemetry, remote support, or workload provisioning can remain blocked or degraded.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Risk summary</th>
    <td>All node commands in this guide are read-only, except <code>Clear-DnsClientCache</code> in Verify the fix, which only empties the node's DNS client cache. Firewall, proxy, TLS-inspection, DNS, or routing changes are shared-infrastructure changes and require the owning team's review and rollback plan.</td>
  </tr>
</table>

> **At a glance**
> - **Fastest safe action:** run the validator on every node, collect the failed target, exception, TCP result, proxy response, and redirect destination, then give that evidence to the network owner.
> - **Workload impact:** the commands in this guide do not drain nodes, restart services, reboot hosts, or interrupt running VMs. The blocked fabric operation remains unavailable until every failed Critical target passes, and an update also stays blocked while a Warning target fails, unless the warnings are bypassed.
> - **Ownership boundary:** this is usually a customer network-control issue. Engage the OEM only if an OEM image or appliance configured the proxy, certificate trust, or network policy. Engage Microsoft support or the Environment Validator product group when the target definition appears stale, moved, or inconsistent with the current manifest.
> - **Do not hardcode an old redirect path:** `https://aka.ms/hciconnectivitytargets` is a short link. Its destination and versioned path can change between releases.

> **Customer-facing status:** One or more Azure Local nodes cannot complete the expected request to a required service endpoint. Existing local workloads normally continue, but while a Critical target fails, the pending deployment or lifecycle action remains blocked, and an update also stays blocked while a Warning target fails, unless the warnings are bypassed. The next step is for the network or proxy owner to review the exact failed destination, emitted port, and any redirect target, then for the cluster administrator to run a fresh validation on every node.

## Quick fix

1. Run the [cluster-wide evidence command](#collect-results-from-every-node).
2. Identify the failed hostname, the node or nodes affected, and the diagnostic branch in the [decision table](#classify-the-failure).
3. Have the network owner apply the narrowest change that permits the required traffic.
4. Run [Verify the fix](#verify-the-fix) in a fresh PowerShell process on every node.

Do not add a broad internet allow rule, disable TLS inspection globally, or bypass the
customer's proxy. The required change should be limited to the exact service endpoint,
protocol, port, source nodes, and current redirect destination.

## What the validator checks

Environment Checker tests Azure Local nodes against a connectivity-target manifest. The
manifest identifies service endpoints, protocols, severity, applicable operations, and
remediation references. A standalone run and a fabric operation use the same underlying
connectivity logic, but the visible result can differ by release and operation.

The validator can run during:

- standalone environment readiness validation;
- deployment;
- update health checks;
- scale out or add-node workflows;
- upgrade.

A target can also be conditional. For example, a target can apply only to a particular
operation, Azure service, Arc Gateway state, or optional workload. Therefore, a target
that exists in the manifest might not appear in every validator run.

### The target list moves with the product

The online manifest is reached through:

```text
https://aka.ms/hciconnectivitytargets
```

As of September 30, 2026, that short link redirects to a versioned file under:

```text
https://azurestackreleases.download.prss.microsoft.com/dbazure/AzureLocal/ConnectivityTargets/10.2610.0.2048/AzStackHciConnectivityTargets-Global.xml
```

Older logs and older versions of this article can show an
`AzureStackHCI/OnRamp/<version>` path instead. That older path is historical evidence,
not a current allow-list value. Always resolve the short link again at the time of the
incident.

Use this read-only command to record the current final URL:

```powershell
$manifestUri = 'https://aka.ms/hciconnectivitytargets'
$response = Invoke-WebRequest -Uri $manifestUri -UseBasicParsing -MaximumRedirection 10
[pscustomobject]@{
    RequestedUri = $manifestUri
    FinalUri     = $response.BaseResponse.ResponseUri.AbsoluteUri
    StatusCode   = [int]$response.StatusCode
    RetrievedUtc = [DateTime]::UtcNow
}
```

To enumerate the effective target IDs from the current manifest:

```powershell
$manifestUri = 'https://aka.ms/hciconnectivitytargets'
$response = Invoke-WebRequest -Uri $manifestUri -UseBasicParsing -MaximumRedirection 10
[xml]$manifest = [Text.Encoding]::UTF8.GetString($response.RawContentStream.ToArray()).TrimStart([char]0xFEFF)

$manifest.SelectNodes("//Property[@Name='TargetResourceID']") |
    ForEach-Object { $_.InnerText.Trim() } |
    Where-Object { $_ } |
    Sort-Object -Unique
```

If the first command reaches `aka.ms` but the redirect destination fails, the short-link
host is already allowed and the current destination is not. The network owner must review
both hosts. Do not assume that allowing only `aka.ms` is sufficient.

## Symptoms

You can encounter the failure in one of these forms:

- `Invoke-AzStackHciConnectivityValidation` reports **Needs Attention** or a failed
  external endpoint.
- A deployment, scale-out, or upgrade action fails in the `ValidateConnectivity`
  Environment Validator role with `Connectivity requirements not met`.
- A pre-update health check reports one or more connectivity results whose
  `AdditionalData.Status` is `FAILURE`.
- `%USERPROFILE%\.AzStackHci\FailedUrls.txt` contains one or more destinations.
- The Environment Checker log records `FAILURE` and a diagnostic object for the URL.

The failure can affect one node, a subset of nodes, or every node. Do not treat a passing
result from one node as cluster-wide success.

## Terms

| Term | Plain-language definition |
| --- | --- |
| Endpoint or target | The hostname or URL that Azure Local must reach for a service operation. |
| Manifest | The current list of connectivity targets and the conditions under which each target is tested. |
| Redirect | A web response that tells the client to make a second request to a different URL. Both destinations can require access. |
| Proxy | An intermediary that makes web requests for the node. A proxy can return its own HTTP status instead of the service's response. |
| TLS inspection | A security device decrypts and re-encrypts HTTPS traffic. Trust or protocol incompatibility can close the connection after TCP succeeds. |
| Transport or TCP result | Whether the node can establish the lower-level network connection to the port in the emitted target URI. This does not prove that the HTTP or HTTPS request succeeded. |
| HTTP response | A web-layer status such as 200, 301, 403, 407, or 503. The responding server and final URL determine whether the response came from the required service or an intermediary. |
| IPS or application firewall | A security control that can block or reset traffic after the network connection is established. |

## Confirm the failure and see where it appears

### Run the validator in PowerShell

Run the validator from an elevated PowerShell session:

```powershell
Import-Module AzStackHci.EnvironmentChecker -Force
$results = @(Invoke-AzStackHciConnectivityValidation -PassThru)

$results |
    Where-Object {
        $_.AdditionalData.Status -eq 'FAILURE' -or
        "$($_.Status)" -eq 'FAILURE' -or
        "$($_.Status)" -eq '1'
    } |
    Select-Object TargetResourceName, TargetResourceID, Severity, Remediation,
        @{ n = 'Status'; e = { $_.AdditionalData.Status } },
        @{ n = 'Detail'; e = { $_.AdditionalData.Detail } }
```

Expected healthy result: the failure filter returns no row with `Severity` `CRITICAL`, and
for an update no row with `Severity` `WARNING` either, because a failed Warning target also
blocks an update unless the warnings are bypassed. An `INFORMATIONAL` row doesn't block the
operation, but its service still can't be reached.

Expected affected result: one or more rows identify the failed target and the failure
detail. If the command emits no result at all, do not call the node healthy. Confirm that
the module is installed, the validator ran, and a fresh log or Event ID 17205 record was
created.

### Check the Azure portal

For an update, open the Azure Local resource, select **Updates**, and review the current
environment or system health check. For deployment, add node, or upgrade, review the
failed validation step in the deployment or operation details.

The portal can show a persisted health result rather than the result of a targeted command
that ran seconds ago. Record the health-check timestamp. Use the fresh on-node command,
event, and component log as the authority while validating a just-applied fix.

### Read Event ID 17205

Environment Checker writes serialized results to the
`AzStackHciEnvironmentChecker` log as Event ID `17205`. Parse the JSON message and read
the human-readable fields from `AdditionalData`:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker `
    -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    ForEach-Object {
        try {
            $result = $_.Message | ConvertFrom-Json
        }
        catch {
            return
        }

        if ($result.TargetResourceType -eq 'External Endpoint') {
            [pscustomobject]@{
                TimeCreated = $_.TimeCreated
                Name        = $result.Name
                Target      = $result.TargetResourceName
                Status      = $result.AdditionalData.Status
                Detail      = $result.AdditionalData.Detail
                Remediation = $result.Remediation
            }
        }
    } |
    Sort-Object TimeCreated -Descending
```

The top-level `Status` is commonly a numeric enum in serialized results. Use
`AdditionalData.Status` and `AdditionalData.Detail` for the readable result.

### Read the component and tool log files

Review these files on the node where the validator ran:

```text
%USERPROFILE%\.AzStackHci\FailedUrls.txt
%USERPROFILE%\.AzStackHci\AzStackHciEnvironmentChecker.log
%USERPROFILE%\.AzStackHci\AzStackHciEnvironmentReport.json
```

`FailedUrls.txt` is written only by a run without `-PassThru` that found a failure, and a
later run that passes leaves it in place, so use it only if its `LastWriteTime` is after
the run you're looking at. The commands in this guide use `-PassThru`, so they don't
write it. Search the log for the exact failed hostname, `FAILURE`, and the diagnostic
object written after the failure. Preserve the UTC time, node name, requested URI, response URI, server
header, exception, status code, retry count, latency, and TCP result.

### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the machine that ran the health check, the Event ID 17205 block above lists each endpoint record with its `Name`, `Target`, `Status` and `Detail`; a target that failed reads `Status` `FAILURE`. After a system health check in which a Critical target failed, `Get-SolutionUpdateEnvironment` reports `HealthState` `Failure` with that run's `HealthCheckDate`; if the only failures are Warning targets, it reports `Warning`. |
| Azure portal | shown | On the cluster's **Updates** tab, the health check results list each failed endpoint record of the newest system health check by its display name, which names the service group, for example **Observability Services** or **1p metrics and logging**, with the status Failed and the record's severity, for example Critical. One unreachable URL can be listed under several groups. A target that passed isn't listed. The tab changes only after the next daily health check or `Invoke-SolutionUpdatePrecheck -SystemHealth`. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so convert the message from JSON and keep the records whose `TargetResourceType` is `External Endpoint`, as the block above does: each record's `Name` is the target's service group, for example `Azure_Arc_Urls`, and no record is named `AzStackHci_Connectivity_ExternalConnectivityFailures`. A run logs one record for each service group, target and node tested, with the node in `AdditionalData.Source`. A failure is logged at level Warning with `AdditionalData.Status` `FAILURE`, and a pass at level Information with `SUCCESS`. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming an endpoint record, `External Endpoint` or `EnvironmentChecker`. The check makes web requests from each node; it doesn't touch a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it, even while a target fails. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | shown | Connected to the machine that ran the check, **Events** lists the run's records in the `AzStackHciEnvironmentChecker` log. Each failed endpoint record is Event ID 17205 from `AzStackHciEnvironmentChecker/Telemetry` at level Warning; its message names the service group, for example `Geneva_Observability_Services`, and the target that failed. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes its log, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker.log`, and its report, `AzStackHciEnvironmentReport.json` and `.xml`, in the same folder. A run that reaches its last validator step renames them with a `_<yyyyMMdd-HHmmss>` suffix. A run in which a Critical target fails stops before that step, so its files keep the plain names, and the newest renamed files are from an earlier run. Until a run reaches that step, later runs write to the same files: the log keeps every run's lines, each with its time, and the report keeps each check's records from the newest run that ran it, so a renamed set can hold more than one health check. The log has an `[Invoke-WebrequestEx] FAILURE:` line for each failed request, tagged with the target's severity (`[CRITICAL]` for a Critical target, `[WARNING]` for a Warning one, `[INFORMATIONAL]` for an Informational one), naming the node, the URL and the error, followed by the request's diagnostic record. The report holds the endpoint records under `Connectivity`. After a later run in which the target passed, the set can have the failed run's `FAILURE` lines in its log while its report reads `SUCCESS` for the same target, so read the log. |

## Collect results from every node

Run this from an Azure Local node in an elevated domain session that can connect to the
other nodes. It runs a fresh validator process on every intended node and returns
structured results. The command does not change node or cluster state.

For an existing cluster, leave `$intendedNodes` empty and the command inventories every
cluster member, including members that are currently down. For deployment or scale-out,
populate `$intendedNodes` with every planned machine name, including a prospective node
that has not joined the cluster. A selected node that is unreachable or returns no
recognizable validator objects remains visible as `NO DATA`.

```powershell
$intendedNodes = @(
    # 'NODE01'
    # 'NODE02'
)

if ($intendedNodes.Count -eq 0) {
    try {
        $intendedNodes = @(Get-ClusterNode -ErrorAction Stop |
            Select-Object -ExpandProperty Name)
    }
    catch {
        throw 'Could not inventory cluster members. For deployment or scale-out, populate $intendedNodes with every planned machine name.'
    }
}

$intendedNodes = @($intendedNodes |
    Where-Object { -not [string]::IsNullOrWhiteSpace($_) } |
    Sort-Object -Unique)

if ($intendedNodes.Count -eq 0) {
    throw 'No intended nodes were identified. Populate $intendedNodes and retry.'
}

$remoteErrors = @()
$returnedResults = @(Invoke-Command -ComputerName $intendedNodes -ScriptBlock {
    Import-Module AzStackHci.EnvironmentChecker -Force
    $started = [DateTime]::UtcNow

    try {
        $results = @(Invoke-AzStackHciConnectivityValidation -PassThru -ErrorAction Stop)
        $recognized = @($results | Where-Object {
            $_.PSObject.Properties.Name -contains 'Status' -or
            $_.PSObject.Properties.Name -contains 'AdditionalData'
        })

        if ($recognized.Count -eq 0) {
            return [pscustomobject]@{
                Node       = $env:COMPUTERNAME
                StartedUtc = $started
                Status     = 'NO DATA'
                Failed     = $null
                Targets    = @()
                Error      = 'The validator returned no recognizable result objects.'
            }
        }

        $failed = @($results | Where-Object {
            $_.AdditionalData.Status -eq 'FAILURE' -or
            "$($_.Status)" -eq 'FAILURE' -or
            "$($_.Status)" -eq '1'
        })

        [pscustomobject]@{
            Node       = $env:COMPUTERNAME
            StartedUtc = $started
            Status     = if ($failed.Count) { 'FAILURE' } else { 'SUCCESS' }
            Failed     = $failed.Count
            Targets    = @($failed | ForEach-Object {
                [pscustomobject]@{
                    Target      = "$($_.TargetResourceName)"
                    TargetId    = "$($_.TargetResourceID)"
                    Severity    = "$($_.Severity)"
                    Status      = "$($_.AdditionalData.Status)"
                    Detail      = "$($_.AdditionalData.Detail)"
                    Remediation = "$($_.Remediation)"
                }
            })
        }
    }
    catch {
        [pscustomobject]@{
            Node       = $env:COMPUTERNAME
            StartedUtc = $started
            Status     = 'NO DATA'
            Failed     = $null
            Targets    = @()
            Error      = $_.Exception.Message
        }
    }
} -ErrorAction Continue -ErrorVariable +remoteErrors)

$clusterResults = @($intendedNodes | ForEach-Object {
    $node = $_
    $returned = @($returnedResults | Where-Object {
        $_.Node -ieq $node -or $_.PSComputerName -ieq $node
    })

    if ($returned.Count -gt 0) {
        $returned[-1]
    }
    else {
        $nodeErrors = @($remoteErrors | Where-Object {
            $_.OriginInfo -and $_.OriginInfo.PSComputerName -ieq $node
        } | ForEach-Object { $_.Exception.Message })

        [pscustomobject]@{
            Node       = $node
            StartedUtc = $null
            Status     = 'NO DATA'
            Failed     = $null
            Targets    = @()
            Error      = if ($nodeErrors.Count) {
                $nodeErrors -join ' | '
            }
            else {
                'The selected node returned no result. Confirm remoting and validator execution, then retry.'
            }
        }
    }
})

$clusterResults | ConvertTo-Json -Depth 8
```

Expected output:

- `SUCCESS`: the validator returned recognizable results and no failed targets on that
  node.
- `FAILURE`: inspect every object in `Targets`.
- `NO DATA`: the validation result is not established. Fix the execution, module, or
  remoting problem before declaring success.

## Classify the failure

Use more than one field. A single status code or successful TCP test is not enough to
identify the failing layer.

| Evidence | Most likely lane | What to confirm next |
| --- | --- | --- |
| The validator reports `Overall Result: True`, even when the HTTP status is 404 | Connectivity succeeded for this target | Do not override the validator with a blanket "only HTTP 200 passes" rule. Some host-root connectivity targets prove the expected server and request path are reachable even though the root resource is not a content page. |
| The remote name cannot be resolved; TCP test is false or absent | DNS or hostname resolution | Resolve the exact hostname from the affected node and through the configured DNS servers. Use the DNS-specific TSG if resolution fails. |
| `Unable to connect`, timeout, or connection refused; the emitted target port test is false | Firewall, route, network access control, proxy path, or service unavailable | Test the exact hostname and emitted port from the same node. Confirm the destination resolves to current addresses and that the source node is included in the rule. |
| HTTP 403 or 407; server header or response URI identifies a proxy | Proxy access policy or an unsupported authenticated-proxy requirement | Record `netsh winhttp show proxy`, the responding server, method, status, and response URI. Azure Local supports only non-authenticated proxies. Confirm the service, not the proxy, generated the response. |
| The emitted target port is reachable, but HTTPS closes during send or TLS negotiation | TLS inspection, application firewall, IPS, certificate trust, or protocol policy | Determine whether inspection is present. Azure Local required endpoints must bypass HTTPS inspection. If the path is not inspected, collect the certificate chain and have the security owner review resets, trust, and protocol policy. |
| The requested host succeeds, then a redirected host fails | Missing redirect destination in the allow list | Record every `Location` and final URL. Allow the required redirected host, not only the short link. |
| The destination is reachable with `curl`, but the validator still fails or tests an unexpected retired target | Product target or validator drift | Record the module version, manifest final URL, target definition, validator result, and raw log. Escalate to Microsoft support or the Environment Validator product group. |

## Examples of failing targets

These examples show common result families and diagnostic shapes, not a permanent
endpoint allow list.
Result names, target hosts, ports, and applicable operations can change by release,
cloud, Arc Gateway state, and manifest version. Always use the current failed result's
`Name`, `DisplayName`, `TargetResourceName`, `AdditionalData.Status`, and
`AdditionalData.Detail`.

### Example 1: Azure Arc service endpoint

| Field | Representative value |
| --- | --- |
| Result name | `Azure_Kubernetes_Service_Azure_Arc` |
| Display name | `Azure Arc` |
| Current manifest target | `https://gbl.his.arc.azure.com` |
| Common evidence | `Unable to connect`, timeout, HTTP 403, or a TLS send failure |
| Required distinction | The same result name can represent several Azure Arc endpoint families. Filter on the exact emitted target URI. |

The global manifest resolved from `https://aka.ms/hciconnectivitytargets` on October 1,
2026 emits `gbl.his.arc.azure.com` for this Azure Arc target. A result can also name a
regional `https://<region>.obo.arc.azure.com:8084` target. In every case, parse and test
the URI emitted by the affected build rather than copying either example.

**[READ-ONLY]** Parse and test the exact target:

```powershell
$targetUri = [uri]'<paste-TargetResourceName>'
$targetPort = if ($targetUri.IsDefaultPort) { 443 } else { $targetUri.Port }

Resolve-DnsName -Name $targetUri.DnsSafeHost -Type A -ErrorAction Continue
Test-NetConnection -ComputerName $targetUri.DnsSafeHost `
    -Port $targetPort -InformationLevel Detailed
netsh winhttp show proxy
```

Mitigation direction:

- **[MEDIUM RISK]** Allow the exact emitted host and port from every Azure Local node.
- **[MEDIUM RISK]** If a proxy is approved, confirm it permits the HTTPS request to
  the emitted port and does not return its own block page.
- **[MEDIUM RISK]** If the target port succeeds but the HTTPS request closes, require
  a narrowly scoped HTTPS-inspection bypass for the required endpoint. If inspection
  is not present, have the security owner review certificate trust, protocol policy,
  and IPS resets.

Do not derive the target from the cluster region. Use the emitted URI.

### Example 2: AKS Arc agent and container-registry download

| Field | Representative value |
| --- | --- |
| Current manifest result name | `Azure_Kubernetes_Service_Azure_Arc_Agents` |
| Older emitted result name | `Azure_Kubernetes_Service_Download_agent` |
| Display name | `Download agent` |
| Target families | Azure Container Registry and Microsoft Container Registry hosts |
| Common evidence | The registry hostname cannot be resolved, followed by connection or TLS failures |

**[READ-ONLY]** Use the target emitted by the affected build:

```powershell
$targetUri = [uri]'<paste-TargetResourceName>'
$targetPort = if ($targetUri.IsDefaultPort) { 443 } else { $targetUri.Port }

Resolve-DnsName -Name $targetUri.DnsSafeHost -Type A -ErrorAction Continue
Test-NetConnection -ComputerName $targetUri.DnsSafeHost `
    -Port $targetPort -InformationLevel Detailed
```

Mitigation direction:

- **[MEDIUM RISK]** Correct the DNS forwarder, conditional forwarder, or DNS egress
  path when the exact registry hostname does not resolve.
- **[MEDIUM RISK]** Permit the exact emitted registry hostname and port through the
  firewall and approved proxy.
- Do not replace the emitted hostname with a remembered registry name from another
  release. Preserve the module version and target result when escalating apparent
  product-target drift.

### Example 3: Microsoft Update endpoints

| Field | Representative value |
| --- | --- |
| Result name | `Microsoft_Update_Microsoft_Microsoft_Update` |
| Display name | `Microsoft Update` |
| Target families | HTTP and HTTPS Microsoft Update, download, and redirect endpoints |
| Common evidence | HTTP 403 or 404, timeout, redirect failure, DNS failure, or TLS interruption |
| Required distinction | The emitted scheme determines whether the target uses port 80 or 443. |

**[READ-ONLY]** Preserve the emitted scheme and follow redirects:

```powershell
$targetUri = [uri]'<paste-TargetResourceName>'
$targetPort = if ($targetUri.IsDefaultPort) {
    if ($targetUri.Scheme -eq 'http') { 80 } else { 443 }
} else {
    $targetUri.Port
}

Resolve-DnsName -Name $targetUri.DnsSafeHost -Type A -ErrorAction Continue
Test-NetConnection -ComputerName $targetUri.DnsSafeHost `
    -Port $targetPort -InformationLevel Detailed
curl.exe $targetUri.AbsoluteUri --verbose --location --include `
    --no-progress-meter --connect-timeout 10
```

Mitigation direction:

- **[MEDIUM RISK]** Permit the emitted HTTP or HTTPS destination, port, and required
  redirect destinations through the customer-owned network controls.
- **[MEDIUM RISK]** Correct proxy policy when the response URI, server header, or
  method shows that the proxy generated the 403 or 407 response.
- Do not declare failure from HTTP 404 alone. Follow the validator's overall result
  and response-host and method analysis. A host-root 404 can be a successful
  connectivity result.

### Check hostname and TCP reachability

```powershell
$targetUri = [uri]'<paste-TargetResourceName>'
$targetPort = if ($targetUri.IsDefaultPort) {
    if ($targetUri.Scheme -eq 'http') { 80 } else { 443 }
} else {
    $targetUri.Port
}

Resolve-DnsName -Name $targetUri.DnsSafeHost -Type A -ErrorAction Continue
Test-NetConnection -ComputerName $targetUri.DnsSafeHost `
    -Port $targetPort -InformationLevel Detailed
```

Use the URI reported by the current failed result. Do not copy an address from an old log,
construct a hostname from the region, or hardcode a resolved CDN IP in a firewall rule.
Service addresses can rotate.

Read the validator's `Overall Result`, response-host match, method match, and failure
detail together. Do not classify every non-200 response as a failed connectivity target.
For example, a host-root probe can return HTTP 404 while the validator reports success
because the expected server answered the expected request and no network control blocked
the path.

### Check the node proxy

```powershell
netsh winhttp show proxy
```

If the result shows a proxy, give the proxy owner the target hostname, node, UTC
timestamp, HTTP method, status code, server header, and response URI. A proxy-generated
403 or 407 does not prove that the required Azure service rejected the node.

### Trace redirects

```powershell
$uri = 'https://aka.ms/hciconnectivitytargets'
curl.exe $uri --verbose --location --include --no-progress-meter --connect-timeout 10
```

Review each `Location:` header and each subsequent connection. The original request can
succeed while a later redirect destination fails.

## Mitigation

All node-side commands in this guide are **[READ-ONLY]**, except `Clear-DnsClientCache` in
[Verify the fix](#verify-the-fix), which only empties the node's DNS client cache. The actual
mitigation belongs
to the customer team that owns the network control.

| Failure lane | State-changing action | Risk and rollback |
| --- | --- | --- |
| DNS | Correct the DNS record, forwarder, conditional forwarder, or DNS egress path for the exact hostname. | **[MEDIUM RISK]** when changing a shared DNS service. Record the prior configuration and restore it if unrelated clients regress. |
| Firewall, route, or network access control | Permit the required protocol and port from every Azure Local node to the exact current hostname or supported service tag. | **[MEDIUM RISK]** shared network change. Use the narrowest rule and retain the prior rule set for rollback. |
| Proxy | Provide an approved, scoped non-authenticated proxy path for the destination and method, and ensure the proxy returns the service response rather than its own block page. Do not configure username or password authentication; authenticated proxies are not supported. | **[MEDIUM RISK]** shared proxy policy change. Roll back only the new scoped exception if verification or security review fails. |
| TLS inspection | Add a narrowly scoped HTTPS-inspection bypass for the required Azure Local endpoint. Trusting the inspection certificate is not an equivalent remediation because HTTPS inspection is unsupported. | **[MEDIUM RISK]** security-control change. Require security-owner approval and a documented rollback. Do not disable inspection globally. |
| Certificate trust, TLS protocol, application firewall, or IPS without inspection | Correct the certificate chain, time, supported protocol, or security policy that resets the uninspected connection. | **[MEDIUM RISK]** shared security-policy change. Record the prior configuration and restore it if unrelated traffic regresses. |
| Redirect | Allow the current redirected destination as well as the original short-link host. | **[MEDIUM RISK]** network allow-list change. Re-resolve the redirect during verification and remove only the newly added destination if rollback is required. |
| Product-target drift | Do not add speculative network rules. Escalate with the evidence package below. | No customer network change is authorized until Microsoft confirms the current target definition. |

The network owner should record:

- change identifier and owner;
- exact source nodes or subnet;
- destination hostname or supported service tag;
- protocol and port;
- proxy or inspection exception, if any;
- prior policy and exact rollback;
- UTC time the change became active.

## Verify the fix

Run verification from a **new PowerShell process**, so that no connection from before the
network change is reused. A new process doesn't clear the DNS cache, which the whole node
shares: if the fix changed DNS, first run `Clear-DnsClientCache` on each node.

**Changes:** empties the node's DNS client cache, which refills as names are looked up
again. Nothing else changes.

### 1. Re-run the standalone validator on every node

Repeat the [cluster-wide evidence command](#collect-results-from-every-node). Success
requires:

- no node returns `NO DATA`;
- no node lists a target with `Severity` `CRITICAL` in `Targets`, and for an update none
  with `Severity` `WARNING` either, unless the warnings are bypassed;
- a fresh Event ID 17205 or component-log entry records the successful run.

A node returns `FAILURE` for a failed target of any severity. A failed `INFORMATIONAL`
target doesn't block the operation, and a failed `WARNING` target doesn't block a
deployment, scale out or upgrade, but the service behind either still can't be reached, so
give it to the network owner too. Don't use `FailedUrls.txt` to confirm the
fix: the command runs the validator with `-PassThru`, which doesn't write that file, and a
run that finds no failure leaves an older file in place.

### 2. Re-run the blocked fabric health check

For a pending update, re-run the system health check and read its endpoint records.
Paste or run the whole block below at once, on any node. It starts the check with
`Invoke-SolutionUpdatePrecheck -SystemHealth`, which returns as soon as the check starts,
so the block then waits: every 30 seconds it reads `Get-SolutionUpdateEnvironment` until
`HealthState` is `Success`, `Warning` or `Failure` with a `HealthCheckDate` later than the
start time, for at most 45 minutes. The check itself takes several minutes, depending on
cluster size. Then the block reads the result file that this run wrote to the `System`
folder on the infrastructure share and lists each endpoint record that failed, with its
severity, service group, node and URL:

```powershell
& {
    $ic = [Globalization.CultureInfo]::InvariantCulture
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
    $severity = @{ '0' = 'Informational'; '1' = 'Warning'; '2' = 'Critical' }
    $records = @((Get-Content $latest.FullName -Raw | ConvertFrom-Json) | Where-Object { $_.TargetResourceType -eq 'External Endpoint' })
    $failed = @($records | Where-Object { $_.AdditionalData.Status -ne 'SUCCESS' })
    if ($records.Count -eq 0) {
        Write-Output 'NO_RECORD: this health check has no endpoint record.'
    } elseif ($failed.Count -gt 0) {
        Write-Output "STILL_FAILING: $($failed.Count) of $($records.Count) endpoint record(s) failed."
        foreach ($r in $failed) {
            $sev = "$($r.Severity)"
            if ($severity.ContainsKey($sev)) { $sev = $severity[$sev] }
            Write-Output "  $sev $($r.Name) on $($r.AdditionalData.Source): $($r.TargetResourceName)"
        }
    } else {
        Write-Output "PASSED: all $($records.Count) endpoint records passed."
    }
}
```

Expected result: `FINISHED: HealthState Success` followed by `PASSED`. The `HealthState`
covers every check in the run: `Failure` means at least one Critical check failed, a
Critical target or another check, and `Warning` means only Warning checks failed. A
`Warning` still blocks an update unless the warnings are bypassed.

- `STILL_FAILING` lists each failed endpoint record. A `Critical` one keeps the update
  blocked, and so does a `Warning` one unless the warnings are bypassed. An
  `Informational` one doesn't block it, but the service behind it still can't be reached:
  give it to the network owner too.
- `NO_RECORD` means this run didn't include the connectivity check, so it doesn't show
  whether the fix worked. Rely on step 1, and read the endpoint records of the next daily
  health check with the [Event ID 17205 block](#read-event-id-17205) on the machine that
  ran it.
- `NO_RESULT_FILE` means the run finished but the block found no result file from it on
  this node. Read the run's endpoint records with the
  [Event ID 17205 block](#read-event-id-17205) on the machine that ran it.
- `ALREADY_RUNNING` means a health check was already running, so the block started
  nothing. Run the block again when `(Get-SolutionUpdateEnvironment).HealthState` is no
  longer `InProgress`. If it is still `InProgress` after an hour, contact Microsoft
  support.
- `NOT_FINISHED` means the check had no new result after 45 minutes. If `HealthState` is
  `InProgress`, the check is still running: don't start another one. Run this block again
  once `(Get-SolutionUpdateEnvironment).HealthState` is no longer `InProgress`; if it is
  still `InProgress` an hour after the `Started (UTC)` time, or the block prints
  `NOT_FINISHED` a second time, contact Microsoft support. If it is `Error`, the health check couldn't
  run or its result couldn't be read: contact Microsoft support. Otherwise the check either
  ended without writing a result or is waiting for another operation on the cluster, such
  as an update that is installing; if no other operation is running, contact Microsoft
  support.
- If the block stops with an error after the `Started (UTC)` line, the health check didn't
  start. Read the error, and if it names another operation that is running, run the block
  again after that operation finishes.

For deployment, scale out, or upgrade, rerun the operation's documented validation step.
Do not retry the full state-changing operation until the connectivity validation is clean.

### 3. Confirm workload and cluster stability

The guide does not require a node drain or reboot. Confirm that no unrelated cluster or
workload issue appeared during the network-policy change:

```powershell
Get-ClusterNode | Format-Table Name, State
Get-ClusterGroup | Format-Table Name, State, OwnerNode
```

If a cluster node or workload is unhealthy, stop and investigate that condition separately.
Do not attribute it to the connectivity validator without evidence.

## Escalation and handoff

### Handoff to the network, proxy, or security team

Use this copy-ready summary:

```text
Azure Local external-connectivity readiness is blocked.

Affected nodes:
Failed requested URL or hostname:
Redirect destination, if any:
UTC failure time:
Exception message:
HTTP status, method, server header, and response URI:
Test-NetConnection result for the emitted target port:
WinHTTP proxy result:
Current manifest final URL:
Business impact:

Please review the outbound DNS, emitted target port, proxy, TLS-inspection, IPS, and access-control path for the exact destination. Apply the narrowest approved change, record rollback, and tell us when to run a fresh validator process on every node.
```

### Escalate to Microsoft support or the Environment Validator product group when

- the current manifest and the validator test different target definitions;
- a target was renamed, removed, or gated on the current release but the operation still
  requires it;
- the exact request succeeds outside the validator from the same node and process context,
  but the validator still reports failure;
- the validator returns no result, writes no fresh event, or reports stale data after a
  confirmed run;
- the remediation link points to a retired product path or does not describe the emitted
  target;
- the issue persists after the network owner confirms the current destination is allowed.

Include:

- Azure Local solution, platform, and Environment Checker module versions;
- operation type and exact UTC failure time;
- affected and unaffected nodes;
- full failed result from `AdditionalData`;
- Event ID 17205 record;
- `FailedUrls.txt`, `AzStackHciEnvironmentChecker.log`, and
  `AzStackHciEnvironmentReport.json`;
- current manifest requested URL, final URL, and retrieved target definition;
- DNS, TCP, proxy, redirect, HTTP, and TLS evidence;
- network change identifier and verification result.

Remove secrets, tokens, private keys, proxy credentials, and unnecessary personal data
before sharing the package.

## Prevention

- Resolve and archive the current manifest destination before each deployment or major
  update window.
- Validate required destinations from every planned Azure Local node, not only from an
  administrator workstation.
- Review short-link redirects and CDN-backed hostnames without pinning resolved IP
  addresses.
- Keep firewall, proxy, and TLS-inspection exceptions scoped and owned.
- Run a fresh `Invoke-AzStackHciConnectivityValidation` before the maintenance window.
- Treat `NO DATA` as an unresolved validation gap, never as a pass.

## Source articles

- [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/use-environment-checker)
- [Azure Local firewall requirements](https://learn.microsoft.com/azure/azure-local/concepts/firewall-requirements)
- [Troubleshoot Azure Local updates](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2)
- [Azure Arc-enabled servers network requirements](https://learn.microsoft.com/azure/azure-arc/servers/network-requirements)
