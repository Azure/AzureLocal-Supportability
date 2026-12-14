
# Test-AzStackHciARBStack Fails on Non-Numeric Az CLI Extension Versions

## Symptoms
- Environment Validator fails in the Test-AzStackHciARBStack function with an error related to parsing az cli extension versions containing non-numeric characters (e.g., "1.0.0b1").
- Error message similar to:
   Exception occurred (Test-AzStackHciARBStack): Cannot convert value "1.0.0b1" to type "System.Version". Error: "Input string was not in a correct format."


## Summary
A bug in the Environment Validator's Test-AzStackHciARBStack function causes it to fail when az cli extensions have non-numeric version strings (such as beta versions like "1.0.0b1").

**Applies to:**
- Azure Stack HCI releases 2601, 2602, and 2603 only.
- **Note:** From release 2604 onwards, the validator has been reworked and no longer checks extension versions in this way.

## Issue Validation
Run this in PowerShell on every node. It lists the installed Azure CLI extensions with `az version` and prints one result line. This check changes nothing.

```powershell
& {
    if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
        'AZ_CLI_EXTENSIONS_UNAVAILABLE'
        'Azure CLI (az) was not found on this machine.'
        return
    }
    $azVersion = az version --output json --only-show-errors | ConvertFrom-Json
    if (-not $azVersion) {
        'AZ_CLI_EXTENSIONS_UNAVAILABLE'
        "Couldn't read the output of az version."
        return
    }
    $nonNumeric = foreach ($extension in $azVersion.extensions.PSObject.Properties) {
        $parsed = $null
        if (-not [System.Version]::TryParse([string]$extension.Value, [ref]$parsed)) {
            '{0} {1}' -f $extension.Name, $extension.Value
        }
    }
    if ($nonNumeric) {
        'UNPARSABLE_EXTENSION_VERSION_FOUND'
        $nonNumeric
    } else {
        'UNPARSABLE_EXTENSION_VERSION_NONE'
    }
}
```

- `UNPARSABLE_EXTENSION_VERSION_FOUND`: at least one installed extension has a version that can't be read as a numeric version (for example `1.0.0b1`); the lines after it name each one. On releases 2601, 2602, and 2603, this is the issue; go to **Mitigation**.
- `UNPARSABLE_EXTENSION_VERSION_NONE`: every installed extension has a numeric version. This node doesn't have this issue.
- `AZ_CLI_EXTENSIONS_UNAVAILABLE`: Azure CLI wasn't found, or `az version` returned nothing. Fix the error it prints and run the check again.

## Mitigation
Refer to the main TSG for incompatible az cli extensions for mitigation steps:

- [UpdatePrerequisites Failure: Remove Incompatible Extensions](./UpdatePrerequisites-Failure-Remove-Incompatible-Extensions.md)
