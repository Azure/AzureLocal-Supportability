# TSG | 23H2 | 11.2510.1002.87 update fails at 'SYSTEM\CurrentControlSet\Services\VSR' not found during AfterOSPlatformUpdate

# Symptoms
Customers would encounter an update failure with an error similar to:

```
Type 'AfterOSPlatformUpdate' of Role 'ComposedImageUpdate' raised an exception: Exception calling 'OnAfterOSSolutionUpdate' with '1' argument(s): 'Registry path 'SYSTEM\\CurrentControlSet\\Services\\VSR' not found.' at AfterOSPlatformUpdate.
```
  
# Issue Validation
To confirm the scenario that you are encountering is the issue documented in this article, confirm that you are seeing the error message above in the update portal.

# Mitigation Details
Run this block in PowerShell as an administrator on each node of your cluster, then retry the update. It creates the `VSR` registry key only on a node where the key is missing. On a node where the key already exists it changes nothing, so it never replaces an existing key or its values. The `VSRInfo` value it writes is the value for the 11.2510.1002.87 update named in this article's title; use this block only for that update.

**Changes:** on a node where `HKLM:\SYSTEM\CurrentControlSet\Services\VSR` is missing, creates that key with a `VSRInfo` string value. On every node, creates the folder `C:\Windows\System32\AzureLocalImage` if it doesn't exist. Existing registry keys, values, and files are not changed.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    New-Item -ItemType Directory -Path 'C:\Windows\System32\AzureLocalImage' -Force | Out-Null
    $RegKeyPath = 'HKLM:\SYSTEM\CurrentControlSet\Services\VSR'
    if (Test-Path -LiteralPath $RegKeyPath) {
        Write-Output 'VSR_KEY_PRESENT'
        return
    }
    New-Item -Path $RegKeyPath | Out-Null
    New-ItemProperty -Path $RegKeyPath -Name 'VSRInfo' -PropertyType String -Value '{"SolutionVersion": "11.2510.1002"}' | Out-Null
    Write-Output 'VSR_KEY_CREATED'
}
```

| Result | What it means |
|---|---|
| `VSR_KEY_CREATED` | The key was missing on this node and is now created. |
| `VSR_KEY_PRESENT` | The key already exists on this node. Nothing was changed. |
| An error and no result line | The folder or key couldn't be created. Don't retry the update; contact Microsoft Support with the error. |

After the block prints `VSR_KEY_CREATED` or `VSR_KEY_PRESENT` on every node, retry the update operation.

---
