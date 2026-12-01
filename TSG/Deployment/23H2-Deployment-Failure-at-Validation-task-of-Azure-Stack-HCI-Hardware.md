<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzStackHci_Hardware_Processor (Test-Processor) or AzStackHci_Hardware_SecureBoot (Test-SecureBoot) fails in the Azure Stack HCI hardware deployment validation task"
  }
}
-->

# Table of contents

- [Symptoms](#symptoms)
  - [At a glance](#at-a-glance)
- [Where this failure appears](#where-this-failure-appears)
- [Issue Validation](#issue-validation)
- [Cause](#cause)
- [Mitigation Details](#mitigation-details)
- [Escalation](#escalation)

# Symptoms

When deploying an Azure Local 23H2 instance via Azure Portal, you may hit a failure in the Validation task "Azure Stack HCI hardware" during the validation stage. If you click the "Error(View detail) of the above failed task, you will see the below exception.  

```Text

Type 'ValidateHardware' of Role 'EnvironmentValidator' raised an exception: {
"ExceptionType": "json", "ErrorMessage": { "Message": "Hardware requirements not met. 
Review output and remediate.", "Results": [ { "Name": 
"AzStackHci_Hardware_Test_Processor_Instance_Property_VMMonitorModeExtensions", 
"DisplayName": "Test Processor Property VMMonitorModeExtensions
```
or
```Text
{"code":"UpdateDeploymentSettingsDataFailed","message":"Deployment Settings validation failed.","details":
[{"code":"UpdateDeploymentSettingsDataFailed",""message":"Failed to create deployment
settings. \nValidation status is
{Name=Azure Stack HCI Hardware, Description=Check hardware requirements, FullStepIndex=3,
StartTimeUtc=xxx, EndTimeUtc=xxx, Status=Error, Exception=Type
'ValidateHardware' of Role 'EnvironmentValidator' raised an exception:\"Message\":  \"Hardware requirements not met. 
```

Newer versions of the Environment Checker, such as version 10.2605, report the processor part of this failure in one result named `AzStackHci_Hardware_Processor` (display name **Processor Properties**) that covers all machines. Its detail names each machine and processor value that failed, for example:

```text
- Node01
  - Processor property 'VMMonitorModeExtensions' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
  - Processor property 'VirtualizationFirmwareEnabled' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
```

The number in `(2 instances)` counts the processors of that machine that report the value. A Secure Boot failure in the same task is reported as `AzStackHci_Hardware_SecureBoot`, or in older versions as `AzStackHci_Hardware_Test_Secure_Boot` for each machine, with a detail line that starts with `SecureBoot is 'False' on Node01. Expected 'True'.` From version 10.2610, the detail lines show the values without quotes, for example `SecureBoot is False on Node01. Expected True.`

## At a glance

| Question | Answer |
| --- | --- |
| Applies to | Azure Local deployments, version 23H2 and later. The result names and detail lines in this article come from Environment Checker version 10.2605; other versions can differ, as [Symptoms](#symptoms) describes. |
| What's blocked? | Deployment. The task fails on the **Validation** tab, before the deployment creates the cluster, so the machines don't host any cluster workloads yet. |
| Severity | Critical. The hardware check blocks deployment until every machine passes. |
| Likely cause | Processor virtualization (Intel VT or AMD-V) or Secure Boot is turned off in the firmware (BIOS or UEFI) of one or more machines. |
| Who fixes it | The server administrator, with access to each machine's firmware setup or its baseboard management controller (BMC), or the hardware vendor. It isn't a network or Azure setting. |
| What it takes | Three read-only checks on each machine, a firmware change and a restart on each machine that needs it, then the validation again in the Azure portal. |

# Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on a node | shown | The checks in [Issue Validation](#issue-validation) show which setting fails on each machine. `Invoke-AzStackHciHardwareValidation -Include Test-Processor, Test-SecureBoot -PassThru` returns `AzStackHci_Hardware_Processor` or `AzStackHci_Hardware_SecureBoot` with the status `FAILURE`. |
| Azure portal | shown | The deployment's **Validation** tab lists **Azure Stack HCI hardware** as failed. **Error (View detail)** shows the exception in [Symptoms](#symptoms). |
| Windows event logs | shown | The Environment Checker writes each result as Event ID 17205 in the **AzStackHciEnvironmentChecker** event log (source `AzStackHciEnvironmentChecker/Telemetry`) on the machine that runs the check. A failed result is a Warning event whose message is the result in JSON. Its `HealthCheckSource` field names the run, for example `Deployment\Standard\Medium\Hardware\00000000` for the deployment's validation task, or `Manual\...` for a run that someone started on the machine. |
| Component / tool log files | shown | During deployment, the validation task writes its log to `C:\CloudDeployment\Logs\EnvironmentValidatorFull.*.log` on the machine that runs the validation. When you run the Environment Checker yourself, it writes `AzStackHciEnvironmentChecker.log`, `AzStackHciEnvironmentReport.json`, and `AzStackHciEnvironmentReport.xml` under `$HOME\.AzStackHci`. |
| Cluster logs (Get-ClusterLog) | not evident | Scope checked: the check runs on the **Validation** tab, before the deployment creates the cluster, so there's no cluster log for it. |
| Failover Cluster Manager | not evident | Scope checked: no cluster exists yet when the check runs, so there's nothing for Failover Cluster Manager to show. |
| Windows Admin Center (standalone) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |

To read the newest hardware results from the event log on the machine that ran the check, run this read-only block. It finds the processor and Secure Boot results under the names of earlier versions, which report each machine and processor value separately (such as `AzStackHci_Hardware_Test_Processor_Instance_Property_VMMonitorModeExtensions` and `AzStackHci_Hardware_Test_Secure_Boot`), and under the names of later versions (`AzStackHci_Hardware_Processor` and `AzStackHci_Hardware_SecureBoot`). It shows only the newest run of the deployment's validation task:
```Powershell
& {
    $results = @(Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 5000 -ErrorAction SilentlyContinue -ErrorVariable readErrors |
        Where-Object { $_.Message -like '*AzStackHci_Hardware_*Processor*' -or $_.Message -like '*AzStackHci_Hardware_*Secure*Boot*' } |
        ForEach-Object {
            $record = $_
            try { $result = $record.Message | ConvertFrom-Json } catch { return }
            if (($result.Name -like 'AzStackHci_Hardware_*Processor*' -or $result.Name -like 'AzStackHci_Hardware_*Secure*Boot*') -and "$($result.HealthCheckSource)" -like 'Deployment*') {
                [pscustomobject]@{ Time = $record.TimeCreated; Run = "$($result.HealthCheckSource)"; Name = $result.Name; Machine = $result.TargetResourceName; Status = "$($result.AdditionalData.Status)"; Detail = $result.AdditionalData.Detail }
            }
        })
    $readFailed = @($readErrors | Where-Object { $_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*' -and $_.FullyQualifiedErrorId -notlike 'NoMatchingLogsFound*' })
    foreach ($readError in $readFailed) { Write-Output "EVENT_LOG_READ_ERROR: $($readError.Exception.Message)" }
    if ($readFailed.Count -gt 0) { return }
    if ($results.Count -eq 0) {
        Write-Output "HARDWARE_RESULTS_NOT_FOUND: The event log on this machine has no processor or Secure Boot results of a deployment validation. Run this block on the machine that ran the validation."
        return
    }
    $run = $results[0].Run
    $runResults = @($results | Where-Object { $_.Run -eq $run })
    $notPassed = @($runResults | Where-Object { $_.Status -ne 'SUCCESS' })
    Write-Output ("NEWEST_HARDWARE_RUN: {0} at {1}: {2} results, {3} not passed" -f $run, $results[0].Time, $runResults.Count, $notPassed.Count)
    $notPassed | Format-List Time, Name, Machine, Status, Detail
}
```
`NEWEST_HARDWARE_RUN` names the newest run of the deployment's validation task, whose run ID starts with `Deployment`, and counts its results. The block leaves out runs of other operations, such as a run that someone started on the machine in [Step 6](#step-6-check-the-hardware-tests-on-the-machine), whose run ID starts with `Manual\`. The results of the run that didn't pass follow; a failed result shows `Status : FAILURE` and detail lines like the ones in [Symptoms](#symptoms). `HARDWARE_RESULTS_NOT_FOUND` means that the deployment's validation didn't write its results on this machine; run the block on the other machines. `EVENT_LOG_READ_ERROR` means that the block couldn't read the event log, so it shows no results; open PowerShell with **Run as administrator** and run the block again.

# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, run the three read-only checks below on each machine (node) in the deployment. Open Windows PowerShell 5.1 with **Run as administrator** (`Confirm-SecureBootUEFI` needs administrator rights), and paste each block as a whole. The checks change nothing on the machine. Checks 2 and 3 read the same values as the hardware check. Each block ends with a result line in capital letters, such as `SECURE_BOOT_ON`. If a block prints an error and no result line, make sure that the session runs as administrator and run the block again. If the error stays, go to [Escalation](#escalation).

Terms used in this article:

- **Firmware (BIOS or UEFI)**: the machine's startup settings. You open them during a restart, or remotely through the BMC.
- **Hypervisor**: the Windows component that runs virtual machines. It needs processor virtualization (Intel VT or AMD-V) to be turned on in firmware.
- **Virtualization-based security (VBS)**: a Windows security feature that runs on the hypervisor.
- **Secure Boot**: a UEFI setting that lets the machine start only trusted boot software.
- **UEFI mode and legacy BIOS mode**: the two ways that a machine can start. Secure Boot works only in UEFI mode.
- **BitLocker**: Windows drive encryption. After a firmware change, it can ask for the drive's recovery key at the next start (see [Mitigation Details](#mitigation-details)).

## 1. Verify "Virtualization-based security (VBS)" setting
Run this cmdlet on each node to check the result. It reads the VBS status from `Win32_DeviceGuard`, which returns the same number in every display language. (The text that `systeminfo` prints is translated, so a check that matches English text fails on a non-English system.)
```Powershell
$vbsStatus = (Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard).VirtualizationBasedSecurityStatus
switch ($vbsStatus) {
    2 { Write-Output "VBS_RUNNING: VBS is running, so the hypervisor is running and processor virtualization is on." }
    1 { Write-Output "VBS_NOT_RUNNING: VBS is enabled but not running. Processor virtualization or Secure Boot can be off in firmware." }
    0 { Write-Output "VBS_NOT_ENABLED: VBS is not enabled. This alone does not show a firmware problem." }
    default { Write-Output "VBS_STATUS_UNKNOWN: The VBS status could not be read. Make sure that the session runs as administrator, and continue with checks 2 and 3." }
}
```
The value is `0` when VBS isn't enabled, `1` when it's enabled but not running, and `2` when it's running. `VBS_NOT_RUNNING` means that VBS is set up but couldn't start, which happens, for example, when processor virtualization is off, or when Secure Boot is off and VBS requires it. No VBS result proves the cause on its own, so run checks 2 and 3 on every machine as well.

## 2. Verify Secure Boot setting
Run this cmdlet on each node to check the result:
```Powershell
try {
    $secureBootEnabled = Confirm-SecureBootUEFI -ErrorAction Stop
}
catch {
    $secureBootEnabled = $null
    Write-Output "Confirm-SecureBootUEFI error: $($_.Exception.Message)"
}
if ($secureBootEnabled -eq $true) {
    Write-Output "SECURE_BOOT_ON: Secure Boot is enabled. No issue found in Secure Boot setting."
} elseif ($secureBootEnabled -eq $false) {
    Write-Output "SECURE_BOOT_OFF: Secure Boot is turned off. Follow the Mitigation Details section."
} else {
    Write-Output "SECURE_BOOT_UNKNOWN: The Secure Boot status could not be read. See the error above."
}
```
If the error says that the cmdlet isn't supported on this platform, the machine doesn't start in UEFI mode with Secure Boot support. The hardware check counts that as Secure Boot off. If the error says that access was denied, open PowerShell with **Run as administrator** and run the block again.

## 3. Check the processor values that the hardware check reads
The **Azure Stack HCI hardware** task runs the Environment Checker test `Test-Processor` (part of `Invoke-AzStackHciHardwareValidation`). It reads these `Win32_Processor` values on every machine and expects each one to be `True`:

| Value | Meaning |
| --- | --- |
| `VMMonitorModeExtensions` | The processor supports the Intel or AMD virtual machine monitor extensions. |
| `VirtualizationFirmwareEnabled` | The firmware has turned on the virtualization extensions. |
| `SecondLevelAddressTranslationExtensions` | The processor supports the address translation extensions used for virtualization (SLAT). |

It also reads `HypervisorPresent` from `Win32_ComputerSystem`. When the hypervisor is running on every machine, the test skips the three values. When the hypervisor isn't running on at least one machine, the test checks the three values on every machine, and any `False` fails the task.

```Powershell
& {
    $computerSystem = Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop
    $processors = @(Get-CimInstance -ClassName Win32_Processor -ErrorAction Stop)
    $off = @($processors | Where-Object { -not ($_.VMMonitorModeExtensions -and $_.VirtualizationFirmwareEnabled -and $_.SecondLevelAddressTranslationExtensions) })
    if ($processors.Count -eq 0) {
        Write-Output "PROCESSOR_DATA_MISSING: Win32_Processor returned no processors."
    }
    elseif ($computerSystem.HypervisorPresent) {
        Write-Output "HYPERVISOR_RUNNING: The hypervisor is running on this machine, so processor virtualization is on here."
    }
    elseif ($off.Count -gt 0) {
        Write-Output "VIRTUALIZATION_OFF: The hypervisor is not running and at least one processor value is False. Turn on processor virtualization in firmware."
    }
    else {
        Write-Output "VIRTUALIZATION_ON: Processor virtualization is on, and the hypervisor is not running on this machine."
    }
    Write-Output "HypervisorPresent: $($computerSystem.HypervisorPresent)"
    foreach ($processor in $processors) {
        Write-Output ("{0}: VMMonitorModeExtensions={1}, VirtualizationFirmwareEnabled={2}, SecondLevelAddressTranslationExtensions={3}" -f $processor.DeviceID, $processor.VMMonitorModeExtensions, $processor.VirtualizationFirmwareEnabled, $processor.SecondLevelAddressTranslationExtensions)
    }
}
```

What each result means:

| Result | Meaning | What to do |
| --- | --- | --- |
| `VIRTUALIZATION_OFF` | Processor virtualization is off in this machine's firmware (or the processor doesn't support it), so the hypervisor can't run here. | Follow [Mitigation Details](#mitigation-details) on this machine. |
| `HYPERVISOR_RUNNING` | Processor virtualization is on. While the hypervisor runs, the three values can read `False`, and `systeminfo` reports "A hypervisor has been detected. Features required for Hyper-V will not be displayed." (see [System requirements for Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/host-hardware-requirements#final-check)). | Nothing on this machine. If the failure lists this machine, look for a machine where the hypervisor isn't running (next section). |
| `VIRTUALIZATION_ON` | Processor virtualization is on, but the hypervisor isn't running. | Nothing, if the hypervisor isn't running on any machine. Otherwise see the next section. |
| `PROCESSOR_DATA_MISSING` | Windows returned no processor data. | Collect the output and see [Escalation](#escalation). |

### Mixed results across machines
The test checks every machine as soon as the hypervisor isn't running on one of them, and on a machine where the hypervisor runs, the three values can read `False`. So the failure can also list machines whose firmware settings are correct. For example, when processor virtualization is off in the firmware of Node01 and the hypervisor runs on Node02, the detail lists both machines:

```text
- Node01
  - Processor property 'VirtualizationFirmwareEnabled' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
- Node02
  - Processor property 'VMMonitorModeExtensions' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
  - Processor property 'SecondLevelAddressTranslationExtensions' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
  - Processor property 'VirtualizationFirmwareEnabled' value 'False'. Expected 'True' (Virtualization Support) (2 instances)
```

Work on the machines where the hypervisor isn't running:

- On a machine that shows `VIRTUALIZATION_OFF`, follow [Mitigation Details](#mitigation-details). After the restart, run check 3 again on it. It reports `HYPERVISOR_RUNNING` when the hypervisor starts there like on the other machines.
- On a machine that shows `VIRTUALIZATION_ON` while other machines show `HYPERVISOR_RUNNING`, don't change Device Guard, Hyper-V, or boot settings by hand. Go to [Escalation](#escalation).

Note: if none of the checks finds an issue on any machine, this isn't the issue addressed by this article. Please refer to [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker?tabs=hardware)
# Cause
"Virtualization Technology" was not enabled on BIOS or SecureBoot is not enabled. Azure Local requires both: the [system requirements](https://learn.microsoft.com/en-us/azure/azure-local/concepts/system-requirements-23h2#machine-and-storage-requirements) state that Intel VT or AMD-V must be turned on in the BIOS, and that Secure Boot must be present and turned on.

When processor virtualization is off, the hypervisor can't start, `HypervisorPresent` is `False`, and `Win32_Processor` reports `VirtualizationFirmwareEnabled` as `False`. `Test-Processor` then checks the three processor values on every machine and reports each `False` value as a Critical failure, including the values of machines where the hypervisor runs (see [check 3](#3-check-the-processor-values-that-the-hardware-check-reads)). That's why the failed value in the error can be `VMMonitorModeExtensions`. `Test-SecureBoot` calls `Confirm-SecureBootUEFI` on each machine and reports a Critical failure when it returns `False` or fails, for example on a machine that doesn't start in UEFI mode. Either failure stops the **Azure Stack HCI hardware** task with "Hardware requirements not met. Review output and remediate."

# Mitigation Details
On each node where the issue is hit, follow below steps. That's each machine where check 2 prints `SECURE_BOOT_OFF` (or `SECURE_BOOT_UNKNOWN` with the error that the cmdlet isn't supported), or where check 3 prints `VIRTUALIZATION_OFF`. The server administrator changes the firmware settings in the machine's firmware setup or through its BMC.

**Changes:** Firmware (BIOS or UEFI) settings on each machine you fix, and a restart of that machine. If BitLocker protects the machine's operating system drive, you also suspend and then resume BitLocker.

**Plan for:** A restart of each machine you change. Before deployment, the machines don't host cluster workloads.

> [!WARNING]
> A firmware change on a machine whose operating system drive is protected by BitLocker can start BitLocker recovery at the next start, and the machine stays locked until someone enters the recovery key. Do Step 1 before you change any firmware setting. If you suspend BitLocker in Step 1, resume it with Step 5 on every path out of these steps, also when you stop early.

## Step 1: Check BitLocker before you change firmware
Run this read-only check on the machine:
```Powershell
if (Get-Command Get-BitLockerVolume -ErrorAction SilentlyContinue) {
    $osVolume = Get-BitLockerVolume -MountPoint $env:SystemDrive -ErrorAction Stop
    $protection = "$($osVolume.ProtectionStatus)"
    $volumeStatus = "$($osVolume.VolumeStatus)"
    if ($protection -eq 'On') {
        Write-Output "BITLOCKER_ON: BitLocker protects $($osVolume.MountPoint). Suspend it before the firmware change."
    }
    elseif ($protection -eq 'Off' -and $volumeStatus -eq 'FullyDecrypted') {
        Write-Output "BITLOCKER_OFF: BitLocker does not protect $($osVolume.MountPoint). Continue with Step 2."
    }
    elseif ($protection -eq 'Off' -and $volumeStatus -eq 'FullyEncrypted') {
        Write-Output "BITLOCKER_SUSPENDED: $($osVolume.MountPoint) is encrypted, but BitLocker protection is suspended. Continue with Step 2, and resume protection in Step 5."
    }
    else {
        Write-Output "BITLOCKER_UNKNOWN: The protection status of $env:SystemDrive is '$protection' and its volume status is '$volumeStatus'. Do not change firmware until you know whether BitLocker protects the drive."
    }
} else {
    Write-Output "BITLOCKER_TOOLS_MISSING: The BitLocker cmdlets are not on this machine, so this check can't tell whether BitLocker protects $env:SystemDrive. Do not change firmware until you know."
}
```
Before deployment, BitLocker is usually off, because the deployment turns it on later. `BITLOCKER_TOOLS_MISSING` means that the BitLocker cmdlets aren't on this machine, which doesn't show whether BitLocker protects the drive. Ask whoever installed the machine whether BitLocker protects its operating system drive, and continue with Step 2 only if they confirm that it doesn't. If it does, or if nobody can confirm it, go to [Escalation](#escalation) without changing firmware, because this step can't suspend protection without the cmdlets. `BITLOCKER_SUSPENDED` means that the drive is encrypted but protection is already suspended, so a firmware change doesn't start recovery; Step 5 turns protection back on when you're done. If the block prints an error or `BITLOCKER_UNKNOWN`, stop and find out the drive's BitLocker state before you go on. Run the next block only if the check printed `BITLOCKER_ON`, and only after you have the drive's recovery key. It suspends protection until you resume it in Step 5:

**Changes:** Suspends BitLocker protection of this machine's operating system drive. The drive stays encrypted, but the key is available in the clear and Windows doesn't check the startup measurements until you resume protection in Step 5.
```Powershell
Suspend-BitLocker -MountPoint $env:SystemDrive -RebootCount 0
```
Expected result: the command returns the drive with no error, and the check above now prints `BITLOCKER_SUSPENDED`. Protection stays suspended across restarts until you resume it. From now on, every path out of these steps goes through [Step 5](#step-5-resume-bitlocker-and-check-it), as soon as the machine starts with the firmware settings that you keep.

## Step 2: Fix the processor virtualization setting in firmware
**Changes:** The machine's processor virtualization setting in firmware.

**Operator action.** Validate that BIOS setting of "Virtualization Technology" is enabled. If not, enable it in BIOS. The server administrator restarts the machine into its firmware setup, or opens the firmware settings through the BMC, and turns on Intel VT or AMD-V. The setting is often named **Virtualization Technology**; on recent Dell PowerEdge servers, for example, it's under **Processor Settings**. Names and menus differ between vendors and models, so use your hardware vendor's documentation, and contact the vendor if the firmware has no such setting. Done when processor virtualization is turned on in firmware; the check in Step 4 confirms it after the restart. If you stop here, for example because the firmware has no such setting, let the machine start and do [Step 5](#step-5-resume-bitlocker-and-check-it) first.

## Step 3: Fix the Secure Boot setting in firmware
**Changes:** The machine's Secure Boot setting in firmware.

**Operator action.** Validate that SecureBoot is enabled. If not, enable it in BIOS. In the same firmware session, at the machine's console or through its BMC, the server administrator turns on **Secure Boot**, with the machine in UEFI boot mode. For UEFI mode, Secure Boot keys, and where the setting is on common servers, see [Troubleshooting Hardware Test Secure Boot](../EnvironmentValidator/Troubleshooting-Hardware-Test-Secure-Boot.md). If check 2 printed an error that the cmdlet isn't supported on this platform, the machine might start in legacy BIOS mode. Then don't switch the boot mode before you read that article, because an operating system installed in legacy BIOS mode might not start in UEFI mode. Done when Secure Boot is turned on in firmware; the check in Step 4 confirms it after the restart. If you stop here, for example to read that article first, let the machine start and do [Step 5](#step-5-resume-bitlocker-and-check-it) first.

## Step 4: Restart the node
Save the firmware settings and let the machine restart, so that they take effect.

**Changes:** Restarts the machine, or turns it off and on.

**Plan for:** The machine is unavailable until it has started again.

When the machine is back, run this read-only check on it:
```Powershell
& {
    $computerSystem = Get-CimInstance -ClassName Win32_ComputerSystem -ErrorAction Stop
    $processors = @(Get-CimInstance -ClassName Win32_Processor -ErrorAction Stop)
    $off = @($processors | Where-Object { -not ($_.VMMonitorModeExtensions -and $_.VirtualizationFirmwareEnabled -and $_.SecondLevelAddressTranslationExtensions) })
    $virtualizationOn = [bool]$computerSystem.HypervisorPresent -or ($processors.Count -gt 0 -and $off.Count -eq 0)
    $secureBootEnabled = $null
    try {
        $secureBootEnabled = Confirm-SecureBootUEFI -ErrorAction Stop
    }
    catch {
        Write-Output "Confirm-SecureBootUEFI error: $($_.Exception.Message)"
    }
    if ($virtualizationOn -and $secureBootEnabled -eq $true) {
        Write-Output "FIRMWARE_SETTINGS_ON: Processor virtualization and Secure Boot are on."
    }
    else {
        $secureBootText = if ($null -eq $secureBootEnabled) { 'unknown' } else { "$secureBootEnabled" }
        Write-Output "FIRMWARE_SETTINGS_NOT_ON: Processor virtualization on: $virtualizationOn. Secure Boot enabled: $secureBootText."
    }
}
```
Expected result: `FIRMWARE_SETTINGS_ON`. If it prints `Processor virtualization on: False`, turn the machine off and on again, and run the check again: after a change to the virtualization setting, a restart might not be enough ([A BIOS update may be required for some computers to install the Hyper-V role](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/bios-update-for-hyper-v)). If the check still prints `FIRMWARE_SETTINGS_NOT_ON`, or an error and no result line, after you changed the settings in firmware, stop: do [Step 5](#step-5-resume-bitlocker-and-check-it), then go to [Escalation](#escalation), and ask your hardware vendor whether the machine needs a firmware update. If the machine doesn't start after the change, return the setting you changed to its earlier value in firmware setup; once the machine has started, do Step 5, and then contact your hardware vendor.

## Step 5: Resume BitLocker and check it
Do this step on each machine where Step 1 printed `BITLOCKER_SUSPENDED`, or printed `BITLOCKER_ON` and you suspended BitLocker, as soon as the machine starts with the firmware settings that you keep. Also do it when you stop early: when the check in Step 4 still fails, after you return a setting to its earlier value, or before you wait for your hardware vendor. Skip it where Step 1 printed `BITLOCKER_OFF`, or printed `BITLOCKER_TOOLS_MISSING` and you confirmed that BitLocker doesn't protect the drive.

**Changes:** Turns BitLocker protection of this machine's operating system drive back on, sealed to the firmware settings that the machine started with.
```Powershell
Resume-BitLocker -MountPoint $env:SystemDrive
```
Expected result: the command returns the drive with no error. Then check the protection with this read-only block:
```Powershell
& {
    $osVolume = Get-BitLockerVolume -MountPoint $env:SystemDrive -ErrorAction Stop
    if ("$($osVolume.ProtectionStatus)" -eq 'On') {
        Write-Output "BITLOCKER_PROTECTION_ON: BitLocker protects $($osVolume.MountPoint) again."
    }
    else {
        Write-Output "BITLOCKER_PROTECTION_NOT_ON: The protection status of $($osVolume.MountPoint) is '$($osVolume.ProtectionStatus)' and its volume status is '$($osVolume.VolumeStatus)'."
    }
}
```
Expected result: `BITLOCKER_PROTECTION_ON`. If `Resume-BitLocker` reports an error, or the check prints `BITLOCKER_PROTECTION_NOT_ON` with the volume status `FullyEncrypted`, protection is still suspended. Keep the recovery key at hand and go to [Escalation](#escalation). Say in your request that BitLocker protection of the operating system drive is still suspended on this machine, and that `Resume-BitLocker -MountPoint $env:SystemDrive`, followed by the check above, resumes it and confirms it.

If protection has to stay suspended for now, for example because your hardware vendor will change the firmware again, tell the vendor or Microsoft Support that it's suspended, and do this step when that work is done.

## Step 6: Check the hardware tests on the machine
If the Environment Checker module is on the machine (it ships with Azure Local), run the same two tests that the task runs. It checks only this machine; the portal validation in Step 7 checks all machines together.

**Changes:** Writes the Environment Checker report files under `$HOME\.AzStackHci` and the results to the event log of this machine. It changes no settings.
```Powershell
if (Get-Command Invoke-AzStackHciHardwareValidation -ErrorAction SilentlyContinue) {
    $results = @(Invoke-AzStackHciHardwareValidation -Include Test-Processor, Test-SecureBoot -PassThru)
    $processorResults = @($results | Where-Object { $_.Name -like 'AzStackHci_Hardware_*Processor*' })
    $secureBootResults = @($results | Where-Object { $_.Name -like 'AzStackHci_Hardware_*Secure*Boot*' })
    if ($processorResults.Count -eq 0) { Write-Output "HARDWARE_TEST_RESULT_MISSING: Test-Processor returned no result on this machine." }
    if ($secureBootResults.Count -eq 0) { Write-Output "HARDWARE_TEST_RESULT_MISSING: Test-SecureBoot returned no result on this machine." }
    if (@($results | Where-Object { $_.Status -ne 'SUCCESS' }).Count -gt 0) {
        Write-Output "HARDWARE_TESTS_FAILED: At least one of the tests failed on this machine."
    }
    elseif ($processorResults.Count -eq 0 -or $secureBootResults.Count -eq 0) {
        Write-Output "HARDWARE_TESTS_INCOMPLETE: The tests that returned a result passed, but at least one test returned no result."
    }
    else {
        Write-Output "HARDWARE_TESTS_PASSED: The processor and Secure Boot tests passed on this machine."
    }
    foreach ($result in $results) {
        Write-Output "$($result.Name): $($result.Status) ($($result.Severity))"
        Write-Output $result.AdditionalData.Detail
    }
} else {
    Write-Output "ENVIRONMENT_CHECKER_NOT_FOUND: The Environment Checker module is not on this machine. Rely on the checks in Issue Validation and Step 4."
}
```
Expected result: `HARDWARE_TESTS_PASSED`. The output can list `AzStackHci_Hardware_Processor` more than once, because the test groups the processor values by severity; the result with the severity `CRITICAL` holds the three virtualization values. If the check prints `HARDWARE_TESTS_FAILED`, the lines after it name the failed test and value; run the checks in [Issue Validation](#issue-validation) on this machine again before you retry in the portal. If you need to change firmware again, start again at Step 1, because Step 5 turned BitLocker protection back on. If it prints `HARDWARE_TESTS_INCOMPLETE`, the `HARDWARE_TEST_RESULT_MISSING` lines before it name each test that returned no result, so this run doesn't show that the setting it checks is on. Run the block again. If a test still returns no result, rely on check 2 (Secure Boot) or check 3 (processor) in [Issue Validation](#issue-validation) and on Step 4 for that setting, and include this output if you go to [Escalation](#escalation). If it prints `ENVIRONMENT_CHECKER_NOT_FOUND`, don't install the module for this step, because Microsoft asks you to [uninstall a separately installed Environment Checker](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker#uninstall-environment-checker) from the machines before deployment.

## Step 7: Retry the validation in the Azure portal
Before you retry, record the time on the machine that ran the validation, so that the check in Step 8 counts only the results of the retry. That's the machine where the event log block in [Where this failure appears](#where-this-failure-appears) found the failed results. If you don't know which machine ran the validation, record the time on every machine, and run the check in Step 8 on every machine.

**Changes:** Writes the current time to a small file in your TEMP folder on this machine.
```Powershell
& {
    $startFile = Join-Path $env:TEMP 'AzStackHci-hardware-retry-start.txt'
    $now = [DateTime]::UtcNow.ToString('o')
    Set-Content -Path $startFile -Value $now -Encoding ASCII -ErrorAction Stop
    $recorded = Get-Content -Path $startFile -TotalCount 1 -ErrorAction Stop
    if ($recorded -eq $now) {
        Write-Output "RETRY_START_RECORDED: $recorded in $startFile"
    }
    else {
        Write-Output "RETRY_START_NOT_WRITTEN: $startFile holds '$recorded' instead of the current time."
    }
}
```
Expected result: `RETRY_START_RECORDED`, followed by the time in UTC and the file name. If it prints an error or `RETRY_START_NOT_WRITTEN` instead, the time isn't recorded: don't select **Try again** yet. Delete the file, or make it writable, and run the block again.

**Operator action.** In the Azure Portal, retry the failed validation by clicking "Try Again" button in the deploy blade, or start the validation again if there is no "Try Again" option. The person running the deployment does this on the deployment's **Validation** tab after every machine passes the check in Step 4, and doesn't select **Try again** while validation tasks are still running. Done when the check in Step 8 prints `RETRY_HARDWARE_PASSED`.

## Step 8: Check the result of the retry
When the **Azure Stack HCI hardware** task has finished, run this read-only check in the same Windows account on the machine where you recorded the time in Step 7:
```Powershell
& {
    $startFile = Join-Path $env:TEMP 'AzStackHci-hardware-retry-start.txt'
    if (-not (Test-Path -Path $startFile)) {
        Write-Output "RETRY_START_NOT_RECORDED: $startFile doesn't exist. Record the time before you select Try again."
        return
    }
    $start = [DateTime]::Parse((Get-Content -Path $startFile -TotalCount 1), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
    $filter = "*[System[(EventID=17205) and TimeCreated[@SystemTime>='{0}']]]" -f $start.ToString("yyyy-MM-dd'T'HH:mm:ss.fff'Z'", [Globalization.CultureInfo]::InvariantCulture)
    $results = @(Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath $filter -ErrorAction SilentlyContinue -ErrorVariable readErrors |
        Where-Object { $_.Message -like '*AzStackHci_Hardware_*' } |
        ForEach-Object {
            $record = $_
            try { $result = $record.Message | ConvertFrom-Json } catch { return }
            $kind = if ($result.Name -like 'AzStackHci_Hardware_*Processor*') { 'PROCESSOR' } elseif ($result.Name -like 'AzStackHci_Hardware_*Secure*Boot*') { 'SECURE_BOOT' }
            if ($kind -and "$($result.HealthCheckSource)" -like 'Deployment*') {
                $severity = switch ("$($result.Severity)") { '2' { 'CRITICAL' } '1' { 'WARNING' } default { "$($result.Severity)" } }
                [pscustomobject]@{ Kind = $kind; Run = "$($result.HealthCheckSource)"; Name = $result.Name; Machine = $result.TargetResourceName; Severity = $severity; Status = "$($result.AdditionalData.Status)"; Detail = $result.AdditionalData.Detail }
            }
        })
    $readFailed = @($readErrors | Where-Object { $_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*' -and $_.FullyQualifiedErrorId -notlike 'NoMatchingLogsFound*' })
    foreach ($readError in $readFailed) { Write-Output "EVENT_LOG_READ_ERROR: $($readError.Exception.Message)" }
    if ($readFailed.Count -gt 0) { return }
    if ($results.Count -gt 0) {
        $run = $results[0].Run
        $results = @($results | Where-Object { $_.Run -eq $run })
        Write-Output "Run $run, results newer than $($start.ToString('u'))"
    }
    $kinds = [ordered]@{ PROCESSOR = 'processor'; SECURE_BOOT = 'Secure Boot' }
    $missing = @($kinds.Keys | Where-Object { @($results.Kind) -notcontains $_ })
    foreach ($kind in $missing) { Write-Output "${kind}_RESULT_MISSING: No $($kinds[$kind]) result is newer than the recorded time on this machine." }
    $failed = @($results | Where-Object { $_.Status -ne 'SUCCESS' })
    if ($failed.Count -gt 0) {
        Write-Output "RETRY_HARDWARE_FAILED: At least one processor or Secure Boot result of the retry didn't pass."
    }
    elseif ($results.Count -eq 0) {
        Write-Output "RETRY_RESULT_PENDING: Wait until the task has finished, and run this check again."
    }
    elseif ($missing.Count -gt 0) {
        Write-Output "RETRY_RESULT_INCOMPLETE: The run of the retry has no such result. Check the result of the task in the portal."
    }
    else {
        Write-Output "RETRY_HARDWARE_PASSED: The processor and Secure Boot results of the retry passed."
    }
    foreach ($result in $failed) { Write-Output ("{0} ({1}) {2} {3}: {4}" -f $result.Status, $result.Severity, $result.Name, $result.Machine, $result.Detail) }
}
```
Expected result: `RETRY_HARDWARE_PASSED`, after a line with the run ID of the retry, which starts with `Deployment`. The check counts only results that are newer than the time recorded in Step 7 and whose run ID starts with `Deployment`. It leaves out runs of other operations, such as the run in Step 6, whose run ID starts with `Manual\`.

- `RETRY_HARDWARE_FAILED`: the lines after it name each processor or Secure Boot result of the retry that didn't pass, with its severity. Run the checks in [Issue Validation](#issue-validation) on every machine; if you need to change firmware again, start again at Step 1.
- `RETRY_RESULT_PENDING`: the retry hasn't written its processor and Secure Boot results on this machine yet. Wait until the task has finished, and run the check again. If the check still prints `RETRY_RESULT_PENDING`, run it on the other machines where you recorded the time.
- `RETRY_RESULT_INCOMPLETE`: the run of the retry has no processor result or no Secure Boot result; the line `PROCESSOR_RESULT_MISSING` or `SECURE_BOOT_RESULT_MISSING` says which. In virtual machines, for example, the task doesn't run the processor test. Check the result of the task in the portal.
- `RETRY_START_NOT_RECORDED`: there's no recorded time on this machine. Record it with the block in Step 7 before the next retry.
- `EVENT_LOG_READ_ERROR`: the check couldn't read the event log, so it can't tell the result. Open PowerShell with **Run as administrator** and run the check again.

If the task fails again, run the checks in [Issue Validation](#issue-validation) on every machine and go to [Escalation](#escalation).

# Escalation
Contact Microsoft Support ([create a support request](https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request)) if the task still fails after every machine passes the checks in Issue Validation, or if a machine shows `VIRTUALIZATION_ON` while other machines show `HYPERVISOR_RUNNING`. Contact your hardware vendor if the firmware has no setting for processor virtualization or Secure Boot. Before you escalate, do [Step 5](#step-5-resume-bitlocker-and-check-it) on every machine where you suspended BitLocker. If protection has to stay suspended, or Step 5 failed, say so in your request: BitLocker protection of the operating system drive is suspended, and `Resume-BitLocker -MountPoint $env:SystemDrive`, followed by the check in Step 5, resumes it. Include:

- the full error text from **Error (View detail)** on the failed task;
- the output of the three checks in Issue Validation from every machine;
- the output of the event log block in [Where this failure appears](#where-this-failure-appears) and of the check in Step 8, from the machine that ran the validation;
- the output of the BitLocker checks in Step 1 and Step 5 from every machine where you changed firmware;
- the output of `bcdedit /enum '{current}'` from every machine;
- the validation task log `C:\CloudDeployment\Logs\EnvironmentValidatorFull.*.log` from the machine that ran the validation, or the files in `$HOME\.AzStackHci` if you ran the Environment Checker yourself.
