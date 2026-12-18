# Symptoms
Mainly seen on Deployment or Scale-out (i.e., AddNode or RepairNode operations) failures at AzureStackBitlocker step with error message similar to the following:

```
Type 'EncryptClusterSharedVolumes' of Role 'AzureStackBitlocker' raised an exception:
The job running on xxx failed due to: System.Management.Automation.RemoteException: 
-> Failed enabling bitlocker for C:\ClusterStorage\UserStorage_13 (F:) 
-> Exception Type : [Microsoft.PowerShell.Commands.WriteErrorException] 
-> EXCEPTION DETAILS: -> Failed backing-up recovery key Id for C:\ClusterStorage\UserStorage_13 
-> Exception Type : [Microsoft.PowerShell.Commands.WriteErrorException] -> EXCEPTION DETAILS:Group policy does not permit the storage of recovery information to Active Directory. The operation was not attempted.
```

Make sure the step is at `EncryptClusterSharedVolumes` and the message **_"Group policy does not permit the storage of recovery information to Active Directory. The operation was not attempted."_** matches your error message. 

This issue will **only occur on 24H2 OS**. If you are on 23H2 OS, the same symptom will be due to a different cause. 

This TSG is only applicable to Azure Local 24H2 nodes, not any VM.

**Severity:** High. The deployment, AddNode or RepairNode operation can't complete until the missing settings are applied. Volumes and workloads that are already running stay online; BitLocker only refuses to save the new volume's recovery information.

# Where this failure appears

The failure is visible in the failed operation's error and in PowerShell on the impacted node. The other surfaces below were checked while the fixed data drive recovery settings were missing from a node.

