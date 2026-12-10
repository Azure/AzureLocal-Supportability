# Known Issue: "AllResults" property error during Pre-Update Health Check

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Component</th>
    <td><strong>Environment Validator (EnvironmentValidatorPreUpdateJIT)</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Update (Pre-Update Readiness Check)</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td><strong>2601, 2602, 2603</strong> (Fixed in 2604, not released at time of writing)</td>
  </tr>
</table>

## Overview

During update readiness checks, the Environment Validator runs JIT (Just-In-Time) validators via the `EnvironmentValidatorPreUpdateJIT` interface. A known bug in versions 2601–2603 causes the Environment Validator itself to crash with an `AllResults` property error when **any** underlying validator throws an unexpected exception.

This error **masks the real validation failure**. The error message about `AllResults` is not the root cause — it is a secondary crash caused by a code defect in how exception results are collected.

## Symptoms

Pre-update readiness checks fail with the following error in the action plan:

```
CloudEngine.Actions.InterfaceInvocationFailedException: 
Type 'EnvironmentValidatorPreUpdateJIT' of Role 'EnvironmentValidator' raised an exception:

The property 'AllResults' cannot be found on this object. 
Verify that the property exists and can be set.

   at RunValidators, C:\NugetStore\AzStackHci.EnvironmentChecker.Deploy.10.2602.0.2003\content\Classes\EnvironmentValidator\EnvironmentValidator.psm1: line 1583
   at EnvironmentValidatorPreUpdateJIT, ...\EnvironmentValidator.psm1: line 87
```

**Observable behaviors:**

- Update readiness check fails at `EnvironmentValidatorPreUpdateJIT` step
- The error message references `AllResults` property — this is **not** the real failure
- The real validator exception is hidden behind this crash
- Any validator module (not just ArcIntegration) can trigger this error

## Root Cause

The `RunValidators` function collects results from each JIT validator. When a validator throws an unexpected exception, the code attempts to append exception results to the array of execution jobs using PowerShell member enumeration:

```powershell
# Line 1583 (2602) — THE BUG
$executionJobs.AllResults += $exceptionResults
```

`$executionJobs` is an **array** of `ExecutionJob` objects. PowerShell member enumeration allows *reading* `$array.Property` but does **not** support *writing* `$array.Property += value`. This causes the `PropertyAssignmentException` which masks the real validator failure.

> [!IMPORTANT]
> This bug is triggered by **any** validator that throws an exception during PreUpdateJIT — it is not specific to any single validator such as ArcIntegration.

## Resolution

### Step 1: Find the real validator exception

The real exception is captured in the Environment Validator progress file **before** the AllResults crash occurs. On the node that ran the `EnvironmentValidatorPreUpdateJIT` step (find it with `Get-ClusterGroup '*Orchestrator*' | Select OwnerNode`), the file is in the `MASLogs` folder under `$env:LocalRootFolderPath`. Each new run renames the previous file with a date and time suffix, and files older than 14 days are removed, so the block below opens the newest one. Run it in an elevated PowerShell session on that node. The first line of the output is the result:

