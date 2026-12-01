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
| PowerShell on an Azure Local node | shown | The failed operation reports the exception in [Symptoms](#symptoms). On the node, the [step 1 check for 2510 and later](#1-check-the-bitlocker-recovery-settings) warns for each missing setting, for example `FDVActiveDirectoryBackup is '', expected 1`, and `Backup-BitLockerKeyProtector` on a BitLocker-encrypted data volume fails with `Group policy does not permit the storage of recovery information to Active Directory. The operation was not attempted.` |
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
| 2506 to 2509 | The cause in this article: the security baseline step skipped settings that `Get-OSConfigDesiredConfiguration` returned without a default value. | Set the eight settings with OSConfig. |
| 2510 to 2609 | Azure Local handles the cause in this article itself. The settings were missing or overridden for another reason, such as a Group Policy object. | Wait for drift control to put them back. |
| 2610 and later | As for 2510 to 2609. | Reset the eight settings with `Set-AzsSecurity`. |

None of the steps applies every baseline default by hand. When Azure Local applies the security baseline, it keeps choices you made at deployment, such as turning off SMB signing or Credential Guard; applying every default by hand would undo them. Step 3 sets only the eight BitLocker recovery settings that this failure needs.

Run these steps in an elevated Windows PowerShell session on the impacted node.

## 1. Check the BitLocker recovery settings
`EncryptClusterSharedVolumes` backs up each volume's recovery password to Active Directory. BitLocker allows that only when the fixed data drive recovery settings of the security baseline are in place. This script reads them and changes nothing:

```powershell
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
$fve = Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\FVE' -ErrorAction SilentlyContinue
$wrong = @(foreach ($name in $expected.Keys) {
    $actual = if ($fve) { $fve.$name }
    if ([string]$actual -ne [string]$expected[$name]) { "$name is '$actual', expected $($expected[$name])" }
})
if ($wrong.Count -eq 0) {
    Write-Host 'All BitLocker fixed data drive recovery settings match the security baseline.'
} else {
    $wrong | ForEach-Object { Write-Warning $_ }
    Write-Warning "$($wrong.Count) setting(s) are missing or different. Continue with step 2."
}
```

These eight values are the same in the security baseline of every release from 2505 on. An empty value (`''`) means the setting isn't on the node. A value that is set but different may be a deliberate customization; save this output, because step 3 sets all eight back to the baseline. If every setting matches, the settings are in place now. Run step 2 anyway, because a Group Policy object can set them again at its next refresh.

## 2. Check for a Group Policy object that sets BitLocker policy
The security baseline doesn't set these values through Group Policy, so on a node that matches the baseline no Group Policy object sets BitLocker policy. This script lists every Group Policy object, domain or local, that sets a value under the BitLocker policy key on this node. It reads the result of the last Group Policy refresh and changes nothing:

```powershell
& {
    $gpoNames = @{}
    Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_GPO' -ErrorAction Stop | ForEach-Object { $gpoNames[$_.id] = $_.name }
    if ($gpoNames.Count -eq 0) {
        Write-Warning 'No Group Policy results are recorded on this node. Use gpresult.exe as described below.'
        return
    }
    $fveRows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
        Where-Object { $_.registryKey -like '*\Policies\Microsoft\FVE' })
    if ($fveRows.Count -eq 0) {
        'No Group Policy object sets BitLocker policy on this node.'
    } else {
        $fveRows | Sort-Object -Property GPOID, valueName |
            Format-Table -Property @{ Name = 'GPO'; Expression = { $gpoNames[$_.GPOID] } }, valueName -AutoSize
    }
}
```

Expected result on a node that matches the security baseline:

```output
No Group Policy object sets BitLocker policy on this node.
```

If the script prints that line and step 1 matched, go to [Resume the operation](#resume-the-operation); if the operation then fails again with the same message, contact Microsoft Support with the error message and the output of steps 1 and 2 and the Validation script. If the script prints that line and step 1 warned, go to step 3. If it returns an error or a warning, run `gpresult.exe /scope computer /r` instead. If **Applied Group Policy Objects** lists only `Local Group Policy`, continue as if the script had printed that line; otherwise ask your Active Directory administrator whether a listed object sets BitLocker policy, and continue below if one does.

If it lists a Group Policy object, that object overrides the security baseline on this node. Example output:

```output
GPO                      valueName
---                      ---------
Contoso BitLocker policy FDVActiveDirectoryBackup
Contoso BitLocker policy FDVRequireActiveDirectoryBackup
```

Changing security baseline settings through Group Policy isn't supported on Azure Local (see [Manage security defaults for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline)). [Prepare Active Directory for Azure Local deployment](https://learn.microsoft.com/azure/azure-local/deploy/deployment-prep-active-directory) blocks inheritance on the organizational unit (OU) of the machines, but a Group Policy object linked with the **Enforced** option, or linked to that OU itself, still applies. Ask your Active Directory administrator to exclude the Azure Local machines from it, for example with the WMI filter that article describes. If the object is `Local Group Policy`, set the policies under **Computer Configuration** > **Administrative Templates** > **Windows Components** > **BitLocker Drive Encryption** back to **Not Configured** in the Local Group Policy Editor (`gpedit.msc`) on this node.

**Changes:** Changing a domain Group Policy object's scope affects every computer it applies to, not only this node. Run steps 1 and 2 on every machine of the system afterward, because the same object can apply to all of them.

Then refresh Group Policy on this node:

```powershell
gpupdate.exe /target:computer /force
```

**Changes:** Group Policy is applied again on this node, and values that the excluded Group Policy object had set are removed. Other policies are applied again unchanged.

Expected result: `gpupdate` reports that the computer policy update completed successfully. Run this step's script again; it should print `No Group Policy object sets BitLocker policy on this node.` If it still lists the object, stop until your Active Directory administrator has changed its scope. Then go to step 3.

## 3. Put the settings back to the security baseline
Use the part for the release range that the version check reported. If step 1 matched, skip this step.

### 2505 and earlier, and 2510 to 2609
These releases have no command that sets only these settings back. If drift control is on, which is the default, Azure Local refreshes its security settings every 90 minutes and puts back values that differ from the baseline (see [Security features for Azure Local](https://learn.microsoft.com/azure/azure-local/concepts/security-features)). Wait up to 90 minutes after step 2, then go to step 4. If step 1 still warns after 90 minutes, or if you turned drift control off at deployment, contact Microsoft Support with the output of steps 1 and 2.

### 2506 to 2509
On these releases, drift control doesn't put back settings that the security baseline step skipped, because they were never applied. Azure Local installs the Microsoft.OSConfig module, and for a domain-joined machine it applies the baseline as the OSConfig scenario `SecurityBaseline/AL/MemberServer` under the authority `8345CBE6-CEFC-462A-8219-78F3FC0377C1`. This script sets the eight fixed data drive recovery settings of that scenario, and only those, to their baseline values under the same authority. It sets the values instead of asking OSConfig for the default values, because missing default values are the cause of this failure. This failure occurs only on domain-joined clusters, so the script uses the member server scenario.

**Changes:** The eight BitLocker recovery policy settings below are set to their baseline values on this node only. OSConfig keeps every other setting of the scenario as it is, including SMB signing and Credential Guard. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node.

```powershell
& {
    if (-not (Get-Command -Name Set-OSConfigDesiredConfiguration -ErrorAction SilentlyContinue)) {
        Write-Warning 'Set-OSConfigDesiredConfiguration was not found. Stop and contact Microsoft Support.'
        return
    }
    $fdvSettings = @{
        Bitlocker_FDVRecovery                     = 1
        Bitlocker_FDVActiveDirectoryBackup        = 1
        Bitlocker_FDVActiveDirectoryInfoToStore   = 1
        Bitlocker_FDVRecoveryPassword             = 2
        Bitlocker_FDVRecoveryKey                  = 2
        Bitlocker_FDVManageDRA                    = 1
        Bitlocker_FDVHideRecoveryPage             = 0
        Bitlocker_FDVRequireActiveDirectoryBackup = 0
    }
    Set-OSConfigDesiredConfiguration -Scenario 'SecurityBaseline/AL/MemberServer' -Authority '8345CBE6-CEFC-462A-8219-78F3FC0377C1' -Value $fdvSettings -ErrorAction Stop
}
```

Expected result: `Processed 8 out of 8 settings.` OSConfig may also warn that a restart is recommended; [Resume the operation](#resume-the-operation) covers the restart. Then go to step 4. If the command returns an error, for example about a conflict with another version of the scenario, stop and contact Microsoft Support with the error. Don't add `-Force`: it removes the conflicting OSConfig document.

### 2610 and later
First check whether any of the eight settings below was set for the whole cluster with `Set-AzsSecurity -Cluster`. This command lists the settings set that way and changes nothing:

```powershell
(Get-AzsSecurityPolicyIntent -Type SecuritySettings).Keys
```

If it lists any of the eight names in the script below, stop and contact Microsoft Support. The reset would put that setting back to the baseline value on this node only, so the node would no longer match the cluster. If the command fails, stop and contact Microsoft Support with the error; don't run the reset.

**Changes:** `Set-AzsSecurity` applies the security baseline again on this node only and sets these eight settings to their baseline values. Settings that you changed with `Set-AzsSecurity` stay as you set them, unless they are among these eight. It doesn't change BitLocker encryption, volumes or key protectors, and it doesn't restart the node. It can take several minutes. `-Confirm:$false` skips the confirmation prompt.

```powershell
$fdvSettings = @(
    'BitlockerFDVRecovery'
    'BitlockerFDVADBackup'
    'BitlockerFDVADInfoToStore'
    'BitlockerFDVRecoveryPassword'
    'BitlockerFDVRecoveryKey'
    'BitlockerFDVManageDRA'
    'BitlockerFDVHideRecoveryPage'
    'BitlockerFDVRequireADBackup'
)
Set-AzsSecurity -Type SecuritySettings -DefaultSettings $fdvSettings -Force -Confirm:$false
```

If the command fails, stop and contact Microsoft Support with the error. After the operation completes, you can set a customized value from step 1 again with `Set-AzsSecurity -Type SecuritySettings -SettingName <setting name> -Value <value>`, using the setting name from this script.

## 4. Verify the fix
Run the step 1 script again. It should report `All BitLocker fixed data drive recovery settings match the security baseline.` Then go to [Resume the operation](#resume-the-operation). If it still warns about a setting, stop and contact Microsoft Support with its output.

## Resume the operation
Resume the deployment or scale-out process that previously failed.

Once deployment or scale-out operation has completed, **please reboot your impacted machine** to make sure all updated settings are in effect.

**Changes:** The drain moves the clustered roles, such as VMs, from the impacted machine to the other machines, and the restart takes only the impacted machine offline. `Resume-ClusterNode -Failback Immediate` moves the roles back. The other machines keep running.

**Plan for:** live migration of the roles on the impacted machine and the time it takes to restart. If the system has only one machine, the roles can't move: schedule a maintenance window and shut down the VMs before the restart.

If workloads already run on the impacted machine, drain it before the restart with `Suspend-ClusterNode -Name <node name> -Drain -Wait`, which returns when the drain has finished. Then run `(Get-ClusterNode -Name <node name>).DrainStatus` and restart only if it shows `Completed`; otherwise resolve the roles that didn't move first. After the machine is back up, run `Resume-ClusterNode -Name <node name> -Failback Immediate`.

# Escalation
If the steps don't resolve the failure, or the same message comes back after you resume, open a support request in the [Azure portal](https://portal.azure.com/#blade/Microsoft_Azure_Support/HelpAndSupportBlade). Include the failed step, the full error message, the output of the Validation script and of the checks you ran, and what you tried.
