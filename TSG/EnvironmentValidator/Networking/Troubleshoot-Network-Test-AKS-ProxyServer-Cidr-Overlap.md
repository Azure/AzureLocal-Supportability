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

Read every machine first. Run the block below on each machine. It changes nothing. It reads the three proxy sources the check reads: WinHTTP, the WinHTTP advanced proxy (`Get-WinhttpProxy -Advanced`, which the check reports as WinInet) and the `HTTP_PROXY` and `HTTPS_PROXY` machine variables. It prints each source's proxy and the WinHTTP and advanced bypass lists. It stops on a machine that uses Arc gateway, has no proxy, or whose sources don't have the same proxy, and when the WinHTTP and advanced bypass lists don't have the same entries. Otherwise it prints the `Current proxy` and `Current bypass list` lines, with every entry of the WinHTTP bypass list, and ends with `PROXY_READ_OK`.

Save the output of every machine. Compare the `Current proxy` and `Current bypass list` lines of all machines. If any machine's lines differ from the others, don't change the proxy: contact Microsoft Support with the saved output. If a machine stops with another result, do what its row in the table says.

```powershell
& {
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
    $sources = [ordered]@{
        'WinHTTP'          = & $pair $winhttp
        'WinHTTP advanced' = & $pair $advanced
        'Environment'      = $(if ($envHttp -or $envHttps) { "$(& $norm $envHttp)|$(& $norm $envHttps)" } else { '' })
    }
    $shown = @($sources.Keys | ForEach-Object { "$_=$(if ($sources[$_]) { $sources[$_] } else { 'none' })" }) -join '; '
    Write-Output "Proxy sources: $shown"
    Write-Output "Bypass lists: WinHTTP=$bypass; WinHTTP advanced=$advBypass"
    if (@($sources.Values | Where-Object { $_ -match 'localhost:40343' }).Count -gt 0) { Write-Output "PROXY_ARC_GATEWAY: $shown"; return }
    $found = @($sources.Values | Where-Object { $_ } | Sort-Object -Unique)
    if ($found.Count -eq 0) { Write-Output 'PROXY_NONE'; return }
    if ($found.Count -gt 1 -or @($sources.Values | Where-Object { -not $_ }).Count -gt 0) { Write-Output "PROXY_SOURCES_DIFFER: $shown"; return }
    # Compare the WinHTTP and advanced bypass lists as case-insensitive sets.
    $set = { param($list) @("$list" -split '[;,\s]+' | ForEach-Object { $_.Trim().ToLowerInvariant() } | Where-Object { $_ } | Sort-Object -Unique) }
    $win = @(& $set $bypass)
    $adv = @(& $set $advBypass)
    $onlyWin = @($win | Where-Object { $_ -notin $adv })
    $onlyAdv = @($adv | Where-Object { $_ -notin $win })
    if ($onlyWin.Count -gt 0 -or $onlyAdv.Count -gt 0) {
        $a = $(if ($onlyWin.Count -gt 0) { $onlyWin -join ',' } else { 'none' })
        $b = $(if ($onlyAdv.Count -gt 0) { $onlyAdv -join ',' } else { 'none' })
        Write-Output "PROXY_BYPASS_DIFFER: only in WinHTTP: $a; only in WinHTTP advanced: $b"
        return
    }
    # The proxy update and Arc registration replace the whole bypass list, so keep every WinHTTP entry (comma-separated).
    $bypassList = @($bypass -split '[;,\s]+' | Where-Object { $_ }) -join ','
    Write-Output "Current proxy: $envHttp"
    Write-Output "Current bypass list: $bypassList"
    Write-Output 'PROXY_READ_OK'
}
```

