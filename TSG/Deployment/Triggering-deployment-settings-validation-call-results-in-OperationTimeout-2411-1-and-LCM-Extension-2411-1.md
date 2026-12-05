# UPDATE - Known Issue Fixed in LCM Extension Build: 30.2411.2.789

**As of January 6th, 2025:** A new LCM Extension has been pushed to all regions
- **LCM Extension version 30.2411.2.789** is now available with the fix for this issue
- All net-new deployments should no longer need any workarounds/mitigations to proceed past this issue
- Any clusters whose deployment is still blocked by this issue can cleanup the Cluster Resource and start the Azure Local Deployment Wizard over again, installing the current LCM Extension from the wizard (Option 1 in the [Mitigation Section Below](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Deployment/Triggering-deployment-settings-validation-call-results-in-OperationTimeout-2411-1-and-LCM-Extension-2411-1.md#mitigation))
- Clusters that already finished deploying with the workaround need no action; see [Undo the date format change](#undo-the-date-format-change) if you want to restore the previous date formats

| | |
| --- | --- |
| Severity | High for a new deployment: validation can't finish, so the deployment can't start. |
| Impact | New deployments only. Validation runs before the cluster is created, so no cluster or workloads exist yet and nothing that is running is affected. |
| Who acts | The administrator who is deploying the instance, with local administrator rights on each node and access to its resource group in the Azure portal. |
| Network or firewall? | No. Despite the timeout wording, the LCM Controller service on the node fails to read a date (event 31 in [Issue Validation](#issue-validation)), so no network or firewall change helps. |

# Symptoms
  
When deploying a new 23h2 cluster based on the newly available 2411.1 image in combination of the newly released LCM Extension (version 30.2411.1.760), there may be occurrences where you will experience a timeout while initiating the validation process "**Triggering deployment settings validation call....**"

**Note:** This article is specific to the issue associated with the 2411.1 release and the associated LCM Extension (version 30.2411.1.760) release. There is a previous issue for the previous build (2411.0) which presents with the same error symptom in the Portal, please see the previous article [Triggering Deployment Settings Validation Call Results in Operation Timeout in 2411.0](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Deployment/Triggering-deployment-settings-validation-call-results-in-OperationTimeout-2411-0.md) for more information on that issue.

# Issue Validation
To confirm the scenario that you are encountering is one of the issues documented in this article, please confirm that you see a similar error as showed below, from the Portal:

About 10 minutes after validation is started, the following error message will be seen in the portal:
"**Could not complete the operation. 200: OperationTimeout , No updates received from device for operation (...) beyond timeout of [600000] ms**.

<img width="400" alt="Items" src="https://github.com/user-attachments/assets/4a397318-7d01-4674-9db5-e406fc15a0fe">

### Additonal Validation Steps
From the seed node run the following PowerShell command to retrieve the detailed error from the LCM Controller Event log. It changes nothing. It reads only the errors logged in the last 24 hours, so an error from an earlier attempt is no longer reported once it is more than 24 hours old. If the validation that timed out started more than 24 hours ago, change `-24` in the `$since` line to cover it, for example to `-72`.

```powershell
& {
    $since = (Get-Date).ToUniversalTime().AddHours(-24)
    $log = 'Microsoft.AzureStack.LCMController.EventSource/Admin'
    $invariant = [System.Globalization.CultureInfo]::InvariantCulture
    $sinceText = $since.ToString('yyyy-MM-dd HH:mm:ss', $invariant) + ' UTC'
    $xpath = "*[System[EventID=31 and Level=2 and TimeCreated[@SystemTime>='" + $since.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', $invariant) + "']]]"
    $events = @()
    try {
        $events = @(Get-WinEvent -LogName $log -FilterXPath $xpath -ErrorAction Stop | Where-Object { $_.Message -match 'String was not recognized as a valid DateTime' })
    } catch {
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
            'EVENT_LOG_NOT_READ: ' + $_.Exception.Message
            return
        }
    }
    if ($events.Count -gt 0) {
        'DATE_ERROR_FOUND: ' + $events.Count + ' event 31 date errors since ' + $sinceText
        $events | ForEach-Object { $_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $invariant) + ' UTC ' + $_.Message }
    } else {
        'DATE_ERROR_NOT_FOUND: no event 31 date error since ' + $sinceText
    }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `DATE_ERROR_FOUND` | The LCM Controller service failed to read a date in the window. Each line after it shows the time (UTC) and the message of one event, similar to the example below. | Run the date format check and the version check below. |
| `DATE_ERROR_NOT_FOUND` | The log has no such error since the time on the line. | If the validation that timed out started before that time, change `-24` to cover it and run the block once more. Otherwise the event log doesn't confirm this issue; the date format check and the version check below still show whether the node is affected. |
| `EVENT_LOG_NOT_READ` | The check could not read the LCM Controller event log. The rest of the line shows why. | Run the block once more in a Windows PowerShell window opened with **Run as administrator**. If it still prints this, use the date format check and the version check below. |

If you already applied a mitigation from this article, an error logged before it can still be in the window. Use the check in [Verify the fix](#verify-the-fix), step 3, instead: it counts only the errors logged since the LCM Controller service last started.

The message of each event is similar to the following:

_Error event message from edge common logger: Exception while checking time of notifcation sent, error = System.FormatException: String was not recognized as a valid DateTime.<br>
&emsp;&emsp;at System.DateTimeParse.Parse(String s, DateTimeFormatInfo dtfi, DateTimeStyles styles)<br>
&emsp;&emsp;at EdgeCommonClient.NotificationClientUtils.IsNotificationWithinExpiry(String notification, IEdgeCommonLogger logger)_

You can also validate what the current culture settings are for the System account, this is the account that the LCM Controller Service runs under:

```powershell
$dateformat = Get-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" 
if ($dateformat.sShortDate -ne "M/d/yyyy" -or $dateFormat.sLongDate -ne "dddd, MMMM d, yyyy") {Write-Host -ForeGroundColor red "`nDate format is not expected! Please run the recommended mitigation steps.`n"} else {Write-Host -ForeGroundColor green "`nExpected Date format!`n"}
```

### Check the LCM extension version on each node

The LCM (lifecycle manager) extension is the Azure Arc extension **AzureEdgeLifecycleManager**, which sets up the LCM Controller service on each node. The fix for this issue is LCM Extension version 30.2411.2.789 or later, and the workaround in this article is only for version 30.2411.1.760. On each node, run this check. It changes nothing. It reads the version that the Azure Arc extension service reports as active, and whether its last enable succeeded, from the extension's own state and status files, not from the downloaded package folders.

```powershell
& {
    $root = 'C:\Packages\Plugins\Microsoft.AzureStack.Orchestration.LcmController'
    $stateFile = 'C:\ProgramData\GuestConfig\extension_logs\Microsoft.AzureStack.Orchestration.LcmController\state.json'
    $state = $null
    try { $state = Get-Content -LiteralPath $stateFile -Raw -ErrorAction Stop | ConvertFrom-Json } catch { }
    if (-not $state) {
        if (Test-Path -LiteralPath $root) { 'LCM_EXTENSION_UNKNOWN: the extension state file could not be read' } else { 'LCM_EXTENSION_NOT_FOUND' }
        return
    }
    $version = "$($state.ExtensionVersion)" -as [version]
    $status = ''
    $latest = Get-ChildItem -LiteralPath (Join-Path $root "$($state.ExtensionVersion)\status") -Filter '*.status' -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
    if ($latest) { try { $status = "$((Get-Content -LiteralPath $latest.FullName -Raw | ConvertFrom-Json)[0].status.status)" } catch { } }
    $detail = "version $($state.ExtensionVersion), state $($state.ExtensionState), handler status '$status'"
    if (-not $version) { "LCM_EXTENSION_UNKNOWN: $detail" }
    elseif ("$($state.ExtensionState)" -like 'FAILED_*' -or ("$($state.ExtensionState)" -eq 'INSTALLED' -and "$($state.ErrorMsg)")) { "LCM_EXTENSION_FAILED: $detail, error '$($state.ErrorMsg)'" }
    elseif ($state.SequenceNumberStarted -ne $state.SequenceNumberFinished -or $status -eq 'transitioning') { "LCM_EXTENSION_IN_PROGRESS: $detail" }
    elseif ($version -eq [version]'30.2411.1.760') { "LCM_EXTENSION_AFFECTED: $detail" }
    elseif ($version -ge [version]'30.2411.2.789' -and "$($state.ExtensionState)" -eq 'ENABLED' -and -not $state.ErrorMsg -and $status -eq 'success') { "LCM_EXTENSION_FIXED: $detail" }
    elseif ($version -lt [version]'30.2411.1.760') { "LCM_EXTENSION_OTHER: $detail" }
    else { "LCM_EXTENSION_UNKNOWN: $detail" }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `LCM_EXTENSION_FIXED` | The active extension is 30.2411.2.789 or later and was enabled successfully. | The registry workaround is not needed on this node. If validation fails with `installed version [...] is not equal to the required version`, install the required version as in [Mitigation](#mitigation) Option 1, step 2. If validation still times out, follow [Mitigation](#mitigation) Option 1 from its step 1 once. If it times out again, follow [Verify the fix](#verify-the-fix), step 3. |
| `LCM_EXTENSION_AFFECTED` | The node has the version with this issue. | Follow [Mitigation](#mitigation) Option 1. Use Option 2 only if you can't install the fixed extension yet. |
| `LCM_EXTENSION_IN_PROGRESS` | An install, update or enable of the extension has not finished. | Wait a few minutes and run the check again. Don't clean up or undo anything until it prints `LCM_EXTENSION_FIXED` or `LCM_EXTENSION_AFFECTED`. If it still prints this after 30 minutes, follow the next step for `LCM_EXTENSION_UNKNOWN`. |
| `LCM_EXTENSION_FAILED` | The last install, update or enable of the extension failed. The rest of the line shows the version and the error. | Install the extension again as in [Mitigation](#mitigation) Option 1, from step 1 (if the cluster object is already gone, from step 2). If it fails again, open a support case and include this line. Until the extension is fixed, a node whose line shows version 30.2411.1.760 can use Option 2. |
| `LCM_EXTENSION_UNKNOWN` | The check could not tell which version is active or whether it was enabled successfully. The rest of the line shows what it read. | Check **AzureEdgeLifecycleManager** on the node's **Extensions** page in the Azure portal: its version and status. Treat the node as not fixed until the portal shows version 30.2411.2.789 or later with status **Succeeded**. If the portal shows that the installation failed, install the extension once more as in [Mitigation](#mitigation) Option 1, from step 1 (if the cluster object is already gone, from step 2). If it fails again, open a support case; until then, a node whose portal shows version 30.2411.1.760 can use Option 2. |
| `LCM_EXTENSION_OTHER` | An active version older than 30.2411.1.760. | For a version before 30.2411.1.760, see the [2411.0 article](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Deployment/Triggering-deployment-settings-validation-call-results-in-OperationTimeout-2411-0.md). Otherwise, install the fixed extension as in [Mitigation](#mitigation) Option 1. |
| `LCM_EXTENSION_NOT_FOUND` | The LCM extension is not installed on this node yet. | This article does not apply until the extension is installed. |

Option 1 is only for an instance whose deployment has not completed. If the instance is already deployed, don't use Option 1 for any result, and keep the date formats as they are unless the check prints `LCM_EXTENSION_FIXED`. Open a support case with the check's output if it prints `LCM_EXTENSION_AFFECTED`, `LCM_EXTENSION_FAILED`, `LCM_EXTENSION_UNKNOWN` or `LCM_EXTENSION_OTHER`, or still prints `LCM_EXTENSION_IN_PROGRESS` after 30 minutes.

The Azure portal shows the same version and its status for **AzureEdgeLifecycleManager** on the node's **Extensions** page under **Azure Arc** > **Machines**.

# Cause
Nodes are not set with Culture/Language settings matching en-US / English (United States) resulting in the DateTime format not being recognized. This issue is a regression in LCM Extension version 30.2411.1.760, which includes the fix for the previous (from 2411.0 release) issue, but now results in this new issue. It is fixed in LCM Extension version 30.2411.2.789 (see the update at the top of this article). On a node that still has version 30.2411.1.760, use the workaround/mitigation steps below.

# Mitigation

Use Option 1 whenever you can. Option 2 is only a workaround for a node that still has LCM Extension 30.2411.1.760 and can't get the fixed extension yet.

## Mitigation option 1 (recommended): install the fixed LCM extension from the deployment wizard

Don't use **Update** for **AzureEdgeLifecycleManager** on a machine's **Extensions** page. Microsoft Learn lists it among the extensions that shouldn't be updated manually, because that can cause issues during deployment ([Extensions not supported for manual upgrade](https://learn.microsoft.com/azure/azure-local/manage/arc-extension-management#extensions-not-supported-for-manual-upgrade)). It can also install a later version than the deployment requires, and validation then fails with `Mandatory extension [Lcm controller] installed version [...] is not equal to the required version [...]` ([known issues in Azure Local 24xx releases](https://learn.microsoft.com/azure/azure-local/previous-releases/known-issues-24)).

1. **Operator action.** From the Azure Portal, you only need to cleanup the cluster object in the resource group. Note it will have type Azure Local and has a lock on it which must be removed prior to deletion. You do not need to remove the Arc Machine, Storage Account or Keyvault as they can be reused. Done when the cluster object is no longer listed in the resource group.
2. **Operator action.** In the Azure portal, an administrator starts the Azure Local deployment wizard again. In the wizard's list of machines, the administrator selects each machine to be clustered and then **Install extensions**. The installation takes about 15 minutes. When it has finished on every machine, the administrator selects **Add machines** to refresh the list and checks that **AzureEdgeLifecycleManager** shows version 30.2411.2.789 or later (the version that **Install extensions** installed) for each machine. Don't validate yet. Done when every machine shows such a version and the check in step 3 prints `LCM_EXTENSION_FIXED` on every node.
3. On each node, run this check before you validate. It changes nothing. Done when it prints `LCM_EXTENSION_FIXED` on every node. For any other result, follow its row in the [version check](#check-the-lcm-extension-version-on-each-node) table.

```powershell
& {
    $root = 'C:\Packages\Plugins\Microsoft.AzureStack.Orchestration.LcmController'
    $stateFile = 'C:\ProgramData\GuestConfig\extension_logs\Microsoft.AzureStack.Orchestration.LcmController\state.json'
    $state = $null
    try { $state = Get-Content -LiteralPath $stateFile -Raw -ErrorAction Stop | ConvertFrom-Json } catch { }
    if (-not $state) {
        if (Test-Path -LiteralPath $root) { 'LCM_EXTENSION_UNKNOWN: the extension state file could not be read' } else { 'LCM_EXTENSION_NOT_FOUND' }
        return
    }
    $version = "$($state.ExtensionVersion)" -as [version]
    $status = ''
    $latest = Get-ChildItem -LiteralPath (Join-Path $root "$($state.ExtensionVersion)\status") -Filter '*.status' -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
    if ($latest) { try { $status = "$((Get-Content -LiteralPath $latest.FullName -Raw | ConvertFrom-Json)[0].status.status)" } catch { } }
    $detail = "version $($state.ExtensionVersion), state $($state.ExtensionState), handler status '$status'"
    if (-not $version) { "LCM_EXTENSION_UNKNOWN: $detail" }
    elseif ("$($state.ExtensionState)" -like 'FAILED_*' -or ("$($state.ExtensionState)" -eq 'INSTALLED' -and "$($state.ErrorMsg)")) { "LCM_EXTENSION_FAILED: $detail, error '$($state.ErrorMsg)'" }
    elseif ($state.SequenceNumberStarted -ne $state.SequenceNumberFinished -or $status -eq 'transitioning') { "LCM_EXTENSION_IN_PROGRESS: $detail" }
    elseif ($version -eq [version]'30.2411.1.760') { "LCM_EXTENSION_AFFECTED: $detail" }
    elseif ($version -ge [version]'30.2411.2.789' -and "$($state.ExtensionState)" -eq 'ENABLED' -and -not $state.ErrorMsg -and $status -eq 'success') { "LCM_EXTENSION_FIXED: $detail" }
    elseif ($version -lt [version]'30.2411.1.760') { "LCM_EXTENSION_OTHER: $detail" }
    else { "LCM_EXTENSION_UNKNOWN: $detail" }
}
```

4. **Operator action.** In the Azure portal deployment wizard, the administrator selects **Validate selected machines** and continues the deployment. Done when the deployment validation completes without the `OperationTimeout` error.

## Mitigation option 2 (only if the fixed extension can't be installed yet): change the System account's date format

1. On each node, record the current date formats of the System account. This changes nothing. Save the output: you need it to undo the change.

```powershell
Get-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" | Select-Object sShortDate, sLongDate
```

2. On each node, run the following PowerShell Commands:

**Note:** The following commands will only change the DateTime format for the values stored in the registry for the System account which is what is used by the service during Validation. They will not change the Culture or Language Settings for the Nodes. This is enough to workaround the Validation issue Timeout for Deployment to start.

**Changes:** sets the short and long date formats of the System account (the account that the LCM Controller service runs as) to the US formats, and restarts the LCM Controller service. It does not change the culture, language, or region settings of the node or of any user. No cluster or workloads exist yet, so nothing that is running is affected. To undo it, see [Undo the date format change](#undo-the-date-format-change).

```powershell
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -name sLongDate -value "dddd, MMMM d, yyyy"
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -name sShortDate -value "M/d/yyyy"
Get-Service LcmController | Restart-Service
```

3. **Operator action.** In the Azure portal, an administrator cleans up the cluster object in the resource group, as in Option 1, step 1. Done when the cluster object is no longer listed in the resource group.
4. **Operator action.** In the Azure portal, an administrator starts the Azure Local Deployment Wizard over again. Done when the deployment validation completes without the `OperationTimeout` error.

**Note:** If you did not do step 3 and instead attemp Validation again it will fail with the following error: "Validate Operation is not allowed in Current State [Disconnected] for HciCluster....."

### Undo the date format change

Once a node has LCM Extension 30.2411.2.789 or later, the workaround is no longer needed there. The US formats can safely stay: they are the formats that a node deployed in English uses, and they change only how the System account formats dates.

The restore restarts the LCM Controller service, which runs deployment and lifecycle operations such as updates and adding a node, so restore only when none is running or about to start, and plan it like other management maintenance. First run this check. It changes nothing.

```powershell
& {
    try {
        $running = @(Get-SolutionUpdate -ErrorAction Stop | Where-Object { "$($_.State)" -match '^(Downloading|Preparing|HealthChecking|Installing)' })
        if ($running.Count -gt 0) { 'UPDATE_RUNNING'; $running | ForEach-Object { "$($_.Version): $($_.State)" } } else { 'NO_UPDATE_RUNNING' }
    } catch {
        'UPDATE_STATE_UNKNOWN: ' + $_.Exception.Message
    }
}
```

The rule depends on whether the instance is deployed, that is, whether its deployment has completed:

- **Before the instance is deployed**, the check normally prints `UPDATE_STATE_UNKNOWN`, because the update service isn't set up yet. You can restore when the instance's **Deployments** page in the Azure portal shows no deployment in progress.
- **After the instance is deployed**, you can restore only when the check prints `NO_UPDATE_RUNNING`. `UPDATE_RUNNING` means an update is in progress: wait until it finishes, then run the check again. `UPDATE_STATE_UNKNOWN` means the check could not read the update state, and an update can be running: don't restore. Run the check again later. If it keeps printing `UPDATE_STATE_UNKNOWN`, keep the US formats, which can safely stay.

**Changes:** sets the System account's short and long date formats back to the values that you recorded, and restarts the LCM Controller service. It does not change any other setting.

**Plan for:** a time when no deployment, update or other lifecycle operation is running or scheduled; the restart interrupts an operation that is running.

**Stop here and confirm.** The administrator decides whether to keep the US formats or to restore the values recorded in Option 2, step 1. Restore them only on a node where the version check prints `LCM_EXTENSION_FIXED` (on a node with 30.2411.1.760, validation times out again), and only when the check above allows it: before the instance is deployed, `UPDATE_STATE_UNKNOWN` and no deployment in progress on its **Deployments** page; after it is deployed, only `NO_UPDATE_RUNNING`. To restore them, run the commands below on each node that you restore, and paste the values recorded on it, each on its own line between `@'` and `'@`, exactly as the record step printed them; this form keeps apostrophes as they are, for example in `d 'de' MMMM 'de' yyyy`. Done when the command in Option 2, step 1, run again on each node that you restored, prints the values recorded on it.

```powershell
$recordedShortDate = @'
<recorded sShortDate>
'@
$recordedLongDate = @'
<recorded sLongDate>
'@
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -Name sShortDate -Value $recordedShortDate
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -Name sLongDate -Value $recordedLongDate
Get-Service LcmController | Restart-Service
```

# Verify the fix

1. On each node, run the [version check](#check-the-lcm-extension-version-on-each-node) again. After Option 1 it prints `LCM_EXTENSION_FIXED`. After Option 2, run the date format check from [Issue Validation](#issue-validation) too: it should print `Expected Date format!` (in green). If it still prints `Date format is not expected!`, repeat Option 2, step 2, on that node in a Windows PowerShell window opened with **Run as administrator**, and check that both `Set-ItemProperty` commands complete without an error. If the check still prints `Date format is not expected!` after that, open a support case and include the output of the date format check and of Option 2, step 2.
2. On each node, confirm that the LCM Controller service is running:

```powershell
Get-Service LcmController
```

The `Status` should be `Running`.

3. In the Azure portal, run the deployment validation again. It should complete instead of failing with `OperationTimeout` after about 10 minutes. If it fails again with the same error, run this check on the seed node. It changes nothing. It counts only the event 31 date errors logged since the LCM Controller service last started, so errors from before the fix are not counted.

```powershell
& {
    $log = 'Microsoft.AzureStack.LCMController.EventSource/Admin'
    $invariant = [System.Globalization.CultureInfo]::InvariantCulture
    $since = $null
    $why = ''
    try {
        $service = Get-CimInstance -ClassName Win32_Service -Filter "Name = 'LcmController'" -ErrorAction Stop
        if ($service -and $service.ProcessId) { $since = (Get-CimInstance -ClassName Win32_Process -Filter "ProcessId = $($service.ProcessId)" -ErrorAction Stop).CreationDate }
    } catch { $why = ': ' + $_.Exception.Message }
    if (-not $since) {
        'LCM_SERVICE_NOT_RUNNING' + $why
        return
    }
    $since = $since.ToUniversalTime()
    $xpath = "*[System[EventID=31 and TimeCreated[@SystemTime>='" + $since.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', $invariant) + "']]]"
    $events = @()
    try {
        $events = @(Get-WinEvent -LogName $log -FilterXPath $xpath -ErrorAction Stop | Where-Object { $_.Message -match 'String was not recognized as a valid DateTime' })
    } catch {
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
            'EVENT_LOG_NOT_READ: ' + $_.Exception.Message
            return
        }
    }
    if ($events.Count -gt 0) {
        'NEW_DATE_ERROR'
        $events | ForEach-Object { $_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', $invariant) + ' UTC ' + $_.Message }
    } else {
        'NO_NEW_DATE_ERROR: no event 31 date error since the LCM Controller service started at ' + $since.ToString('yyyy-MM-dd HH:mm:ss', $invariant) + ' UTC'
    }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `NEW_DATE_ERROR` | The service still fails to read a date. Each line after it shows the time (UTC) and the message of one event. | Open a support case and include these lines and the output of the version check and the date format check from each node. |
| `NO_NEW_DATE_ERROR` | The service has not logged the date error since it started, so the timeout has another cause that this article does not cover. | Open a support case and include the portal error and the output of the version check from each node. |
| `LCM_SERVICE_NOT_RUNNING` | The LCM Controller service is not running, so validation can't work on this node. If the check could not read the service's state, the rest of the line shows why. | Run `Start-Service LcmController`. Then clean up the cluster object and start the deployment wizard again, as in [Mitigation](#mitigation) Option 1, steps 1 and 2 (or Option 2, steps 3 and 4), validate, and if validation times out again, run this check again. If the service doesn't stay running, open a support case. |
| `EVENT_LOG_NOT_READ` | The check could not read the LCM Controller event log. The rest of the line shows why. | Run the check again in a Windows PowerShell window opened with **Run as administrator**. If it still prints this, open a support case and include this line. |
