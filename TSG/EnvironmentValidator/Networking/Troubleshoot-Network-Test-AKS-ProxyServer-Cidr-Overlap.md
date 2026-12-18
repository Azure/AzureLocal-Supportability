# AzureLocal_Network_Test_AKS_Subnet_POD_CIDR_ProxyServer_Overlap

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzureLocal_Network_Test_AKS_Subnet_POD_CIDR_ProxyServer_Overlap</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Informational</strong>: This validator provides information but will not block operations.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment</strong></td>
  </tr>
</table>

## Overview

This validator checks that proxy server addresses configured on the system do not overlap with the Kubernetes POD CIDR or Service CIDR subnets. While this is informational and will not block deployment, proxy servers in these ranges may cause routing conflicts or connectivity issues with AKS workloads.

## Requirements

Proxy servers should meet the following recommendation:
1. Proxy server IP addresses should not fall within the POD CIDR subnet (default: `10.244.0.0/16`)
2. Proxy server IP addresses should not fall within the Service CIDR subnet (default: `10.96.0.0/12`)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about the proxy server addresses and whether they overlap with AKS CIDR ranges.

```json
{
  "Name": "AzureLocal_Network_Test_AKS_Subnet_POD_CIDR_ProxyServer_Overlap",
  "DisplayName": "Test for Proxy server overlaps with POD CIDR Subnet 10.244.0.0/16 and Service CIDR Subnet 10.96.0.0/12",
  "Title": "Test for Proxy server overlaps with POD CIDR Subnet 10.244.0.0/16 and Service CIDR Subnet 10.96.0.0/12",
  "Status": 1,
  "Severity": 0,
  "Description": "Checking Proxy server address(es) not within the POD CIDR Subnet 10.244.0.0/16 and Service CIDR Subnet 10.96.0.0/12",
  "Remediation": "Verify IP of the proxy server(s) configured are not overlapping with AKS pre-defined POD subnet and Service subnet. Check https://learn.microsoft.com/en-us/azure/aks/aksarc/aks-hci-ip-address-planning for more information.",
  "TargetResourceID": "ProxyServer-proxyserver.contoso.com",
  "TargetResourceName": "ProxyServer-proxyserver.contoso.com",
  "TargetResourceType": "ProxyServer-proxyserver.contoso.com",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "ProxyServerPODServiceCIDR",
    "Resource": "ProxyServerPODServiceCIDR",
    "Detail": "Proxy server address(es): proxyserver.contoso.com. POD CIDR: 10.244.0.0/16; Service CIDR: 10.96.0.0/12",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Informational: Proxy Server Overlaps with POD or Service CIDR

**Message:**
```text
Proxy server address(es): proxyserver.contoso.com. POD CIDR: 10.244.0.0/16; Service CIDR: 10.96.0.0/12
```

**Description:** The proxy server address configured on the system overlaps with the POD CIDR or Service CIDR subnet. This is informational and will not block deployment, but may indicate a configuration issue or potential routing conflicts when deploying AKS workloads. Microsoft will upgrade the severity level in future.

#### Recommended Actions

##### Verify Proxy Server Configuration

The validator checks proxy configuration from three sources:
- WinHTTP proxy settings (`Get-WinhttpProxy -Default`)
- WinHTTP advanced proxy settings (`Get-WinhttpProxy -Advanced`), which the check reports as WinInet
- Machine environment variables (HTTP_PROXY and HTTPS_PROXY)

1. Check the current proxy configuration:

   ```powershell
   # Check WinHTTP proxy settings
   netsh winhttp show proxy

   # Check WinHTTP advanced proxy settings (the check reports these as WinInet)
   Get-WinhttpProxy -Advanced

   # Check machine environment variables
   [Environment]::GetEnvironmentVariable("HTTP_PROXY", "Machine")
   [Environment]::GetEnvironmentVariable("HTTPS_PROXY", "Machine")
   ```

2. Resolve the proxy server hostname to verify its IP address:

   ```powershell
   # Replace <proxyserver> with your proxy server hostname from the error message
   $proxyHostname = "proxyserver.contoso.com"
   [System.Net.Dns]::GetHostAddresses($proxyHostname) | Select-Object IPAddressToString
   ```

3. Check if the resolved IP address is in the POD CIDR or Service CIDR range:
   - POD CIDR: `10.244.0.0/16` (range: `10.244.0.0` to `10.244.255.255`)
   - Service CIDR: `10.96.0.0/12` (range: `10.96.0.0` to `10.111.255.255`)

##### Reconfigure Proxy Settings (If Needed)

If the proxy server IP address conflicts with AKS CIDR ranges, consider one of these options:

**Option 1: Use a different proxy server**

If available, use a proxy server that is not in the conflicting range. Change it the supported way, not by hand:

- Arc registration sets the proxy server and the bypass list in WinHTTP, WinINET and the machine environment variables together. The bypass list must keep the name and IP address of each machine and of the cluster, and the infrastructure IP addresses or subnet ([Proxy requirements](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#proxy-requirements)).
- `netsh winhttp set proxy` sets the proxy server and the bypass list together ([netsh winhttp](https://learn.microsoft.com/windows-server/administration/windows-commands/netsh-winhttp)). So a proxy set by hand replaces that bypass list.
- On a deployed instance on Azure Local 2610 or later, `Update-AzureLocalProxy` (preview) changes the proxy on all machines and on Azure Arc resource bridge together ([Update proxy settings after deployment](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings)).

Set `$newProxy` to your new proxy server. The update replaces the proxy and the bypass list on every machine with the values this machine has, so read every machine first. Run the block below on each machine with `$apply = $false`: it changes nothing, and it ends with `PROXY_READ_ONLY`. Compare the `Current proxy` and `Current bypass list` lines of all machines. If any machine's lines differ from the others, or a machine stops with another result, don't continue: contact Microsoft Support with the saved output. When every machine shows the same lines, set `$apply = $true` and run the block once, on one machine. It changes nothing until you enter `Yes`. First it reads the three proxy sources the check reads: WinHTTP, the WinHTTP advanced proxy (`Get-WinhttpProxy -Advanced`, which the check reports as WinInet) and the `HTTP_PROXY` and `HTTPS_PROXY` machine variables. It prints each source's proxy and bypass list. It stops on a machine that uses Arc gateway, has no proxy, or whose sources don't have the same proxy and bypass list, and on a machine that isn't deployed yet. Otherwise it passes the new proxy server and every entry of the current bypass list to `Update-AzureLocalProxy`, which shows the planned values and applies them only when you enter `Yes`.

Before you enter `Yes`, save the output of every machine, and keep the old proxy working until **Verify Changes** passes on every machine. Its `Current proxy` and `Current bypass list` lines are what you need to undo the change: run `Update-AzureLocalProxy` again with the saved proxy as `-ProxyServer` and the full saved list as `-BypassList`. If the update fails or ends partway, or the instance loses its Azure connection, don't run it again. Stop and contact Microsoft Support with the saved output and the logs in `C:\MASLogs` ([Troubleshoot proxy updates](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings#troubleshoot-proxy-updates)).

The update also replaces the bypass list of Azure Arc resource bridge with the list the block passes. The block reads only the machines' lists, so if the resource bridge was given bypass entries of its own (for example for a private endpoint), don't enter `Yes`: contact Microsoft Support, because the update would remove those entries.

**Changes:** on every machine of the instance, replaces the proxy server and the bypass list in WinHTTP and WinINET and the `HTTP_PROXY` and `HTTPS_PROXY` machine environment variables, and updates the proxy configuration of Azure Arc resource bridge. The bypass list keeps every entry it has now (the list that step 1 under **Verify Proxy Server Configuration** shows). Existing AKS clusters don't receive the change; see the Learn article above.

```powershell
& {
    $newProxy = 'http://newproxy.contoso.com:8080'
    # $false: read this machine's settings only. $true: update every machine (run on one machine).
    $apply = $false
    # "<http proxy>|<https proxy>" without the scheme, so the three sources can be compared.
    $norm = { param($v) ("$v".Trim() -replace '^\w+://', '' -replace '/+$', '').ToLowerInvariant() }
    $pair = { param($raw)
        $h = ''; $s = ''
        foreach ($p in @("$raw" -split ';' | Where-Object { $_.Trim() })) {
            if ($p -match '^\s*https=(.+)$') { $s = & $norm $Matches[1] }
            elseif ($p -match '^\s*http=(.+)$') { $h = & $norm $Matches[1] }
            else { $h = & $norm $p; $s = $h }
        }
        if ($h -or $s) { "$h|$s" } else { '' }
    }
    $winhttp = ''; $advanced = ''; $bypass = ''; $advBypass = ''
    try {
        Import-Module WinHttpProxy -Verbose:$false -ErrorAction Stop
        foreach ($line in @(Get-WinhttpProxy -Default -ErrorAction Stop)) {
            if ("$line" -match 'Proxy Server\(s\)\s*:\s*(.+)') { $winhttp = $Matches[1].Trim() }
            elseif ("$line" -match 'Bypass[^:]*:\s*(.*)') { $bypass = $Matches[1].Trim() }
        }
        # The check reads this source as "WinInet".
        foreach ($line in @(Get-WinhttpProxy -Advanced -ErrorAction Stop)) {
            if ("$line" -match '^Proxy\s*:\s*(.+)$') { $advanced = $Matches[1].Trim() }
            elseif ("$line" -match 'Bypass[^:]*:\s*(.*)') { $advBypass = $Matches[1].Trim() }
        }
    } catch {
        Write-Output "PROXY_UNREAD: $($_.Exception.Message)"
        return
    }
    $envHttp = [Environment]::GetEnvironmentVariable('HTTP_PROXY', 'Machine')
    $envHttps = [Environment]::GetEnvironmentVariable('HTTPS_PROXY', 'Machine')
    $noProxy = [Environment]::GetEnvironmentVariable('NO_PROXY', 'Machine')
    $sources = [ordered]@{
        'WinHTTP'          = & $pair $winhttp
        'WinHTTP advanced' = & $pair $advanced
        'Environment'      = $(if ($envHttp -or $envHttps) { "$(& $norm $envHttp)|$(& $norm $envHttps)" } else { '' })
    }
    $shown = @($sources.Keys | ForEach-Object { "$_=$(if ($sources[$_]) { $sources[$_] } else { 'none' })" }) -join '; '
    Write-Output "Proxy sources: $shown"
    Write-Output "Bypass lists: WinHTTP=$bypass; WinHTTP advanced=$advBypass; NO_PROXY=$noProxy"
    if (@($sources.Values | Where-Object { $_ -match 'localhost:40343' }).Count -gt 0) { Write-Output "PROXY_ARC_GATEWAY: $shown"; return }
    $found = @($sources.Values | Where-Object { $_ } | Sort-Object -Unique)
    if ($found.Count -eq 0) { Write-Output 'PROXY_NONE'; return }
    if ($found.Count -gt 1 -or @($sources.Values | Where-Object { -not $_ }).Count -gt 0) { Write-Output "PROXY_SOURCES_DIFFER: $shown"; return }
    # Compare the bypass lists as case-insensitive sets. In NO_PROXY, ".contoso.com" means "*.contoso.com",
    # and the Kubernetes-only entries (.svc, .svc.cluster.local, kubernetes.default.svc) aren't compared.
    $set = { param($list, [switch]$NoProxy)
        @("$list" -split '[;,\s]+' | ForEach-Object { $e = $_.Trim().ToLowerInvariant(); if ($NoProxy) { $e -replace '^\.', '*.' } else { $e } } |
            Where-Object { $_ -and -not ($NoProxy -and $_ -in @('*.svc', '*.svc.cluster.local', 'kubernetes.default.svc')) } | Sort-Object -Unique)
    }
    $lists = [ordered]@{ 'WinHTTP' = & $set $bypass; 'WinHTTP advanced' = & $set $advBypass; 'NO_PROXY' = & $set $noProxy -NoProxy }
    $all = @($lists.Values | ForEach-Object { $_ } | Sort-Object -Unique)
    $missing = @($lists.Keys | ForEach-Object { $k = $_; $m = @($all | Where-Object { $_ -notin @($lists[$k]) }); if ($m.Count) { "$k is missing $($m -join ',')" } })
    if ($missing.Count) { Write-Output ("PROXY_BYPASS_DIFFER: " + ($missing -join '; ')); return }
    # Update-AzureLocalProxy replaces the whole bypass list, so pass every current entry (comma-separated).
    $bypassList = @($bypass -split '[;,\s]+' | Where-Object { $_ }) -join ','
    Write-Output "Current proxy: $envHttp"
    Write-Output "Current bypass list: $bypassList"
    # A machine of a deployed instance is in a failover cluster.
    $deployed = $true
    try { $null = Get-Cluster -ErrorAction Stop } catch { $deployed = (Get-Service -Name ClusSvc -ErrorAction SilentlyContinue).Status -eq 'Running' }
    if (-not $deployed) { Write-Output 'PROXY_NOT_DEPLOYED'; return }
    if (-not $apply) { Write-Output 'PROXY_READ_ONLY'; return }
    try {
        $nuget = Get-ASArtifactPath -NugetName 'Microsoft.AzureLocal.ArcGateway.Deploy.ProxyConfiguration' -ErrorAction Stop
        Import-Module -Name "$nuget\content\PowerShell\Roles\ProxyConfiguration\ProxyConfiguration.psm1" -Force -Verbose:$false -ErrorAction Stop
        $null = Get-Command Update-AzureLocalProxy -ErrorAction Stop
    } catch {
        Write-Output "PROXY_UPDATE_UNAVAILABLE: $($_.Exception.Message)"
        return
    }
    Update-AzureLocalProxy -ProxyServer $newProxy -BypassList $bypassList
}
```

| Result | Meaning and what to do |
|---|---|
| `PROXY_READ_ONLY` | `$apply` is `$false`, so nothing changed. Save this machine's `Current proxy` and `Current bypass list` lines and run the block on the next machine. When every machine shows the same lines, set `$apply = $true` and run it once, on one machine. |
| `[SUCCESS] Azure Local proxy configuration has been updated successfully.` | The proxy changed on every machine. Go to **Verify Changes** and run it on each machine. |
| `PROXY_ARC_GATEWAY: <sources>` | This machine uses Arc gateway: its HTTPS proxy is the local Arc proxy `http://localhost:40343`. Nothing changed. Don't replace it; follow [Register Azure Local with Azure Arc using Arc gateway](https://learn.microsoft.com/azure/azure-local/deploy/deployment-with-azure-arc-gateway) and, after deployment, [Update proxy settings after deployment](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings). |
| `PROXY_NONE` | None of the three sources has a proxy on this machine, so there is nothing to replace. Nothing changed. If the check reported a proxy on another machine, run the block on that machine. |
| `PROXY_SOURCES_DIFFER: <sources>` | The three sources don't have the same proxy. Nothing changed. Make them the same the supported way: [Fix the proxy through Arc registration](#fix-the-proxy-through-arc-registration) on a machine that isn't deployed yet, or `Update-AzureLocalProxy` on a deployed instance on 2610 or later. If neither fits, contact Microsoft Support with this output. |
| `PROXY_BYPASS_DIFFER: <missing entries>` | The proxy is the same in every source, but the bypass lists aren't: the line names the entries each list is missing. Nothing changed, so no entry is dropped. Make the lists the same the supported way, as for `PROXY_SOURCES_DIFFER`, or contact Microsoft Support with this output. |
| `PROXY_NOT_DEPLOYED` | This machine isn't in a failover cluster yet, so the instance isn't deployed and `Update-AzureLocalProxy` can't run. Nothing changed. Go to [Fix the proxy through Arc registration](#fix-the-proxy-through-arc-registration). |
| `PROXY_UPDATE_UNAVAILABLE: <error>` | The instance is deployed, but `Update-AzureLocalProxy` isn't available: it needs Azure Local 2610 or later. Nothing changed. Don't register the machines again. Update the instance to 2610 or later and then run this block, or contact Microsoft Support with this output. |
| `PROXY_UNREAD: <error>` | The proxy settings couldn't be read. Nothing changed. Run step 1 under **Verify Proxy Server Configuration** and contact Microsoft Support with its output. |
| You didn't enter `Yes` | `Update-AzureLocalProxy` canceled the operation. Nothing changed. |

