# AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNSClientServerAddress_Readiness

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNSClientServerAddress_Readiness</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment (without ArcGateway), Upgrade (without ArcGateway)</strong></td>
  </tr>
</table>

## Overview

This validator checks that DNS client server addresses are properly configured on the management adapter. DNS servers are required for the validator to test infrastructure IP connectivity to public Azure endpoints.

## Requirements

1. DNS client server addresses must be configured on the management adapter
2. At least one DNS server IP must be available
3. DNS servers must be accessible for connectivity testing

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information.

```json
{
  "Name": "AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNSClientServerAddress_Readiness",
  "DisplayName": "Test DNS client server addresses readiness for all IP in infra IP pool",
  "Title": "Test DNS client server addresses readiness for all IP in infra IP pool",
  "Status": 1,
  "Severity": 2,
  "Description": "Test DNS client server addresses readiness for all IP in infra IP pool",
  "Remediation": "Set DNS client server address correctly on management adapter [ vManagement(ManagementIntent) ] on SERVER01. Check it using Get-DnsClientServerAddress",
  "TargetResourceID": "Infra_IP_Connection_DNSClientReadiness",
  "TargetResourceName": "Infra_IP_Connection_DNSClientReadiness",
  "TargetResourceType": "Infra_IP_Connection_DNSClientReadiness",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "SERVER01",
    "Resource": "DNSClientReadiness",
    "Detail": "[FAILED] Cannot find correctly DNS client server address on host SERVER01.",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

---

### Failure: DNS Client Server Address Not Found

**Error Message:**
```text
[FAILED] Cannot find correctly DNS client server address on host SERVER01.
```

**Root Cause:** No DNS server addresses are configured on the management adapter, or the validator cannot retrieve them. DNS servers are required to resolve public endpoint names during infrastructure IP connectivity testing.

#### Remediation Steps

##### 1. Check Current DNS Configuration

Verify DNS settings on management adapters:

```powershell
# Check DNS servers on all adapters
Get-DnsClientServerAddress -AddressFamily IPv4 |
    Where-Object { $_.ServerAddresses.Count -gt 0 } |
    Format-Table InterfaceAlias, ServerAddresses -AutoSize

# Check specifically on management adapter
$mgmtAdapter = Get-NetAdapter -Name "myAdapter" # Replace with your actual adapter name in the system

if ($mgmtAdapter) {
    Write-Host "Management Adapter: $($mgmtAdapter.Name)" -ForegroundColor Cyan
    $dnsServers = Get-DnsClientServerAddress -InterfaceAlias $mgmtAdapter.Name -AddressFamily IPv4
    Write-Host "DNS Servers: $($dnsServers.ServerAddresses -join ', ')" -ForegroundColor White
} else {
    Write-Host "No management adapter found" -ForegroundColor Red
}
```

##### 2. Configure DNS Servers

Set DNS server addresses on the management adapter:

```powershell
# Set DNS servers on management adapter
$mgmtAdapter = Get-NetAdapter | Where-Object { $_.Name -like "*vManagement*" } | Select-Object -First 1

if ($mgmtAdapter) {
    # Example: Set DNS servers (replace with your actual DNS server IPs)
    $dnsServers = @("192.168.1.100", "192.168.1.101")  # Replace with your DNS servers

    Set-DnsClientServerAddress -InterfaceAlias $mgmtAdapter.Name -ServerAddresses $dnsServers

    # Verify configuration
    Get-DnsClientServerAddress -InterfaceAlias $mgmtAdapter.Name -AddressFamily IPv4 |
        Select-Object InterfaceAlias, ServerAddresses

    Write-Host "✓ DNS servers configured successfully" -ForegroundColor Green
} else {
    Write-Host "✗ Management adapter not found" -ForegroundColor Red
}
```
##### 3. Test DNS Resolution

Verify DNS is working:

```powershell
# Test DNS resolution
$testDomains = @("microsoft.com", "azure.com", "portal.azure.com")