```powershell
# On the node where PreUpdateJIT ran
& {
    $logDir = $null
    $progressFile = $null
    $progress = $null
    $readError = $null
    if (-not $env:LocalRootFolderPath) {
        $readError = 'LocalRootFolderPath is not set in this session. Run this on a machine of the instance, in an elevated session.'
    } else {
        $logDir = Join-Path $env:LocalRootFolderPath 'MASLogs'
        try {
            $progressFile = Get-ChildItem -Path $logDir -Filter 'AzStackHciEnvironmentProgress*.json' -File -ErrorAction Stop |
                Sort-Object LastWriteTimeUtc -Descending | Select-Object -First 1
            if ($progressFile) {
                $progress = Get-Content -LiteralPath $progressFile.FullName -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
            }
        } catch {
            $readError = "Couldn't read $logDir`: $($_.Exception.Message)"
        }
    }
    if ($readError) {
        "PROGRESS_READ_ERROR: $readError"
    } elseif (-not $progressFile) {
        "PROGRESS_FILE_NOT_FOUND: no Environment Validator progress file in $logDir"
    } else {
        # Find the validator(s) that actually failed
        $failed = @($progress | Where-Object { $_ -and $_.Status -eq 'Error' })
        if ($failed.Count -eq 0) {
            "NO_VALIDATOR_ERROR: no validator has Status Error in $($progressFile.FullName)"
        } else {
            "VALIDATOR_ERROR_FOUND: $($failed.Count) validator(s) failed in $($progressFile.FullName)"
        }
        $failed | Format-List Name, Command, Status, ExecutionDetail | Out-String
    }
}
```

| First line | Meaning | Next step |
|---|---|---|
| `VALIDATOR_ERROR_FOUND` | The progress file names the validator that threw. `ExecutionDetail` has its real exception. | Go to Step 2. |
| `NO_VALIDATOR_ERROR` | The newest progress file has no failed validator. It can be from a later run, or from another node. | Confirm you're on the node that owns the orchestrator group, then run this block again once. If it prints the same, contact Microsoft Support with the action plan error and this file. |
| `PROGRESS_FILE_NOT_FOUND` | No progress file is left in the folder. Files older than 14 days are removed. | Run the readiness check again (Step 3, first block), wait for it to fail, then run this block again. |
| `PROGRESS_READ_ERROR` | The folder or the file couldn't be read, so nothing was checked. A folder you can't read is not the same as a missing file. The line gives the reason. | Fix the reason (for example, open an elevated session), then run this block again once. If it fails again, contact Microsoft Support with the message. |

Example output showing the **real** failure:

```text
VALIDATOR_ERROR_FOUND: 1 validator(s) failed in <LocalRootFolderPath>\MASLogs\AzStackHciEnvironmentProgress.json

Name            : Arc Integration
Command         : Test-AzStackHciArcIntegration
Status          : Error
ExecutionDetail : Exception occurred (Test-AzStackHciArcIntegration): The provided account MSI@50342 
                  does not have access to subscription ID "00000000-..."
