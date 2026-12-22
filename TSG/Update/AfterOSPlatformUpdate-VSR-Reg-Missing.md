# TSG | 23H2 | 11.2510.1002.87 update fails at 'SYSTEM\CurrentControlSet\Services\VSR' not found during AfterOSPlatformUpdate

# Symptoms
Customers would encounter an update failure with an error similar to:

```
Type 'AfterOSPlatformUpdate' of Role 'ComposedImageUpdate' raised an exception: Exception calling 'OnAfterOSSolutionUpdate' with '1' argument(s): 'Registry path 'SYSTEM\\CurrentControlSet\\Services\\VSR' not found.' at AfterOSPlatformUpdate.
```
  
# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm that you are seeing the error message above in the update portal.

Then run this read-only check in PowerShell on each node of your cluster. It prints `VSR_KEY_MISSING` on a node that does not have the registry key, `VSR_VALUE_MISSING` on a node whose key has no `VSRInfo` value with a valid solution version, and `VSR_KEY_PRESENT` on a node where both are in place.

```powershell
& {
    $RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
    if (-not (Test-Path -Path $RegKeyPath)) {
        "VSR_KEY_MISSING: $env:COMPUTERNAME"
        return
    }
    $Value = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo -ErrorAction SilentlyContinue).VSRInfo
    $Version = $null
    $Parsed = $null
    try { $Version = ("$Value" | ConvertFrom-Json -ErrorAction Stop).SolutionVersion } catch { }
    if ($Version -and [version]::TryParse("$Version", [ref]$Parsed)) {
        "VSR_KEY_PRESENT: $env:COMPUTERNAME VSRInfo=$Value"
    } else {
        "VSR_VALUE_MISSING: $env:COMPUTERNAME VSRInfo=$Value"
    }
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_MISSING` | This node has the issue in this article. | Go to [Step 1](#step-1-find-the-solution-version-for-the-fix) on this node. |
| `VSR_VALUE_MISSING` | The key exists, but its `VSRInfo` value is missing or has no valid solution version. | Go to [Step 1](#step-1-find-the-solution-version-for-the-fix) on this node. |
| `VSR_KEY_PRESENT` on every node | The registry key and its value are in place on every node. The update raises the error above only while the key is missing, and shows it until the update runs again. So if the update still shows it, the key was probably created after the failure (for example by Step 2 of this article) and nobody has retried the update since. | Do not change the registry. If nobody has retried the update since every node printed `VSR_KEY_PRESENT`, or you don't know, go to [Step 4](#step-4-retry-the-update) and retry it once. If a retry made after every node printed `VSR_KEY_PRESENT` already failed with the error above, stop and contact Microsoft Support. If the update doesn't show the error above, this article does not apply. |

# Mitigation Details
Run Step 1 to Step 3 on each node. Step 2 changes only a node whose key or `VSRInfo` value is missing: on a node that printed `VSR_KEY_PRESENT` it makes no change.

## Step 1: Find the solution version for the fix
This read-only check prints the solution version that each source on the node reports. The update service (`Get-SolutionUpdateEnvironment`) reports the solution version that the system runs now. `C:\ImageComposition\VSRInfo.json` is the solution version file that the product keeps on the node. The check prints `VSR_VERSION_FOUND` with the version to use, or `VSR_VERSION_UNKNOWN` when no source gives a valid version.

```powershell
$FromUpdateService = $null
try { $FromUpdateService = @(Get-SolutionUpdateEnvironment -ErrorAction SilentlyContinue)[0].CurrentVersion } catch { }
$FromImageFile = $null
$ImageFile = 'C:\ImageComposition\VSRInfo.json'
if (Test-Path -Path $ImageFile) {
    try { $FromImageFile = (Get-Content -Path $ImageFile -Raw | ConvertFrom-Json).SolutionVersion } catch { }
}
"Update service CurrentVersion: $FromUpdateService"
"$ImageFile SolutionVersion: $FromImageFile"
$Parsed = $null
$Found = @($FromUpdateService, $FromImageFile) | Where-Object { $_ -and [version]::TryParse("$_", [ref]$Parsed) } | Select-Object -First 1
if ($Found) { "VSR_VERSION_FOUND: $Found" } else { 'VSR_VERSION_UNKNOWN' }
```

- If it prints `VSR_VERSION_FOUND`, go to [Step 2](#step-2-create-the-registry-key-and-value).
- If it prints `VSR_VERSION_UNKNOWN`, do the next part before Step 2.

### If Step 1 prints `VSR_VERSION_UNKNOWN`
**Stop here and confirm.** A person who manages the Azure Local instance finds the solution version that the system runs now. In the Azure portal, open your Azure Local instance and go to **Updates**. Use the current version. Do not use the version of the update that you are installing, or a later version. Step 3 checks this. Before Step 3, run the next step with `$SolutionVersion` set to that version.

## Step 2: Create the registry key and value
Run this on each node. Paste or run the whole block at once. It makes no change on a node whose key already has a valid `VSRInfo` value. Leave `$SolutionVersion` empty to use the version that Step 1 found. Set it only to the version that a person confirmed in [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown). Step 2 makes no change when the version is not valid, or is the same as or later than the version of the failed update. It reads that version from the update service; if the update service lists no failed update, it uses 11.2510.1002.87, the update this article covers.

**Changes:** Creates the folder `C:\Windows\System32\AzureLocalImage` if it does not exist. Creates the registry key `HKLM:\SYSTEM\CurrentControlSet\Services\VSR` if it does not exist, and adds its `VSRInfo` value only if that value does not exist. It never replaces an existing `VSRInfo` value, and it does not change other nodes.

```powershell
$SolutionVersion = ''
& {
    $ErrorActionPreference = 'Stop'
    $RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
    $ImageFolder = 'C:\Windows\System32\AzureLocalImage'
    $Parsed = $null
    $TargetParsed = $null
    $Target = $null
    # The lowest version of any failed update. The version written must be earlier than it.
    try { $Target = @(@(Get-SolutionUpdate -ErrorAction SilentlyContinue) | Where-Object { "$($_.State)" -eq 'InstallationFailed' -and [version]::TryParse("$($_.Version)", [ref]$TargetParsed) } | Sort-Object { [version]"$($_.Version)" })[0].Version } catch { }
    # If the update service lists no failed update, use the update this article covers.
    if (-not $Target) { $Target = '11.2510.1002.87' }
    $TargetParsed = $null
    if (-not $SolutionVersion) {
        $FromUpdateService = $null
        try { $FromUpdateService = @(Get-SolutionUpdateEnvironment -ErrorAction SilentlyContinue)[0].CurrentVersion } catch { }
        $FromImageFile = $null
        if (Test-Path -Path 'C:\ImageComposition\VSRInfo.json') {
            try { $FromImageFile = (Get-Content -Path 'C:\ImageComposition\VSRInfo.json' -Raw | ConvertFrom-Json).SolutionVersion } catch { }
        }
        $SolutionVersion = @(@($FromUpdateService, $FromImageFile) | Where-Object { $_ -and [version]::TryParse("$_", [ref]$Parsed) })[0]
    }
    $KeyExists = Test-Path -Path $RegKeyPath
    $CurrentValue = $null
    if ($KeyExists) { $CurrentValue = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo -ErrorAction SilentlyContinue).VSRInfo }
    if ($KeyExists -and $null -ne $CurrentValue) {
        $Existing = $null
        try { $Existing = ("$CurrentValue" | ConvertFrom-Json -ErrorAction Stop).SolutionVersion } catch { }
        if ($Existing -and [version]::TryParse("$Existing", [ref]$Parsed)) {
            "VSR_KEY_PRESENT: $env:COMPUTERNAME no change made"
        } else {
            "VSR_VALUE_INVALID: $env:COMPUTERNAME VSRInfo=$CurrentValue no change made"
        }
        return
    }
    if (-not $SolutionVersion -or -not [version]::TryParse("$SolutionVersion", [ref]$Parsed)) {
        "VSR_VERSION_UNKNOWN: $env:COMPUTERNAME no change made"
        return
    }
    if (-not [version]::TryParse("$Target", [ref]$TargetParsed) -or $Parsed -ge $TargetParsed) {
        "VSR_VERSION_INVALID: $env:COMPUTERNAME $SolutionVersion is the version of the failed update $Target or later, no change made"
        return
    }
    if (-not (Test-Path -Path $ImageFolder)) { New-Item -Path $ImageFolder -ItemType Directory | Out-Null }
    $DesiredValue = @{ SolutionVersion = "$SolutionVersion" } | ConvertTo-Json -Compress
    if (-not $KeyExists) { New-Item -Path $RegKeyPath | Out-Null }
    New-ItemProperty -Path $RegKeyPath -Name VSRInfo -PropertyType String -Value $DesiredValue | Out-Null
    $ReadBack = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo).VSRInfo
    if ("$ReadBack" -ne $DesiredValue) { throw "VSRInfo reads back '$ReadBack', expected '$DesiredValue'." }
    "VSR_KEY_CREATED: $env:COMPUTERNAME SolutionVersion=$SolutionVersion"
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_CREATED` | Step 2 created the key and value. | Go to [Step 3](#step-3-confirm-the-registry-key). |
| `VSR_KEY_PRESENT` | The key already exists. Step 2 made no change. | Go to [Step 3](#step-3-confirm-the-registry-key). |
| `VSR_VERSION_UNKNOWN` | No valid version was found or set. Step 2 made no change. | Go to [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown). |
| `VSR_VERSION_INVALID` | The version is the version of the failed update, or later. Step 2 made no change. | Go to [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown) and confirm the version again, once. If Step 2 prints `VSR_VERSION_INVALID` again, stop and contact Microsoft Support. |
| `VSR_VALUE_INVALID` | The key has a `VSRInfo` value that is not a valid solution version. Step 2 made no change. | Stop and contact Microsoft Support with the output. Do not retry the update. |
| An error and no result line | The folder, key or value could not be created, or the value read back differs. | Do not retry the update. Contact Microsoft Support with the error. |

## Step 3: Confirm the registry key
Run this read-only check on each node. It prints `VSR_KEY_PRESENT` when the key has a `VSRInfo` value with a valid solution version, `VSR_VALUE_MISSING` when the key has no such value, and `VSR_KEY_MISSING` when the key does not exist.

```powershell
& {
    $RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
    if (-not (Test-Path -Path $RegKeyPath)) {
        "VSR_KEY_MISSING: $env:COMPUTERNAME"
        return
    }
    $Value = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo -ErrorAction SilentlyContinue).VSRInfo
    $Version = $null
    $Parsed = $null
    try { $Version = ("$Value" | ConvertFrom-Json -ErrorAction Stop).SolutionVersion } catch { }
    if ($Version -and [version]::TryParse("$Version", [ref]$Parsed)) {
        "VSR_KEY_PRESENT: $env:COMPUTERNAME VSRInfo=$Value"
    } else {
        "VSR_VALUE_MISSING: $env:COMPUTERNAME VSRInfo=$Value"
    }
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_PRESENT` | The registry key and its value are in place on this node. | When every node prints this, go to [Step 4](#step-4-retry-the-update). |
| `VSR_VALUE_MISSING` | The key exists, but `VSRInfo` has no valid solution version. | Run [Step 2](#step-2-create-the-registry-key-and-value) on this node once more, then this check. If it prints `VSR_VALUE_MISSING` again, stop and contact Microsoft Support. Do not retry the update. |
| `VSR_KEY_MISSING` | Step 2 did not create the key on this node. | Stop here and contact Microsoft Support. Do not retry the update. |

## Step 4: Retry the update
**Operator action.** A person with access to the Azure Local instance retries the failed update after every node prints `VSR_KEY_PRESENT`. In the Azure portal, open your Azure Local instance, go to **Updates**, and retry the update. The update writes the solution version of the update into the registry value when it runs again. Done when the check below prints `UPDATE_RETRY_RUNNING`.

Run this read-only check a few minutes after the retry.

```powershell
$States = @(Get-SolutionUpdate -ErrorAction SilentlyContinue | ForEach-Object { "$($_.State)" })
if ($States -contains 'Installing') { 'UPDATE_RETRY_RUNNING' } else { "UPDATE_RETRY_NOT_RUNNING: $($States -join ', ')" }
```

| Result | What it means | What to do |
|---|---|---|
| `UPDATE_RETRY_RUNNING` | The update runs again. | The mitigation is complete. Follow the update progress in the Azure portal. |
| `UPDATE_RETRY_NOT_RUNNING` | The update does not run now. It did not start yet, it failed again, or it finished. | Wait 5 minutes and run the check again, up to 3 times. If it still prints `UPDATE_RETRY_NOT_RUNNING`, look at the update status in the Azure portal. If the update failed again with the error in this article, stop and contact Microsoft Support: the key was in place on every node before this retry, so this article can't fix it. Do not retry the update again. If it failed with a different error, follow the guidance for that error. |

---
