# Facing "Access Denied" for the LCM User
## Symptoms
During deployment, update, or add-node you may encounter 'Access Denied'. Some examples include:

During deployment you might see the following error message(s)

```
Exception: Connecting to remote server <hostname/IP> failed with the following error message: Access is denied
```

```
Exception : Type 'ValidateConnectivity' of Role 'EnvironmentValidator' raised an exception: Unable to create a valid session to <ip>: [<ip>] 
Connecting to remote server <ip> failed with the following error message : Access is denied. 
```

During update download stage, you may see:

```
update package download failure with details similar to "Action plan GetCauDeviceInfo ID xxx failed with state: Failed".
```

During any action plan, if you see the following, go to "Known Causes" #6
```
Connecting to remote server <ClusterName> failed with the following error message : An unknown security error occured
```
## Known Causes
1. The password for the LCM (deployment) user in Active Directory (AD) may differ from the password stored in Enterprise Cloud Engine (ECE). Use [Set-AzureStackLCMUserPassword](https://learn.microsoft.com/en-us/azure/azure-local/manage/manage-secrets-rotation#powershell-cmdlet-and-properties) to set the LCM User Password.
2. The LCM user does not have sufficient permissions on the Organization Unit (OU) in Active Directory (AD).
3. The NTLM policy, configured via Group Policy, may be blocking remote operations such as Invoke-Command. This can occur if NTLM is restricted either at the OU level or on the individual nodes or the domain controller via applied Group Policy Objects (GPOs).
4. The WinRM trusted hosts configuration is set up incorrectly.
5. The LCM user is part of the "Protected Users" group (See Protected Users heading below).
6. Cluster's SPN is misconfigured (See Unknown Security Error heading below)

## Issue Validation

Run these steps in an elevated PowerShell session on a cluster node. You don't need to sign in as the LCM user: Step 1 finds the LCM user by itself, and Step 2 checks that its credentials work. To look up the LCM username, see [Retrieving your LCM (deployment user) username](#retrieving-your-lcm-deployment-user-username). If you do not know your LCM user credentials, then you will need to recreate the LCM user and follow this document to ensure the LCM user is set up properly.

### Retrieving your LCM (deployment user) username
The LCM username is stored in the deployment configuration of the cluster. To read it, run the command below in an elevated PowerShell session on a cluster node. The command comes with the [Support Diagnostic Tool](https://learn.microsoft.com/en-us/azure/azure-local/manage/support-tools) (module `Microsoft.AzLocal.CSSTools`). It prints the username without the domain prefix, and it changes nothing.

```powershell
Get-AzsSupportLcmDeploymentUserName -ErrorAction Stop
```

### Step 1: Check if LCM user is in the Local Administrators Group on all cluster nodes
Run the script below locally on each cluster node, in an elevated PowerShell session at the console or over Remote Desktop. Don't run it through a remote PowerShell session (`Invoke-Command` or `Enter-PSSession`): from a remote session it can't read the account's groups, and it prints `LOCAL_ADMIN_MEMBERSHIP_GROUPS_UNREADABLE`. It reads the LCM username with `Get-AzsSupportLcmDeploymentUserName` and checks that account, not the account you signed in with. It finds the account and its groups by security identifier (SID), and checks whether the account is in the local Administrators group directly or through one of its groups. It changes nothing. It prints the account it checked and one result line that starts with one of the markers in the table after the script.

```powershell
& {
    if (-not (Get-Command -Name 'Get-AzsSupportLcmDeploymentUserName' -ErrorAction SilentlyContinue)) {
        'LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: Get-AzsSupportLcmDeploymentUserName is not available. Install the Support Diagnostic Tool module (Microsoft.AzLocal.CSSTools).'
        return
    }
    try {
        $userName = "$(Get-AzsSupportLcmDeploymentUserName -ErrorAction Stop)".Trim()
        $computer = Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop
    } catch {
        "LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: Couldn't read the LCM username: $($_.Exception.Message)"
        return
    }
    if (-not $userName -or $userName -match '\s') {
        "LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: Get-AzsSupportLcmDeploymentUserName returned '$userName', not one username."
        return
    }
    if (-not $computer.PartOfDomain) {
        'LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: This machine is not joined to a domain, so the LCM user cannot be looked up here.'
        return
    }

    # The LCM username has no domain prefix. Look it up as <username>@<domain of this machine>.
    $samName = $userName
    if ($userName -match '^[^\\@]+\\([^\\@]+)$') { $samName = $Matches[1] }
    if ($samName -match '@') { $logonName = $samName } else { $logonName = "$samName@$($computer.Domain)" }

    try {
        $userSid = ([System.Security.Principal.NTAccount]$logonName).Translate([System.Security.Principal.SecurityIdentifier])
        $account = $userSid.Translate([System.Security.Principal.NTAccount]).Value
    } catch {
        "LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: $logonName doesn't resolve to an account: $($_.Exception.Message)"
        return
    }
    if ($userSid.Value -notlike 'S-1-5-21-*' -or $account.Split('\')[0] -eq $env:COMPUTERNAME) {
        "LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: $logonName resolves to $account, which is not a domain account."
        return
    }
    if ($userName -match '\\' -and $account -ne $userName) {
        "LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN: $logonName resolves to $account, not to $userName."
        return
    }
    "LCM user: $account ($($userSid.Value))"

    # SIDs of the local Administrators group members.
    $memberSids = $null
    $memberError = ''
    try {
        $memberSids = @(Get-LocalGroupMember -SID 'S-1-5-32-544' -ErrorAction Stop | ForEach-Object { "$($_.SID.Value)" })
    } catch {
        $memberError = $_.Exception.Message
    }

    # SIDs of the account's groups, as Windows builds them when the account signs in to this machine.
    $tokenSids = $null
    $tokenError = ''
    try {
        $identity = [System.Security.Principal.WindowsIdentity]::new($logonName)
        try {
            if ($identity.User.Value -eq $userSid.Value) {
                $tokenSids = @($identity.Groups | ForEach-Object { "$($_.Value)" })
            } else {
                $tokenError = "the sign-in groups are for $($identity.User.Value), not $($userSid.Value)"
            }
        } finally {
            $identity.Dispose()
        }
    } catch {
        $tokenError = $_.Exception.Message
    }

    $direct = ($null -ne $memberSids) -and ($memberSids -contains $userSid.Value)
    $viaGroups = @()
    if (($null -ne $memberSids) -and ($null -ne $tokenSids)) {
        $viaGroups = @($memberSids | Where-Object { $tokenSids -contains $_ })
    }
    $tokenAdmin = ($null -ne $tokenSids) -and ($tokenSids -contains 'S-1-5-32-544')

    if ($direct) { 'The account is a direct member of the local Administrators group.' }
    foreach ($groupSid in $viaGroups) {
        $groupName = $groupSid
        try { $groupName = ([System.Security.Principal.SecurityIdentifier]$groupSid).Translate([System.Security.Principal.NTAccount]).Value } catch { }
        "The account is in the group $groupName ($groupSid), which is in the local Administrators group."
    }
    if ($tokenAdmin -and -not $direct -and $viaGroups.Count -eq 0) {
        "The account's sign-in groups on this machine include the local Administrators group."
    }

    if ($direct -or $viaGroups.Count -gt 0 -or $tokenAdmin) {
        "LOCAL_ADMIN_MEMBERSHIP_CONFIRMED: $account has administrative rights on $env:COMPUTERNAME."
    } elseif ($null -eq $memberSids) {
        "LOCAL_ADMIN_MEMBERSHIP_UNAVAILABLE: Couldn't read the members of the local Administrators group on ${env:COMPUTERNAME}: $memberError"
    } elseif ($null -eq $tokenSids) {
        "LOCAL_ADMIN_MEMBERSHIP_GROUPS_UNREADABLE: $account is not a direct member of the local Administrators group on $env:COMPUTERNAME, and its groups couldn't be read: $tokenError"
    } else {
        "LOCAL_ADMIN_MEMBERSHIP_MISSING: $account is not in the local Administrators group on $env:COMPUTERNAME, directly or through a group."
    }
}
```

| It prints | What it means | What to do |
| --- | --- | --- |
| `LOCAL_ADMIN_MEMBERSHIP_CONFIRMED` | The LCM user is in the local Administrators group on this machine, directly or through a group. | Run Step 1 on the next node. When every node prints this, go to [Step 2](#step-2-check-the-lcm-user-credentials-work-on-all-nodes). |
| `LOCAL_ADMIN_MEMBERSHIP_MISSING` | The LCM user is not in the local Administrators group on this machine, directly or through a group. | Run the [mitigation](#add-the-lcm-user-to-the-local-administrators-group) on this machine. |
| `LOCAL_ADMIN_MEMBERSHIP_GROUPS_UNREADABLE` | The LCM user is not a direct member, and this session couldn't read the account's groups. A remote PowerShell session causes this: from a remote session, Windows can't look up the account's groups for this machine, and the error reads `A specified logon session does not exist`. | Run Step 1 once more on this machine, in a Remote Desktop or console session. If it prints this again, ask your Active Directory administrator for the account's groups, and compare them with the members of the local Administrators group. |
| `LOCAL_ADMIN_MEMBERSHIP_USER_UNKNOWN` | The script couldn't identify the LCM user, so it checked nothing. The line says why: the Support Diagnostic Tool isn't installed, it returned no username, or the name doesn't resolve to a domain account. | Fix the reason it printed, see [Retrieving your LCM (deployment user) username](#retrieving-your-lcm-deployment-user-username), and run Step 1 once more. If it prints this again, contact Microsoft Support. |
| `LOCAL_ADMIN_MEMBERSHIP_UNAVAILABLE` | The script couldn't read the members of the local Administrators group, and found no other proof of membership, so it can't decide. This isn't evidence that the LCM user is missing. `Get-LocalGroupMember` fails, for example, when the group holds an account that no longer exists. | Resolve the errors it printed, and run Step 1 once more. If it prints this again, contact Microsoft Support. |

#### Add the LCM user to the local Administrators group
Run this only on a machine where Step 1 printed `LOCAL_ADMIN_MEMBERSHIP_MISSING`. Replace `DOMAIN\LCMUser` with the account that Step 1 printed after `LCM user:`.

**Changes:** adds the LCM user to the local Administrators group on this machine only. The change applies at once to new connections as the LCM user: no restart or sign-out is needed, and the cluster isn't affected. Run it on each machine where the check reported the user missing. To undo it, run `Remove-LocalGroupMember -Group 'Administrators' -Member <lcm_user>` on that machine.

```Powershell
# Replace 'DOMAIN\LCMUser' with your actual LCM username
$lcmUser = 'DOMAIN\LCMUser'

Write-Output "Attempting to add $lcmUser to the local Administrators group..."
try {
    Add-LocalGroupMember -Group 'Administrators' -Member $lcmUser
    Write-Output "$lcmUser was successfully added to the local Administrators group."
} catch {
    Write-Error "Failed to add $lcmUser to the Administrators group. Error: $_"
}
```

Then run the Step 1 script on that machine once more. It prints `LOCAL_ADMIN_MEMBERSHIP_CONFIRMED` when the change worked. If it still prints `LOCAL_ADMIN_MEMBERSHIP_MISSING`, contact Microsoft Support.

### Step 2: Check the LCM user credentials work on all nodes
Verify the LCM user credentials work with all iterations of Invoke-Command with and without CredSSP and using the hostname or the IP as the target:

```PowerShell
$credential = Get-Credential # Input your LCM (deployment user) credentials

$targetHostname = "<target_hostname>" # Replace with your target host
$targetIp = "<target_ip>" # Replace with your target IP address

Invoke-Command -computername $targetHostname -credential $credential -scriptblock {hostname}
Invoke-Command -ComputerName $targetHostname -Credential $credential -Authentication Credssp -ScriptBlock {whoami}

Invoke-Command -computername $targetIp -credential $credential -scriptblock {hostname}
Invoke-Command -ComputerName $targetIp -Credential $credential -Authentication Credssp -ScriptBlock {whoami}
```

If there are no issues running the previous script, then proceed to **Step 3**, otherwise:

1. If no Invoke-Command works (with or without CredSSP), double check you have entered the right LCM user credentials. If you are certain they are correct, then check the [WinRM Trusted Hosts configuration](#winrm-trusted-hosts-configuration) is set up properly to include all hostnames, FQDNs and IPs of all nodes in your cluster.
2. If Invoke-Command without CredSSP works, but CredSSP does not work, please review the [CredSsp-Authentication-Issues Doc](../Security/CredSsp-Authentication-Issues.md).
3. If Invoke-Command with hostname works, but using the IP does not work, ensure the [WinRM Trusted Hosts configuration](#winrm-trusted-hosts-configuration) is set up properly to include all IPs of all nodes in your cluster and that a Group Policy Object (GPO) [is not blocking NTLM](#check-ntlm-is-not-blocked-by-gpo).
 
### Step 3: Synchronize the LCM credential with ECE
If the remote-command checks from Step 2 succeed but the original operation still fails with access denied, follow [Synchronize the LCM password with ECE](#synchronize-the-lcm-password-with-ece). This validates the supplied password against AD and writes it to ECE; it does **not** detect or prove an AD/ECE password mismatch. Retry the failed operation to verify recovery. If access denied persists, continue to **Step 4** and the other applicable diagnostic sections.

### Step 4: Check LCM user permissions on the OU
Verify the Active Directory permissions are set properly for the LCM user. Log into the domain controller node using the LCM user credentials and run the following to get the Access Control List (ACL) for the user on the OU. Replace the LCM username in the script with your LCM username and the sample OU with your environment OU. You can get the OU by running `Get-ADOrganizationalUnit -Filter *` on the domain controller (DC) node. You should also check the permissions of any groups that the LCM user belongs to, since they are inherited by the LCM user.

```Powershell
# Define the target OU (update to match your environment)
$ou = "OU=MyOU,DC=domain,DC=com"

# Get the ACL of the OU
$acl = Get-Acl "AD:$ou"

# Define the LCM username (without domain prefix)
$lcmUsername = "<lcm_username>"

# Get the domain name in short form
$domain = (Get-WmiObject -Class Win32_ComputerSystem).Domain
$shortDomain = $domain.Split('.')[0]
$user = "$shortDomain\$lcmUsername"

$userAcl = $acl.Access | Where-Object { $_.IdentityReference -like "*$user*" }
$userAcl | Select-Object IdentityReference, ActiveDirectoryRights, AccessControlType
```

You should see output like the following:
```
IdentityReference           ActiveDirectoryRights AccessControlType
-----------------           --------------------- -----------------
<domain>\<LCM Username>              ReadProperty             Allow
<domain>\<LCM Username>                GenericAll             Allow
<domain>\<LCM Username>  CreateChild, DeleteChild             Allow
```

The user should have the following permissions on the OU:
* ReadProperty 
* GenericAll 
* CreateChild 
* DeleteChild 
 
If you do not see all of these ActiveDirectoryRights listed for this user, please follow [instructions to prepare active directory](https://learn.microsoft.com/en-us/azure/azure-local/deploy/deployment-prep-active-directory), including running the `AsHciADArtifactsPreCreationTool` listed in the wiki to ensure all permissions are set appropriately for the user. Ensure these same permissions are applied to all OU objects and their descendents.

### WinRM Trusted Hosts Configuration
TrustedHosts should be checked on each node for correct configuration.
```Powershell
Get-Item WSMan:\localhost\Client\TrustedHosts
```

TrustedHosts should include the following:
- Each cluster node's hostname
- Each cluster node's IP address
- Each cluster node's FQDN

To set TrustedHosts, use one of the commands below and replace the placeholder values with your cluster node hostnames, IPs, and FQDNs.

**Changes:** the WinRM TrustedHosts list on this machine only. The first command replaces the whole list, so any entry you leave out is removed. The second command adds to the existing list. Record the full current value first, so you can set it back. The table that `Get-Item` prints can cut off a long list, so save the `.Value` to a file. Run the save block once, before your first change; running it again later saves the changed list instead.

The save block writes one line that starts with `TRUSTEDHOSTS-SAVED:`, followed by the list (nothing after the colon when the list is empty). If it can't read the list, it stops with an error and writes no file. It prints `SAVED` and the list when it worked. Don't change TrustedHosts until it prints `SAVED`:

```powershell
& {
    $file = Join-Path $env:USERPROFILE 'TrustedHosts-before.txt'
    try {
        $current = [string](Get-Item WSMan:\localhost\Client\TrustedHosts -ErrorAction Stop).Value
    } catch {
        throw "Couldn't read TrustedHosts, so nothing was saved: $($_.Exception.Message)"
    }
    Set-Content -Path $file -Value ('TRUSTEDHOSTS-SAVED:' + $current) -Encoding UTF8 -ErrorAction Stop
    "SAVED: '$current' to $file"
}
```

To set it back later, run the following. It restores exactly the saved list, including an empty one. If the saved file is missing, or doesn't hold one `TRUSTEDHOSTS-SAVED:` line, it stops with an error and changes nothing. That happens when the save block didn't print `SAVED` on this machine under this account. It reads the list back after the change and prints `RESTORED` and the list only when it matches the saved one exactly:

```powershell
& {
    $file = Join-Path $env:USERPROFILE 'TrustedHosts-before.txt'
    $lines = @(Get-Content -Path $file -ErrorAction Stop)
    if ($lines.Count -ne 1 -or $lines[0] -notmatch '^TRUSTEDHOSTS-SAVED:(.*)$') {
        throw "$file doesn't hold a saved TrustedHosts list, so nothing was changed."
    }
    $saved = $Matches[1]
    Set-Item WSMan:\localhost\Client\TrustedHosts -Value $saved -Force -ErrorAction Stop
    $now = [string](Get-Item WSMan:\localhost\Client\TrustedHosts -ErrorAction Stop).Value
    if ($now -cne $saved) {
        throw "TrustedHosts reads '$now' after the restore, not the saved '$saved'."
    }
    "RESTORED: '$now'"
}
```

```PowerShell
# Setting and overwriting all values
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "hostname1,hostname2,192.168.0.1,192.168.0.2,hostname1.contoso.local,hostname2.contoso.local" -Force
```
```PowerShell
# Adding missing values to existing TrustedHosts
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "hostname1.contoso.local,hostname2.contoso.local" -Concatenate -Force
```

## Synchronize the LCM password with ECE

**Applies to:** Azure Local, release **2601 and later**. For releases earlier than 2601, instead contact Microsoft CSS.

Validation of the issue is difficult due to multiple changes across different releases, and different states the cluster may be in. So instead of validating the issue, we will simply fix the issue and retry. Fixing the issue involves setting the LCM user's password in ECE to match what is in AD. No changes to AD or AD password will be made. Once fix is applied, please retry the failed action plan.

### Preconditions

- Confirm the remote-command checks in [Step 2](#step-2-check-the-lcm-user-credentials-work-on-all-nodes) succeed.

### Step 1: Validate the current password against AD [READ-ONLY]

Run this block first. Replace `<lcm_username>` with your LCM username (without domain prefix). LCM password synchronization can be run from any node. Paste the whole block at once: it runs as one unit, so a failed check stops the block before `$adPasswordValidated` is set.

```powershell
. {
$lcmUsername = '<lcm_username>'
$adPasswordValidated = $false
$ErrorActionPreference = 'Stop'
if ([string]::IsNullOrWhiteSpace($lcmUsername) -or $lcmUsername -match '[\\@<>]') {
    throw 'Provide the configured LCM username without the domain prefix.'
}

Get-Command Set-AzureStackLCMUserPassword -ErrorAction Stop | Out-Null
$pw = Read-Host 'Current LCM password in AD' -AsSecureString

Add-Type -AssemblyName System.DirectoryServices.AccountManagement
$computer = Get-CimInstance Win32_ComputerSystem
if (-not $computer.PartOfDomain) {
    throw 'Run this procedure on a domain-joined Azure Local node. For AD-Less deployments contact CSS'
}
$domain = $computer.Domain
$ctx = [System.DirectoryServices.AccountManagement.PrincipalContext]::new('Domain', $domain)
$plain = $null
try {
    $plain = [pscredential]::new($lcmUsername, $pw).GetNetworkCredential().Password
    if (-not $ctx.ValidateCredentials($lcmUsername, $plain)) {
        throw "AD rejected the password for $domain\$lcmUsername. Stop; do not update ECE."
    }
    "AD accepted the password for $domain\$lcmUsername."
}
finally {
    $plain = $null
    $ctx.Dispose()
}
$adPasswordValidated = $true
}
```

**Expected result:** `AD accepted the password for <domain>\<lcm_username>.`

**Stop condition:** If AD rejects the password, do not run Step 2. Have the AD administrator resolve the credential, account, or domain-connectivity issue first. For any other issues with the script reach out to CSS.

### Step 2: Write the validated password to ECE

Run this block in the **same session**, only after Step 1 succeeds and you confirm the displayed account is the configured deployment account. Paste the whole block at once.

**Changes:** Updates the stored LCM credentials used by ECE lifecycle operations. This changes a deployment setting: the deployment (LCM) user password that ECE stores. The stored password can't be read back, so this step can't record the current value first. No AD password change, node restart, or VM restart is requested.

> [!WARNING]
> This overwrites the password that ECE stores, and the previous value can't be recovered. Step 1 lets through only a password that AD accepts for this account, so if an operation still fails afterward, run Step 1 and Step 2 again with the account's current AD password; don't try to restore the old value. If you aren't sure that the displayed account is the configured deployment account, stop and contact CSS before you run this step.

```powershell
& {
if ($adPasswordValidated -ne $true) {
    throw 'Complete Step 1 successfully in this session before updating ECE.'
}
Set-AzureStackLCMUserPassword -Identity $lcmUsername -NewPassword $pw -ErrorAction Stop
}
```

**Expected result:** The cmdlet completes without errors.

### Verify recovery

Retry the originally failed action plan using its normal retry workflow. The previously failing step should complete without the access-denied error.

If the cmdlet succeeds but the original error persists, do not assume a password mismatch was confirmed or repeat synchronization indefinitely. Continue with the OU permissions and other applicable checks in this guide, or contact CSS.

Close the PowerShell session when finished to discard the credential variables.

## Check NTLM is not Blocked by GPO
Verify that you do not have policies in your domain controller that are restricting NTLM access. Please review [Network security: Restrict NTLM: NTLM authentication in this domain](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-ntlm-authentication-in-this-domain).

## Access Denied because LCM is part of "Protected User" Group
### Symptoms
Deployment fails with `access denied` when doing invoke-command or new-pssession from node1 -> node1

The following variations of invoke-command or new-pssession from node1 -> node1 fail
- new-pssession \<node1 hostname\>
- new-pssession localhost
- new-pssession \<loopback IP\>

The following variations of invoke-command or new-pssession succeed
- new-pssession \<node1 hostname\> -EnableNetworkAccess
- new-pssession \<node1 hostname.fqdn>
- new-pssession \<node2 hostname\>

### Issue Validation
#### Validation Step 1
Repro the issue by running the following from node1:
```Powershell
new-pssession <node1 hostname>
$event = Get-WinEvent -LogName Security -FilterXPath "*[System[(EventID=4625)]]" | Select-Object -First 1
$event.message
```
If you see the following error code in the message, this is an indication of the problem
```
Failure Information:

              Failure Reason:                  Unknown user name or bad password.
              Status:                          0xC000006E
              Sub Status:                      0xC000006E
```
#### Validation Step 2
From the DC, run the following:
```Powershell
Get-ADUser -Identity <LCMUser> -Properties MemberOf | Select-Object -ExpandProperty MemberOf # Use LCM username without domain prefix
```
If the output has something similar to `CN="...protectedusers..."` the LCM user is part of the "Protected Users" group. If both validations passed, follow the mitigation below.
### Mitigation
The LCM user must be removed from the "Protected Users" group.

**Changes:** the LCM user's membership in the Protected Users group in AD. This applies to the account everywhere in the domain and removes the extra sign-in protections that group gives it. The password doesn't change.

Run the blocks below on a machine that has the ActiveDirectory PowerShell module, such as a domain controller, as an account that can change the group's membership. Each block finds the group by its well-known SID, so it works when the group name is localized, and uses one domain controller for every read and change.

1. Record the membership before you change it. Replace `<lcm_username>` with the LCM user name, without the domain prefix. The block writes one line that starts with `PROTECTEDUSERS-SAVED:` and prints `SAVED`, the account and `MEMBER` or `NOT-MEMBER` (a direct member or not). If it can't read the account or the group, it stops with an error and writes no file. Don't continue until it prints `SAVED`.

   ```powershell
   & {
       $account = '<lcm_username>'
       if ([string]::IsNullOrWhiteSpace($account) -or $account -match '[<>\\@]') {
           throw 'Replace <lcm_username> with the LCM user name, without the domain prefix.'
       }
       $file = Join-Path $env:USERPROFILE 'ProtectedUsers-before.txt'
       try {
           $dc = (Get-ADDomainController -ErrorAction Stop).HostName
           $group = Get-ADGroup -Identity "$((Get-ADDomain -Server $dc -ErrorAction Stop).DomainSID.Value)-525" -Server $dc -ErrorAction Stop
           $user = Get-ADUser -Identity $account -Properties MemberOf -Server $dc -ErrorAction Stop
       } catch {
           throw "Couldn't read the account or the Protected Users group, so nothing was saved: $($_.Exception.Message)"
       }
       $state = if ($user.MemberOf -contains $group.DistinguishedName) { 'MEMBER' } else { 'NOT-MEMBER' }
       Set-Content -Path $file -Value ('PROTECTEDUSERS-SAVED:' + $user.SamAccountName + ':' + $state) -Encoding UTF8 -ErrorAction Stop
       "SAVED: $($user.SamAccountName) $state to $file"
   }
   ```

   `NOT-MEMBER` means the account isn't a direct member. If Validation Step 2 still showed the group, the account is in it through another group; have the AD administrator review that group instead, and don't run step 2.

2. Remove the account from the group. The block runs only when the saved record says `MEMBER`, removes only that account, reads the membership back, and prints `REMOVED` when the account is no longer a direct member.

   ```powershell
   & {
       $file = Join-Path $env:USERPROFILE 'ProtectedUsers-before.txt'
       $lines = @(Get-Content -Path $file -ErrorAction Stop)
       if ($lines.Count -ne 1 -or $lines[0] -notmatch '^PROTECTEDUSERS-SAVED:([^:]+):(MEMBER|NOT-MEMBER)$') {
           throw "$file doesn't hold a saved Protected Users record, so nothing was changed. Run step 1 first."
       }
       $account = $Matches[1]
       if ($Matches[2] -ne 'MEMBER') {
           throw "$account wasn't a direct member when step 1 ran, so nothing was changed."
       }
       $dc = (Get-ADDomainController -ErrorAction Stop).HostName
       $group = Get-ADGroup -Identity "$((Get-ADDomain -Server $dc -ErrorAction Stop).DomainSID.Value)-525" -Server $dc -ErrorAction Stop
       Remove-ADGroupMember -Identity $group -Members $account -Server $dc -Confirm:$false -ErrorAction Stop
       $user = Get-ADUser -Identity $account -Properties MemberOf -Server $dc -ErrorAction Stop
       if ($user.MemberOf -contains $group.DistinguishedName) {
           throw "$account is still a member of Protected Users on $dc."
       }
       "REMOVED: $account from Protected Users on $dc"
   }
   ```

   AD replication can take some time to reach every domain controller.

   The removal doesn't change sign-ins that already exist. According to [Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group), the group's protections on a device apply from the member's sign-in, and a member's Kerberos ticket-granting ticket (TGT) lasts at most four hours (240 minutes) and can't be renewed. A session of the LCM user that started before the removal can still carry those restrictions until it ends. Before you retry the failed action, sign the LCM user out of any existing sessions on the nodes, so its next sign-in gets new tickets without the group. Running `klist purge` in such a session isn't a substitute: the same page says Kerberos doesn't keep a member's long-term keys after the first TGT, so that session can't get the new tickets it needs.

   Then retry the failed action.

#### Undo the Protected Users change

Adding the account back restores the restrictions that caused this failure, so a later operation that uses this account the same way, such as an update or adding a node, can fail again. Undo the change only if removing the account didn't fix the failure, or if your security policy requires the account in the group. In the second case, agree the change with your security owner first, because the cluster's lifecycle operations need this account outside the group.

Adding the account back also applies from its next sign-in: [Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group) says the protections activate when a new member signs in. Sessions of the LCM user that are already open keep working without them until they end, so sign those sessions out after the undo if the restrictions must apply right away.

**Changes:** adds the LCM user back to the Protected Users group in AD, only if the saved record says it was a direct member.

The block re-adds the account only when the saved record says `MEMBER`, reads the membership back, and prints `RESTORED` when the account is a direct member again. For a `NOT-MEMBER` record it prints `NOTHING-TO-UNDO` and changes nothing.

```powershell
& {
    $file = Join-Path $env:USERPROFILE 'ProtectedUsers-before.txt'
    $lines = @(Get-Content -Path $file -ErrorAction Stop)
    if ($lines.Count -ne 1 -or $lines[0] -notmatch '^PROTECTEDUSERS-SAVED:([^:]+):(MEMBER|NOT-MEMBER)$') {
        throw "$file doesn't hold a saved Protected Users record, so nothing was changed."
    }
    $account = $Matches[1]
    if ($Matches[2] -ne 'MEMBER') {
        "NOTHING-TO-UNDO: $account wasn't a direct member when the record was saved."
        return
    }
    $dc = (Get-ADDomainController -ErrorAction Stop).HostName
    $group = Get-ADGroup -Identity "$((Get-ADDomain -Server $dc -ErrorAction Stop).DomainSID.Value)-525" -Server $dc -ErrorAction Stop
    Add-ADGroupMember -Identity $group -Members $account -Server $dc -Confirm:$false -ErrorAction Stop
    $user = Get-ADUser -Identity $account -Properties MemberOf -Server $dc -ErrorAction Stop
    if ($user.MemberOf -notcontains $group.DistinguishedName) {
        throw "$account isn't a member of Protected Users on $dc after the undo."
    }
    "RESTORED: $account is a member of Protected Users again on $dc"
}
```


## Invoke-Command fails with with Unknown Security Error
`Note this section applies to errors with Invoke-Command to the <ClusterName> only, not to the <HostName>`
### Symptoms
Invoke-Command from any host node to the \<ClusterName\> fails with:
```
Connecting to remote server <ClusterName> failed with the following error message : An unknown security error occured
```
The issue can be manually repro'd with the following:
```Powershell
Invoke-Command -ComputerName <ClusterName> -Credential <LCMUserCreds> -Authentication Credssp -ScriptBlock { hostname }
```
The following scenarios still work:
- Invoke-Command to \<ClusterName\> without Credssp
- Invoke-Command to \<HostName\> with Credssp
### Issue Validation
From any host node check ClusterName's SPN for WSMAN/\<ClusterName\>
```Powershell
setspn -L <ClusterName>
```
You should see a bunch of entries including `HOST/<Clustername>` and `HOST/<ClusterName>.<FQDN>`

If you see entries for either `wsman/<ClusterName>` or `wsman/<ClusterName>.<FQDN>` follow the mitigation

`Note - this issue is only for the Cluster's SPN. Nodes with SPN's of wsman/<HostName> is expected`
### Mitigation
Remove the entries for `wsman/<ClusterName>` and `wsman/<ClusterName>.<FQDN>`

**Changes:** removes these two service principal names from the cluster name object in AD, which affects connections to the cluster name from every machine. Nothing else on the object changes. Keep the `setspn -L <ClusterName>` output from above; to put an entry back, run `setspn -S <entry> <ClusterName>`.

```Powershell
setspn -D wsman/<ClusterName> <ClusterName>
setspn -D wsman/<ClusterName>.<FQDN> <ClusterName>
```

## Access Denied because remote logon related GPO policy is applied
### Symptoms
#### Symptom 1
Deployment fails with `Access is Denied` during `AddAsZHostToDomain` step, right after node is joined to domain. An example of error message can be:
```
Type 'AddAsZHostToDomain' of Role 'BareMetal' raised an exception: Unable to connect to the <NODE_IP> using .\Administrator credentials. Please check the .\Administrator credentials.
```


#### Symptom 2
When you recently made Group Policy change and applied to Azure Local clusters, your admin account, either local admin or domain account added to node's local `Administrators` group, fails to remotely logon to a node and gets `Access is Denied` error. 

### Issue Validation
Please run the following script on your node through BMC console, or through another user that can still remotely connect (i.e., via PowerShell session or RDP) to the impacted node. Run it in an elevated session.

```powershell
& {
$ErrorActionPreference = 'Stop'

# SIDs to check
$Sid_LocalAdminCapability = 'S-1-5-114'
$Sid_AdministratorsGroup  = 'S-1-5-32-544'
$isBlocked = $false

$TempCfg = Join-Path $env:TEMP ('secpol-{0}.cfg' -f [guid]::NewGuid())

Write-Host "=== Checking SeDenyNetworkLogonRight ==="

# Export effective user rights to a new file, so an old export can't be read by mistake
secedit /export /areas USER_RIGHTS /cfg $TempCfg | Out-Null
if (-not (Test-Path $TempCfg)) {
    throw 'secedit could not export the user rights, so nothing was checked. Run this in an elevated session.'
}

$denyLine = Select-String -Path $TempCfg `
    -Pattern '^SeDenyNetworkLogonRight\s*=' `
    -ErrorAction SilentlyContinue |
    Select-Object -First 1

Remove-Item $TempCfg -Force -ErrorAction SilentlyContinue

if (-not $denyLine) {
    Write-Host "SeDenyNetworkLogonRight: NOT configured"
    Write-Host "Local admins blocked: NO"
} else {
    Write-Host "SeDenyNetworkLogonRight: CONFIGURED"
    Write-Host "Raw value:"
    Write-Host "  $($denyLine.Line)"

    $assignedSids = (($denyLine.Line -split '=', 2)[1] -split ',') |
        ForEach-Object { $_.Trim().TrimStart('*') }

    Write-Host "Assigned SIDs:"
    foreach ($sid in $assignedSids) {
        Write-Host "  - $sid"
    }

    $blocked114 = $assignedSids -contains $Sid_LocalAdminCapability
    $blocked544 = $assignedSids -contains $Sid_AdministratorsGroup
    $isBlocked = $blocked114 -or $blocked544

    if ($isBlocked) {
        Write-Host "Local admins blocked: YES"
    }
    else {
        Write-Host "Local admins blocked: NO"
    }
}

if ($isBlocked)
{
    Write-Host ""
    Write-Host "=== Identifying applying GPO(s) ==="

    $gpresultText = gpresult /scope computer /Z 2>$null

    $gpos = $gpresultText |
        Select-String 'Policy:\s+DenyNetworkLogonRight' -Context 3,3 |
        ForEach-Object {
            $_.Context.PreContext |
                Select-String 'GPO:' |
                ForEach-Object {
                    ($_ -split 'GPO:\s*')[1].Trim()
                }
        } |
        Select-Object -Unique

    if ($gpos) {
        foreach ($gpo in $gpos) {
            Write-Host "GPO that contains the DenyNetworkLogonRight policy: $gpo"
        }
    }
    else {
        Write-Host "GPO that contains the DenyNetworkLogonRight policy: UNKNOWN (Run gpresult /scope computer /Z manually to confirm, or it may not be applied via Group Policy)"
    }
}
Write-Host "=== Done ==="
}
```
If you see `Local admins blocked: YES` in the output, that means the issue is validated. If the script stops with `secedit could not export the user rights`, it checked nothing; that isn't a `NO` result.

### Mitigation
Here is an example output from the validation script that validated the issue.

```
=== Checking SeDenyNetworkLogonRight ===
SeDenyNetworkLogonRight: CONFIGURED
Raw value:
  SeDenyNetworkLogonRight = *S-1-5-32-544
Assigned SIDs:
  - S-1-5-32-544
Local admins blocked: YES

=== Identifying applying GPO(s) ===
GPO that contains the DenyNetworkLogonRight policy: Test-GPO
=== Done ===
```

Before you change anything, record the current setting so you can put it back:

1. On each impacted node, record the node's effective `SeDenyNetworkLogonRight` value in an elevated session. The block writes one line that starts with `DENYNETWORKLOGON-SAVED:` and prints `SAVED` and the value (`NOT-CONFIGURED` when the right isn't set, `(set, empty)` when it's set with no accounts). If `secedit` can't export the user rights, it stops with an error and writes no file. This step changes nothing on the node.

   ```powershell
   & {
       $file = Join-Path $env:USERPROFILE 'DenyNetworkLogon-before.txt'
       $cfg = Join-Path $env:TEMP ('secpol-{0}.cfg' -f [guid]::NewGuid())
       secedit /export /areas USER_RIGHTS /cfg $cfg | Out-Null
       if (-not (Test-Path $cfg)) {
           throw 'secedit could not export the user rights, so nothing was saved. Run this in an elevated session.'
       }
       try {
           $line = Select-String -Path $cfg -Pattern '^SeDenyNetworkLogonRight\s*=' -ErrorAction Stop | Select-Object -First 1
       } finally {
           Remove-Item $cfg -Force -ErrorAction SilentlyContinue
       }
       $value = if ($line) { ($line.Line -split '=', 2)[1].Trim() } else { 'NOT-CONFIGURED' }
       Set-Content -Path $file -Value ('DENYNETWORKLOGON-SAVED:' + $value) -Encoding UTF8 -ErrorAction Stop
       $shown = if ($value -eq '') { '(set, empty)' } else { $value }
       "SAVED: SeDenyNetworkLogonRight = $shown to $file"
   }
   ```

2. Back up the GPO before you edit it. The GPO is usually a domain GPO that applies to other computers too. If you don't own it, don't run this step or edit the GPO yourself: give the GPO owner the validation output and the saved value from step 1, and ask them to make the change and keep their own backup. If you do own it, run this on a machine with the GroupPolicy PowerShell module, replacing `<GPO name>` with the name from the validation output. It writes one line that starts with `GPOBACKUP-SAVED:` and prints `SAVED` with the backup ID. If the backup fails, it stops with an error and writes no record.

   ```powershell
   & {
       $gpoName = '<GPO name>'
       if ([string]::IsNullOrWhiteSpace($gpoName) -or $gpoName -match '^<.*>$') {
           throw 'Replace <GPO name> with the GPO name from the validation output.'
       }
       $file = Join-Path $env:USERPROFILE 'GpoBackup-before.txt'
       $path = Join-Path $env:USERPROFILE 'GpoBackup-DenyNetworkLogon'
       New-Item -ItemType Directory -Path $path -Force -ErrorAction Stop | Out-Null
       $backup = Backup-GPO -Name $gpoName -Path $path -Comment 'Before the DenyNetworkLogonRight change' -ErrorAction Stop
       Set-Content -Path $file -Value ('GPOBACKUP-SAVED:' + $backup.GpoId + ':' + $backup.Id) -Encoding UTF8 -ErrorAction Stop
       "SAVED: GPO $($backup.DisplayName) ($($backup.GpoId)) backup $($backup.Id) in $path"
   }
   ```

Please check the last section and find the GPO name that contains this  `DenyNetworkLogonRight` policy. In Group Policy console it is displayed as `Deny Access to this computer from the network`. Go to the Group Policy management console and find the GPO with that name. Either uncheck the `Define these policy settings` checkbox for this policy, or remove `Administrators` group from the policy value. 

Location where you can find the policy: 
![Image](./images/access-denied-gpo-location.png)

**Changes:** the GPO setting applies to every computer the GPO is linked to, not only the cluster machines. `gpupdate /force` reapplies all Group Policy settings on the machine where you run it.

Once finished, run
```powershell
gpupdate /force
```
on each impacted node. This will help mitigate the issue. Once this is done on all impacted nodes, you can then retry the failed action.

### Undo the GPO change

Undo the change only if it didn't fix the failure, or if your security owner requires the old setting. Putting the setting back makes the remote sign-in failure in this section return.

If the GPO owner made the change, ask them to put the setting back from their backup. If you made it, restore the backup you saved in step 2.

**Plan for:** console access to every impacted node. Before you restore, confirm that you can sign in to each node through its BMC or a local console, and use that console for `gpupdate /force` and the check below.

> [!WARNING]
> If the backup denies network sign-in to administrators, restoring it blocks remote PowerShell and remote desktop for administrators on every computer the GPO applies to again, as soon as Group Policy refreshes there. Without console access you can't reach those computers to fix it.

**Changes:** `Restore-GPO` puts every setting in that GPO back to how it was when the backup was taken, on every computer the GPO is linked to. If anyone else changed the GPO since your backup, their changes are lost too; in that case, have the GPO owner set this one policy back by hand instead.

The block restores exactly the backup in the saved record, and prints `RESTORED` with the backup ID. If the record is missing or isn't valid, it stops and changes nothing.

```powershell
& {
    $file = Join-Path $env:USERPROFILE 'GpoBackup-before.txt'
    $path = Join-Path $env:USERPROFILE 'GpoBackup-DenyNetworkLogon'
    $lines = @(Get-Content -Path $file -ErrorAction Stop)
    if ($lines.Count -ne 1 -or $lines[0] -notmatch '^GPOBACKUP-SAVED:([0-9a-fA-F-]{36}):([0-9a-fA-F-]{36})$') {
        throw "$file doesn't hold a saved GPO backup record, so nothing was changed."
    }
    $gpoId = $Matches[1]
    $backupId = $Matches[2]
    Restore-GPO -BackupId $backupId -Path $path -Confirm:$false -ErrorAction Stop | Out-Null
    "RESTORED: GPO $gpoId from backup $backupId"
}
```

Then run `gpupdate /force` on each impacted node, and run the following check on each one. It compares the node's effective `SeDenyNetworkLogonRight` value with the one you saved in step 1, and prints `MATCHES-SAVED` or `DIFFERS` with both values. If the saved record is missing or isn't valid, or `secedit` can't export the user rights, it stops with an error.

```powershell
& {
    $file = Join-Path $env:USERPROFILE 'DenyNetworkLogon-before.txt'
    $lines = @(Get-Content -Path $file -ErrorAction Stop)
    if ($lines.Count -ne 1 -or $lines[0] -notmatch '^DENYNETWORKLOGON-SAVED:(.*)$') {
        throw "$file doesn't hold a saved SeDenyNetworkLogonRight record."
    }
    $saved = $Matches[1]
    $cfg = Join-Path $env:TEMP ('secpol-{0}.cfg' -f [guid]::NewGuid())
    secedit /export /areas USER_RIGHTS /cfg $cfg | Out-Null
    if (-not (Test-Path $cfg)) {
        throw 'secedit could not export the user rights, so nothing was checked. Run this in an elevated session.'
    }
    try {
        $line = Select-String -Path $cfg -Pattern '^SeDenyNetworkLogonRight\s*=' -ErrorAction Stop | Select-Object -First 1
    } finally {
        Remove-Item $cfg -Force -ErrorAction SilentlyContinue
    }
    $current = if ($line) { ($line.Line -split '=', 2)[1].Trim() } else { 'NOT-CONFIGURED' }
    $savedSet = @($saved -split ',' | ForEach-Object { $_.Trim() })
    $currentSet = @($current -split ',' | ForEach-Object { $_.Trim() })
    $shownNow = if ($current -eq '') { '(set, empty)' } else { $current }
    $shownSaved = if ($saved -eq '') { '(set, empty)' } else { $saved }
    if (@(Compare-Object $savedSet $currentSet).Count -eq 0) {
        "MATCHES-SAVED: SeDenyNetworkLogonRight = $shownNow"
    } else {
        "DIFFERS: SeDenyNetworkLogonRight is now $shownNow; saved $shownSaved"
    }
}
```
