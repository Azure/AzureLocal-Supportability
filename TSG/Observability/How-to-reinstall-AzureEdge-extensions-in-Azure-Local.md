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

**Operator action.** In the Azure portal, navigate to the node with the failed extension. Expand **Settings** in the left menu and select **Locks**. Make a note of any locks present, because you recreate them in Step 4, then delete them: locks prevent deleting a failed extension. If a later step fails or you stop before the end, do Step 4 so the node gets its locks back. Then select **Extensions**, and uninstall or delete the failed extension or the extension that needs to be reinstalled. Deleting can take several minutes. Done when the extension no longer appears on the node's **Extensions** page, and the check below, run on that node, prints `EXTENSION_REMOVED`.

**Changes:** removes the node's delete locks and this node's copy of the extension. The feature that the extension provides stops on this node until Step 3 shows the extension enabled. Other nodes are not affected.

To confirm the delete reached the node, run this in PowerShell as an administrator on the node whose extension you deleted. At the top of the block, set `$extensionName` to the name of the extension you deleted, exactly as it appears in the list under [Affected extensions](#affected-extensions), for example `'AzureEdgeRemoteSupport'`. This step changes nothing.

```powershell
& {
    $extensionName = ''
    $wanted = 'AzureEdgeRemoteSupport', 'AzureEdgeTelemetryAndDiagnostics', 'AzureEdgeDeviceManagement', 'AzureEdgeLifecycleManager'
    if ($wanted -notcontains $extensionName) {
        'EXTENSION_NAME_NOT_VALID'
        'Set $extensionName at the top of this block to one of: {0}' -f ($wanted -join ', ')
        return
    }
    try {
        $folders = @(Get-ChildItem -LiteralPath 'C:\ProgramData\GuestConfig\extension_logs' -Directory -ErrorAction Stop)
    } catch {
        'EXTENSION_CHECK_FAILED'
        "Couldn't list the extension state on this node: $($_.Exception.Message)"
        return
    }
    $unreadable = @()
    $states = foreach ($folder in $folders) {
        $stateFile = Join-Path $folder.FullName 'state.json'
        if (-not (Test-Path -LiteralPath $stateFile)) { continue }
        try {
            $state = Get-Content -LiteralPath $stateFile -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
            if (-not $state -or -not "$($state.ExtensionName)") { throw 'The state file is empty or incomplete.' }
            [pscustomobject]@{ Name = "$($state.ExtensionName)"; Version = "$($state.ExtensionVersion)"; Folder = $folder.Name }
        } catch { $unreadable += $folder.Name }
    }
    $named = @($states | Where-Object { $_.Name -eq $extensionName })
    $onNode = @($named | Where-Object { $_.Version -and (Test-Path -LiteralPath (Join-Path (Join-Path 'C:\Packages\Plugins' $_.Folder) $_.Version)) })
    if ($named.Count -eq 0 -and $unreadable.Count -gt 0) {
        'EXTENSION_CHECK_FAILED'
        "Couldn't read the extension state in: $($unreadable -join ', ')"
    } elseif ($onNode.Count -eq 0) {
        'EXTENSION_REMOVED'
        '{0}: no longer on this node' -f $extensionName
    } else {
        'EXTENSION_STILL_PRESENT'
        '{0}: still on this node, version {1}' -f $extensionName, $onNode[0].Version
    }
}
```

| Result | Meaning | Next step |
| --- | --- | --- |
| `EXTENSION_REMOVED` | The Arc agent uninstalled the extension from this node. | Go to [Step 2](#step-2-start-the-automated-remediation). |
| `EXTENSION_STILL_PRESENT` | The extension is still on this node; the uninstall hasn't finished. | Wait a few minutes and run the check again, up to 30 minutes after you deleted the extension. If it still prints `EXTENSION_STILL_PRESENT`, stop here: do [Step 4](#step-4-recreate-locks), then see the note at the end of this article. |
| `EXTENSION_CHECK_FAILED` | The check couldn't read the extension state it needs, for example because the agent was writing it. | Stop here. Check that the extension no longer appears on the node's **Extensions** page in the Azure portal, wait a minute, then run this check again. If it still prints `EXTENSION_CHECK_FAILED` after three tries, do [Step 4](#step-4-recreate-locks), then see the note at the end of this article. |
| `EXTENSION_NAME_NOT_VALID` | `$extensionName` isn't set to one of the four extension names. | Set it to the name of the extension you deleted and run the check again. |

### Step 2: Start the automated remediation

Log on to any cluster node and run the command below. When the cluster connects to Azure, an automated workflow checks the versions of the extensions on the cluster nodes, and installs any extension that is missing or has an incorrect version.

**Changes:** syncs the cluster with Azure, which starts the extension remediation. Workloads are not affected.

```powershell
Sync-AzureStackHCI
```

### Step 3: Verify the extension is reinstalled

Wait a few minutes, then run this on the node whose extension you deleted. For each extension, it reads the state that the Arc agent keeps on the node and the status file that the extension writes for its latest enable operation, which is what the Azure portal shows. This step changes nothing.

```powershell
& {
    $wanted = 'AzureEdgeRemoteSupport', 'AzureEdgeTelemetryAndDiagnostics', 'AzureEdgeDeviceManagement', 'AzureEdgeLifecycleManager'
    $found = @{}
    foreach ($folder in Get-ChildItem -LiteralPath 'C:\ProgramData\GuestConfig\extension_logs' -Directory -ErrorAction Stop) {
        $stateFile = Join-Path $folder.FullName 'state.json'
        if (-not (Test-Path -LiteralPath $stateFile)) { continue }
        $state = Get-Content -LiteralPath $stateFile -Raw -ErrorAction Stop | ConvertFrom-Json
        if ($wanted -contains $state.ExtensionName) { $found[$state.ExtensionName] = @{ State = $state; Folder = $folder.Name } }
    }
    $results = foreach ($name in $wanted) {
        if (-not $found.ContainsKey($name)) {
            [pscustomobject]@{ Result = 'NOT_READY'; Line = '{0}: not installed' -f $name }
            continue
        }
        $state = $found[$name].State
        $statusFile = 'C:\Packages\Plugins\{0}\{1}\status\{2}.status' -f $found[$name].Folder, $state.ExtensionVersion, $state.SequenceNumberStarted
        if (Test-Path -LiteralPath $statusFile) {
            try { $handler = "$((Get-Content -LiteralPath $statusFile -Raw -ErrorAction Stop | ConvertFrom-Json)[0].status.status)" } catch { $handler = 'unreadable' }
            if (-not $handler) { $handler = 'unreadable' }
        } else { $handler = 'missing' }
        if ("$($state.ExtensionState)" -like 'FAILED*' -or ("$($state.ExtensionState)" -eq 'INSTALLED' -and "$($state.ErrorMsg)") -or $handler -eq 'error' -or $handler -eq 'failed') { $result = 'FAILED' }
        elseif ("$($state.ExtensionState)" -eq 'ENABLED' -and -not $state.ErrorMsg -and $state.SequenceNumberFinished -eq $state.SequenceNumberStarted -and $handler -eq 'success') { $result = 'READY' }
        else { $result = 'NOT_READY' }
        [pscustomobject]@{ Result = $result; Line = ('{0}: {1} {2}, status file {3} {4}' -f $name, $state.ExtensionState, $state.ExtensionVersion, $handler, $state.ErrorMsg).TrimEnd() }
    }
    if (@($results | Where-Object Result -eq 'FAILED').Count -gt 0) { 'EXTENSIONS_FAILED' }
    elseif (@($results | Where-Object Result -ne 'READY').Count -gt 0) { 'EXTENSIONS_NOT_READY' }
    else { 'EXTENSIONS_ENABLED' }
    foreach ($row in $results) { $row.Line }
}
```

`EXTENSIONS_ENABLED` means all four extensions are installed and enabled on this node, and the status file of each one reports `success` for its latest enable operation. In the Azure portal, the extensions show **Succeeded** on the node's **Extensions** page. `EXTENSIONS_NOT_READY` means an extension is not installed yet, is installed but not enabled yet (`INSTALLED` with no error message), or its enable operation is still running (`transitioning`) or hasn't written its status file yet (`missing`), or its status file reports another value; wait a few more minutes and run it again, up to 30 minutes after Step 2. `EXTENSIONS_FAILED` means the reinstall of an extension failed: its status file reports `error` or `failed`, or the Arc agent reports a failed state, either a state that starts with `FAILED` or `INSTALLED` with an error message, as it does when the enable command fails or times out; the line for that extension shows it, and the Azure portal shows the extension as **Failed**. If it prints `EXTENSIONS_FAILED`, or still prints `EXTENSIONS_NOT_READY` after 30 minutes, see the note at the end of this article. Whatever the result, including an error from the check or a timeout, do Step 4 so the node gets its locks back.

### Step 4: Recreate locks

**Operator action.** If you removed any locks in Step 1, recreate each one in the Azure portal: on the node's **Locks** page, select **Add**, enter the name you noted, set **Lock type** to **Delete**, and select **OK**. Done when the node's **Locks** page lists the same locks as before Step 1.

Note that not all failed extension issues will be fixed using these steps.  If an extension is reinstalled and continues to fail, further investigation will be required to understand the cause of the failure.  For this, you may need to open a support request.