foreach ($domain in $testDomains) {
    try {
        $result = Resolve-DnsName $domain -ErrorAction Stop
        Write-Host "✓ Successfully resolved $domain" -ForegroundColor Green
        Write-Host "  IP: $($result[0].IPAddress)" -ForegroundColor White
    } catch {
        Write-Host "✗ Failed to resolve $domain" -ForegroundColor Red
    }
}
```

##### 4. Check DNS Server Connectivity

Verify the configured DNS servers are reachable:

```powershell
$mgmtAdapter = Get-NetAdapter | Where-Object { $_.Name -like "*vManagement*" } | Select-Object -First 1
$dnsConfig = Get-DnsClientServerAddress -InterfaceAlias $mgmtAdapter.Name -AddressFamily IPv4

foreach ($dnsServer in $dnsConfig.ServerAddresses) {
    Write-Host "`nTesting DNS server: $dnsServer" -ForegroundColor Cyan

    # Test ping
    $ping = Test-Connection -ComputerName $dnsServer -Count 2 -Quiet
    if ($ping) {
        Write-Host "  ✓ Ping successful" -ForegroundColor Green
    } else {
        Write-Host "  ✗ Ping failed" -ForegroundColor Red
    }

    # Test port 53 (DNS)
    $tcpTest = Test-NetConnection -ComputerName $dnsServer -Port 53 -InformationLevel Quiet
    if ($tcpTest) {
        Write-Host "  ✓ Port 53 (DNS) accessible" -ForegroundColor Green
    } else {
        Write-Host "  ✗ Port 53 (DNS) not accessible" -ForegroundColor Red
    }
}
```

##### 5. Check Firewall Rules

Two things on the node can block DNS: an outbound Block rule, or a firewall profile in use whose default outbound action is Block. This check reads the effective firewall state (local rules and Group Policy) for the profiles of the node's connected networks and lists what could block TCP or UDP port 53. It changes nothing:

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

| Result | What to do |
|---|---|
| `NO_LOCAL_DNS_BLOCK_FOUND` | The node's firewall isn't blocking DNS. Go to step 6. |
| `DNS_BLOCK_RULE_CANDIDATE` or `FIREWALL_DEFAULT_OUTBOUND_BLOCK` | Something on the node may block DNS. A listed rule is only a candidate until it is reviewed. Follow step 4 of [DNS server port 53](./Troubleshoot-Network-Test-InfraIP-DNS-Port-53.md#4-check-firewall-rules), which explains each result and who changes what. |
| `FIREWALL_READ_FAILED: <error>` | The firewall state couldn't be read, so nothing is ruled out. Run the check again in an administrator session. If it fails again, contact Microsoft Support with the error. |

##### 6. Check the Domain Secure Channel

While a domain-joined node has no working DNS server, it can lose its secure channel to the domain controllers, and restoring the DNS servers doesn't always repair it. Name lookups and the validator can then pass while domain authentication from this node fails. After DNS works again (step 3), run this check on each node. It changes nothing:

```powershell
& {
    $cs = Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop
    if (-not $cs.PartOfDomain) {
        Write-Output 'NOT_DOMAIN_JOINED'
        return
    }
    try {
        if (Test-ComputerSecureChannel -ErrorAction Stop) {
            Write-Output "SECURE_CHANNEL_OK: $($cs.Domain)"
        } else {
            Write-Output "SECURE_CHANNEL_BROKEN: $($cs.Domain)"
        }
    } catch {
        Write-Output "SECURE_CHANNEL_CHECK_FAILED: $($_.Exception.Message)"
    }
}
```

| Result | What to do |
|---|---|
| `SECURE_CHANNEL_OK: <domain>` or `NOT_DOMAIN_JOINED` | Nothing to repair. Go to step 7. |
| `SECURE_CHANNEL_BROKEN: <domain>` | Reset the secure channel with the command below, then run this check again. If it still prints `SECURE_CHANNEL_BROKEN`, contact Microsoft Support with the output. |
| `SECURE_CHANNEL_CHECK_FAILED: <error>` | The check couldn't run. Confirm step 3 resolves names, then run it again. If it fails again, contact Microsoft Support with the error. |

**Changes:** resets this node's secure channel to a domain controller of the node's domain. The computer account, its password, and the DNS settings are not changed.

```powershell
& {
    $domain = "$((Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop).Domain)"
    nltest "/sc_reset:$domain"
}
```

##### 7. Retry the Validation

After configuring DNS servers, re-run the Environment Validator.

---

## Additional Information

### Why DNS is Required

The infrastructure IP connectivity validator needs DNS to:

1. **Resolve public Azure endpoint names** - Endpoints like `management.azure.com`, `login.microsoftonline.com`
2. **Test name resolution** - Validates infrastructure IPs can reach DNS servers
3. **Verify end-to-end connectivity** - From infrastructure IP → DNS → Public endpoint

### DNS Server Requirements

For Azure Local deployments:

| Deployment Type | DNS Requirements |
|----------------|------------------|
| **Static IP** | Must manually configure DNS servers on management adapter |
| **DHCP** | DNS servers should be provided by DHCP server |
| **Domain-joined** | Use domain DNS servers (typically domain controllers) |
| **Workgroup** | Use corporate DNS servers or public DNS (e.g., 8.8.8.8) |

### Recommended DNS Server Configuration

**For production deployments:**
- Use at least 2 DNS servers for redundancy
- DNS servers should be internal corporate DNS that can resolve public names
- DNS servers must be reachable from infrastructure IP pool

**Example configurations:**
```powershell
# Domain-joined (recommended)
$dnsServers = @("10.0.0.1", "10.0.0.2")  # Domain controllers

