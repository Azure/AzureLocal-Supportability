# TSG | 23H2 | 11.2510.1002.87 update fails at 'SYSTEM\CurrentControlSet\Services\VSR' not found during AfterOSPlatformUpdate

# Symptoms
Customers would encounter an update failure with an error similar to:

```
Type 'AfterOSPlatformUpdate' of Role 'ComposedImageUpdate' raised an exception: Exception calling 'OnAfterOSSolutionUpdate' with '1' argument(s): 'Registry path 'SYSTEM\\CurrentControlSet\\Services\\VSR' not found.' at AfterOSPlatformUpdate.
```
  
# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm that you are seeing the error message above in the update portal.

Then run this read-only check in PowerShell on each node of your cluster. It prints `VSR_KEY_MISSING` on a node that does not have the registry key, and `VSR_KEY_PRESENT` on a node that has it.

```powershell
$RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
if (Test-Path -Path $RegKeyPath) {
    $Value = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo -ErrorAction SilentlyContinue).VSRInfo
    "VSR_KEY_PRESENT: $env:COMPUTERNAME VSRInfo=$Value"
} else {
    "VSR_KEY_MISSING: $env:COMPUTERNAME"
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_MISSING` | This node has the issue in this article. | Go to [Step 1](#step-1-find-the-solution-version-for-the-fix) on this node. |
| `VSR_KEY_PRESENT` on every node | The registry key exists on every node, so this article does not apply. | Do not change the registry. |

# Mitigation Details
Do Step 1 to Step 3 only on a node that printed `VSR_KEY_MISSING`. Do not change a node that printed `VSR_KEY_PRESENT`.

## Step 1: Find the solution version for the fix
This read-only check prints the solution version that each source on the node reports. The update service (`Get-SolutionUpdateEnvironment`) reports the solution version that the system runs now. `C:\ImageComposition\VSRInfo.json` is the solution version file that the product keeps on the node. The check prints `VSR_VERSION_FOUND` with the version to use, or `VSR_VERSION_UNKNOWN` when no source gives a valid version.

```powershell
$FromUpdateService = $null
try { $FromUpdateService = (Get-SolutionUpdateEnvironment -ErrorAction SilentlyContinue | Select-Object -First 1).CurrentVersion } catch { }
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
Run this on the node that printed `VSR_KEY_MISSING`. Leave `$SolutionVersion` empty to use the version that Step 1 found. Set it only to the version that a person confirmed in [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown). Step 2 makes no change when the version is not valid or is later than the failed update.

**Changes:** Creates the folder `C:\Windows\System32\AzureLocalImage` if it does not exist. Creates the registry key `HKLM:\SYSTEM\CurrentControlSet\Services\VSR` and its `VSRInfo` value only if the key does not exist. It does not change a key that exists, and it does not change other nodes.

```powershell
$SolutionVersion = ''
$RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
$ImageFolder = 'C:\Windows\System32\AzureLocalImage'
$Parsed = $null
$Target = (Get-SolutionUpdate -ErrorAction SilentlyContinue | Where-Object { "$($_.State)" -eq 'InstallationFailed' } | Select-Object -First 1).Version
if (-not (Test-Path -Path $ImageFolder)) { New-Item -Path $ImageFolder -ItemType Directory | Out-Null }
if (-not $SolutionVersion) {
    $FromUpdateService = $null
    try { $FromUpdateService = (Get-SolutionUpdateEnvironment -ErrorAction SilentlyContinue | Select-Object -First 1).CurrentVersion } catch { }
    $FromImageFile = $null
    if (Test-Path -Path 'C:\ImageComposition\VSRInfo.json') {
        try { $FromImageFile = (Get-Content -Path 'C:\ImageComposition\VSRInfo.json' -Raw | ConvertFrom-Json).SolutionVersion } catch { }
    }
    $SolutionVersion = @($FromUpdateService, $FromImageFile) | Where-Object { $_ -and [version]::TryParse("$_", [ref]$Parsed) } | Select-Object -First 1
}
if (Test-Path -Path $RegKeyPath) {
    "VSR_KEY_PRESENT: $env:COMPUTERNAME no change made"
} elseif (-not $SolutionVersion -or -not [version]::TryParse("$SolutionVersion", [ref]$Parsed)) {
    "VSR_VERSION_UNKNOWN: $env:COMPUTERNAME no change made"
} elseif ($Target -and [version]"$Target" -lt $Parsed) {
    "VSR_VERSION_INVALID: $env:COMPUTERNAME $SolutionVersion is later than the failed update $Target, no change made"
} else {
    $DesiredValue = @{ SolutionVersion = "$SolutionVersion" } | ConvertTo-Json
    New-Item -Path $RegKeyPath | Out-Null
    New-ItemProperty -Path $RegKeyPath -Name VSRInfo -PropertyType String -Value $DesiredValue | Out-Null
    "VSR_KEY_CREATED: $env:COMPUTERNAME SolutionVersion=$SolutionVersion"
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_CREATED` | Step 2 created the key and value. | Go to [Step 3](#step-3-confirm-the-registry-key). |
| `VSR_KEY_PRESENT` | The key already exists. Step 2 made no change. | Go to [Step 3](#step-3-confirm-the-registry-key). |
| `VSR_VERSION_UNKNOWN` | No valid version was found or set. Step 2 made no change. | Go to [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown). |
| `VSR_VERSION_INVALID` | The version is later than the failed update. Step 2 made no change. | Go to [If Step 1 prints `VSR_VERSION_UNKNOWN`](#if-step-1-prints-vsr_version_unknown) and confirm the version again, once. If Step 2 prints `VSR_VERSION_INVALID` again, stop and contact Microsoft Support. |

## Step 3: Confirm the registry key
Run this read-only check on each node that printed `VSR_KEY_MISSING`. It prints `VSR_KEY_PRESENT` with the value when the key exists, and `VSR_KEY_MISSING` when it does not.

```powershell
$RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
if (Test-Path -Path $RegKeyPath) {
    $Value = (Get-ItemProperty -Path $RegKeyPath -Name VSRInfo -ErrorAction SilentlyContinue).VSRInfo
    "VSR_KEY_PRESENT: $env:COMPUTERNAME VSRInfo=$Value"
} else {
    "VSR_KEY_MISSING: $env:COMPUTERNAME"
}
```

| Result | What it means | What to do |
|---|---|---|
| `VSR_KEY_PRESENT` | The registry key exists on this node. | When every node that you changed prints this, go to [Step 4](#step-4-retry-the-update). |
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
| `UPDATE_RETRY_NOT_RUNNING` | The update does not run now. It did not start yet, it failed again, or it finished. | Wait 5 minutes and run the check again, up to 3 times. If it still prints `UPDATE_RETRY_NOT_RUNNING`, look at the update status in the Azure portal. If the update failed with the error in this article, go back to [Issue Validation](#issue-validation). If it failed with a different error, follow the guidance for that error. |

---
