# Symptoms
Solution Update (PNU) fails at step 'InstallRemoteSupportArcExtension' with error:
```Powershell
Type 'InstallRemoteSupportArcExtension' of Role 'ObservabilityConfig' raised an exception: H1750207052254 Extension installation found failed. AzureEdgeEdgeRemoteSupport ProvisioningState: Failed Publisher: Microsoft.AzureStack.Observability at , : line 64 at CloudEngine.Actions.PowerShellHost.WaitAndReceiveJob(Job job, CancellationToken token, UInt32 timeoutSeconds, Stopwatch watch) in C:\__w\1\s\src\EceEngine\ece\CloudEngine\Actions\Source\PowerShellHost.cs:line 231 at CloudEngine.Actions.PowerShellHost.Invoke(InterfaceParameters parameters, CancellationToken token, UInt32 timeoutSeconds, ThrottlingDescription throttlingDesc) in C:\__w\1\s\src\EceEngine\ece\CloudEngine\Actions\Source\PowerShellHost.cs:line 156 at CloudEngine.Actions.InterfaceTask.Invoke(Configuration roleConfiguration, String startStep, String endStep, String[] skip, Nullable`1 retries, Nullable`1 interfaceTimeout, CancellationToken token, Dictionary`2 runtimeParameter, Boolean runInProcess) in C:\__w\1\s\src\EceEngine\ece\CloudEngine\Actions\Source\InterfaceTask.cs:line 236
```

# Issue Validation

This issue applies only to builds earlier than 2405.3. The InstallRemoteSupportArcExtension step was removed in builds 2405.3 and 2408 onwards.

To check the Remote Support extension on a node, first sign in to Azure with `Connect-AzAccount` (with the registration account, as in step 2 below). `Get-AzConnectedMachineExtension` needs the Az.ConnectedMachine module. Then run this on each node. It reads the node's Azure Arc machine name, resource group and subscription with `azcmagent show` (the Arc machine name isn't always the same as the host name), finds the Remote Support extension by its publisher (`Microsoft.AzureStack.Observability`) and type (`EdgeRemoteSupport`), so it is found whether it is named `AzureEdgeRemoteSupport` or `EdgeRemoteSupport`, and checks whether the extension folder `C:\Packages\Plugins\Microsoft.AzureStack.Observability.EdgeRemoteSupport` is on the node. It prints one result line. This check changes nothing.

```powershell
& {
    $folder = 'C:\Packages\Plugins\Microsoft.AzureStack.Observability.EdgeRemoteSupport'
    $onNode = if (Test-Path -LiteralPath $folder) { 'present' } else { 'not present' }
    try {
        $arcInfo = & azcmagent show -j | ConvertFrom-Json
        $extensions = @(Get-AzConnectedMachineExtension -ResourceGroupName $arcInfo.resourceGroup -SubscriptionId $arcInfo.subscriptionId -MachineName $arcInfo.resourceName -ErrorAction Stop)
    } catch {
        'REMOTE_SUPPORT_EXTENSION_STATE_UNAVAILABLE'
        "Couldn't read the extensions of this machine: $($_.Exception.Message)"
        return
    }
    # The Remote Support extension is found by publisher and type, not by name.
    $remoteSupport = @($extensions | Where-Object {
        $type = if ($_.MachineExtensionType) { $_.MachineExtensionType } else { $_.PropertiesType }
        $_.Publisher -eq 'Microsoft.AzureStack.Observability' -and $type -eq 'EdgeRemoteSupport'
    })
    if ($remoteSupport.Count -eq 0) {
        'REMOTE_SUPPORT_EXTENSION_UNINSTALLED'
        "The Remote Support extension isn't installed on this machine. Extension folder on this node: $onNode."
        return
    }
    $states = @($remoteSupport | ForEach-Object { [string]$_.ProvisioningState })
    if ($states -contains 'Failed') {
        'REMOTE_SUPPORT_EXTENSION_FAILED'
    } elseif (@($states | Where-Object { $_ -ne 'Succeeded' }).Count -eq 0) {
        'REMOTE_SUPPORT_EXTENSION_OK'
    } else {
        'REMOTE_SUPPORT_EXTENSION_PENDING'
    }
    $found = ($remoteSupport | ForEach-Object { '{0} ({1})' -f $_.Name, $_.ProvisioningState }) -join ', '
    "Remote Support extension: $found. Extension folder on this node: $onNode."
}
```

- `REMOTE_SUPPORT_EXTENSION_FAILED`: the extension's provisioning state is `Failed`. On a build earlier than 2405.3, this is the issue; go to **Mitigation Details**.
- `REMOTE_SUPPORT_EXTENSION_OK`: the extension's provisioning state is `Succeeded`. This node doesn't have this issue.
- `REMOTE_SUPPORT_EXTENSION_UNINSTALLED`: no extension with that publisher and type is installed on this node. After step 1 below, this is expected until the extension is reinstalled in step 2. The line after it says whether the extension folder is still on the node; if it is, finish step 1.
- `REMOTE_SUPPORT_EXTENSION_PENDING`: the extension is in another provisioning state, which the line after it shows, for example `Creating`, `Updating` or `Deleting`. Wait a few minutes and run the check again, for up to 30 minutes; then go to **If the check still prints `REMOTE_SUPPORT_EXTENSION_PENDING`** below.
- `REMOTE_SUPPORT_EXTENSION_STATE_UNAVAILABLE`: the extensions couldn't be read, for example because you aren't signed in to Azure. Fix the error it prints and run the check again.

## If the check still prints `REMOTE_SUPPORT_EXTENSION_PENDING`

If the check still prints `REMOTE_SUPPORT_EXTENSION_PENDING` after 30 minutes, stop waiting and treat the extension as failed. If the line after it shows `Deleting`, the uninstall is stuck: do the manual uninstall in step 1 of **Mitigation Details**, then continue from step 2. For any other state, follow **Mitigation Details** from step 1.

# Mitigation Details

Since the InstallRemoteSupportArcExtension step is not necessary anymore, we've removed it in builds 2405.3 and 2408 onwards. For any builds below this, if update fails due to this issue we can uninstall the extension and wait for extension to be automatically reinstalled (as a mandatory extension), then resume update. The steps are below:

1/ Uninstall the Remote Support extension from all nodes through Azure Portal. If the uninstallation gets stuck in portal then we'll need to manually uninstall through Powershell. The steps are below:
*	Restart the node (This will kill any open handles to the extension folder which can block deletion)
*	Run ```logman stop remoteSupportLogmanTraces```
*	Check the extension folder C:\Packages\Plugins\Microsoft.AzureStack.Observability.EdgeRemoteSupport\<version>\scripts if it still exists
		If it does, cd to that folder and run ./Disable-Extension.ps1
		Then run ./Uninstall-Extension.ps1
*	Once the scripts are completed. Check back in portal to make sure extension has been uninstalled

2/ Wait a few minutes and check portal to see if extension is automatically reinstalled. If it doesn't show up, extension can be manually installed by:
* Run Connect-AzAccount (log in with registration account)
* Run New-AzConnectedMachineExtension -Name AzureEdgeRemoteSupport -ResourceGroupName $ResourceGroupName `
                                        -MachineName $(hostname)`
                                        -Location $Region `
                                        -Publisher Microsoft.AzureStack.Observability `
                                        -ExtensionType EdgeRemoteSupport `
                                        -EnableAutomaticUpgrade


Before you resume, run the check in **Issue Validation** on every node. Each node should print `REMOTE_SUPPORT_EXTENSION_OK`.

3/Resume update