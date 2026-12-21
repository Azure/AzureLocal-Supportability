# AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNS_Server_Port_53

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNS_Server_Port_53</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong> (or <strong>Warning</strong> if proxy is enabled): This validator will block operations until remediated, or provide a warning if proxy is configured.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment (without ArcGateway), Upgrade (without ArcGateway)</strong></td>
  </tr>
</table>

## Overview

This validator tests TCP connectivity from infrastructure pool IPs to DNS servers on port 53. This ensures that services running on infrastructure IPs will be able to perform DNS name resolution for accessing Azure services and other resources.

## Requirements

1. Infrastructure IPs must be able to reach DNS servers on TCP port 53
2. DNS servers must be configured and accessible
3. Network path must allow DNS traffic from infrastructure IPs
4. Firewall rules must permit DNS queries (TCP port 53)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field.

```json
{
  "Name": "AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNS_Server_Port_53",
  "DisplayName": "Test DNS server port connection for all IP in infra IP pool",
  "Title": "Test DNS server port connection for all IP in infra IP pool",
  "Status": 1,
  "Severity": 2,
  "Description": "Test DNS server port connection for all IP in infra IP pool",
  "Remediation": "Make sure infra IP 10.0.0.100 could connect to your DNS server correctly.",
  "TargetResourceID": "Infra_IP_Connection_DNS_Connection_10.0.0.100",
  "TargetResourceName": "Infra_IP_Connection_DNS_Connection_10.0.0.100",
  "TargetResourceType": "Infra_IP_Connection_DNS_Connection_10.0.0.100",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "SERVER01",
    "Resource": "10.0.0.100-Ethernet",
    "Detail": "[FAILED] Connection from 10.0.0.100 (via physical adapter Ethernet) to DNS server port 53 failed after 3 attempts. DNS server used: 192.168.1.100 192.168.1.101",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Failure: Cannot Connect to DNS Server Port 53

**Error Message:**
```text
[FAILED] Connection from 10.0.0.100 (via physical adapter Ethernet) to DNS server port 53 failed after 3 attempts. DNS server used: 192.168.1.100 192.168.1.101
```

**Root Cause:** Infrastructure IP cannot establish TCP connection to DNS servers on port 53. Possible causes:
- DNS servers are not reachable from infrastructure IP subnet
- Firewall blocking DNS traffic
- DNS servers not listening on TCP port 53
- Network routing issues
- DNS servers offline or misconfigured

#### Remediation Steps

##### 1. Verify DNS Server Configuration

Check which DNS servers are being tested:

```powershell
# Get DNS servers configured on management adapter
$mgmtAdapter = Get-NetAdapter -Name "MyAdapterName" # Replace with the actual name in the system
$dnsServers = (Get-DnsClientServerAddress -InterfaceAlias $mgmtAdapter.Name -AddressFamily IPv4).ServerAddresses

Write-Host "DNS Servers configured:" -ForegroundColor Cyan
$dnsServers | ForEach-Object { Write-Host "  $_" -ForegroundColor White }
```

##### 2. Test DNS Server Connectivity from Management IP

First verify DNS works from management IP:

```powershell
# Test from management IP
$mgmtIP = (Get-NetIPAddress -InterfaceAlias $mgmtAdapter.Name -AddressFamily IPv4 |
    Where-Object { $_.IPAddress -notlike "169.254.*" }).IPAddress

Write-Host "Testing from management IP: $mgmtIP" -ForegroundColor Cyan

foreach ($dnsServer in $dnsServers) {
    Write-Host "`nTesting DNS server: $dnsServer" -ForegroundColor Yellow

    # Ping test
    $ping = Test-Connection -ComputerName $dnsServer -Count 2 -Quiet
    Write-Host "  Ping: $(if ($ping) { '✓ Success' } else { '✗ Failed' })" -ForegroundColor $(if ($ping) { 'Green' } else { 'Red' })

    # TCP Port 53 test
    $tcpTest = Test-NetConnection -ComputerName $dnsServer -Port 53 -InformationLevel Quiet
    Write-Host "  Port 53 (TCP): $(if ($tcpTest) { '✓ Open' } else { '✗ Closed/Filtered' })" -ForegroundColor $(if ($tcpTest) { 'Green' } else { 'Red' })

    # UDP Port 53 test (typical DNS)
    # Note: Test-NetConnection doesn't support UDP well, but DNS primarily uses UDP
    try {
        $dnsResolve = Resolve-DnsName microsoft.com -Server $dnsServer -ErrorAction Stop
        Write-Host "  DNS Resolution: ✓ Working" -ForegroundColor Green
    } catch {
        Write-Host "  DNS Resolution: ✗ Failed" -ForegroundColor Red
    }
}
```

##### 3. Check Routing from Infrastructure IP Subnet

Verify routing configuration:

```powershell
# Check routing table
Get-NetRoute | Where-Object { $_.DestinationPrefix -eq "0.0.0.0/0" } |
    Format-Table DestinationPrefix, NextHop, InterfaceAlias, RouteMetric -AutoSize

