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
Both commands should return **CloudDeployment**. If the registry key is missing on one or more nodes, or if `$deploymentType` is empty or does not return **CloudDeployment**, follow the mitigation steps below.

# Cause
The `DeploymentLaunchType` registry key is set on all nodes during cluster deployment. For clusters deployed before this registry key was introduced (build 2306 and earlier), updates to build 2503 will fail. This issue also occurs if the registry key was deleted post-deployment for any reason.
# Mitigation Details

The mitigation has two parts: set the registry key on every node, and then set the ECE parameter once for the cluster.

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

After the registry key is set on every node, run the following commands from one node of the cluster to set the ECE parameter. ECE keeps one set of cloud parameters for the whole cluster, so these commands need to run only once:

**Changes:** Reads the cluster's ECE cloud parameters, sets the `DeploymentType` parameter to `CloudDeployment`, and imports the parameters back into ECE for the whole cluster. The other cloud parameters are imported with the values they already had. If the Setup category has no `DeploymentType` parameter, nothing is imported and a message says so. The registry is not changed.

> [!WARNING]
> These commands replace the cluster's ECE cloud parameters, and this article has no step that restores the earlier values. Run them only when the validation above shows that the ECE parameter is empty or is not **CloudDeployment**, and run them from one node only.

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

## Confirm the fix

After both parts are done, run the validation commands again: the registry command on every node and the ECE commands from one node. Both should return **CloudDeployment**.
