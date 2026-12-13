# Symptoms
If update fails with one of the following errors:
```
Type 'AddDeploymentTypeParameter' of Role 'BareMetal' raised an exception: Property DeploymentLaunchType does not exist at path HKEY_LOCAL_MACHINE\Software\Microsoft\AzureStackStampInformation. at AddDeploymentTypeParameter, C:\NugetStore\Microsoft.AzureStack.Solution.Deploy.CloudDeployment.10.2503.0.9\content\Classes\BareMetal\BareMetal.psm1: line 5144 at <ScriptBlock>, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 139 at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 134 at <ScriptBlock>, <No file>: line 36_
```
```
Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception: [[UpgradeArbAndExtensions] - Get SPN credentials from ECE Store if available] Token cache based deployment is not Supported. Please redeploy with SPN or CloudDeploy Command Arguments ------- --------- Login-AzureForMocarb {tenantId=00000000-0000-0000-0000-000000000000, subcriptionId=00000000-0000-0000-0000... UpgradeArbAndExtensionsInternal {Parameters=CloudEngine.Configurations.EceInterfaceParameters} {} <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, MocArb, UpdateArbAndExtensions, C... Invoke-EceInterfaceInternal {CloudDeploymentModulePath=C:\NugetStore\Microsoft.AzureStack.Solution.Deploy.CloudDe... <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, 00000000-0000-0000-0000-000000000... at at Trace-Error, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\Common\Tracer.psm1: line 63 at Login-AzureForMocarb, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbHelper.psm1: line 4059 at UpgradeArbAndExtensionsInternal, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbHelper.psm1: line 2523 at UpdateArbAndExtensions, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbLifeCycleManager.psm1: line 425 at <ScriptBlock>, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 139 at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 134 at <ScriptBlock>, <No file>: line 36 Command Arguments ------- --------- Login-AzureForMocarb {tenantId=00000000-0000-0000-0000-000000000000, subcriptionId=00000000-0000-0000-0000... UpgradeArbAndExtensionsInternal {Parameters=CloudEngine.Configurations.EceInterfaceParameters} {} <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, MocArb, UpdateArbAndExtensions, C... Invoke-EceInterfaceInternal {CloudDeploymentModulePath=C:\NugetStore\Microsoft.AzureStack.Solution.Deploy.CloudDe... <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, 00000000-0000-0000-0000-000000000... at at Trace-Error, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\Common\Tracer.psm1: line 63 at Login-AzureForMocarb, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbHelper.psm1: line 4179 at UpgradeArbAndExtensionsInternal, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbHelper.psm1: line 2523 at UpdateArbAndExtensions, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbLifeCycleManager.psm1: line 425 at <ScriptBlock>, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 139 at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 134 at <ScriptBlock>, <No file>: line 36 Command Arguments ------- --------- UpgradeArbAndExtensionsInternal {Parameters=CloudEngine.Configurations.EceInterfaceParameters} {} <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, MocArb, UpdateArbAndExtensions, C... Invoke-EceInterfaceInternal {CloudDeploymentModulePath=C:\NugetStore\Microsoft.AzureStack.Solution.Deploy.CloudDe... <ScriptBlock> {CloudEngine.Configurations.EceInterfaceParameters, 00000000-0000-0000-0000-000000000... at Trace-Error, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\Common\Tracer.psm1: line 63 at UpgradeArbAndExtensionsInternal, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbHelper.psm1: line 3026 at UpdateArbAndExtensions, C:\NugetStore\Microsoft.AzureStack.MocArb.LifeCycle.1.2502.0.12\content\Scripts\MocArbLifeCycleManager.psm1: line 425 at <ScriptBlock>, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 139 at Invoke-EceInterfaceInternal, C:\Agents\Microsoft.AzureStack.Solution.ECEWinService.10.2503.0.881\content\ECEWinService\InvokeInterfaceInternal.psm1: line 134 at <ScriptBlock>, <No file>: line 36
```
# Issue Validation
Run the following command on every node of the cluster to check the registry key:
```powershell
Get-ItemProperty -Path "HKLM:\Software\Microsoft\AzureStackStampInformation" -Name DeploymentLaunchType
```
Run the following commands from one node of the cluster to check the ECE parameter. ECE keeps one set of cloud parameters for the whole cluster:
```powershell

$eceClient = create-ececlusterserviceclient
$eceParamsXml = [XML]($eceClient.GetCloudParameters().getAwaiter().GetResult().CloudDefinitionAsXmlString)
$deploymentType = $eceParamsXml.SelectSingleNode("//Category[@Name='Setup']//Parameter[@Name='DeploymentType']")
$deploymentType
```
The registry command should return **CloudDeployment** on every node. If the registry key is missing on one or more nodes, follow the mitigation steps below.