# Workgroup with corporate DNS
$dnsServers = @("192.168.1.10", "192.168.1.11")  # Corporate DNS servers

# Testing only (not recommended for production)
$dnsServers = @("8.8.8.8", "8.8.4.4")  # Google Public DNS
```
### Common DNS Configuration Issues

#### Issue: DNS servers configured but not working

**Solution:**
```powershell
# Flush DNS cache
Clear-DnsClientCache

# Reset DNS client
Restart-Service Dnscache

# Test again
Resolve-DnsName microsoft.com
```

#### Issue: DNS servers not accessible from infrastructure IPs

**Solution:**
- Ensure DNS servers are on a routable network from infrastructure IP subnet
- Check firewall rules between infrastructure IP pool and DNS servers
- Verify routing tables allow traffic to DNS servers
- Test connectivity using `Test-NetConnection -ComputerName <DNSServer> -Port 53`

### DNS and Infrastructure IP Pool

The infrastructure IP pool must be able to reach DNS servers:

```
Infrastructure IP Pool (e.g., 10.0.0.100-10.0.0.150)
           ↓
       Default Gateway
           ↓
       DNS Servers (e.g., 192.168.1.100)
           ↓
       Public Internet / Azure Endpoints
```

Ensure:
- Infrastructure IPs can reach default gateway
- Default gateway can route to DNS servers
- DNS servers can resolve public names

### Prerequisites for This Validator

This validator requires:
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_Hyper_V_Readiness** - Hyper-V installed
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_VMSwitch_Readiness** - Virtual switch exists
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_MANAGEMENT_VNIC_Readiness** - Management vNIC exists
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_vNIC_Readiness** - Test vNIC can be created

### Related Validators

Validators that run after this validator:
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_IPReadiness** - Tests infrastructure IP assignment
- **AzureLocal_NetworkInfraConnection_Test_Infra_IP_Connection_DNS_Server_Port_53** - Tests DNS port 53 connectivity

### Related Documentation

- [Azure Local host network requirements](https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements)
- [Firewall requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/concepts/firewall-requirements)