# For infrastructure IP subnet, verify gateway can reach DNS servers
$infraGateway = "10.0.0.1"  # Your infrastructure IP gateway
$dnsServer = "192.168.1.100"  # Your DNS server

Write-Host "`nChecking if gateway $infraGateway can reach DNS server $dnsServer" -ForegroundColor Cyan
# This assumes you can access the gateway - may need to check on gateway device
```

##### 4. Check Firewall Rules

DNS traffic from the node can be blocked by the firewall on the node itself, or by a firewall on the network between the node and the DNS server. On the node, two things can block it: an outbound Block rule, or a firewall profile in use whose default outbound action is Block, which blocks everything that no Allow rule permits. This check reads the effective firewall state (local rules and Group Policy) for the profiles of the node's connected networks and lists what could block TCP or UDP port 53. It changes nothing:

```powershell
& {
    try {
        $profiles = @(Get-NetFirewallProfile -PolicyStore ActiveStore -ErrorAction Stop)
    } catch {
        Write-Output "FIREWALL_READ_FAILED: $($_.Exception.Message)"
        return
    }
    try {
        $rules = @(Get-NetFirewallRule -PolicyStore ActiveStore -Direction Outbound -Enabled True -ErrorAction Stop)
    } catch {
        if ("$($_.CategoryInfo.Category)" -ne 'ObjectNotFound') {
            Write-Output "FIREWALL_READ_FAILED: $($_.Exception.Message)"
            return
        }
        $rules = @()
    }
    # Profiles in use: the categories of this node's connected networks (all three if they can't be read)
    $inUse = @(Get-NetConnectionProfile -ErrorAction SilentlyContinue | ForEach-Object {
        switch ("$($_.NetworkCategory)") { 'DomainAuthenticated' { 'Domain' } 'Private' { 'Private' } 'Public' { 'Public' } }
    } | Sort-Object -Unique)
    if ($inUse.Count -eq 0) { $inUse = @('Domain', 'Private', 'Public') }
    $defaultBlock = @($profiles | Where-Object { "$($_.Enabled)" -eq 'True' -and "$($_.DefaultOutboundAction)" -eq 'Block' -and "$($_.Name)" -in $inUse })
    # Enabled outbound rules on a profile in use whose protocol and remote port can carry DNS (TCP or UDP port 53)
    $unreadable = @()
    $dnsRules = @($rules | Where-Object {
        $ruleProfile = "$($_.Profile)"
        try {
            $pf = $_ | Get-NetFirewallPortFilter -ErrorAction Stop
        } catch {
            $unreadable += "$($_.Exception.Message)"
            return $false
        }
        $port53 = @(@($pf.RemotePort) | Where-Object {
            "$_" -eq 'Any' -or "$_" -eq '53' -or
            ("$_" -match '^(\d+)-(\d+)$' -and [int]$Matches[1] -le 53 -and [int]$Matches[2] -ge 53) })
        ($ruleProfile -eq 'Any' -or @($inUse | Where-Object { $ruleProfile -match $_ }).Count -gt 0) -and
            "$($pf.Protocol)" -in @('TCP', 'UDP', 'Any') -and $port53.Count -gt 0
    })
    if ($unreadable.Count -gt 0) {
        Write-Output "FIREWALL_READ_FAILED: the ports of $($unreadable.Count) rule(s) couldn't be read: $($unreadable[0])"
        return
    }
    $blockRules = @($dnsRules | Where-Object { "$($_.Action)" -eq 'Block' })
    $allowRules = @($dnsRules | Where-Object { "$($_.Action)" -eq 'Allow' })
    if ($blockRules.Count -gt 0) { Write-Output "DNS_BLOCK_RULE_CANDIDATE: $($blockRules.Count) rule(s)" }
    if ($defaultBlock.Count -gt 0) { Write-Output "FIREWALL_DEFAULT_OUTBOUND_BLOCK: $(@($defaultBlock.Name) -join ', ')" }
    if ($blockRules.Count -eq 0 -and $defaultBlock.Count -eq 0) { Write-Output 'NO_LOCAL_DNS_BLOCK_FOUND' }
    $show = @($blockRules)
    if ($defaultBlock.Count -gt 0) { $show += $allowRules }
    foreach ($r in $show) {
        $pf = $r | Get-NetFirewallPortFilter
        $af = $r | Get-NetFirewallAddressFilter
        $app = $r | Get-NetFirewallApplicationFilter
        $svc = $r | Get-NetFirewallServiceFilter
        $iface = $r | Get-NetFirewallInterfaceFilter
        Write-Output ("  {0} rule '{1}' ({2}): protocol {3}, remote port {4}, remote address {5}, program {6}, service {7}, interface {8}, profile {9}, source {10}" -f
            $r.Action, $r.Name, $r.DisplayName, $pf.Protocol, (@($pf.RemotePort) -join ';'), (@($af.RemoteAddress) -join ';'),
            $app.Program, $svc.Service, (@($iface.InterfaceAlias) -join ';'), $r.Profile, $r.PolicyStoreSourceType)
    }
}
```

It prints one or two result lines, then one line for each rule to review.

| Result | What it means |
|---|---|
| `DNS_BLOCK_RULE_CANDIDATE: <count> rule(s)` | Enabled outbound Block rules on a profile in use name TCP or UDP port 53 (or any port). Each is only a candidate. It blocks this DNS traffic only if its remote address includes the DNS server (`Any`, the server's address, or a range or subnet that contains it), its program and service are `Any` or the ones that send the request, and its interface is `Any` or the adapter the traffic leaves on (step 1). Review each listed line against the DNS servers from step 1. |
| `FIREWALL_DEFAULT_OUTBOUND_BLOCK: <profiles>` | A profile in use blocks outbound traffic by default, so DNS works only where an outbound Allow rule permits it. The listed Allow rules are the ones that name port 53. DNS to these servers works only if they allow both TCP and UDP port 53 to the DNS servers, for the program or service that sends the request, on the adapter it leaves on. |
| `NO_LOCAL_DNS_BLOCK_FOUND` | No outbound Block rule on a profile in use names port 53, and no profile in use blocks outbound traffic by default. The node's firewall isn't blocking DNS. If the validator still fails this test (step 9), the cause is on the DNS server or on the network path: the DNS server doesn't accept TCP port 53 from the infrastructure IP subnet (it answers only UDP, its own firewall drops the traffic, or it allows only the management IPs), or a firewall on the network path drops it. If step 1 shows a wrong DNS server address, fix the address instead; see [DNS client server address readiness](./Troubleshoot-Network-Test-InfraIP-DNS-Client-Readiness.md). |
| `FIREWALL_READ_FAILED: <error>` | The firewall state couldn't be read, so nothing is ruled out. Run the check again in an administrator session. If it fails again, contact Microsoft Support with the error. |

Also check that the DNS Client service is running:

```powershell
Get-Service Dnscache | Select-Object Name, Status, StartType
```

**Changes:** changing a local rule on the node changes only that rule on this node; other rules and other nodes are not changed. A change in a Group Policy Object applies to every computer in that policy's scope, including the other nodes. A change on the DNS server or on a network firewall changes only the settings of that server or firewall.

**Operator action.** The owner of this node's firewall policy reviews what the check listed; a rule may have been added on purpose. For `DNS_BLOCK_RULE_CANDIDATE`, they change only a rule that the review shows matches this DNS traffic (remote address, program, service, interface, and profile): a local rule on this node with `Disable-NetFirewallRule -Name` and the rule's `Name` (`Enable-NetFirewallRule` with the same name undoes it), a rule whose source is `GroupPolicy` in that Group Policy. A rule that doesn't match is left alone. For `FIREWALL_DEFAULT_OUTBOUND_BLOCK`, they add or correct an outbound Allow rule for TCP and UDP port 53 to the DNS servers, locally or in the Group Policy that sets the profile. For `NO_LOCAL_DNS_BLOCK_FOUND` when the validator still fails this test, the DNS server owner and the network team check both ends: each DNS server accepts TCP and UDP port 53 from the infrastructure IP subnet and the management IPs, in its DNS service and in its own firewall, and each network firewall on the path (step 6 shows the path) allows that traffic to the DNS servers. Done when the Environment Validator (step 9) reports this test as passed on this node: every `AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNS_Server_Port_53` result whose `AdditionalData.Source` is this node has `Status` 0 (`AdditionalData.Status` `SUCCESS`).

##### 5. Verify DNS Servers Are Operational

Check DNS server status. This check runs from the management IP. The validator connects to TCP port 53 from the infrastructure IPs and doesn't ping the DNS servers, so a failed ping here doesn't mean the validator fails, and a pass here doesn't mean it passes. If DNS resolution works but TCP port 53 doesn't, the server answers only UDP or drops TCP; the validator needs TCP port 53.

```powershell
foreach ($dnsServer in $dnsServers) {
    Write-Host "`nDNS Server: $dnsServer" -ForegroundColor Cyan

    # Test basic connectivity (ICMP can be filtered, so the port test runs either way)
    $reachable = Test-Connection -ComputerName $dnsServer -Count 1 -Quiet
    if (-not $reachable) {
        Write-Host "  ✗ DNS server doesn't answer ping (ICMP may be filtered)" -ForegroundColor Yellow
    }

    # Test DNS service is listening
    $portOpen = Test-NetConnection -ComputerName $dnsServer -Port 53 -WarningAction SilentlyContinue
    if ($portOpen.TcpTestSucceeded) {
        Write-Host "  ✓ DNS service is listening on port 53" -ForegroundColor Green
    } else {
        Write-Host "  ✗ TCP port 53 isn't reachable" -ForegroundColor Red
        Write-Host "    Check that the DNS server accepts TCP port 53 (DNS service and its own firewall), then the network path" -ForegroundColor Yellow
    }

    # Test actual DNS resolution
    try {
        $result = Resolve-DnsName -Name "microsoft.com" -Server $dnsServer -ErrorAction Stop
        Write-Host "  ✓ DNS resolution is working" -ForegroundColor Green
    } catch {
        Write-Host "  ✗ DNS resolution failed: $($_.Exception.Message)" -ForegroundColor Red
    }
}
```

##### 6. Check Network Path Between Infrastructure IP and DNS

Verify network connectivity path:

```powershell
# Trace route from management IP to DNS server (as a proxy for infrastructure IP path)
$dnsServer = $dnsServers[0]
Write-Host "Tracing route to DNS server $dnsServer..." -ForegroundColor Cyan
Test-NetConnection -ComputerName $dnsServer -TraceRoute |
    Select-Object -ExpandProperty TraceRoute
