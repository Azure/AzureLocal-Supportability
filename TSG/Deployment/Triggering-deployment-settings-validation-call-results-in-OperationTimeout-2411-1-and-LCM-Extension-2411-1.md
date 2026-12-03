# UPDATE - Known Issue Fixed in LCM Extension Build: 30.2411.2.789

**As of January 6th, 2025:** A new LCM Extension has been pushed to all regions
- **LCM Extension version 30.2411.2.789** is now available with the fix for this issue
- All net-new deployments should no longer need any workarounds/mitigations to proceed past this issue
- Any clusters previously requiring the workaround/mitigation can take the updated LCM Extension, cleanup the Cluster Resource and start the Azure Local Deployment Wizard over again (Option 1 in the [Mitigation Section Below](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Deployment/Triggering-deployment-settings-validation-call-results-in-OperationTimeout-2411-1-and-LCM-Extension-2411-1.md#mitigation) once the LCM Extension has been updated to 30.2411.2.789 on the Registered Nodes)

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
From the seed node run the following PowerShell command to retrieve the detailed error from the LCM Controller Event log:

```powershell
(Get-WinEvent -LogName Microsoft.AzureStack.LCMController.EventSource/Admin | ? ID -eq 31 | ? LevelDisplayName -eq Error | ? Message -match "String was not recognized as a valid DateTime.").message
```

You should see output with an error message similar to the following:

_Error event message from edge common logger: Exception while checking time of notifcation sent, error = System.FormatException: String was not recognized as a valid DateTime.<br>
&emsp;&emsp;at System.DateTimeParse.Parse(String s, DateTimeFormatInfo dtfi, DateTimeStyles styles)<br>
&emsp;&emsp;at EdgeCommonClient.NotificationClientUtils.IsNotificationWithinExpiry(String notification, IEdgeCommonLogger logger)_

You can also validate what the current culture settings are for the System account, this is the account that the LCM Controller Service runs under:

```powershell
$dateformat = Get-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" 
if ($dateformat.sShortDate -ne "M/d/yyyy" -or $dateFormat.sLongDate -ne "dddd, MMMM d, yyyy") {Write-Host -ForeGroundColor red "`nDate format is not expected! Please run the recommended mitigation steps.`n"} else {Write-Host -ForeGroundColor green "`nExpected Date format!`n"}
```

### Check the LCM extension version on each node

The LCM (lifecycle manager) extension is the Azure Arc extension **AzureEdgeLifecycleManager**, which sets up the LCM Controller service on each node. The fix for this issue is LCM Extension version 30.2411.2.789 or later, and the workaround in this article is only for version 30.2411.1.760. On each node, run this check. It changes nothing.

```powershell
& {
    $folder = 'C:\Packages\Plugins\Microsoft.AzureStack.Orchestration.LcmController'
    $versions = @(Get-ChildItem -LiteralPath $folder -Directory -ErrorAction SilentlyContinue | ForEach-Object { $_.Name -as [version] } | Where-Object { $_ } | Sort-Object -Descending)
    if ($versions.Count -eq 0) { 'LCM_EXTENSION_NOT_FOUND' }
    elseif ($versions[0] -ge [version]'30.2411.2.789') { "LCM_EXTENSION_FIXED $($versions[0])" }
    elseif ($versions[0] -eq [version]'30.2411.1.760') { "LCM_EXTENSION_AFFECTED $($versions[0])" }
    else { "LCM_EXTENSION_OTHER $($versions[0])" }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `LCM_EXTENSION_FIXED` | The node has the fix. | The registry workaround is not needed on this node. If validation still times out, follow [Mitigation](#mitigation) Option 1 from its step 1. |
| `LCM_EXTENSION_AFFECTED` | The node has the version with this issue. | Follow [Mitigation](#mitigation) Option 1. Use Option 2 only if you can't update the extension yet. |
| `LCM_EXTENSION_OTHER` | Another version. | For a version before 30.2411.1.760, see the [2411.0 article](https://github.com/Azure/AzureLocal-Supportability/blob/main/TSG/Deployment/Triggering-deployment-settings-validation-call-results-in-OperationTimeout-2411-0.md). Otherwise, update the extension as in [Mitigation](#mitigation) Option 1. |
| `LCM_EXTENSION_NOT_FOUND` | The LCM extension is not installed on this node yet. | This article does not apply until the extension is installed. |

The Azure portal shows the same version for **AzureEdgeLifecycleManager** on the node's **Extensions** page under **Azure Arc** > **Machines**.

# Cause
Nodes are not set with Culture/Language settings matching en-US / English (United States) resulting in the DateTime format not being recognized. This issue is a regression in LCM Extension version 30.2411.1.760, which includes the fix for the previous (from 2411.0 release) issue, but now results in this new issue. It is fixed in LCM Extension version 30.2411.2.789 (see the update at the top of this article). On a node that still has version 30.2411.1.760, use the workaround/mitigation steps below.

# Mitigation

Use Option 1 whenever you can. Option 2 is only a workaround for a node that still has LCM Extension 30.2411.1.760 and can't be updated yet.

## Mitigation option 1 (recommended): update the LCM extension

**Operator action.** In the Azure portal, an administrator opens each node under **Azure Arc** > **Machines**, then **Extensions**, and updates **AzureEdgeLifecycleManager** to version 30.2411.2.789 or later, as described in [Upgrade extensions](https://learn.microsoft.com/azure/azure-arc/servers/manage-vm-extensions-portal#upgrade-extensions). Done when the version check below, run on each node, prints `LCM_EXTENSION_FIXED` on every node. It changes nothing.

```powershell
& {
    $folder = 'C:\Packages\Plugins\Microsoft.AzureStack.Orchestration.LcmController'
    $versions = @(Get-ChildItem -LiteralPath $folder -Directory -ErrorAction SilentlyContinue | ForEach-Object { $_.Name -as [version] } | Where-Object { $_ } | Sort-Object -Descending)
    if ($versions.Count -eq 0) { 'LCM_EXTENSION_NOT_FOUND' }
    elseif ($versions[0] -ge [version]'30.2411.2.789') { "LCM_EXTENSION_FIXED $($versions[0])" }
    elseif ($versions[0] -eq [version]'30.2411.1.760') { "LCM_EXTENSION_AFFECTED $($versions[0])" }
    else { "LCM_EXTENSION_OTHER $($versions[0])" }
}
```

Then:

1. **Operator action.** From the Azure Portal, you only need to cleanup the cluster object in the resource group. Note it will have type Azure Local and has a lock on it which must be removed prior to deletion. You do not need to remove the Arc Machine, Storage Account or Keyvault as they can be reused. Done when the cluster object is no longer listed in the resource group.
2. **Operator action.** In the Azure portal, an administrator starts the Azure Local Deployment Wizard over again. Done when the deployment validation completes without the `OperationTimeout` error.

## Mitigation option 2 (only if the extension can't be updated yet): change the System account's date format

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

**Stop here and confirm.** The administrator decides whether to keep the US formats or to restore the values recorded in Option 2, step 1. Restore them only on a node where the version check prints `LCM_EXTENSION_FIXED`; on a node with 30.2411.1.760, validation times out again. To restore them, replace the placeholders in the commands below with the recorded values. Done when the command in Option 2, step 1, run again, prints the recorded values.

**Changes:** sets the System account's short and long date formats back to the values that you recorded, and restarts the LCM Controller service. It does not change any other setting.

```powershell
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -Name sShortDate -Value '<recorded sShortDate>'
Set-ItemProperty -Path "Registry::HKEY_USERS\S-1-5-18\Control Panel\International\" -Name sLongDate -Value '<recorded sLongDate>'
Get-Service LcmController | Restart-Service
```

# Verify the fix

1. On each node, run the [version check](#check-the-lcm-extension-version-on-each-node) again. After Option 1 it prints `LCM_EXTENSION_FIXED`. After Option 2, run the date format check from [Issue Validation](#issue-validation) too: it should print `Expected Date format!` (in green). If it still prints `Date format is not expected!`, repeat Option 2, step 2, on that node.
2. On each node, confirm that the LCM Controller service is running:

```powershell
Get-Service LcmController
```

The `Status` should be `Running`.

3. In the Azure portal, run the deployment validation again. It should complete instead of failing with `OperationTimeout` after about 10 minutes. If it fails again with the same error, run the `Get-WinEvent` command from [Issue Validation](#issue-validation) on the seed node. If it shows a new event 31 error with `String was not recognized as a valid DateTime.` after the time you restarted the service, open a support case and include that event message and the output of the version check and the date format check from each node.