| Result | Meaning and what to do |
|---|---|
| `PROXY_READ_OK` | This machine has one proxy and one bypass list in all its sources. Nothing changed. Save its `Current proxy` and `Current bypass list` lines and run the block on the next machine. When every machine shows the same lines, change the proxy on the path that fits your instance, below. |
| `PROXY_ARC_GATEWAY: <sources>` | This machine uses Arc gateway: its HTTPS proxy is the local Arc proxy `http://localhost:40343`. Nothing changed. Don't replace it; follow [Register Azure Local with Azure Arc using Arc gateway](https://learn.microsoft.com/azure/azure-local/deploy/deployment-with-azure-arc-gateway) and, after deployment, [Update proxy settings after deployment](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings). |
| `PROXY_NONE` | None of the three sources has a proxy on this machine, so there is nothing to replace. Nothing changed. If the check reported a proxy on another machine, run the block on that machine. |
| `PROXY_SOURCES_DIFFER: <sources>` | The three sources don't have the same proxy. Nothing changed. Make them the same the supported way: [Fix the proxy through Arc registration](#fix-the-proxy-through-arc-registration) on a machine that isn't deployed yet, or `Update-AzureLocalProxy` on a deployed instance on 2610 or later. If neither fits, contact Microsoft Support with this output. |
| `PROXY_BYPASS_DIFFER: <entries>` | The proxy is the same in every source, but the WinHTTP and advanced bypass lists aren't: the line names each entry that is in only one of them. Nothing changed, so no entry is dropped. Make the lists the same the supported way, as for `PROXY_SOURCES_DIFFER`, or contact Microsoft Support with this output. |
| `PROXY_UNREAD: <error>` | The proxy settings couldn't be read. Nothing changed. Run step 1 under **Verify Proxy Server Configuration** and contact Microsoft Support with its output. |

Then pick the path that fits your instance. You choose it; the block doesn't:

- **A deployed instance on Azure Local 2610 or later:** change the proxy with the update, as described next.
- **A deployed instance on a release before 2610:** `Update-AzureLocalProxy` needs 2610 or later ([Update proxy settings after deployment](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings)). Update the instance to 2610 or later first and then change the proxy with the update, or contact Microsoft Support with the saved output. Don't register the machines with Azure Arc again: that's only for machines that aren't deployed yet.
- **Machines that aren't deployed yet:** go to [Fix the proxy through Arc registration](#fix-the-proxy-through-arc-registration).

**Change the proxy with the update (a deployed instance on 2610 or later).** Follow the steps to change the enterprise proxy in [Update proxy settings after deployment](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings): import the `ProxyConfiguration` module, then run `Update-AzureLocalProxy` once, on one machine, with your new proxy server as `-ProxyServer` and the saved `Current bypass list` line as `-BypassList`. It shows the planned values and applies them only when you enter `Yes`. Then run **Verify Changes** on each machine.

**Changes:** on every machine of the instance, the update replaces the proxy server and the bypass list in WinHTTP and WinINET and the `HTTP_PROXY` and `HTTPS_PROXY` machine environment variables, and updates the proxy configuration of Azure Arc resource bridge. The bypass list is the list you give it, so it keeps every entry of the saved `Current bypass list` line. The update writes the `NO_PROXY` machine variable from that list too, plus the required entries it adds itself (see the Learn article). So an entry that is only in `NO_PROXY` now, other than those added entries, isn't kept. Existing AKS clusters don't receive the change; see the Learn article.

Before you enter `Yes`, keep the saved output of every machine, and keep the old proxy working until **Verify Changes** passes on every machine. The saved `Current proxy` and `Current bypass list` lines are what you need to undo the change: run `Update-AzureLocalProxy` again with the saved proxy as `-ProxyServer` and the full saved list as `-BypassList`. If the update fails or ends partway, or the instance loses its Azure connection, don't run it again. Stop and contact Microsoft Support with the saved output and the logs in `C:\MASLogs` ([Troubleshoot proxy updates](https://learn.microsoft.com/azure/azure-local/manage/update-proxy-settings#troubleshoot-proxy-updates)).

The update also replaces the bypass list of Azure Arc resource bridge with the list you give it. The block reads only the machines' lists, so if the resource bridge was given bypass entries of its own (for example for a private endpoint), don't enter `Yes`: contact Microsoft Support, because the update would remove those entries.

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

