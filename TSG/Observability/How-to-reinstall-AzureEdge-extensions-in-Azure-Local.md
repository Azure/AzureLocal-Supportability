This article describes the proper steps to reinstall extensions in Azure Local 23H2 and later.

**Severity:** Warning. A failed extension stops the feature it provides, such as remote support, telemetry, device management, or lifecycle management, until it's reinstalled.

# Symptoms
Use this article when one of the extensions listed below shows **Failed** on a node's **Extensions** page in the Azure portal, or when Microsoft Support asks you to reinstall one of them.

# Overview
Extensions are initially installed as part of the deployment workflow and should not be manually installed prior. However, there are times when extensions may fail or reinstalling the extension post-deployment may be required. In these scenarios, the use of the AzConnectedMachineExtension cmdlets is now discouraged. Instead, use the automated remediation steps to ensure the correct extension versions are installed.

# Affected extensions
The following extensions are included in this process.

- AzureEdgeRemoteSupport
- AzureEdgeTelemetryAndDiagnostics
- AzureEdgeDeviceManagement
- AzureEdgeLifecycleManager

> :ledger: **NOTE**
>
> Extensions that are not listed here are not reinstalled using this method.  Please consult the documentation for the extension for information on troubleshooting or reinstalling the extension.

# Reinstalling extensions using the automated remediation
To correctly reinstall any of the extensions listed above to an Azure Local node, follow the steps below.

## Remediation steps

### Step 1: Remove locks and delete the extension

**Operator action.** In the Azure portal, navigate to the node with the failed extension. Expand **Settings** in the left menu and select **Locks**. Make a note of any locks present, because you recreate them in Step 4, then delete them: locks prevent deleting a failed extension. If a later step fails or you stop before the end, do Step 4 so the node gets its locks back. Then select **Extensions**, and uninstall or delete the failed extension or the extension that needs to be reinstalled. Deleting can take several minutes. Done when the extension no longer appears on the node's **Extensions** page.

**Changes:** removes the node's delete locks and this node's copy of the extension. The feature that the extension provides stops on this node until Step 3 shows the extension enabled. Other nodes are not affected.

### Step 2: Start the automated remediation

Log on to any cluster node and run the command below. When the cluster connects to Azure, an automated workflow checks the versions of the extensions on the cluster nodes, and installs any extension that is missing or has an incorrect version.

**Changes:** syncs the cluster with Azure, which starts the extension remediation. Workloads are not affected.

```powershell
Sync-AzureStackHCI
```

### Step 3: Verify the extension is reinstalled

Wait a few minutes, then run this on the node whose extension you deleted. It reads the extension state that the Arc agent keeps on the node. This step changes nothing.

```powershell
& {
    $wanted = 'AzureEdgeRemoteSupport', 'AzureEdgeTelemetryAndDiagnostics', 'AzureEdgeDeviceManagement', 'AzureEdgeLifecycleManager'
    $found = @{}
    foreach ($file in Get-ChildItem -Path 'C:\ProgramData\GuestConfig\extension_logs' -Filter 'state.json' -Recurse -ErrorAction Stop) {
        $state = Get-Content -LiteralPath $file.FullName -Raw | ConvertFrom-Json
        if ($wanted -contains $state.ExtensionName) { $found[$state.ExtensionName] = $state }
    }
    $notReady = @($wanted | Where-Object { -not $found.ContainsKey($_) -or $found[$_].ExtensionState -ne 'ENABLED' -or $found[$_].ErrorMsg -or $found[$_].SequenceNumberFinished -ne $found[$_].SequenceNumberStarted })
    if ($notReady.Count -eq 0) { 'EXTENSIONS_ENABLED' } else { 'EXTENSIONS_NOT_READY' }
    foreach ($name in $wanted) {
        if ($found.ContainsKey($name)) { '{0}: {1} {2} {3}' -f $name, $found[$name].ExtensionState, $found[$name].ExtensionVersion, $found[$name].ErrorMsg } else { '{0}: not installed' -f $name }
    }
}
```

`EXTENSIONS_ENABLED` means all four extensions are installed and enabled on this node, with no error and no enable operation still running. If it prints `EXTENSIONS_NOT_READY`, wait a few more minutes and run it again, up to 30 minutes after Step 2. In the Azure portal, the extension should also show **Succeeded** on the node's **Extensions** page. Whatever the result, including an error from the check or a timeout, do Step 4 so the node gets its locks back.

### Step 4: Recreate locks

**Operator action.** If you removed any locks in Step 1, recreate each one in the Azure portal: on the node's **Locks** page, select **Add**, enter the name you noted, set **Lock type** to **Delete**, and select **OK**. Done when the node's **Locks** page lists the same locks as before Step 1.

Note that not all failed extension issues will be fixed using these steps.  If an extension is reinstalled and continues to fail, further investigation will be required to understand the cause of the failure.  For this, you may need to open a support request.
