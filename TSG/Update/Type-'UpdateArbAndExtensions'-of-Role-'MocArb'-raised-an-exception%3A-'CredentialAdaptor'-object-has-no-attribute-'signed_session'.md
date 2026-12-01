# Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception: 'CredentialAdaptor' object has no attribute 'signed_session'

Each Azure Local release installs a specific version of the Az CLI (the Azure CLI) on every node, and updating it out-of-band can cause unexpected issues. There is a known compatibility issue between **Az CLI 2.70.0** or higher and the **customlocation** extension (the Az CLI extension for Azure Arc custom locations) **0.1.3** or earlier. The Azure Local releases that ship customlocation 0.1.3 ship an older Az CLI, so the issue appears when the Az CLI on a node is updated outside of Azure Local. The solution update then fails with this error message when it runs a customlocation command:


```text
Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception:
[ERROR: The command failed with an unexpected error. Here is the traceback: ERROR: 'CredentialAdaptor' object has no attribute 'signed_session' Traceback (most recent call last):   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\knack/cli.py", line 233, in invoke   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 666, in execute   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 734, in _run_jobs_serially   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 703, in _run_job   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 336, in __call__   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/command_operation.py", line 362, in handler   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/arm.py", line 432, in show_exception_handler   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/command_operation.py", line 360, in handler   File "C:\CloudContent\AzCliExtensions\customlocation\azext_customlocation\custom.py", line 142, in get_customlocation     return cl_client.get(resource_group_name=resource_group_name, resource_name=cl_name)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^   File "C:\CloudContent\AzCliExtensions\customlocation\azext_customlocation\vendored_sdks\azure\mgmt\extendedlocation\v2021_08_15\operations\_custom_locations_operations.py", line 282, in get     response = self._client.send(request, stream=False, **operation_config)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/service_client.py", line 336, in send   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/__init__.py", line 197, in run   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/__init__.py", line 150, in send   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/requests.py", line 65, in send AttributeError: 'CredentialAdaptor' object has no attribute 'signed_session' To check existing issues, please visit: https://github.com/Azure/azure-cli/issues]
```
**Do not update the Az CLI or its extensions on Azure Local nodes outside of Azure Local. Each release installs the version it needs.**