| Admin surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The failed operation reports the exception in [Symptoms](#symptoms). On the node, the [step 1 check for 2510 and later](#1-check-the-bitlocker-recovery-settings) warns for each missing setting, for example `FDVActiveDirectoryBackup is not set, expected 1.`, and prints `FDV_MISSING`; and `Backup-BitLockerKeyProtector` on a BitLocker-encrypted data volume fails with `Group policy does not permit the storage of recovery information to Active Directory. The operation was not attempted.` |
| Azure portal | absent | Not characterized. |
| Windows event logs | not-evident | The refused backup writes no event. Checked: the `Microsoft-Windows-BitLocker/BitLocker Management` and `BitLocker Operational` logs and the Azure Local, health, update, deployment, failover clustering, Application and System logs, while the settings were missing. A successful backup writes event 784 (or 783 when the recovery information is already in Active Directory) to `Microsoft-Windows-BitLocker/BitLocker Management`. |
| Cluster logs using Get-ClusterLog | not-evident | Checked: `Get-ClusterLog` from every node for the period the settings were missing. No entry mentions it. |
| Windows Failover Cluster Manager | not-evident | Checked: cluster nodes, roles, resources and failover clustering events while the settings were missing. Nodes stay Up, cluster disks and Cluster Shared Volumes stay Online, and no warning or error is raised. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | For the cause in this article, the security OSConfig logs `ASOSConfig_ASStartOSConfigSecuritySettings_<timestamp>.log` in `C:\CloudContent\MASLogs\ASSecurityOSConfigLogs` or `C:\MASLogs\ASSecurityOSConfigLogs` record how many settings had no default value; the [Validation](#validation) script reads them. If the settings went missing later for another reason, these logs have no line about it. |

# Cause
Azure Local applies its security baseline through OSConfig, the Windows component that applies and keeps configuration settings on the node. Each baseline setting has a default value, the value the baseline applies. There is an issue with `Get-OSConfigDesiredConfiguration`, which leads to missing settings on system. Later it will fail `EncryptClusterSharedVolumes` because the pre-requisite is not met.

For each volume, `EncryptClusterSharedVolumes` backs up the recovery password to Active Directory with `Backup-BitLockerKeyProtector`. BitLocker allows that only when the fixed data drive recovery settings of the security baseline are on the node. When they're missing, the backup fails with the message in [Symptoms](#symptoms).

This cause applies to Azure Local 2506 to 2509. Before 2506, Azure Local applies the security baseline as one OSConfig document and doesn't use `Get-OSConfigDesiredConfiguration`. From 2510, it handles missing default values itself during the security baseline step. On those releases, the same message means that the settings weren't in place for another reason, for example a Group Policy object that overrides them; see [Mitigation](#mitigation).

# Validation

Run the following script on the impacted node, where the original exception was thrown.

```powershell
# Define the directory and prefix
$directories = @("C:\CloudContent\MASLogs\ASSecurityOSConfigLogs", "C:\MASLogs\ASSecurityOSConfigLogs")
$prefix = "ASOSConfig_ASStartOSConfigSecuritySettings_"

foreach ($directory in $directories) {
    if (Test-Path -Path $directory) {
        $files = Get-ChildItem -Path $directory -Filter "$prefix*"
        foreach ($file in $files) {
            $content = Get-Content $file.FullName
            foreach ($line in $content) {
                if ($line -match 'without default value(?: \(retrieved from PSD1\))?: (\d+)') {
                    $number = [int]$matches[1]
                    Write-Verbose "File: $($file.Name) → Number of policies without default value: $number"
                    if ($number -gt 6) {
                        Write-Warning "Number of policies without default value: $number found in file: $($file.Name)."
                        Write-Warning "Issue validated"
                    }
                }
            }
        }
    }
}
```

The script reads how many settings were left without a default value. On 2506 to 2509, the log has one count, `without default value: <count>`. From release 2510, the log first records the count that `Get-OSConfigDesiredConfiguration` returned, `without default value (retrieved from cmdlet): <count>`. If that count is above six, Azure Local reads the default values from the OSConfig module's metadata file instead and records a second count, `without default value (retrieved from PSD1): <count>`. That second count shows whether settings were left without a value, so the script reads it and not the first one. When `Get-OSConfigDesiredConfiguration` returns a default value for every setting, the log has no count line.

If you see warning messages, that means this issue happened at least once. No warning doesn't rule out the failure, because the settings can also be missing or overridden for another reason, and before 2506 the log has no count; step 1 in [Mitigation](#mitigation) reads the settings directly.

# Mitigation
The steps below are the same on every release, except step 3. To find out which release range this node is in, run this on the impacted node. It changes nothing:

```powershell
& {
    if ([Environment]::OSVersion.Version.Build -lt 26100) {
        Write-Warning 'This node does not run the 24H2 operating system, so this article does not apply.'
        return
    }
    $agent = Get-Module -ListAvailable -Name AzureStackOSConfigAgent | Select-Object -First 1
    if (-not $agent) {
        Write-Warning 'The AzureStackOSConfigAgent module was not found on this node. Stop and contact Microsoft Support.'
        return
    }
    $common = Join-Path -Path $agent.ModuleBase -ChildPath 'Scripts\Common.ps1'
    if (Get-Command -Name Set-AzsSecurity -ErrorAction SilentlyContinue) {
        'This node runs Azure Local 2610 or later.'
    } elseif (-not (Test-Path -LiteralPath $common)) {
        'This node runs Azure Local 2505 or earlier.'
    } elseif (Select-String -LiteralPath $common -Pattern 'retrieved from PSD1' -SimpleMatch -Quiet) {
        'This node runs Azure Local 2510 to 2609.'
    } elseif (Select-String -LiteralPath $common -Pattern 'Get-OSConfigDesiredConfiguration' -SimpleMatch -Quiet) {
        'This node runs Azure Local 2506 to 2509.'
    } else {
        Write-Warning 'The release could not be determined from the AzureStackOSConfigAgent module. Stop and contact Microsoft Support.'
    }
}
```

Expected result: one line that names the release range, for example:

```output
This node runs Azure Local 2506 to 2509.
```

If it prints a warning instead, stop and contact Microsoft Support.

The script reads the AzureStackOSConfigAgent module that applies the security baseline. `Set-AzsSecurity` is available from 2610. Before 2506 the module is one file with no `Scripts` folder. The text `retrieved from PSD1` belongs to the check that 2510 added to its security baseline step, and from 2506 the module applies the baseline with `Get-OSConfigDesiredConfiguration`.

| Release | Why the settings can be missing | Step 3 |
| --- | --- | --- |
| 2505 and earlier | The cause in this article doesn't apply. The settings were missing or overridden for another reason, such as a Group Policy object. | Wait for drift control to put them back. |
| 2506 to 2509 | The cause in this article: the security baseline step skipped settings that `Get-OSConfigDesiredConfiguration` returned without a default value. | Set the missing settings with OSConfig. |
| 2510 to 2609 | Azure Local handles the cause in this article itself. The settings were missing or overridden for another reason, such as a Group Policy object. | Wait for drift control to put them back. |
| 2610 and later | As for 2510 to 2609. | Reset the missing settings with `Set-AzsSecurity`. |

None of the steps applies every baseline default by hand. When Azure Local applies the security baseline, it keeps choices you made at deployment, such as turning off SMB signing or Credential Guard; applying every default by hand would undo them. Step 3 names only BitLocker recovery settings that are missing. Where it resets them, Azure Local applies the node's security baseline again, which also puts back any other setting changed outside the security cmdlets; so with drift control off, the owner of the security settings decides first.

Run these steps in an elevated Windows PowerShell session on the impacted node.

## 1. Check the BitLocker recovery settings
`EncryptClusterSharedVolumes` backs up each volume's recovery password to Active Directory. BitLocker allows that only when the fixed data drive recovery settings of the security baseline are in place. This script reads them and changes nothing:

```powershell
& {
    $expected = [ordered]@{
        FDVRecovery                     = 1
        FDVActiveDirectoryBackup        = 1
        FDVActiveDirectoryInfoToStore   = 1
        FDVRecoveryPassword             = 2
        FDVRecoveryKey                  = 2
        FDVManageDRA                    = 1
        FDVHideRecoveryPage             = 0
        FDVRequireActiveDirectoryBackup = 0
    }
    # With either of these two set to another value, BitLocker doesn't save recovery information in Active Directory.
    $backupSettings = 'FDVRecovery', 'FDVActiveDirectoryBackup'
    $missing = @()
    $changed = @()
    $fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
    foreach ($name in $expected.Keys) {
        $actual = if ($fve) { $fve.$name }
        if ($null -eq $actual) {
            $missing += $name
            Write-Warning "$name is not set, expected $($expected[$name])."
        } elseif ([string]$actual -ne [string]$expected[$name]) {
            $changed += $name
            Write-Warning "$name is $actual, expected $($expected[$name]). This value looks set on purpose."
        }
    }
    if ($missing.Count -eq 0 -and $changed.Count -eq 0) {
        Write-Host 'All BitLocker fixed data drive recovery settings match the security baseline.'
        'FDV_MATCH'
    } elseif (@($changed | Where-Object { $_ -in $backupSettings }).Count -gt 0) {
        'FDV_CHANGED_BLOCKING'
    } elseif ($missing.Count -gt 0) {
        'FDV_MISSING'
    } else {
        'FDV_CHANGED'
    }
}
```

The last line of the output is one of these results:

| Result | Meaning |
| --- | --- |
| `FDV_MATCH` | All eight settings match the security baseline. |
| `FDV_MISSING` | One or more settings aren't on the node. `FDVRecovery` and `FDVActiveDirectoryBackup` don't have a value other than the baseline value. Other settings may also have another value. |
| `FDV_CHANGED` | All eight settings are on the node. One or more have a value other than the baseline value, but `FDVRecovery` and `FDVActiveDirectoryBackup` don't. |
| `FDV_CHANGED_BLOCKING` | `FDVRecovery` or `FDVActiveDirectoryBackup` has a value other than the baseline value. With it, BitLocker doesn't save recovery information in Active Directory. Other settings may also be missing or have another value. |

These eight values are the same in the security baseline of every release from 2505 on. None of them is a deployment choice: the security settings you choose at deployment, such as SMB signing, Credential Guard, drift control and BitLocker for data volumes, don't include them, and Azure Local always applies the baseline values. A setting that isn't on the node wasn't applied. A setting with another value was changed after deployment, for example by a Group Policy object, with `Set-AzsSecurity` on 2610 and later, or while drift control was off, so it looks set on purpose. Save this output: step 3 sets missing settings, and changes a value that was set on purpose only after its owner agrees, or, with drift control on, puts back only what drift control puts back anyway.

If the result is `FDV_MATCH`, the settings are in place now. Run step 2 anyway, because a Group Policy object can set them again at its next refresh.

## 2. Check for a Group Policy object that sets BitLocker policy
The security baseline doesn't set these values through Group Policy, so on a node that matches the baseline no Group Policy object sets them. In Group Policy, all eight belong to one policy: **Computer Configuration** > **Administrative Templates** > **Windows Components** > **BitLocker Drive Encryption** > **Fixed Data Drives** > **Choose how BitLocker-protected fixed drives can be recovered**. This script lists every Group Policy object, domain or local, that sets one of the eight values on this node. Other BitLocker policies that an object sets don't cause this failure, so the script doesn't list them. It reads the result of the last Group Policy refresh and changes nothing:

```powershell
& {
    $fdvNames = 'FDVRecovery', 'FDVActiveDirectoryBackup', 'FDVActiveDirectoryInfoToStore', 'FDVRecoveryPassword',
        'FDVRecoveryKey', 'FDVManageDRA', 'FDVHideRecoveryPage', 'FDVRequireActiveDirectoryBackup'
    $gpoNames = @{}
    $fveRows = @()
    try {
        Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_GPO' -ErrorAction Stop | ForEach-Object { $gpoNames[$_.id] = $_.name }
        $fveRows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
            Where-Object { $_.registryKey -like '*\Policies\Microsoft\FVE' -and $_.valueName -in $fdvNames })
    } catch {
        Write-Host "Group Policy results can't be read on this node: $($_.Exception.Message)"
        'GPO_RESULTS_UNAVAILABLE'
        return
    }
    if ($gpoNames.Count -eq 0) {
        Write-Host 'No Group Policy results are recorded on this node.'
        'GPO_RESULTS_UNAVAILABLE'
    } elseif ($fveRows.Count -eq 0) {
        Write-Host 'No Group Policy object sets a fixed data drive recovery setting on this node.'
        'GPO_NONE'
    } else {
        $fveRows | Sort-Object -Property GPOID, valueName |
            ForEach-Object { Write-Host "$($gpoNames[$_.GPOID]) sets $($_.valueName)" }
        'GPO_SETS_FVE'
    }
}
```

The last line of the output is one of these results:

| Result | Meaning | Next |
| --- | --- | --- |
| `GPO_NONE` | The last Group Policy refresh applied none of the eight fixed data drive recovery values to this node. | If step 1 printed `FDV_MATCH`, go to [Resume the operation](#resume-the-operation). Otherwise go to step 3. |
| `GPO_SETS_FVE` | A Group Policy object sets one or more of the eight values on this node. The lines above the result name each object and value. | Go to [Fix a Group Policy object that sets BitLocker policy](#fix-a-group-policy-object-that-sets-bitlocker-policy). |
| `GPO_RESULTS_UNAVAILABLE` | The node has no Group Policy results to read, or they can't be read. | Go to [If Group Policy results aren't available](#if-group-policy-results-arent-available). |

Expected result on a node that matches the security baseline:

```output
No Group Policy object sets a fixed data drive recovery setting on this node.
GPO_NONE
```

Example output when a Group Policy object sets the fixed data drive recovery policy:

```output
Contoso BitLocker policy sets FDVActiveDirectoryBackup
Contoso BitLocker policy sets FDVRequireActiveDirectoryBackup
GPO_SETS_FVE
```

If you resume with `GPO_NONE` and the operation fails again with the same message, contact Microsoft Support with the error message, the output of steps 1 and 2, and the output of the Validation script.

### If Group Policy results aren't available
Without Group Policy results, this node can't show which settings a domain Group Policy object applies, so this check never reports that no object sets the eight values. It reads the local Group Policy file on the node for the eight values, and lists the Group Policy objects that the last refresh applied. It changes nothing:

```powershell
& {
    $fdvNames = 'FDVRecovery', 'FDVActiveDirectoryBackup', 'FDVActiveDirectoryInfoToStore', 'FDVRecoveryPassword',
        'FDVRecoveryKey', 'FDVManageDRA', 'FDVHideRecoveryPage', 'FDVRequireActiveDirectoryBackup'
    $found = @()
    $localRead = $true
    $pol = Join-Path -Path $env:SystemRoot -ChildPath 'System32\GroupPolicy\Machine\Registry.pol'
    if (Test-Path -LiteralPath $pol) {
        # Registry.pol: an 8-byte header, then [key;value;type;size;data] records in UTF-16LE.
        $bytes = [IO.File]::ReadAllBytes($pol)
        $u = [Text.Encoding]::Unicode
        $localRead = $bytes.Length -ge 8 -and [Text.Encoding]::ASCII.GetString($bytes, 0, 4) -ceq 'PReg'
        $i = 8
        while ($localRead -and $i -lt $bytes.Length) {
            if ($i + 1 -ge $bytes.Length -or $bytes[$i] -ne 0x5B -or $bytes[$i + 1] -ne 0) { $localRead = $false; break }
            $i += 2
            $parts = @()
            foreach ($n in 1, 2) {
                $end = $i
                while ($end + 1 -lt $bytes.Length -and ($bytes[$end] -ne 0 -or $bytes[$end + 1] -ne 0)) { $end += 2 }
                $parts += $u.GetString($bytes, $i, $end - $i)
                $i = $end + 4
            }
            if ($i + 12 -gt $bytes.Length) { $localRead = $false; break }
            $i += 12 + [BitConverter]::ToUInt32($bytes, $i + 6) + 2
            if ($i -gt $bytes.Length) { $localRead = $false; break }
            if ($parts[0] -like '*\Policies\Microsoft\FVE' -and
                (($parts[1] -replace '^\*\*del\.', '') -in $fdvNames -or $parts[1] -like '`*`*delvals*')) {
                $found += $parts[1]
            }
        }
    }
    $list = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Group Policy\State\Machine\GPO-List'
    $applied = @(Get-ChildItem -LiteralPath $list -ErrorAction SilentlyContinue |
        ForEach-Object { (Get-ItemProperty -LiteralPath $_.PSPath -ErrorAction SilentlyContinue).DisplayName } |
        Where-Object { $_ })
    Write-Host "Group Policy objects applied at the last refresh: $(if ($applied.Count) { $applied -join '; ' } else { 'none listed' })"
    if ($found.Count -gt 0) {
        Write-Host "Local Group Policy sets fixed data drive recovery settings: $($found -join ', ')"
        'GPO_SETS_FVE'
    } elseif ($localRead) {
        Write-Warning 'Local Group Policy sets no fixed data drive recovery setting. The settings of the other listed objects cannot be read on this node.'
        'GPO_CHECK_INCOMPLETE'
    } else {
        Write-Warning 'The local Group Policy file could not be read completely, so Local Group Policy is not ruled out. The settings of the other listed objects cannot be read on this node.'
        'GPO_CHECK_INCOMPLETE'
    }
}
```

If it prints `GPO_SETS_FVE`, Local Group Policy sets the fixed data drive recovery policy; go to [Fix a Group Policy object that sets BitLocker policy](#fix-a-group-policy-object-that-sets-bitlocker-policy). If it prints `GPO_CHECK_INCOMPLETE`, the result isn't clean. Ask your Active Directory administrator to look at each listed object other than `Local Group Policy`, and at any object linked with the **Enforced** option above the organizational unit (OU) of the machines, for the policy **Choose how BitLocker-protected fixed drives can be recovered** under **Computer Configuration** > **Administrative Templates** > **Windows Components** > **BitLocker Drive Encryption** > **Fixed Data Drives**, set to **Enabled** or **Disabled**. If the warning says that the local Group Policy file could not be read completely, the administrator of this node also looks for that policy in the Local Group Policy Editor (`gpedit.msc`). If one sets it, go to [Fix a Group Policy object that sets BitLocker policy](#fix-a-group-policy-object-that-sets-bitlocker-policy). If none sets it, go to step 3.

### Fix a Group Policy object that sets BitLocker policy
The object overrides the security baseline on this node. Changing security baseline settings through Group Policy isn't supported on Azure Local (see [Manage security defaults for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline)). [Prepare Active Directory for Azure Local deployment](https://learn.microsoft.com/azure/azure-local/deploy/deployment-prep-active-directory) blocks inheritance on the OU of the machines, but a Group Policy object linked with the **Enforced** option, or linked to that OU itself, still applies.

The object was set up by your organization, so changing it changes configuration that your organization chose.

> [!WARNING]
> Changing a domain Group Policy object changes it for every computer in its scope, not only for the Azure Local machines. Taking the Azure Local machines out of the object's scope instead removes every setting that the object applies to them, not only the fixed data drive recovery policy. The Group Policy refresh that follows also applies any other Group Policy change that is waiting for this node. Plan for these before anything changes.

**Stop here and confirm.** The administrator who owns the object decides how to stop it from setting the fixed data drive recovery policy on the Azure Local machines, and makes the change: the Active Directory administrator, from their management machine, for a domain object, or the administrator of this node for `Local Group Policy`. Before changing anything, the administrator checks which other computers and settings the object covers, saves a backup of the object with its links and filters, and plans a maintenance window. Then the administrator makes one of the changes below, and in the maintenance window refreshes Group Policy on each machine with `gpupdate.exe /target:computer /force`. Done when the following check prints `GPO_NONE` on this node.

- For a domain object, the administrator chooses one of these:
  - If no other computer in the object's scope needs it, set **Choose how BitLocker-protected fixed drives can be recovered** to **Not Configured** in the object. The object's other settings stay as they are.
  - If other computers need it, move that policy to a separate object that doesn't apply to the Azure Local machines, and set it to **Not Configured** in this object.
  - Take the Azure Local machines out of the object's scope, for example with the WMI filter that the Prepare Active Directory article describes, after keeping the other controls they still need, for example in a separate object without this policy.
- For `Local Group Policy`, the administrator sets **Choose how BitLocker-protected fixed drives can be recovered** back to **Not Configured** in the Local Group Policy Editor (`gpedit.msc`).

**Changes:** The object no longer sets the fixed data drive recovery policy on the Azure Local machines. If the administrator sets the policy to **Not Configured** in a domain object, every computer in the object's scope loses that one policy, unless a separate object now sets it for them, and the object's other settings stay. If the administrator takes the machines out of the object's scope, they lose every setting of the object, and other computers in its scope keep it. For `Local Group Policy`, only that policy changes, on this node only. The refresh applies Group Policy again on this node: the values that the object had set are removed, and any other Group Policy change that was waiting for this node takes effect.

**Plan for:** the maintenance window that the administrator planned, and a review of the other computers and settings the object covers, before the change.

```powershell
& {
    $fdvNames = 'FDVRecovery', 'FDVActiveDirectoryBackup', 'FDVActiveDirectoryInfoToStore', 'FDVRecoveryPassword',
        'FDVRecoveryKey', 'FDVManageDRA', 'FDVHideRecoveryPage', 'FDVRequireActiveDirectoryBackup'
    $gpoNames = @{}
    $fveRows = @()
    try {
        Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_GPO' -ErrorAction Stop | ForEach-Object { $gpoNames[$_.id] = $_.name }
        $fveRows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
            Where-Object { $_.registryKey -like '*\Policies\Microsoft\FVE' -and $_.valueName -in $fdvNames })
    } catch {
        Write-Host "Group Policy results can't be read on this node: $($_.Exception.Message)"
        'GPO_RESULTS_UNAVAILABLE'
        return
    }
    if ($gpoNames.Count -eq 0) {
        Write-Host 'No Group Policy results are recorded on this node.'
        'GPO_RESULTS_UNAVAILABLE'
    } elseif ($fveRows.Count -eq 0) {
        Write-Host 'No Group Policy object sets a fixed data drive recovery setting on this node.'
        'GPO_NONE'
    } else {
        $fveRows | Sort-Object -Property GPOID, valueName |
            ForEach-Object { Write-Host "$($gpoNames[$_.GPOID]) sets $($_.valueName)" }
        'GPO_SETS_FVE'
    }
}
```

If it prints `GPO_SETS_FVE`, the object still applies; stop until the administrator has changed it. If it prints `GPO_RESULTS_UNAVAILABLE`, run the check in [If Group Policy results aren't available](#if-group-policy-results-arent-available) and ask the administrator to confirm the change. When the check prints `GPO_NONE`, or when the administrator confirms the change after that check, run steps 1 and 2 again on every machine of the system before you decide anything, because the same object can apply to all of them and the refresh removes the values that the object had set: a step 1 result from before the refresh can show `FDV_MATCH` for values that are now gone. Then go to step 3, and use the new step 1 result there.

## 3. Put the settings back to the security baseline
Use the part for the release range that the version check reported. On 2506 to 2509, and on 2610 and later, first run the check in [Before you fix the settings on 2506 to 2509, or 2610 and later](#before-you-fix-the-settings-on-2506-to-2509-or-2610-and-later). If the latest step 1 run printed `FDV_MATCH`, skip this step.

### 2505 and earlier, and 2510 to 2609
These releases have no command that sets only these settings back. If drift control is on, which is the default, Azure Local refreshes its security settings every 90 minutes and puts back values that differ from the baseline (see [Security features for Azure Local](https://learn.microsoft.com/azure/azure-local/concepts/security-features)). Wait up to 90 minutes after step 2, then go to step 4. If step 1 still prints `FDV_MISSING` or `FDV_CHANGED_BLOCKING` after 90 minutes, or if drift control is off on this node, for example because it was turned off at deployment or to change a protected setting, contact Microsoft Support with the output of steps 1 and 2. This article doesn't change a value that was set on purpose on these releases.

### Before you fix the settings on 2506 to 2509, or 2610 and later
The resets below name only BitLocker recovery settings, but Azure Local then applies the node's whole security baseline document again. Settings changed with `Enable-AzsSecurity` or `Disable-AzsSecurity`, or with `Set-AzsSecurity` on 2610 and later, and the security choices made at deployment, keep their values. A setting changed any other way, for example directly in the registry while drift control was off, goes back to its baseline value, whether it's a BitLocker setting or not. With drift control on, Azure Local puts such a value back every 90 minutes anyway. This check reads the drift control state of this node and changes nothing:

```powershell
& {
    try {
        $drift = Get-AzsSecurity -FeatureName DriftControl -Local -ErrorAction Stop
    } catch {
        Write-Host "The drift control state can't be read on this node: $($_.Exception.Message)"
        'DRIFT_CONTROL_UNKNOWN'
        return
    }
    if ([string]$drift -eq 'True') {
        'DRIFT_CONTROL_ON'
    } elseif ([string]$drift -eq 'False') {
        Write-Host 'Drift control is off on this node.'
        'DRIFT_CONTROL_OFF'
    } else {
        Write-Host "The drift control state of this node is not clear: '$drift'"
        'DRIFT_CONTROL_UNKNOWN'
    }
}
```

| Result | Next |
| --- | --- |
| `DRIFT_CONTROL_ON` | Continue with the part for your release range below. |
| `DRIFT_CONTROL_OFF` or `DRIFT_CONTROL_UNKNOWN` | Continue with the confirmation below. |

> [!WARNING]
> With drift control off, the reset puts back every security setting on this node that was changed outside `Set-AzsSecurity`, `Enable-AzsSecurity` and `Disable-AzsSecurity`, not only the BitLocker recovery settings. Such changes may have been made on purpose, for example while following the steps to change protected settings on 2609 and earlier.

**Stop here and confirm.** Only if the check printed `DRIFT_CONTROL_OFF` or `DRIFT_CONTROL_UNKNOWN`. The administrator who owns the security settings of this system decides whether the reset can go ahead on this node. Before deciding, they review which security settings were changed on this node outside the security cmdlets, record their current values, and accept that those settings go back to their baseline values. If those settings must keep their values, don't run the reset; contact Microsoft Support with the output of steps 1 and 2 and this check. Done when the owner has agreed, and the following check prints the same result as before, `DRIFT_CONTROL_OFF` or `DRIFT_CONTROL_UNKNOWN`, which means the drift control state the owner reviewed hasn't changed. If it prints `DRIFT_CONTROL_ON`, nothing else is put back beyond what drift control does every 90 minutes; continue below.

```powershell
& {
    try {
        $drift = Get-AzsSecurity -FeatureName DriftControl -Local -ErrorAction Stop
    } catch {
        Write-Host "The drift control state can't be read on this node: $($_.Exception.Message)"
        'DRIFT_CONTROL_UNKNOWN'
        return
    }
    if ([string]$drift -eq 'True') {
        'DRIFT_CONTROL_ON'
    } elseif ([string]$drift -eq 'False') {
        Write-Host 'Drift control is off on this node.'
        'DRIFT_CONTROL_OFF'
    } else {
        Write-Host "The drift control state of this node is not clear: '$drift'"
        'DRIFT_CONTROL_UNKNOWN'
    }
}
```

### 2506 to 2509
Run the check in [Before you fix the settings on 2506 to 2509, or 2610 and later](#before-you-fix-the-settings-on-2506-to-2509-or-2610-and-later) first. On these releases, drift control doesn't put back settings that the security baseline step skipped, because they were never applied. Azure Local installs the Microsoft.OSConfig module, and for a domain-joined machine it applies the baseline as the OSConfig scenario `SecurityBaseline/AL/MemberServer` under the authority `8345CBE6-CEFC-462A-8219-78F3FC0377C1`. This script adds the fixed data drive recovery settings that aren't on the node, and only those, to that scenario's document under the same authority, with their baseline values. It doesn't change the value of any other setting in the document, including a BitLocker setting that has another value. OSConfig then applies the whole document again, so a setting changed outside it goes back to its value in the document; see [Before you fix the settings on 2506 to 2509, or 2610 and later](#before-you-fix-the-settings-on-2506-to-2509-or-2610-and-later). It sets the values instead of asking OSConfig for the default values, because missing default values are the cause of this failure. This failure occurs only on domain-joined clusters, so the script uses the member server scenario.

**Changes:** The BitLocker recovery policy settings that aren't on the node are set to their baseline values, on this node only. The other settings in the scenario's document keep their values there, including the SMB signing and Credential Guard choices made at deployment. OSConfig applies the whole document again, so any setting on this node that was changed outside it goes back to its value in the document. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node.

```powershell
& {
    if (-not (Get-Command -Name Set-OSConfigDesiredConfiguration -ErrorAction SilentlyContinue)) {
        Write-Warning 'Set-OSConfigDesiredConfiguration was not found. Stop and contact Microsoft Support.'
        return
    }
    $baseline = [ordered]@{
        FDVRecovery                     = 'Bitlocker_FDVRecovery', 1
        FDVActiveDirectoryBackup        = 'Bitlocker_FDVActiveDirectoryBackup', 1
        FDVActiveDirectoryInfoToStore   = 'Bitlocker_FDVActiveDirectoryInfoToStore', 1
        FDVRecoveryPassword             = 'Bitlocker_FDVRecoveryPassword', 2
        FDVRecoveryKey                  = 'Bitlocker_FDVRecoveryKey', 2
        FDVManageDRA                    = 'Bitlocker_FDVManageDRA', 1
        FDVHideRecoveryPage             = 'Bitlocker_FDVHideRecoveryPage', 0
        FDVRequireActiveDirectoryBackup = 'Bitlocker_FDVRequireActiveDirectoryBackup', 0
    }
    $missing = @{}
    $fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
    foreach ($name in $baseline.Keys) {
        $actual = if ($fve) { $fve.$name }
        if ($null -eq $actual) { $missing[$baseline[$name][0]] = $baseline[$name][1] }
    }
    if ($missing.Count -eq 0) {
        'No fixed data drive recovery setting is missing.'
        return
    }
    Set-OSConfigDesiredConfiguration -Scenario 'SecurityBaseline/AL/MemberServer' -Authority '8345CBE6-CEFC-462A-8219-78F3FC0377C1' -Value $missing -ErrorAction Stop
}
```

Expected result: `Processed <count> out of <count> settings.`, where the count is the number of settings that step 1 reported as not set, or `No fixed data drive recovery setting is missing.` OSConfig may also warn that a restart is recommended; [Resume the operation](#resume-the-operation) covers the restart. If the command returns an error, for example about a conflict with another version of the scenario, stop and contact Microsoft Support with the error. Don't add `-Force`: it removes the conflicting OSConfig document.

If step 1 printed `FDV_CHANGED_BLOCKING`, continue with [Fix a value that was set on purpose on 2506 to 2509](#fix-a-value-that-was-set-on-purpose-on-2506-to-2509). Otherwise go to step 4.

#### Fix a value that was set on purpose on 2506 to 2509
Only if step 1 printed `FDV_CHANGED_BLOCKING`. `FDVRecovery` or `FDVActiveDirectoryBackup` has a value other than the baseline value 1, and someone set it after deployment. With that value, BitLocker doesn't save recovery information in Active Directory, which `EncryptClusterSharedVolumes` needs. Putting it back changes a setting that looks to have been chosen on purpose.

**Stop here and confirm.** The administrator who owns the security settings of this system decides whether `FDVRecovery` and `FDVActiveDirectoryBackup` can go back to 1 on this node. If they must keep their values, don't continue; contact Microsoft Support with the output of steps 1 and 2. Done when the owner has agreed, and the following check prints `FDV_BACKUP_SETTINGS_CHANGED`, which means the values the owner reviewed are still on the node. If it prints `FDV_BACKUP_SETTINGS_MATCH`, nothing needs to change; go to step 4.

```powershell
& {
    $fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
    $changed = @(foreach ($name in 'FDVRecovery', 'FDVActiveDirectoryBackup') {
        $actual = if ($fve) { $fve.$name }
        if ($null -ne $actual -and [string]$actual -ne '1') { "$name is $actual, expected 1." }
    })
    if ($changed.Count -gt 0) {
        $changed | ForEach-Object { Write-Host $_ }
        'FDV_BACKUP_SETTINGS_CHANGED'
    } else {
        'FDV_BACKUP_SETTINGS_MATCH'
    }
}
```

> [!WARNING]
> The next script changes settings that look to have been set on purpose. It sets `FDVRecovery` and `FDVActiveDirectoryBackup` to 1 on this node, so BitLocker saves recovery information for fixed data drives in Active Directory again. Run it only after the owner has agreed.

**Changes:** `Bitlocker_FDVRecovery` and `Bitlocker_FDVActiveDirectoryBackup` are set to 1 in the OSConfig scenario on this node only. The other settings in the scenario's document keep their values there, and OSConfig applies the whole document again, so any setting on this node that was changed outside it goes back to its value in the document. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node. To go back, the owner sets the previous values again the same way they set them before.

```powershell
& {
    if (-not (Get-Command -Name Set-OSConfigDesiredConfiguration -ErrorAction SilentlyContinue)) {
        Write-Warning 'Set-OSConfigDesiredConfiguration was not found. Stop and contact Microsoft Support.'
        return
    }
    $backupSettings = @{
        Bitlocker_FDVRecovery              = 1
        Bitlocker_FDVActiveDirectoryBackup = 1
    }
    Set-OSConfigDesiredConfiguration -Scenario 'SecurityBaseline/AL/MemberServer' -Authority '8345CBE6-CEFC-462A-8219-78F3FC0377C1' -Value $backupSettings -ErrorAction Stop
}
```

Expected result: `Processed 2 out of 2 settings.` If the command returns an error, stop and contact Microsoft Support with the error. Then go to step 4.

### 2610 and later
Run the check in [Before you fix the settings on 2506 to 2509, or 2610 and later](#before-you-fix-the-settings-on-2506-to-2509-or-2610-and-later) first. Then check whether any of the eight settings was set for the whole cluster with `Set-AzsSecurity -Cluster`. This command lists the settings set that way and changes nothing:

```powershell
(Get-AzsSecurityPolicyIntent -Type SecuritySettings).Keys
```

If it lists any of the names in the scripts below, stop and contact Microsoft Support. A reset would put that setting back to the baseline value on this node only, so the node would no longer match the cluster. If the command fails, stop and contact Microsoft Support with the error; don't run the reset.

This script names only the settings that aren't on the node. A setting that has another value because it was changed with `Set-AzsSecurity` keeps that value. `Set-AzsSecurity` applies the whole security baseline again, so a setting changed any other way goes back to its baseline value; see [Before you fix the settings on 2506 to 2509, or 2610 and later](#before-you-fix-the-settings-on-2506-to-2509-or-2610-and-later).

**Changes:** `Set-AzsSecurity` applies the security baseline again on this node only and sets the BitLocker recovery settings that aren't on the node to their baseline values. Settings changed with `Set-AzsSecurity`, `Enable-AzsSecurity` or `Disable-AzsSecurity` keep their values, and so do the security choices made at deployment. Any other setting changed outside those cmdlets on this node goes back to its baseline value. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node. It can take several minutes. `-Confirm:$false` skips the confirmation prompt.

```powershell
& {
    $baseline = [ordered]@{
        FDVRecovery                     = 'BitlockerFDVRecovery'
        FDVActiveDirectoryBackup        = 'BitlockerFDVADBackup'
        FDVActiveDirectoryInfoToStore   = 'BitlockerFDVADInfoToStore'
        FDVRecoveryPassword             = 'BitlockerFDVRecoveryPassword'
        FDVRecoveryKey                  = 'BitlockerFDVRecoveryKey'
        FDVManageDRA                    = 'BitlockerFDVManageDRA'
        FDVHideRecoveryPage             = 'BitlockerFDVHideRecoveryPage'
        FDVRequireActiveDirectoryBackup = 'BitlockerFDVRequireADBackup'
    }
    $fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
    $missing = @(foreach ($name in $baseline.Keys) {
        $actual = if ($fve) { $fve.$name }
        if ($null -eq $actual) { $baseline[$name] }
    })
    if ($missing.Count -eq 0) {
        'No fixed data drive recovery setting is missing.'
        return
    }
    Set-AzsSecurity -Type SecuritySettings -DefaultSettings $missing -Force -Confirm:$false
}
```

If the command fails, stop and contact Microsoft Support with the error. If step 1 printed `FDV_CHANGED_BLOCKING`, continue with [Fix a value that was set on purpose on 2610 and later](#fix-a-value-that-was-set-on-purpose-on-2610-and-later). Otherwise go to step 4.

#### Fix a value that was set on purpose on 2610 and later
Only if step 1 printed `FDV_CHANGED_BLOCKING`. `FDVRecovery` or `FDVActiveDirectoryBackup` has a value other than the baseline value 1, and someone set it after deployment, for example with `Set-AzsSecurity`. With that value, BitLocker doesn't save recovery information in Active Directory, which `EncryptClusterSharedVolumes` needs. Putting it back changes a setting that looks to have been chosen on purpose.

**Stop here and confirm.** The administrator who owns the security settings of this system decides whether `FDVRecovery` and `FDVActiveDirectoryBackup` can go back to 1 on this node. If they must keep their values, don't continue; contact Microsoft Support with the output of steps 1 and 2. Done when the owner has agreed, and the following check prints `FDV_BACKUP_SETTINGS_CHANGED`, which means the values the owner reviewed are still on the node. If it prints `FDV_BACKUP_SETTINGS_MATCH`, nothing needs to change; go to step 4.

```powershell
& {
    $fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
    $changed = @(foreach ($name in 'FDVRecovery', 'FDVActiveDirectoryBackup') {
        $actual = if ($fve) { $fve.$name }
        if ($null -ne $actual -and [string]$actual -ne '1') { "$name is $actual, expected 1." }
    })
    if ($changed.Count -gt 0) {
        $changed | ForEach-Object { Write-Host $_ }
        'FDV_BACKUP_SETTINGS_CHANGED'
    } else {
        'FDV_BACKUP_SETTINGS_MATCH'
    }
}
```

> [!WARNING]
> The next script changes settings that look to have been set on purpose. It resets `BitlockerFDVRecovery` and `BitlockerFDVADBackup` to the baseline value 1 on this node, so BitLocker saves recovery information for fixed data drives in Active Directory again. Run it only after the owner has agreed.

**Changes:** `Set-AzsSecurity` applies the security baseline again on this node only and sets `BitlockerFDVRecovery` and `BitlockerFDVADBackup` to their baseline values. Every other setting changed with `Set-AzsSecurity`, `Enable-AzsSecurity` or `Disable-AzsSecurity` keeps its value. Any other setting changed outside those cmdlets on this node goes back to its baseline value. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node. To go back, the owner sets the previous values from the step 1 output again with `Set-AzsSecurity`.

```powershell
Set-AzsSecurity -Type SecuritySettings -DefaultSettings 'BitlockerFDVRecovery', 'BitlockerFDVADBackup' -Force -Confirm:$false
```

If the command fails, stop and contact Microsoft Support with the error. Then go to step 4.

## 4. Verify the fix
Run the step 1 script again. It should print `FDV_MATCH`. `FDV_CHANGED` is also a valid result: all eight settings are on the node, and the values that differ were set on purpose and aren't `FDVRecovery` or `FDVActiveDirectoryBackup`, which BitLocker needs to save recovery information in Active Directory. Then go to [Resume the operation](#resume-the-operation). If it prints `FDV_MISSING` or `FDV_CHANGED_BLOCKING`, stop and contact Microsoft Support with its output.

## Resume the operation
Resume the deployment or scale-out process that previously failed.

Once deployment or scale-out operation has completed, **please reboot your impacted machine** to make sure all updated settings are in effect.

**Changes:** The drain moves the clustered roles, such as VMs, from the impacted machine to the other machines, and the restart takes only the impacted machine offline. `Resume-ClusterNode -Failback Immediate` moves the roles back. The other machines keep running.

**Plan for:** live migration of the roles on the impacted machine and the time it takes to restart. If the system has only one machine, the roles can't move: schedule a maintenance window and shut down the VMs before the restart.

If workloads already run on the impacted machine, drain it before the restart with `Suspend-ClusterNode -Name <node name> -Drain -Wait`, which returns when the drain has finished. Then run `(Get-ClusterNode -Name <node name>).DrainStatus` and restart only if it shows `Completed`; otherwise resolve the roles that didn't move first. After the machine is back up, run `Resume-ClusterNode -Name <node name> -Failback Immediate`.

# Escalation
If the steps don't resolve the failure, or the same message comes back after you resume, open a support request in the [Azure portal](https://portal.azure.com/#blade/Microsoft_Azure_Support/HelpAndSupportBlade). Include the failed step, the full error message, the output of the Validation script and of the checks you ran, and what you tried.
