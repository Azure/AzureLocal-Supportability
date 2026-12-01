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

From release 2510, Azure Local handles the missing default values itself during the security baseline step. On 2510 and later, the same message means that the settings weren't in place for another reason, for example a Group Policy object that overrides them; see [Azure Local 2510 and later](#azure-local-2510-and-later).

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

The script reads how many settings were left without a default value. Before release 2510, the log has one count, `without default value: <count>`. From release 2510, the log first records the count that `Get-OSConfigDesiredConfiguration` returned, `without default value (retrieved from cmdlet): <count>`. If that count is above six, Azure Local reads the default values from the OSConfig module's metadata file instead and records a second count, `without default value (retrieved from PSD1): <count>`. That second count shows whether settings were left without a value, so the script reads it and not the first one. When `Get-OSConfigDesiredConfiguration` returns a default value for every setting, the log has no count line.

If you see warning messages, that means this issue happened at least once. On 2510 and later, no warning doesn't rule out the failure, because the settings can also be missing or overridden for another reason; step 1 for [2510 and later](#azure-local-2510-and-later) reads them directly.

# Mitigation
Which steps to use depends on the Azure Local version of the node. Run this on the impacted node. It changes nothing:

```powershell
& {
    $agent = Get-Module -ListAvailable -Name AzureStackOSConfigAgent | Select-Object -First 1
    $common = if ($agent) { Join-Path -Path $agent.ModuleBase -ChildPath 'Scripts\Common.ps1' }
    if (Get-Command -Name Set-AzsSecurity -ErrorAction SilentlyContinue) {
        'Use the steps for Azure Local 2510 and later. This node has Set-AzsSecurity (2610 and later).'
    } elseif ($common -and (Test-Path -LiteralPath $common)) {
        if (Select-String -LiteralPath $common -Pattern 'retrieved from PSD1' -SimpleMatch -Quiet) {
            'Use the steps for Azure Local 2510 and later. This node runs 2510 to 2609.'
        } else {
            'Use the steps for Azure Local 2509 and earlier.'
        }
    } else {
        Write-Warning 'The AzureStackOSConfigAgent module was not found on this node. Stop and contact Microsoft Support.'
    }
}
```

Expected result: one line that names the steps to use, for example:

```output
Use the steps for Azure Local 2510 and later. This node runs 2510 to 2609.
```

If it prints a warning instead, stop and contact Microsoft Support.