**Severity:** High. The solution update stops at this step and stays failed until you fix the Az CLI on each affected node and resume the update. Steps 1 to 8 of the mitigation change only the Az CLI and its settings on the node; they do not restart the node or stop virtual machines, unless the installer in step 3, 4, or 5 asks for a restart with exit code `3010` (see [Restart after exit code 3010](#restart-after-exit-code-3010)). An administrator of the nodes can do them without Microsoft support, unless a step says to stop.

Releases that ship customlocation 0.1.4 or later are not affected: customlocation 0.1.4 requires Az CLI 2.70.0 or later and works with it. This is a software issue in the Az CLI on the nodes; no hardware, firmware, or driver action applies. The error happens before the command sends any request to Azure, so network, proxy, and firewall settings are not the cause.

# Symptoms
On an affected node, every `az customlocation` command that calls Azure fails with the same error, for example `az customlocation show --resource-group <resource group> --name <custom location name>`:
```text
[ERROR: The command failed with an unexpected error. Here is the traceback: ERROR: 'CredentialAdaptor' object has no attribute 'signed_session' Traceback (most recent call last):   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\knack/cli.py", line 233, in invoke   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 666, in execute   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 734, in _run_jobs_serially   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 703, in _run_job   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 336, in __call__   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/command_operation.py", line 362, in handler   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/arm.py", line 432, in show_exception_handler   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/command_operation.py", line 360, in handler   File "C:\CloudContent\AzCliExtensions\customlocation\azext_customlocation\custom.py", line 142, in get_customlocation     return cl_client.get(resource_group_name=resource_group_name, resource_name=cl_name)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^   File "C:\CloudContent\AzCliExtensions\customlocation\azext_customlocation\vendored_sdks\azure\mgmt\extendedlocation\v2021_08_15\operations\_custom_locations_operations.py", line 282, in get     response = self._client.send(request, stream=False, **operation_config)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/service_client.py", line 336, in send   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/__init__.py", line 197, in run   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/__init__.py", line 150, in send   File "D:\a\_work\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\msrest/pipeline/requests.py", line 65, in send AttributeError: 'CredentialAdaptor' object has no attribute 'signed_session' To check existing issues, please visit: https://github.com/Azure/azure-cli/issues]
```

The solution update fails in the step that updates the Arc Resource Bridge (ARB) and its extensions. To find the error in the last run of each failed update, run this read-only block on any node:
```Powershell
& {
    $failed = @(Get-SolutionUpdate | Where-Object State -eq 'InstallationFailed')
    if (-not $failed) { Write-Output 'No solution update is in the InstallationFailed state.'; return }
    if ($failed.Count -gt 1) { Write-Output "$($failed.Count) solution updates are in the InstallationFailed state. The block checks the last run of each one." }
    foreach ($update in $failed) {
        $run = @($update | Get-SolutionUpdateRun | Where-Object { $_ } | Sort-Object TimeStarted)[-1]
        if (-not $run) { Write-Output "Update: $($update.ResourceId) has no update run to check."; continue }
        $pending = New-Object System.Collections.Queue
        foreach ($step in @($run.Progress.Steps)) { if ($step) { $pending.Enqueue($step) } }
        $found = $false
        while ($pending.Count -gt 0) {
            $step = $pending.Dequeue()
            if ([string]$step.ErrorMessage -like '*signed_session*') {
                Write-Output "Update: $($update.ResourceId)"
                Write-Output "Step: $($step.Name)"
                Write-Output "Error: $($step.ErrorMessage)"
                $found = $true
            }
            foreach ($child in @($step.Steps)) { if ($child) { $pending.Enqueue($child) } }
        }
        if (-not $found) { Write-Output "Update: $($update.ResourceId) has no step error that mentions signed_session in its last run, so this article might not apply to it." }
    }
}
```
For each update in the `InstallationFailed` state, the block prints the update ID and each step whose error mentions `signed_session`, so it can print the failed step and the steps that contain it. If more than one update failed, step 9 needs the ID of the update that shows this error.

# Issue Validation
Run this block in an elevated Windows PowerShell 5.1 session on each node. It changes nothing. While it runs, it sets the environment variable `AZURE_AUTO-UPGRADE_ENABLE` to `no` for this window only, so that its az commands can't start an automatic Az CLI upgrade, and then it restores the previous value. The update loads the Az CLI extensions from the folder that the machine environment variable `AZURE_EXTENSION_DIR` names, for example `C:\CloudContent\AzCliExtensions`, the folder in the error text above. A PowerShell session can load them from another folder, for example one where an administrator installed a newer customlocation, and then shows versions that the update does not use. So the block first checks that this session and az use the same folder as the update. It then reads the Az CLI version with `az version` and the customlocation version with `az extension list`, lists the Az CLI packages that the release keeps in `C:\NugetStore`, and prints one `RESULT` line.

```Powershell
& {
    if (-not (Get-Command -Name az -ErrorAction SilentlyContinue)) {
        Write-Output 'RESULT: UNKNOWN - az was not found in this session. Open a new PowerShell window and run this block again. If az is still not found, do not change anything; contact Microsoft support with the output of the read-only block in step 1 of Mitigation Details, which lists the installed Az CLI versions.'
        return
    }
    $previousAutoUpgrade = [Environment]::GetEnvironmentVariable('AZURE_AUTO-UPGRADE_ENABLE', 'Process')
    [Environment]::SetEnvironmentVariable('AZURE_AUTO-UPGRADE_ENABLE', 'no', 'Process')
    try {
        $extensionDir = [string][Environment]::GetEnvironmentVariable('AZURE_EXTENSION_DIR', 'Machine')
        if (-not $extensionDir -or -not (Test-Path -LiteralPath $extensionDir -PathType Container)) {
            Write-Output "RESULT: UNKNOWN - the machine environment variable AZURE_EXTENSION_DIR ('$extensionDir') does not name an existing folder, so the folder that the update loads the Az CLI extensions from is not known. Contact Microsoft support."
            return
        }
        $extensionDir = $extensionDir.TrimEnd('\')
        if (([string]$env:AZURE_EXTENSION_DIR).TrimEnd('\') -ne $extensionDir) {
            $sessionDir = if ($env:AZURE_EXTENSION_DIR) { "'$env:AZURE_EXTENSION_DIR'" } else { 'the default folder of your account' }
            Write-Output "RESULT: UNKNOWN - this session loads the Az CLI extensions from $sessionDir, not from '$extensionDir', the folder that the update uses. Open a new elevated Windows PowerShell 5.1 window and run this block again. If it prints this line again, contact Microsoft support."
            return
        }
        $json = az version --output json --only-show-errors 2>$null
        try { $versions = ($json -join "`n") | ConvertFrom-Json -ErrorAction Stop } catch { $versions = $null }
        if (-not $versions -or -not $versions.'azure-cli') {
            Write-Output 'RESULT: UNKNOWN - az version did not return the installed versions. Contact Microsoft support with the output of az version.'
            return
        }
        $cli = [string]$versions.'azure-cli'
        $listJson = (az extension list --output json --only-show-errors 2>$null) -join "`n"
        try { $extensions = $listJson | ConvertFrom-Json -ErrorAction Stop } catch { $listJson = '' }
        if (-not $listJson.Trim()) {
            Write-Output 'RESULT: UNKNOWN - az extension list did not return the installed extensions. Contact Microsoft support with the output of az extension list.'
            return
        }
        $entries = @($extensions | Where-Object { $_.name -eq 'customlocation' })
        $packages = @(Get-ChildItem -Path 'C:\NugetStore' -Directory -Filter 'Microsoft.AzureStack.AzureCLI.*' -ErrorAction SilentlyContinue | ForEach-Object { $_.Name -replace '^Microsoft\.AzureStack\.AzureCLI\.', '' }) -join ', '
        if (-not $packages) { $packages = 'none found' }
        if (-not $entries) {
            Write-Output "Installed Az CLI: $cli. customlocation extension: not installed in $extensionDir. Az CLI packages in C:\NugetStore: $packages."
            Write-Output 'RESULT: UNKNOWN - the customlocation extension is not installed in the folder that the update uses. Contact Microsoft support.'
            return
        }
        if ($entries.Count -gt 1 -or -not ([string]$entries[0].path).StartsWith($extensionDir + '\', [StringComparison]::OrdinalIgnoreCase)) {
            Write-Output "RESULT: UNKNOWN - az loads customlocation from $(($entries | ForEach-Object { $_.path }) -join ' and '), not only from $extensionDir. Contact Microsoft support."
            return
        }
        $customLocation = [string]$entries[0].version
        Write-Output "Installed Az CLI: $cli. customlocation extension: $customLocation in $extensionDir. Az CLI packages in C:\NugetStore: $packages."
        try { $newCli = [version]$cli -ge [version]'2.70.0'; $newExtension = [version]$customLocation -ge [version]'0.1.4' }
        catch { Write-Output "RESULT: UNKNOWN - could not compare the versions $cli and $customLocation. Contact Microsoft support."; return }
        if ($newCli -and -not $newExtension) { Write-Output "RESULT: AFFECTED - Az CLI $cli cannot run customlocation $customLocation. Follow Mitigation Details on this node." }
        elseif ($newExtension -and -not $newCli) { Write-Output "RESULT: UNKNOWN - customlocation $customLocation requires Az CLI 2.70.0 or later, but the Az CLI is $cli. Do not change the Az CLI; contact Microsoft support." }
        else { Write-Output "RESULT: NOT AFFECTED - Az CLI $cli with customlocation $customLocation is not the version combination that causes this error." }
    }
    finally { [Environment]::SetEnvironmentVariable('AZURE_AUTO-UPGRADE_ENABLE', $previousAutoUpgrade, 'Process') }
}
```

Example output on an affected node:
```text
Installed Az CLI: 2.71.0. customlocation extension: 0.1.3 in C:\CloudContent\AzCliExtensions. Az CLI packages in C:\NugetStore: 2.67.0.1.
RESULT: AFFECTED - Az CLI 2.71.0 cannot run customlocation 0.1.3. Follow Mitigation Details on this node.
```

Example output on a node of a release that ships customlocation 0.1.4:
```text
Installed Az CLI: 2.90.0. customlocation extension: 0.1.4 in C:\CloudContent\AzCliExtensions. Az CLI packages in C:\NugetStore: 2.90.0.1.
RESULT: NOT AFFECTED - Az CLI 2.90.0 with customlocation 0.1.4 is not the version combination that causes this error.
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `RESULT: AFFECTED` | The Az CLI is 2.70.0 or higher and the customlocation extension in the folder that the update uses is earlier than 0.1.4. The `Az CLI packages in C:\NugetStore` list names the package of the Az CLI that the release ships, for example `2.67.0.1` for Az CLI 2.67.0. | Follow [Mitigation Details](#mitigation-details) on this node. |
| `RESULT: NOT AFFECTED` | This node does not have the version combination that causes this error: the Az CLI is 2.70.0 or later and customlocation is 0.1.4 or later, or the Az CLI is earlier than 2.70.0 and customlocation is earlier than 0.1.4. This result does not show that the Az CLI and its extensions are the versions that the release ships. | Do not change the Az CLI on this node for this error. To compare the installed versions with the release, see [Troubleshooting Azure CLI drift against the Validated Solution Recipe](../EnvironmentValidator/Troubleshooting-Azure-CLI-Drift-Using-VSR-Infra.md). If no node is affected and the update still fails with this error, contact Microsoft support. |
| `RESULT: UNKNOWN` | The block could not read the versions or the extension folder, this session or az does not use the folder that the update uses, or the Az CLI is older than the installed customlocation needs (customlocation 0.1.4 requires Az CLI 2.70.0 or later). | Do what the line says. Do not change the Az CLI and do not resume the update until Issue Validation prints `AFFECTED` or `NOT AFFECTED`. |

# Where this failure appears
The update error appears in the Azure portal and in PowerShell. The rows below also describe where the cause, an Az CLI version that Azure Local did not install, shows in each administrator tool.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | [Issue Validation](#issue-validation) prints `RESULT: AFFECTED` with the installed Az CLI and customlocation versions. The block in [Symptoms](#symptoms) prints the update ID and the error of the failed step from `Get-SolutionUpdateRun`. |
| Azure portal | shown | The **Update history** of your Azure Local instance shows the update as failed. Select **View details** on the error to see the failed step and the error text `Type 'UpdateArbAndExtensions' of Role 'MocArb' raised an exception`, which includes `'CredentialAdaptor' object has no attribute 'signed_session'`. |
| Windows event logs | shown | The cause shows in Event Viewer > **Windows Logs** > **Application**, source **MsiInstaller**. Each install of an Az CLI msi, including an Az CLI upgrade, writes Event ID **1033** (`Windows Installer installed the product. Product Name: Microsoft Azure CLI (32-bit). Product Version: ...`) and Event ID **11707**, with the account that ran it, while the log still covers that time. The update error itself is not characterized in an event log. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The cluster log records cluster roles, resources, and nodes. The Az CLI is not a cluster resource (`Get-ClusterResource` lists no resource for it), and the error is raised inside the az process before it sends a request, so this error is not expected in the cluster log. Use [Symptoms](#symptoms) and [Issue Validation](#issue-validation) instead. |
| Windows Failover Cluster Manager | not-evident | Failover Cluster Manager shows the same cluster roles, resources, and nodes as `Get-ClusterResource`, and none of them is the Az CLI, so this error is not expected there. |
| Windows Admin Center (standalone host) | not-evident | Windows Admin Center is not an interface for Azure Local solution updates (see "Unsupported interfaces for updates" in [About updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/about-updates-23h2)), so the failed update is not expected there. Use the Azure portal or PowerShell. |
| Windows Admin Center in the Azure portal | not-evident | As for the standalone host, Windows Admin Center is not an interface for solution updates, so the failed update is not expected there. Use the **Update history** of your Azure Local instance in the Azure portal (see the Azure portal row). |
| Component / tool log files | shown | The Az CLI keeps a log of each of the last 25 az commands (or fewer) that an account ran, in `%USERPROFILE%\.azure\commands` of that account. The log of a failed customlocation command, named like `2025-03-20.10-15-30.customlocation_show.1234.log`, has the lines `extension name: customlocation` and `extension version: 0.1.3`, and the error. The update runs its az commands under a service account, so in an elevated window search the user profiles and the service profiles: `Get-ChildItem -Path 'C:\Users\*\.azure\commands\*customlocation*.log', 'C:\Windows\System32\config\systemprofile\.azure\commands\*customlocation*.log', 'C:\Windows\ServiceProfiles\*\.azure\commands\*customlocation*.log' -ErrorAction SilentlyContinue`. If the machine environment variable `AZURE_CONFIG_DIR` is set, also search the `commands` folder under the folder it names. An empty result does not prove that the logs are missing: the Az CLI keeps only the last 25 logs of each account, and an account can set `AZURE_CONFIG_DIR` to another folder for its own sessions. |

# Cause
There was a breaking change introduced in Azure CLI 2.70.0, released on 03/03/2025. [Release notes: Release Azure CLI 2.70.0 · Azure/azure-cli](https://github.com/Azure/azure-cli/releases/tag/azure-cli-2.70.0)

 As part of this release, the Track 1 SDK has been removed from Azure CLI, including the removal of the resource parameter from the get_login_credentials() function. More details on the PR that introduced this breaking change - https://github.com/Azure/azure-cli/pull/29631#discussion_r1947487038

The customlocation extension 0.1.3 and earlier versions call Azure through a Track 1 SDK (`msrest`), which calls `signed_session` on the credential object that the Az CLI passes in. Azure CLI 2.70.0 removed `signed_session` from that object (`CredentialAdaptor`), so every customlocation command fails with this error. customlocation 0.1.4 uses the newer SDK and requires Az CLI 2.70.0 or later. The Azure Local releases that ship customlocation 0.1.3 ship a 32-bit Az CLI that is earlier than 2.70.0.

# Mitigation Details

To mitigate we need to downgrade the Azure CLI version. To do this, we will remove the current Az CLI and install it back using the specific version supported for the release.

Before you start:
- Run [Issue Validation](#issue-validation) on every node. Follow these steps only on the nodes where it prints `RESULT: AFFECTED`.
- You need administrator access to each affected node. Open **Windows PowerShell 5.1** with **Run as administrator** on the node, and run steps 1 to 8 in order in that same window: steps 3 to 5 use the variables that step 2 sets, the later blocks of step 6 use the variable that its first block sets, and step 6 updates the window's own `PATH`.
- Make sure no update step is running: wait until the update shows as failed before you change anything.
- Between steps 3 and 5, the Az CLI is not installed on the node, so az commands fail there until step 5 completes. The recovery material is the msi of the release's Az CLI in `C:\NugetStore`: step 2 finds it and checks its signature, and steps 3, 4, and 5 do nothing unless step 2 found it in the same window and it still exists. Read [Rollback and recovery](#rollback-and-recovery) before step 3.

1.  **Confirm the version of Az CLI installed**:
- This read-only block lists every installed Az CLI from the installed programs list in the registry. It does not use `Get-WmiObject -Class Win32_Product`, which starts a consistency check of every installed Windows Installer package and can repair them (see [References](#references)).
```Powershell
& {
    $uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName -like '*Azure CLI*' } |
        Select-Object DisplayName, DisplayVersion, @{ Name = 'ProductCode'; Expression = { $_.PSChildName } } |
        Format-Table -AutoSize | Out-String -Width 200
}
```
Example output on an affected node:
```text
DisplayName                  DisplayVersion ProductCode
-----------                  -------------- -----------
Microsoft Azure CLI (32-bit) 2.71.0         {00000000-0000-0000-0000-000000000000}
```
- The releases affected by this issue use the 32-bit Az CLI, `Microsoft Azure CLI (32-bit)`. If the 64-bit version, `Microsoft Azure CLI (64-bit)`, is present, step 4 removes it.

2. **Finding the packaged version of the Azure CLI in nugetstore**
- A copy of the msi (the Windows Installer package) for the valid Az CLI version is available on each node in `C:\NugetStore`, in a folder named `Microsoft.AzureStack.AzureCLI.<version>`. This read-only block finds it, checks that the msi has a valid digital signature, and sets `$azcliPath` to the msi and `$azSupportedVersion` to the Az CLI version that the msi installs, which is the supported release of the Az CLI for your version of Azure Local.
- During Update process, you might find multiple versions of this nuget. In case of multiple nugets for Azure CLI, the block picks the latest.

```Powershell
$azcliPath = $null
$azSupportedVersion = $null
$azcliNuget = Get-ChildItem -Path 'C:\NugetStore' -Directory -Filter 'Microsoft.AzureStack.AzureCLI.*' -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -match '^Microsoft\.AzureStack\.AzureCLI\.\d+(\.\d+){1,3}$' } |
    Sort-Object { [version]($_.Name -replace '^Microsoft\.AzureStack\.AzureCLI\.', '') } |
    Select-Object -Last 1
$azcliMsi = $null
if ($azcliNuget) { $azcliMsi = Get-ChildItem -Path (Join-Path $azcliNuget.FullName 'content') -Filter 'azure-cli-*.msi' -File -ErrorAction SilentlyContinue | Select-Object -First 1 }
if (-not $azcliMsi) {
    Write-Host 'Stop: no Azure CLI msi was found in C:\NugetStore. Contact Microsoft support.'
}
elseif ($azcliMsi.Name -match '^azure-cli-(\d+\.\d+\.\d+)\.msi$') {
    $version = $Matches[1]
    $signature = Get-AuthenticodeSignature -LiteralPath $azcliMsi.FullName
    if ($signature.Status -ne 'Valid') {
        Write-Host "Stop: the signature of $($azcliMsi.FullName) is $($signature.Status). Contact Microsoft support."
    }
    else {
        $azcliPath = $azcliMsi.FullName
        $azSupportedVersion = $version
        Write-Host "Supported Az CLI version: $azSupportedVersion"
        Write-Host "msi: $azcliPath"
    }
}
else {
    Write-Host "Stop: $($azcliMsi.Name) is not a 32-bit Azure CLI msi. This release does not ship the Az CLI that this article restores; contact Microsoft support."
}
```
Example output:
```text
Supported Az CLI version: 2.67.0
msi: C:\NugetStore\Microsoft.AzureStack.AzureCLI.2.67.0.1\content\azure-cli-2.67.0.msi
```
- Continue only if the block printed the two lines above. Steps 3, 4, and 5 stop without changing anything if step 2 did not print them in the same window. A release whose msi is named `azure-cli-<version>-x64.msi` ships the 64-bit Az CLI and customlocation 0.1.4 or later, so it is not affected by this issue.

> [!WARNING]
> Steps 3 and 4 can't be undone: this article does not reinstall the Az CLI versions that they remove, because only the release's version from `C:\NugetStore` is supported. Until step 5 installs the release's version from the msi that step 2 found, az commands on this node fail. If step 2 printed a `Stop` line, do not remove anything; contact Microsoft support first. If step 5 fails, follow [Rollback and recovery](#rollback-and-recovery).

3. **Uninstall any Azure CLI with an unsupported version**

**Changes:** uninstalls from this node every Az CLI, 32-bit or 64-bit, whose version is not `$azSupportedVersion`. It does not change the Az CLI extensions in the folder that the machine environment variable `AZURE_EXTENSION_DIR` names, usually `C:\CloudContent\AzCliExtensions`. **Plan for:** az commands on this node fail from this step until step 5 completes, so run steps 3, 4, and 5 one after the other.
```Powershell
& {
    if (-not $azSupportedVersion -or -not $azcliPath) { Write-Host 'Stop: run step 2 in this PowerShell window first.'; return }
    if (-not (Test-Path -LiteralPath $azcliPath -PathType Leaf)) { Write-Host "Stop: $azcliPath, the msi that step 5 installs, no longer exists. Nothing was removed. Run step 2 again."; return }
    $uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    $products = @(Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -like '*Azure CLI*' -and $_.DisplayVersion -ne $azSupportedVersion })
    if (-not $products) { Write-Host "No Azure CLI with a version other than $azSupportedVersion is installed."; return }
    foreach ($product in $products) {
        if ($product.PSChildName -notmatch '^\{[0-9A-Fa-f-]{36}\}$') { Write-Host "Stop: $($product.DisplayName) has no Windows Installer product code. Contact Microsoft support."; return }
        Write-Host "Uninstalling $($product.DisplayName) $($product.DisplayVersion)"
        $process = Start-Process -FilePath msiexec.exe -ArgumentList '/x', $product.PSChildName, '/quiet', '/norestart' -Wait -PassThru
        Write-Host "msiexec exit code: $($process.ExitCode)"
        if ($process.ExitCode -notin 0, 3010) { Write-Host 'Stop: the uninstall failed. Do not continue; contact Microsoft support with this output.'; return }
        if ($process.ExitCode -eq 3010) { Write-Host 'The uninstall succeeded, and this node must restart to complete it. Restart the node before step 5.' }
    }
}
```
- Expected result: one `Uninstalling` line and `msiexec exit code: 0` for each removed version, or the line that says no other version is installed. `3010` means that the uninstall succeeded and that the node must restart to complete it: run step 4, then follow [Restart after exit code 3010](#restart-after-exit-code-3010) before step 5. Stop at any other exit code.

4. **Uninstall Azure CLI 64-bits if present**
- If the 64-bits version of the Azure CLI is present, independent of the version, we will need to remove it since the releases affected by this issue use the 32-bit Az CLI.

**Changes:** uninstalls `Microsoft Azure CLI (64-bit)` from this node if it is installed.
```Powershell
& {
    if (-not $azcliPath) { Write-Host 'Stop: run step 2 in this PowerShell window first.'; return }
    if (-not (Test-Path -LiteralPath $azcliPath -PathType Leaf)) { Write-Host "Stop: $azcliPath, the msi that step 5 installs, no longer exists. Nothing was removed. Run step 2 again."; return }
    $uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    $products = @(Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue | Where-Object { $_.DisplayName -like '*Azure CLI (64-bit)*' })
    if (-not $products) { Write-Host 'The 64-bit Azure CLI is not installed.'; return }
    foreach ($product in $products) {
        if ($product.PSChildName -notmatch '^\{[0-9A-Fa-f-]{36}\}$') { Write-Host "Stop: $($product.DisplayName) has no Windows Installer product code. Contact Microsoft support."; return }
        Write-Host "Uninstalling $($product.DisplayName) $($product.DisplayVersion)"
        $process = Start-Process -FilePath msiexec.exe -ArgumentList '/x', $product.PSChildName, '/quiet', '/norestart' -Wait -PassThru
        Write-Host "msiexec exit code: $($process.ExitCode)"
        if ($process.ExitCode -notin 0, 3010) { Write-Host 'Stop: the uninstall failed. Do not continue; contact Microsoft support with this output.'; return }
        if ($process.ExitCode -eq 3010) { Write-Host 'The uninstall succeeded, and this node must restart to complete it. Restart the node before step 5.' }
    }
}
```
- Expected result: `The 64-bit Azure CLI is not installed.`, or `msiexec exit code: 0` after the `Uninstalling` line. If step 3 or step 4 printed `3010`, follow [Restart after exit code 3010](#restart-after-exit-code-3010) before step 5. Stop at any exit code other than `0` or `3010`.

5. **Install Az CLI using the msi from Step 2**

**Changes:** installs the Az CLI on this node from the msi in `C:\NugetStore`, without restarting the node. The installer adds the Az CLI folder to the system `PATH`.
```Powershell
& {
    if (-not $azcliPath) { Write-Host 'Stop: run step 2 in this PowerShell window first.'; return }
    if (-not (Test-Path -LiteralPath $azcliPath -PathType Leaf)) { Write-Host "Stop: $azcliPath no longer exists. Run step 2 again, then this step."; return }
    $logFile = Join-Path $env:TEMP 'azure-cli-install.log'
    $argStr = "/I `"$azcliPath`" /quiet /norestart /l*v `"$logFile`""
    $process = Start-Process msiexec.exe -Wait -PassThru -ArgumentList $argStr
    Write-Host "msiexec exit code: $($process.ExitCode). Log: $logFile"
    if ($process.ExitCode -eq 3010) { Write-Host 'The install succeeded, and this node must restart to complete it. Restart the node before step 6.' }
}
```
- Expected result: the block waits until the install finishes, which usually takes a few minutes, and prints `msiexec exit code: 0`. `3010` means that the install succeeded and that the node must restart to complete it: follow [Restart after exit code 3010](#restart-after-exit-code-3010) before step 6. At any other exit code, do not continue: follow [Rollback and recovery](#rollback-and-recovery). For example, `A newer version of Microsoft Azure CLI is already installed` in the log means that step 3 or step 4 did not remove it.

6. **Add the Az CLI path if not already added**
- The installer adds the Az CLI folder to the system `PATH`, but a PowerShell window that was open before the install does not see the change. The following scriptblocks find the folder where step 5 installed `az.cmd`, and add it to the Environment Variables at Machine and Process level if not already added:

```Powershell
$NewPath = @('C:\Program Files (x86)\Microsoft SDKs\Azure\CLI2\wbin', 'C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin') | Where-Object { Test-Path -LiteralPath (Join-Path $_ 'az.cmd') } | Select-Object -First 1 # Az CLI path
if (-not $NewPath) { Write-Host 'Stop: az.cmd was not found in the Azure CLI folders. Check the result of step 5.' }
else { Write-Host "Az CLI path: $NewPath" }
```
- Add to Environment Variable at Machine level. **Changes:** if the folder is missing from the machine `PATH` of this node, adds it, so that new sessions on this node find az.
```Powershell
$path = [Environment]::GetEnvironmentVariable('PATH', 'Machine')
if (-not $NewPath) {
    Write-Host 'Stop: $NewPath is empty. Run the previous block first.'
}
elseif ( -not( $path -like "*$NewPath*") ) {
    $path += ";$NewPath;"
    [Environment]::SetEnvironmentVariable('PATH', $path, 'Machine')
    Write-Host "Path [$NewPath] set to Machine level environment Path variable" -Verbose
}
else {
    Write-Host "Path [$NewPath] already set at Machine Level" -Verbose
}
```

- Add to Environment Variable at Process level. **Changes:** the `PATH` of this PowerShell window only.
```Powershell
$path = [Environment]::GetEnvironmentVariable('PATH', 'Process')
if (-not $NewPath) {
    Write-Host 'Stop: $NewPath is empty. Run the first block of this step first.'
}
elseif ( -not( $path -like "*$NewPath*") ) {
    $path += ";$NewPath;"
    [Environment]::SetEnvironmentVariable('PATH', $path, 'Process')
    Write-Host "Path [$NewPath] set to Process level environment Path variable" -Verbose
}
else {
    Write-Host "Path [$NewPath] already set at Process Level" -Verbose
}
```

- Confirm that the path has been successfully added at Machine and Process level:
```Powershell
$updatedMachineLevelPath = [Environment]::GetEnvironmentVariable('PATH', 'Machine')
Write-Host "Updated Machine Level Path = $updatedMachineLevelPath" -Verbose

$updatedProcessLevelPath = [Environment]::GetEnvironmentVariable('PATH', 'Process')
Write-Host "Updated Process Level Path = $updatedProcessLevelPath" -Verbose
```
- Expected result: both lines contain the Az CLI path that the first block printed.

7. **Set the Az CLI to not auto-update**

**Changes:** writes two settings to the Az CLI configuration file of the account that runs the commands on this node, `%USERPROFILE%\.azure\config`. Automatic upgrade is off by default. The first setting turns it off if it was turned on, and the second keeps an automatic upgrade from also updating the extensions if it is turned on again.
```Powershell
az config set auto-upgrade.enable=no # Will disable auto-upgrade for Az CLI
az config set auto-upgrade.all=no # Will disable auto-upgrade for extensions
```
- Expected result: `az config get auto-upgrade` lists `enable` and `all`, each with the value `no`. Each command can also print a warning that the `config` command group is experimental; you can ignore it. Run these commands as each account that you use to run az commands on the node.

8. **Verify the fix**
- Run the following commands and confirm that the Az CLI installed is the expected version from the nugetstore (`$azSupportedVersion`), and that only the 32-bits version is installed.
```Powershell
az version
& {
    $uninstallKeys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    Get-ItemProperty -Path $uninstallKeys -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName -like '*Azure CLI*' } |
        Select-Object DisplayName, DisplayVersion |
        Format-Table -AutoSize | Out-String -Width 200
}
```
- Expected result: `az version` shows `"azure-cli"` with the version of `$azSupportedVersion`, and the list has one line, `Microsoft Azure CLI (32-bit)` with the same version. Then run [Issue Validation](#issue-validation) again in this window. It prints `RESULT: NOT AFFECTED`. If it still prints `RESULT: AFFECTED`, do not resume the update; contact Microsoft support with the output of steps 1 to 8. If it prints `RESULT: UNKNOWN`, do what the line says.

9. **Resume the update**

**Changes:** resumes the failed solution update from the step that failed. The update continues on every machine of the system. **Plan for:** the rest of the solution update, which can restart the machines.

> [!WARNING]
> Resuming the update continues the solution update, and its remaining steps can restart the machines. On a single-machine system, the restart interrupts the workloads until the machine is back.
- Resume the update only after every node prints `RESULT: NOT AFFECTED` and every node where step 3, 4, or 5 printed exit code `3010` has restarted, and only once, from one node or from the Azure portal. In the Azure portal, open the failed update and select **Try again**. In PowerShell, run this block. It resumes the update only when exactly one update is in the `InstallationFailed` state:
```Powershell
& {
    $failed = @(Get-SolutionUpdate | Where-Object State -eq 'InstallationFailed')
    if ($failed.Count -eq 0) { Write-Host 'No solution update is in the InstallationFailed state, so there is nothing to resume.'; return }
    if ($failed.Count -gt 1) {
        Write-Host "Stop: $($failed.Count) solution updates are in the InstallationFailed state, so this block does not choose one. Run only the line for the update that the Symptoms block showed with this error:"
        foreach ($update in $failed) { Write-Host "Get-SolutionUpdate -Id '$($update.ResourceId)' | Start-SolutionUpdate" }
        return
    }
    Write-Host "Resuming $($failed[0].ResourceId)"
    $failed[0] | Start-SolutionUpdate
}
```
- Expected result: `Resuming` and the update ID, then the ID of the new update run. The update state changes from `InstallationFailed` to `Installing`. If the update fails again with this error, run the Symptoms block and Issue Validation on every node and contact Microsoft support with the output.

## Restart after exit code 3010

Exit code `3010` from msiexec means that the change succeeded and that Windows Installer needs a restart to complete it; `/norestart` only delays that restart. Issue Validation checks the versions, not whether the installer still needs a restart, so restart the node before you continue.

**Changes:** restarts this node only. **Plan for:** the virtual machines on this node move to the other machines while it is suspended. On a single-machine system, they stop until the machine is back.

> [!WARNING]
> On a single-machine system, the restart interrupts the workloads until the machine is back. On a system with more than one machine, restart one node at a time.

1. On a system with more than one machine, suspend the node, restart it, and resume it with the steps in [Suspend and resume Azure Local machines for maintenance](https://learn.microsoft.com/azure/azure-local/manage/suspend-resume-cluster-maintenance), and wait until the storage pool is healthy before you restart another node. On a single-machine system, restart the machine in a maintenance window.
2. After the node is back, open a new Windows PowerShell 5.1 window with **Run as administrator** and run step 2 again. It changes nothing and sets the variables that the later steps use.
3. Continue where you stopped. After a restart for step 3 or step 4, run steps 3 to 5 again; steps 3 and 4 find nothing more to remove. After a restart for step 5, continue with step 6.

## Rollback and recovery

Issue Validation and steps 1, 2, and 8 change nothing, so they need no rollback.

| Mitigation step | Trigger to roll back | Rollback action | Expected rollback output | Verification after rollback |
| --- | --- | --- | --- | --- |
| 3 and 4 | Step 3 or 4 printed `Stop: the uninstall failed`. | Do not run step 5. Run step 1 to see which Az CLI versions are still installed, and contact Microsoft support with the output of step 1 and of the step that stopped. A version that was already removed is not reinstalled, because only the release's version is supported. | None. | None. |
| 5 | Step 5 printed an exit code other than `0` or `3010`, so the node has no Az CLI. | Open the log that step 5 printed and find the first line that contains `Return value 3`; the lines just before it name the error. For exit code `1618`, another installation is running: wait until it finishes. If the log says `A newer version of Microsoft Azure CLI is already installed`, run step 1, then steps 3 and 4 again. Then run step 5 again, in the same window as step 2. | `msiexec exit code: 0`. | Step 1 lists only `Microsoft Azure CLI (32-bit)`, with the version that step 2 printed. Then steps 6 to 8 succeed, and Issue Validation prints `RESULT: NOT AFFECTED`. |
| 6 | Not needed. | The Machine-level block adds only the folder where step 5 installed `az.cmd`, which the installer also adds to the system `PATH`. The Process-level change ends when you close the window. | None. | None. |
| 7 | Not needed. | Both settings only keep automatic upgrades from changing the Az CLI: automatic upgrade is off by default, and `auto-upgrade.all=no` matters only if automatic upgrade is turned on again. | None. | None. |
| 9 | The update fails again. | A resumed update can't be undone. | None. | Run the Symptoms block and Issue Validation on every node, and contact Microsoft support with the output. |

If step 5 still fails after you fixed the cause that the log names, the node has no Az CLI and az commands on it fail, so do not resume the update. Removing the Az CLI does not stop virtual machines or cluster services. Contact Microsoft support with the log and the output of steps 1, 2, and 5.


### **Additional Notes**

-  These steps need to be run on every node in the cluster where Issue Validation prints `RESULT: AFFECTED`.
-  Do not update the Az CLI or its extensions on Azure Local nodes outside of Azure Local, for example with `az upgrade`.

### **References**
- [Release notes: Release Azure CLI 2.70.0 · Azure/azure-cli](https://github.com/Azure/azure-cli/releases/tag/azure-cli-2.70.0)
- [How to update the Azure CLI - Automatic Update](https://learn.microsoft.com/en-us/cli/azure/update-azure-cli#:~:text=installed%20extensions.-,Automatic%20Update,-By%20default%2C%20autoupgrade)
- [Troubleshoot solution updates for Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-troubleshooting-23h2)
- [Azure CLI configuration](https://learn.microsoft.com/cli/azure/azure-cli-configuration)
- [Understand update phases of Azure Local](https://learn.microsoft.com/azure/azure-local/update/update-phases-23h2): resuming an update that failed during installation
- [Working with software installations](https://learn.microsoft.com/powershell/scripting/samples/working-with-software-installations): `Win32_Product` queries start a consistency check of installed packages
- [Microsoft Standard Installer command-line options](https://learn.microsoft.com/windows/win32/msi/standard-installer-command-line-options): without `/norestart`, a `/quiet` install restarts the computer whenever necessary without a prompt
- [MsiExec.exe and InstMsi.exe error messages](https://learn.microsoft.com/windows/win32/msi/error-codes) and [Logging of action return values](https://learn.microsoft.com/windows/win32/msi/logging-of-action-return-values): exit codes `1618` and `3010`, and `Return value 3` in a verbose log