```

**Network path requirements:**
- Infrastructure IP subnet → Default Gateway → DNS Server subnet
- All routers/firewalls in path must allow DNS traffic (port 53 TCP/UDP)
- VLANs must be properly configured and routed

##### 7. Test with Manual Connection from Infrastructure IP

If possible, manually test from an infrastructure IP:

```powershell
# This requires temporarily assigning an infrastructure IP to test with
$testIP = "10.0.0.100"  # Infrastructure IP
$dnsServer = "192.168.1.100"  # Your DNS server

# Use Test-NetConnection with specific source if possible
# Note: Windows doesn't directly support source IP specification in Test-NetConnection
# The validator uses curl.exe internally with --interface parameter

# Alternative: Use PowerShell TCP client
$tcpClient = New-Object System.Net.Sockets.TcpClient
try {
    $tcpClient.Connect($dnsServer, 53)
    if ($tcpClient.Connected) {
        Write-Host "✓ Successfully connected to $dnsServer :53" -ForegroundColor Green
        $tcpClient.Close()
    }
} catch {
    Write-Host "✗ Failed to connect to $dnsServer :53" -ForegroundColor Red
    Write-Host "  Error: $($_.Exception.Message)" -ForegroundColor Yellow
}
```

##### 8. If Using Proxy

If proxy is enabled, DNS connectivity failure is downgraded to WARNING severity:

**Why:** When proxy is configured, DNS resolution may happen on the proxy server rather than from the infrastructure IP directly.

**Considerations:**
- Proxy must be configured to handle DNS requests
- Proxy must be reachable from infrastructure IPs
- Some Azure services may require direct DNS connectivity even with proxy

**Check proxy configuration:**
```powershell
# Check proxy settings
Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" |
    Select-Object ProxyEnable, ProxyServer