**Option 2: Contact your network administrator**

If the proxy server is managed by your network team:
1. Inform them about the IP address conflict with AKS CIDR ranges
2. Request that the proxy server be moved to a non-conflicting IP address
3. Update the proxy configuration once the change is made

**Option 3: Remove proxy configuration (if not required)**

If the proxy is not required for your deployment:

```powershell
# Remove WinHTTP proxy
netsh winhttp reset proxy

# Remove environment variables
[Environment]::SetEnvironmentVariable("HTTP_PROXY", $null, "Machine")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", $null, "Machine")
```

> **Warning**: Only remove proxy configuration if you're certain it's not required for internet connectivity or deployment requirements.

###### Fix the proxy through Arc registration

Use this only on machines that aren't deployed yet: when Option 1 printed `PROXY_NOT_DEPLOYED`, or `PROXY_SOURCES_DIFFER` on such a machine. [Proxy requirements](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#proxy-requirements) says: "Since Azure Local 2506, you no longer configure the host proxy manually. For initial deployment, provide the enterprise proxy server and proxy bypass list during Arc registration."

**Operator action.** Register each machine with Azure Arc again, with the new proxy server and the full bypass list, by following the proxy steps in [Register Azure Local with Azure Arc without using Arc gateway](https://learn.microsoft.com/azure/azure-local/deploy/deployment-without-azure-arc-gateway?pivots=register-proxy). Start the bypass list from the `Bypass lists` line that Option 1 printed, and check it against the bypass requirements in that article. Done when the check below prints `PROXY_SET` on every machine and its four lines show the new proxy server. Then run the deployment validation again, for example with **Try again** on the **Validation** tab in the Azure portal. If it still reports this check, contact Microsoft Support.

```powershell
& {
    $winhttp = ''; $advanced = ''
    foreach ($line in @(Get-WinhttpProxy -Default -ErrorAction Stop)) {
        if ("$line" -match 'Proxy Server\(s\)\s*:\s*(.+)') { $winhttp = $Matches[1].Trim() }
    }
    foreach ($line in @(Get-WinhttpProxy -Advanced -ErrorAction Stop)) {
        if ("$line" -match '^Proxy\s*:\s*(.+)$') { $advanced = $Matches[1].Trim() }
    }
    $values = [ordered]@{
        'WinHTTP'          = $winhttp
        'WinHTTP advanced' = $advanced
        'HTTP_PROXY'       = [Environment]::GetEnvironmentVariable('HTTP_PROXY', 'Machine')
        'HTTPS_PROXY'      = [Environment]::GetEnvironmentVariable('HTTPS_PROXY', 'Machine')
    }
    # Every source set, and every one names the same proxy server (scheme and http=/https= prefixes removed).
    $servers = @($values.Values | ForEach-Object { "$_" -split ';' } |
        ForEach-Object { ($_.Trim() -replace '^https?=', '' -replace '^\w+://', '' -replace '/+$', '').ToLowerInvariant() } |
        Where-Object { $_ } | Sort-Object -Unique)
    if (@($values.Values | Where-Object { -not $_ }).Count -eq 0 -and $servers.Count -eq 1) { Write-Output 'PROXY_SET' } else { Write-Output 'PROXY_NOT_SAME_EVERYWHERE' }
    $values.Keys | ForEach-Object { Write-Output "${_}: $($values[$_])" }
}
```

If you can't register the machines again, use Option 2. If neither fits, contact Microsoft Support.

##### Verify Changes

After making changes, verify the new configuration:

```powershell
# Check WinHTTP proxy
netsh winhttp show proxy

# Check environment variables
[Environment]::GetEnvironmentVariable("HTTP_PROXY", "Machine")
[Environment]::GetEnvironmentVariable("HTTPS_PROXY", "Machine")

# Test connectivity through new proxy
$proxyUri = "http://newproxy.contoso.com:8080"
$webRequest = [System.Net.WebRequest]::Create("https://www.microsoft.com")
$webRequest.Proxy = New-Object System.Net.WebProxy($proxyUri)
$response = $webRequest.GetResponse()
$response.StatusCode
$response.Close()
```

##### Understanding the Impact

Having a proxy server in the POD or Service CIDR ranges may cause:
- **Routing conflicts**: Proxy traffic may be misdirected when AKS workloads are deployed
- **Connectivity issues**: Outbound connections through the proxy may fail
- **AKS deployment problems**: Container image pulls may fail
- **Service mesh conflicts**: If using service mesh, proxy configuration may interfere

##### When to Reconfigure

Consider reconfiguring the proxy server if:
1. You plan to deploy AKS workloads on this cluster
2. The proxy server can be moved to a non-conflicting IP address
3. You want to avoid potential future networking conflicts
4. Your network team can provide an alternative proxy

##### When It's Acceptable to Proceed

You may proceed without changes if:
1. The proxy server is intentionally placed in this range and properly configured
2. Your network routing explicitly handles this scenario
3. You've verified no conflicts exist with your specific AKS deployment plans
4. You've documented this configuration for future reference
5. You've tested connectivity and confirmed it works as expected

---

## Additional Information

### Default AKS CIDR Ranges

- **POD CIDR**: `10.244.0.0/16` (default)
  - Range: `10.244.0.0` to `10.244.255.255`
  - Reserved for Kubernetes pod IP addresses
- **Service CIDR**: `10.96.0.0/12` (default)
  - Range: `10.96.0.0` to `10.111.255.255`
  - Reserved for Kubernetes service IP addresses

### Proxy Configuration Sources

The validator checks the following proxy configuration sources:

1. **WinHTTP Proxy**:
   - System-wide proxy settings
   - Used by Windows services and applications
   - Configured via `netsh winhttp`

2. **WinHTTP Advanced Proxy** (reported by the check as WinInet):
   - Machine-level advanced WinHTTP proxy settings
   - Read with `Get-WinhttpProxy -Advanced`

3. **Environment Variables**:
   - `HTTP_PROXY` (Machine level)
   - `HTTPS_PROXY` (Machine level)
   - Used by many command-line tools and applications

All unique proxy servers found in these sources are checked against the AKS CIDR ranges.

### DNS Resolution

The validator resolves proxy server hostnames to IP addresses using DNS. If DNS resolution fails for a proxy server hostname, that proxy is skipped in the validation.

### Recommended Proxy Server Placement

For optimal network design, place proxy servers in ranges that do not conflict with:
- POD CIDR: `10.244.0.0/16`
- Service CIDR: `10.96.0.0/12`
- Infrastructure IP pools

**Example non-conflicting ranges:**
- `192.168.x.x` - Private network range
- `10.0.x.x` - Private network range (avoid `10.96-10.111` and `10.244`)
- `172.16.x.x` - Private network range

### Proxy Bypass Configuration

If you must keep a proxy server in a conflicting range, consider configuring bypass lists to exclude AKS-related traffic:

```powershell
# Example: Set proxy with bypass list
netsh winhttp set proxy proxy-server="proxyserver.contoso.com:8080" bypass-list="*.local;10.244.*;10.96.*;localhost"
```

This ensures that traffic to AKS CIDR ranges bypasses the proxy, reducing potential conflicts.

### Related Documentation

- [AKS IP Address Planning](https://learn.microsoft.com/en-us/azure/aks/aksarc/aks-hci-ip-address-planning)
- [Azure Local Network Requirements](https://learn.microsoft.com/en-us/azure-stack/hci/concepts/host-network-requirements)
- [Proxy configuration for Azure Local](https://learn.microsoft.com/en-us/azure-stack/hci/manage/configure-proxy-settings)
- [Configure WinHTTP proxy settings](https://learn.microsoft.com/en-us/windows/win32/winhttp/winhttp-autoproxy-support)