What the ECE commands should return depends on the error:
- For the first error (`AddDeploymentTypeParameter`), the ECE commands are expected to print nothing. That update step adds the `DeploymentType` parameter itself, from the registry value, when the update is resumed, so only the registry part of the mitigation applies.
- For the second error (`UpdateArbAndExtensions`), if `$deploymentType` exists and its value is not **CloudDeployment**, also follow the ECE part of the mitigation.

# Cause
The `DeploymentLaunchType` registry key is set on all nodes during cluster deployment. For clusters deployed before this registry key was introduced (build 2306 and earlier), updates to build 2503 will fail. This issue also occurs if the registry key was deleted post-deployment for any reason.
# Mitigation Details

The mitigation sets the registry key on every node, sets the ECE parameter once for the cluster only for the second error, and then resumes the update.

## Set the registry key on every node

Run the following commands on every node of the cluster to set the registry key:

**Changes:** Creates the `HKLM:\Software\Microsoft\AzureStackStampInformation` registry key if it is missing, and sets its `DeploymentLaunchType` value to `CloudDeployment`, in the local registry. Nothing else changes.

```powershell
$path = "HKLM:\Software\Microsoft\AzureStackStampInformation"
if (!(Test-Path $path)) {
    New-Item -Path 'HKLM:\Software\Microsoft\AzureStackStampInformation' -Force
}
 New-ItemProperty -Path 'HKLM:\Software\Microsoft\AzureStackStampInformation' -Name 'DeploymentLaunchType' -PropertyType 'String' -Value "CloudDeployment" -Force
```

## Set the ECE parameter once for the cluster

Skip this part for the first error (`AddDeploymentTypeParameter`). For the second error, after the registry key is set on every node, run the following commands from one node of the cluster to set the ECE parameter. ECE keeps one set of cloud parameters for the whole cluster, so these commands need to run only once:

**Changes:** Reads the cluster's ECE cloud parameters, sets the `DeploymentType` parameter to `CloudDeployment`, and imports the parameters back into ECE for the whole cluster. The other cloud parameters are imported with the values they already had. If the Setup category has no `DeploymentType` parameter, nothing is imported and a message says so. The registry is not changed.

> [!WARNING]
> These commands replace the cluster's ECE cloud parameters, and this article has no step that restores the earlier values. Run them only for the second error, when the validation above shows that the `DeploymentType` parameter exists with a value other than **CloudDeployment**, and run them from one node only. For the first error the parameter doesn't exist yet, so skip these commands; the resumed update adds it.