# Check WinHTTP proxy
netsh winhttp show proxy
```

##### 9. Retry the Validation

After fixing DNS connectivity issues, re-run the Environment Validator.

---

## Additional Information

### Why DNS Port 53 Connectivity Is Important

Azure Local services running on infrastructure IPs need DNS for:

1. **Azure service endpoint resolution** - Resolving names like `management.azure.com`, `login.microsoftonline.com`
2. **Certificate validation** - Accessing CRL/OCSP endpoints for certificate validation
3. **Service discovery** - Finding other cluster services and resources
4. **Monitoring and telemetry** - Sending data to Azure monitoring endpoints

### TCP vs UDP for DNS

DNS typically uses:
- **UDP port 53** - Primary protocol for DNS queries (fast, lightweight)
- **TCP port 53** - Used for large responses, zone transfers, and some security features

The validator tests **TCP port 53** because:
- More reliable for connectivity testing
- Required for DNSSEC and large responses
- Indicates DNS server is fully operational

### Retry Logic

The validator attempts DNS connectivity **10 times** (configurable via retryTimes parameter) before reporting failure:
- Each attempt tests TCP connection to port 53
- Short delays between retries
- Tests against all configured DNS servers
- Stops on first successful connection

### Severity Levels

| Configuration | Severity | Reason |
|--------------|----------|--------|
| **No proxy** | CRITICAL | DNS connectivity is essential |
| **Proxy enabled** | WARNING | DNS may be handled by proxy |

### Infrastructure IP → DNS Path

```
Infrastructure IP (10.0.0.100)
        ↓
    vNIC on Virtual Switch
        ↓
    Physical Adapter (Ethernet)
        ↓
    Network Switch/Router
        ↓
    Default Gateway (10.0.0.1)
        ↓
    Network Infrastructure
        ↓
    DNS Server (192.168.1.100) Port 53
