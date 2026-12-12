The issue is during Solution upgrade, the step to set trusted host failed due to the existing group policy settings on some customer settings. This TSG will explain how to modify the group policies and resume upgrade. 
# Symptoms
This exception message will be thrown during Solution upgrade and can be seen from the Portal. 
**Exception**:
`Type 'SetTrustedHosts' of Role 'BareMetal' raised an exception: The config setting TrustedHosts cannot be changed because is controlled by policies. The policy would need to be set to "Not Configured" in order to change the config setting.`



# Issue Validation
Run this in PowerShell on each host. It reads the **Trusted Hosts** Group Policy setting, which is stored under `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Client`: the value `TrustedHosts` is 1 when the policy is enabled and 0 when it's disabled, and `TrustedHostsList` holds the list of hosts. Either state means the policy is configured. It prints one result line, and the configured list when there is one. This check changes nothing.

```powershell
$policy = Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WinRM\Client' -ErrorAction SilentlyContinue
if ($null -ne $policy -and $null -ne $policy.TrustedHosts) {
    'TRUSTEDHOSTS_POLICY_CONFIGURED'
    $state = if ("$($policy.TrustedHosts)" -eq '0') { 'Disabled' } else { 'Enabled' }
    if ($policy.TrustedHostsList) {
        "The Trusted Hosts policy is $state on $env:COMPUTERNAME (hosts: $($policy.TrustedHostsList))."
    } else {
        "The Trusted Hosts policy is $state on $env:COMPUTERNAME."
    }
} else {
    'TRUSTEDHOSTS_POLICY_NOT_CONFIGURED'
}
```

- `TRUSTEDHOSTS_POLICY_CONFIGURED`: the Trusted Hosts policy is set on this host, so the upgrade can't change TrustedHosts. This is the issue; go to **Mitigation Details**.
- `TRUSTEDHOSTS_POLICY_NOT_CONFIGURED`: the policy is **Not Configured** on this host. This host is not the cause; run the check on the other hosts.

# Cause
For Deployment customers, we don't allow group policy settings. However, for existing customers doing Solution upgrade, we don't have such requirements. Therefore there could be cases where the trusted hosts can not be changed due to the group policy settings. 

# Mitigation Details

**Modify GPO**
1. Open Edit Group Policy on the host.
1. Go to Computer Configuration → Administrative Templates → Windows Components → Windows Remote Management (WinRM) → WinRM Client.
1. Set "Trusted Hosts" to be **"Not Configured"** as shown in the screenshot below.
![Image](./images/trustedhosts.png)
1. Run `gpupdate /force` from Powershell session.
1. Repeat 1-4 on all hosts.
1. Run the check in **Issue Validation** again on every host. Each host should print `TRUSTEDHOSTS_POLICY_NOT_CONFIGURED`. If a host still prints `TRUSTEDHOSTS_POLICY_CONFIGURED` after `gpupdate /force`, the setting comes from a domain Group Policy Object rather than the host's local policy; ask your Group Policy administrator to set **Trusted Hosts** to **Not Configured** in that Group Policy Object for these hosts.

**Resume Solution Upgrade**
- Click resume Solution upgrade through Azure Portal. 