```powershell
import-module ECEClient
$eceClient = create-ececlusterserviceclient
$eceParamsXml = [XML]($eceClient.GetCloudParameters().GetAwaiter().GetResult().CloudDefinitionAsXmlString)
$setup = $eceParamsXml.SelectSingleNode("//Category[@Name='Setup']")
$deploymentType = $setup.SelectSingleNode(".//Parameter[@Name='DeploymentType']")
if ($deploymentType)
{
    $deploymentType.SetAttribute("Value", "CloudDeployment")
    $eceCloudParametersDefinition = New-Object Microsoft.AzureStack.Solution.Deploy.EnterpriseCloudEngine.Controllers.Models.CloudDefinitionDescription
    $eceCloudParametersDefinition.ConfigurationName = 'AzureStack'
    $eceCloudParametersDefinition.CloudDefinitionAsXmlString = $eceParamsXml.OuterXml
    $null = $eceClient.ImportCloudParameters($eceCloudParametersDefinition).GetAwaiter().GetResult()
} else {
    Write-Host "The DeploymentType parameter was not found in the Setup category. Nothing was imported."
}
```

## Retry the update

After the registry key is set on every node, and for the second error the ECE parameter is set, resume the failed update. Run the following commands from one node of the cluster. They resume the update only when exactly one update is in a failed state; otherwise they list the failed updates and resume nothing.

**Changes:** Resumes the failed solution update run. Nothing else changes.

```powershell
& {
    try {
        $failed = @(Get-SolutionUpdate -ErrorAction Stop | Where-Object { "$($_.State)" -like '*Failed' })
    } catch {
        Write-Output "UPDATE_STATE_UNAVAILABLE: Get-SolutionUpdate failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    if ($failed.Count -ne 1) {
        Write-Output "UPDATE_NOT_RESUMED: $($failed.Count) update(s) in a failed state, so nothing was resumed. $(($failed | ForEach-Object { "$($_.Version) ($($_.State))" }) -join ', ')"
        return
    }
    try {
        $failed[0] | Start-SolutionUpdate -ErrorAction Stop
    } catch {
        Write-Output "UPDATE_NOT_RESUMED: Start-SolutionUpdate failed for update $($failed[0].Version). Error: $($_.Exception.Message)"
        return
    }
    Write-Output "UPDATE_RESUMED: resumed update $($failed[0].Version)."
}
```

- `UPDATE_RESUMED`: the update run is resuming. Continue with **Confirm the fix** once it has passed the step that failed.
- `UPDATE_NOT_RESUMED`: no single failed update was found, or resuming it failed, so nothing was resumed. Follow the operator action below.
- `UPDATE_STATE_UNAVAILABLE`: the update state couldn't be read, so nothing was resumed. Fix the error it shows and run the block again; if it persists, follow the operator action below.

**Operator action.** A person with access to the cluster in the Azure portal browses to the failed update and selects **Try again**. It's done when the following check, run on one node of the cluster, prints `NO_FAILED_UPDATE`. The check changes nothing:

```powershell
& {
    try {
        $failed = @(Get-SolutionUpdate -ErrorAction Stop | Where-Object { "$($_.State)" -like '*Failed' })
    } catch {
        Write-Output "UPDATE_STATE_UNAVAILABLE: Get-SolutionUpdate failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    if ($failed.Count -eq 0) {
        Write-Output 'NO_FAILED_UPDATE: no update is in a failed state.'
    } else {
        Write-Output "FAILED_UPDATE_REMAINS: $(($failed | ForEach-Object { "$($_.Version) ($($_.State))" }) -join ', ')"
    }
}
```

- `NO_FAILED_UPDATE`: the update is running again. Continue with **Confirm the fix** once it has passed the step that failed.
- `FAILED_UPDATE_REMAINS`: the update is still in a failed state. Select **Try again** once more; if it still fails, contact Microsoft Support.
- `UPDATE_STATE_UNAVAILABLE`: the update state couldn't be read, so this isn't a confirmation. Fix the error it shows and run the check again.

For more information, see [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2#resume-an-update).

## Confirm the fix

Run the registry command from the validation on every node; it should return **CloudDeployment**. Once the resumed update has passed the step that failed (`AddDeploymentTypeParameter` or `UpdateArbAndExtensions`), run the ECE commands from the validation from one node; `$deploymentType` should exist with the value **CloudDeployment**.