`Set-AzsSecurity` is available from Azure Local 2610. The text `retrieved from PSD1` belongs to the check that Azure Local 2510 added to its security baseline step (see [Azure Local 2510 and later](#azure-local-2510-and-later)), so the script finds it only on 2510 and later.

## Azure Local 2509 and earlier
This can be a transient error so there are two steps to mitigate the issue.

### 1. Validate if the issue is still there
Run script on the impacted node. If it shows `Expected count and issue cannot be reproduced.`, the issue is no longer applicable and reproducible on this node.

**Change the `domainJoinedCluster` value properly based on your deployment type.**

```powershell
# Change this value if cluster is not domain joined
$domainJoinedCluster = $true
$scenario = if ($domainJoinedCluster) { "SecurityBaseline/AL/MemberServer" } else { "SecurityBaseline/AL/WorkgroupMember" }
$allSettings = Get-OSConfigDesiredConfiguration -Scenario $scenario
$noDefault = ($allSettings | Where-Object {$null -eq $_.Default}).Count
$actionType = 0
if ($noDefault -gt 6) {
    Write-Warning "$noDefault settings do not have a default value. Issue can be reproduced."
    $actionType = 2
} elseif (6 -eq $noDefault) {
    Write-Host "$noDefault settings do not have a default value. Expected count and issue cannot be reproduced."
    $actionType = 1
} else {
    Write-Warning "$noDefault settings do not have a default value. Unexpected count."
    $actionType = 2
}
```

### 2. Set the policy manually
Please run the following script to apply settings manually. Please run it using the same PowerShell context (i.e., Same window or same remote session). 

**Changes:** On this node only, the script applies the security baseline default values again (action type 1), or imports the OSConfig registry settings that ship with Azure Local and applies the security baseline document again (action type 2). It doesn't restart the node.

```powershell
if ($actionType -eq 1) {
    $scenario = if ($domainJoinedCluster) { "SecurityBaseline/AL/MemberServer" } else { "SecurityBaseline/AL/WorkgroupMember" }
    $allSettings = Get-OSConfigDesiredConfiguration -Scenario $scenario
    $settingsWithDefault = $allSettings | Where-Object {$null -ne $_.Default} | ForEach-Object Name
    Write-Host "Number of settings with default value defined in $scenario`: $($settingsWithDefault.Count)"
    Set-OSConfigDesiredConfiguration -Scenario $scenario -Authority "8345CBE6-CEFC-462A-8219-78F3FC0377C1" -Setting $settingsWithDefault -Default
} elseif ($actionType -eq 2) {
    reg import "C:\Program Files\WindowsPowerShell\Modules\AzureStackOSConfigAgent\OSConfigCfg\OSConfig.reg"
    reg import "C:\Program Files\WindowsPowerShell\Modules\AzureStackOSConfigAgent\OSConfigCfg\PMSystem.reg"
    $content = Get-Content -Raw "C:\Program Files\WindowsPowerShell\Modules\AzureStackOSConfigAgent\OSConfigDoc\SecurityBaseLine.json"
    Set-OsConfigurationDocument -Content $content -SourceId "8345CBE6-CEFC-462A-8219-78F3FC0377C1" -Wait
} else {
    Write-Error "Unexpected action type. Please double check if you have run the Step #1 mitigation script."
}
```
Once you've applied the script without seeing any issues (you can ignore the registry import error that says `The operation completed successfully`), go to [Resume the operation](#resume-the-operation).

## Azure Local 2510 and later
From 2510, Azure Local handles the cause above itself. When `Get-OSConfigDesiredConfiguration` returns more than six settings without a default value, the security baseline step reads the default values from the OSConfig module's metadata file instead and applies them. If you still see the message on these releases, the fixed data drive recovery settings weren't in place on the node when `EncryptClusterSharedVolumes` ran, for example because a Group Policy object sets BitLocker policy on the node and overrides them.

Don't use the steps for 2509 and earlier on these releases. Their count of settings without a default value no longer shows whether the settings were applied, and their step 2 applies the default value of every baseline setting, while Azure Local leaves out settings you chose at deployment, such as SMB signing or Credential Guard when you turned them off. From 2610 the files that their step 2 imports are no longer installed.

Run these steps in an elevated Windows PowerShell session on the impacted node.

### 1. Check the BitLocker recovery settings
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

These eight values are the same in the security baseline for 2506 through 2609 and for 2610 and later. An empty value (`''`) means the setting isn't on the node. A value that is set but different may be a deliberate customization; save this output, because step 3 sets all eight back to the baseline. If every setting matches, the settings are in place now. Run step 2 anyway, because a Group Policy object can set them again at its next refresh.

### 2. Check for a Group Policy object that sets BitLocker policy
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

### 3. Put the settings back to the security baseline
On 2510 to 2609, Azure Local has no command that sets only these settings back. If drift control is on, which is the default, Azure Local refreshes its security settings every 90 minutes and puts back values that differ from the baseline (see [Security features for Azure Local](https://learn.microsoft.com/azure/azure-local/concepts/security-features)). Wait up to 90 minutes after step 2, then go to step 4. If step 1 still warns after 90 minutes, or if you turned drift control off at deployment, contact Microsoft Support with the output of steps 1 and 2.

On 2610 and later, first check whether any of the eight settings below was set for the whole cluster with `Set-AzsSecurity -Cluster`. This command lists the settings set that way and changes nothing:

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

### 4. Verify the fix
Run the step 1 script again. It should report `All BitLocker fixed data drive recovery settings match the security baseline.` Then go to [Resume the operation](#resume-the-operation). If it still warns about a setting, stop and contact Microsoft Support with its output.

## Resume the operation
Resume the deployment or scale-out process that previously failed.

Once deployment or scale-out operation has completed, **please reboot your impacted machine** to make sure all updated settings are in effect.

**Changes:** The drain moves the clustered roles, such as VMs, from the impacted machine to the other machines, and the restart takes only the impacted machine offline. `Resume-ClusterNode -Failback Immediate` moves the roles back. The other machines keep running.

**Plan for:** live migration of the roles on the impacted machine and the time it takes to restart. If the system has only one machine, the roles can't move: schedule a maintenance window and shut down the VMs before the restart.

If workloads already run on the impacted machine, drain it before the restart with `Suspend-ClusterNode -Name <node name> -Drain -Wait`, which returns when the drain has finished. Then run `(Get-ClusterNode -Name <node name>).DrainStatus` and restart only if it shows `Completed`; otherwise resolve the roles that didn't move first. After the machine is back up, run `Resume-ClusterNode -Name <node name> -Failback Immediate`.

# Escalation
If the steps don't resolve the failure, or the same message comes back after you resume, open a support request in the [Azure portal](https://portal.azure.com/#blade/Microsoft_Azure_Support/HelpAndSupportBlade). Include the failed step, the full error message, the output of the Validation script and of the checks you ran, and what you tried.