```

The `ExecutionDetail` field contains the actual exception message from the validator that failed.

### Step 2: Remediate the underlying validator failure

Use the `ExecutionDetail` from Step 1 to identify and resolve the real issue. Common examples:

| Validator that threw | Typical causes |
|---|---|
| `Test-AzStackHciArcIntegration` | MSI permission issues, Az.Accounts version mismatch |
| `Test-AzStackHciNetwork` | Network adapter or switch configuration issues |
| `Test-AzStackHciDNS` | DNS resolution failures |
| `Test-AzStackHciHardware` | WMI/CIM query timeouts, missing drivers |
| `Test-AzStackHciConnectivity` | Endpoint unreachable, proxy misconfiguration |

Refer to the specific validator's TSG based on the validator name shown in the `Command` field.

**Operator action.** In a console or Remote Desktop session on the node that ran the step, follow the article for the validator named in the `Command` field and fix the cause in its `ExecutionDetail`. Done when that article's own check passes and Step 4 prints `HEALTH_CHECK_CLEAN` (results with Severity Informational may remain; they don't block the update). Step 4 checks this, after the next step reruns the health check.

### Step 3: Verify the fix and re-run readiness checks

After resolving the underlying validator issue, re-run the system health check. The first block records the start time and starts the check:

**Changes:** Starts a system health check, the same checks that run every day. It changes no configuration. It writes one small file with the start time to your local application data folder, so the next block can tell whether the result is new.

```powershell
& {
    $stampFile = Join-Path $env:LOCALAPPDATA 'AllResultsHealthCheckStart.txt'
    try {
        $current = @(Get-SolutionUpdateEnvironment -ErrorAction Stop)[0]
        if ($current -and "$($current.HealthState)" -eq 'InProgress') {
            'HEALTH_CHECK_ALREADY_RUNNING: a health check is already in progress; nothing was started'
            return
        }
        (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture) |
            Set-Content -LiteralPath $stampFile -ErrorAction Stop
        $started = Invoke-SolutionUpdatePrecheck -SystemHealth -ErrorAction Stop
        'HEALTH_CHECK_STARTED'
        if ($started) { $started | Out-Host }
    } catch {
        "HEALTH_CHECK_START_FAILED: $($_.Exception.Message)"
    }
}
```

If it prints `HEALTH_CHECK_ALREADY_RUNNING`, a health check started earlier (the daily check, or one started from the portal) is still running. A new check isn't started while one runs, and the running one may have begun before your fix, so its result doesn't show whether the fix worked. The block didn't record a start time. Wait until that check finishes (about half an hour), then run this block again. If it prints `HEALTH_CHECK_START_FAILED`, fix the reason on that line (for example, open an elevated session on a machine of the instance) and run it again once; if it fails again, contact Microsoft Support with the message. After `HEALTH_CHECK_STARTED`, wait a few minutes, then check the result. The check takes about half an hour:

```powershell
& {
    $stampFile = Join-Path $env:LOCALAPPDATA 'AllResultsHealthCheckStart.txt'
    $start = $null
    if (Test-Path -LiteralPath $stampFile) {
        $parsed = [datetime]::MinValue
        $text = "$(Get-Content -LiteralPath $stampFile -Raw)".Trim()
        if ([datetime]::TryParse($text, [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind, [ref]$parsed)) {
            $start = $parsed.ToUniversalTime()
        }
    }
    if (-not $start) {
        'HEALTH_CHECK_START_UNKNOWN: no start time was recorded in this user profile'
        return
    }
    try {
        $environment = @(Get-SolutionUpdateEnvironment -ErrorAction Stop)[0]
    } catch {
        "HEALTH_CHECK_READ_ERROR: $($_.Exception.Message)"
        return
    }
    if (-not $environment) {
        'HEALTH_CHECK_READ_ERROR: Get-SolutionUpdateEnvironment returned nothing'
        return
    }
    $state = "$($environment.HealthState)"
    $date = $environment.HealthCheckDate -as [datetime]
    $when = if ($date) { $date.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture) + ' UTC' } else { 'none' }
    if ($state -eq 'InProgress' -or -not $date -or $date.ToUniversalTime() -lt $start) {
        "HEALTH_CHECK_NOT_FINISHED: HealthState $state, last health check $when"
    } elseif ($state -eq 'Success') {
        "HEALTH_CHECK_SUCCESS: health check of $when succeeded"
    } else {
        "HEALTH_CHECK_NOT_SUCCESS: HealthState $state, health check of $when"
    }
}
```

| First line | Meaning | Next step |
|---|---|---|
| `HEALTH_CHECK_SUCCESS` | A health check that finished after you started it succeeded. | Go to Step 4. |
| `HEALTH_CHECK_NOT_SUCCESS` | A new health check finished, and it did not succeed. | Go to Step 4 to see which results failed. |
| `HEALTH_CHECK_NOT_FINISHED` | The new health check is still running, or hasn't written a result yet. This doesn't show whether the fix worked. | Run this block again every 5 minutes, for up to 60 minutes. If it still prints this after 60 minutes, contact Microsoft Support. |
| `HEALTH_CHECK_START_UNKNOWN` | The start time from the first block isn't in this user profile (another user, or the first block didn't run). | Run the first block again as this user, then this block. |
| `HEALTH_CHECK_READ_ERROR` | The update environment couldn't be read, so nothing was checked. | Run this block again once in an elevated session on a machine of the instance. If it fails again, contact Microsoft Support with the message. |

### Step 4: Verify the validator now passes

After the health check finishes, confirm the previously failing validator is no longer in error. The first line of the output is the result:

```powershell
& {
    # -FullHealthCheckDetails returns every result, passing ones included; without it only failed results are returned
    $full = $true
    try {
        try {
            $environment = @(Get-SolutionUpdateEnvironment -FullHealthCheckDetails -ErrorAction Stop)[0]
        } catch [System.Management.Automation.ParameterBindingException] {
            $full = $false
            $environment = @(Get-SolutionUpdateEnvironment -ErrorAction Stop)[0]
        }
    } catch {
        "HEALTH_RESULT_READ_ERROR: $($_.Exception.Message)"
        return
    }
    if (-not $environment) {
        'HEALTH_RESULT_READ_ERROR: Get-SolutionUpdateEnvironment returned nothing'
        return
    }
    $results = @($environment.HealthCheckResult | Where-Object { $_ })
    if ($results.Count -eq 0 -and $full) {
        'HEALTH_RESULT_READ_ERROR: the update environment has no health check results'
        return
    }
    # Without -FullHealthCheckDetails an empty list means "no failed results" only if the health check succeeded
    if ($results.Count -eq 0 -and "$($environment.HealthState)" -ne 'Success') {
        "HEALTH_RESULT_NOT_VERIFIED: HealthState is $($environment.HealthState), but no health check results were returned"
        return
    }
    $exceptions = @($results | Where-Object { $_.Title -eq 'Environment Validator Exception' })
    $notSuccess = @($results | Where-Object { "$($_.Status)" -ne 'SUCCESS' })
    # Failed results with Severity INFORMATIONAL don't block an update
    $informational = @($notSuccess | Where-Object { "$($_.Severity)" -eq 'INFORMATIONAL' })
    $blocking = @($notSuccess | Where-Object { "$($_.Severity)" -ne 'INFORMATIONAL' })
    if ($exceptions.Count -gt 0) {
        "VALIDATOR_EXCEPTION_REMAINS: $($exceptions.Count) Environment Validator Exception result(s)"
    } elseif ($blocking.Count -eq 0 -and -not $full) {
        "HEALTH_CHECK_CLEAN: no failed health check results other than $($informational.Count) informational one(s) (this build returns only failed results)"
    } elseif ($blocking.Count -eq 0) {
        "HEALTH_CHECK_CLEAN: none of the $($results.Count) health check result(s) failed with Severity Critical or Warning ($($informational.Count) informational)"
    } else {
        "HEALTH_CHECK_ITEMS_NOT_SUCCESS: $($blocking.Count) of $($results.Count) result(s) failed with Severity Critical or Warning"
    }
    if ($blocking.Count -gt 0) {
        $blocking | Format-List Title, Status, Severity, Description, Remediation | Out-String
    }
    if ($informational.Count -gt 0) {
        'Informational results (these don''t block the update):'
        $informational | Format-List Title, Status, Severity, Description | Out-String
    }
}
```

| First line | Meaning | Next step |
|---|---|---|
| `HEALTH_CHECK_CLEAN` | No validator throws, and every result that isn't SUCCESS has Severity Informational. Informational results are listed but don't block the update. | The update can proceed. |
| `VALIDATOR_EXCEPTION_REMAINS` | A validator still throws. | Go back to Step 1 once to read its new exception. If the same exception remains after you fixed it, contact Microsoft Support. |
| `HEALTH_CHECK_ITEMS_NOT_SUCCESS` | No validator throws any more, but the listed results failed with Severity Critical or Warning. Each names its own remediation. A Critical result blocks the update, and a Warning result can. | Fix the listed results with their articles, then run Step 3 again. If the same results remain after one more run of Step 3, contact Microsoft Support with the output. |
| `HEALTH_RESULT_NOT_VERIFIED` | The health check did not succeed, but this build returned no results that show why, so the fix isn't verified. | Run Step 3 again. If this result remains after one more run of Step 3, contact Microsoft Support with the output. |
| `HEALTH_RESULT_READ_ERROR` | The results couldn't be read, so nothing was checked. | Run this block again once in an elevated session on a machine of the instance. If it fails again, contact Microsoft Support with the message. |

## Related Issues

- [Troubleshooting MSI Does Not Have Access To Subscription](Troubleshooting-MSI-Does-Not-Have-Access-To-Subscription.md) — common ArcIntegration exception that can trigger this bug
- [Known Issue: This module requires Az.Accounts version 5.3.0](Known-Issue-This-module-requires-Az-Accounts-version-5-3-0.md) — module version issues can cause validator exceptions
- [Update Troubleshooting (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/azure-local/update/update-troubleshooting) — general update readiness check troubleshooting