Use this only on machines that aren't deployed yet. Don't use it on a deployed instance, whatever its release. [Proxy requirements](https://learn.microsoft.com/azure/azure-local/plan/cloud-deployment-network-considerations#proxy-requirements) says: "Since Azure Local 2506, you no longer configure the host proxy manually. For initial deployment, provide the enterprise proxy server and proxy bypass list during Arc registration."

**Operator action.** Register each machine with Azure Arc again, with the new proxy server and the full bypass list. On Azure Local 2508 and later, first unregister the machine with `Invoke-AzStackHCiArcReset` and then register it again, as [Unregister and re-register Azure Local machines](https://learn.microsoft.com/azure/azure-local/manage/unregister-register-machine) describes. To register, follow the proxy steps in [Register Azure Local with Azure Arc without using Arc gateway](https://learn.microsoft.com/azure/azure-local/deploy/deployment-without-azure-arc-gateway?pivots=register-proxy). Start the bypass list from the saved `Current bypass list` line that Option 1 printed. If Option 1 stopped before that line, do what its result row says, then run Option 1 again and use the `Current bypass list` line it prints. If it stops again, contact Microsoft Support with its output. Check it against the bypass requirements in that article. Done when the check below prints `PROXY_SET` on every machine and its four lines show the new proxy server. Then run the deployment validation again, for example with **Try again** on the **Validation** tab in the Azure portal. If it still reports this check, contact Microsoft Support.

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

On a release before 2508, Learn describes no way to undo a machine's registration other than installing the operating system again. Contact Microsoft Support before you do that. If you can't register the machines again, use Option 2. If neither fits, contact Microsoft Support.

##### Verify Changes

After making changes, run this check on each machine. It reads the proxy that the machine now uses (WinHTTP and the `HTTP_PROXY` and `HTTPS_PROXY` machine variables) and sends one request to `https://www.microsoft.com` through the `HTTPS_PROXY` proxy. It changes nothing:

```powershell
& {
    Write-Output "WinHTTP: $((netsh winhttp show proxy | Where-Object { $_ -match 'Proxy Server|Direct access' }) -join ' ')"
    $httpProxy = [Environment]::GetEnvironmentVariable('HTTP_PROXY', 'Machine')
    $httpsProxy = [Environment]::GetEnvironmentVariable('HTTPS_PROXY', 'Machine')
    Write-Output "HTTP_PROXY: $httpProxy"
    Write-Output "HTTPS_PROXY: $httpsProxy"
    if (-not $httpsProxy) {
        Write-Output 'PROXY_NOT_SET'
        return
    }
    # Invoke-WebRequest needs a URI; a value such as proxy.contoso.com:8080 has no scheme.
    $proxyUri = $httpsProxy
    if ($proxyUri -notmatch '://') { $proxyUri = "http://$proxyUri" }
    Write-Output "Proxy used for the test: $proxyUri"
    try {
        $response = Invoke-WebRequest -Uri 'https://www.microsoft.com' -Proxy $proxyUri -UseBasicParsing -TimeoutSec 30 -ErrorAction Stop
        Write-Output "PROXY_CONNECT_OK: $($response.StatusCode) through $proxyUri"
    } catch {
        Write-Output "PROXY_CONNECT_FAILED: $proxyUri $($_.Exception.Message)"
    }
}
```

| Result | What to do |
|---|---|
| `PROXY_CONNECT_OK` | This machine reaches the internet through its proxy. Check that the lines above it show the new proxy server, then run the check on the next machine. |
| `PROXY_CONNECT_FAILED` | The request through the proxy failed. The line names the proxy and the error. Keep the old proxy working, and check the proxy server and its bypass list. If you changed the proxy with the update, undo it as described there. |
| `PROXY_NOT_SET` | The machine has no `HTTPS_PROXY` value. If you removed the proxy with Option 3, this is expected. Otherwise the change didn't reach this machine: run the check in [Fix the proxy through Arc registration](#fix-the-proxy-through-arc-registration) on it and contact Microsoft Support with both outputs. |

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