```

Each hop must allow and route DNS traffic correctly.

### Common DNS Connectivity Issues

| Issue | Symptoms | Solution |
|-------|----------|----------|
| **Firewall blocking** | Timeout on port 53 | Allow DNS in firewall rules |
| **DNS server offline** | No response | Check DNS server status |
| **Routing issue** | Cannot reach DNS subnet | Fix routing tables/gateway config |
| **Wrong DNS IPs** | Connection refused | Verify DNS server IPs are correct |
| **VLAN misconfiguration** | Intermittent failures | Check VLAN settings on switches |
| **DNS service not running** | Port closed | Start DNS service on DNS server |

### Alternative DNS Testing Tools

For advanced troubleshooting:

```powershell
# nslookup with specific DNS server
nslookup microsoft.com 192.168.1.100

# Resolve-DnsName with specific server
Resolve-DnsName -Name microsoft.com -Server 192.168.1.100 -Type A

# Test DNS port with Test-NetConnection
Test-NetConnection -ComputerName 192.168.1.100 -Port 53

### DNS Server Requirements

For Azure Local deployments:

| DNS Server Type | Requirements |
|----------------|--------------|
| **Domain Controllers** | Must be reachable from infrastructure IPs |
| **Corporate DNS** | Must resolve external/public names |
| **Public DNS** | Use only for testing (not recommended for production) |
| **Forwarders** | Must be configured if internal DNS does not resolve public names |


**Best practice**: Use at least 2 DNS servers for redundancy.

### Prerequisites for This Validator

Requires these validators to pass first:
- Hyper-V Readiness
- VMSwitch Readiness
- Management vNIC Readiness
- Test vNIC Readiness
- DNS Client Readiness
- **IP Readiness** - Infrastructure IP must be configured and reach gateway

### Related Validators

After this validator passes, the validator tests connectivity to Azure endpoints (if DNS passed).

### Related Documentation

- [DNS requirements](https://learn.microsoft.com/windows-server/networking/dns/dns-top)
- [Azure Local firewall requirements](https://learn.microsoft.com/en-us/azure/azure-local/concepts/firewall-requirements)
- [Network requirements](https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements)
