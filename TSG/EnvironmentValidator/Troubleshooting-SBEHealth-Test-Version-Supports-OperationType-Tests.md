# AzStackHci_SBEHealth_Test-Version-Supports-OperationType-Tests

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_SBEHealth_Test-Version-Supports-&lt;OperationType&gt;-Tests</strong> (for example <code>Test-Version-Supports-PreUpdate-Tests</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Display name</th>
    <td>Solution Builder Extension version supports the operation-type health tests ("Validate SBE Version supports &lt;OperationType&gt; type tests")</td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-Version-Supports-&lt;OperationType&gt;-Tests</code> (an SBE health check emitted during pre-update validation; <code>&lt;OperationType&gt;</code> is the operation, e.g. <code>PreUpdate</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>SBEHealth (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Informational</strong>: the check always reports SUCCESS. It is a <strong>notice that SBE health tests were skipped</strong> because the installed Solution Builder Extension is older than the minimum supported version. It does not block the update, but the SBE health checks will not run until you update the SBE.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Requirement</th>
    <td>To run the Solution Builder Extension (SBE) health tests for an operation, the installed/staged SBE must be version <strong>4.1.x.x or later</strong>. An older SBE causes the health tests to be skipped.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>Pre-update SBE health validation (update readiness), on solutions that ship a Solution Builder Extension.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td>Azure Local, version 23H2 and later.</td>
  </tr>
</table>

## Quick fix

If you just want the short version: this is **not a failure**. The check reports SUCCESS, and its
detail says *"Skipping tests. SBE ... type Health Checks are only supported with version 4.1.x.x or
later"*. It means the installed Solution Builder Extension (SBE) is **older than 4.1**, so the SBE
health checks were **skipped** for this operation. To make those health checks actually run, **update
the SBE to version 4.1.x.x or later**, then re-run the pre-update health check. You can proceed with the
update without fixing this (it does not block), but the trade-off is that the SBE's own health checks
stay skipped (reduced update-safety coverage) until the SBE is updated, which is often an OEM
dependency, so weigh "proceed now" against "wait for the updated SBE". Full detail and how to verify
are below.

## Overview

A **Solution Builder Extension (SBE)** is the hardware partner (OEM) content (drivers, firmware, and a
partner PowerShell module) that ships alongside the Azure Local solution. The SBE can contribute its own
health tests that run during pre-update validation, but only **version 4.1.x.x or later** (that is,
version 4.1 or newer) implements those health tests.

During pre-update validation this check compares the installed/staged SBE version against that minimum.
The comparison is a .NET version compare (`[System.Version]`) against `4.1`, so `4.1` and `4.1.0.0` are
supported, while `4.0.9.9` is not (the rule is "version is at least 4.1"); a non-numeric / malformed
version simply falls through and the tests proceed. There are two outcomes:

- **SBE is 4.1.x.x or later:** the check does not emit a result, and the SBE health tests run
  normally. You will not see this check.
- **SBE is older than 4.1.x.x:** the check emits a **SUCCESS** result named
  `Test-Version-Supports-<OperationType>-Tests` whose detail reads *"Skipping tests. SBE
  '<OperationType>' type Health Checks are only supported with version 4.1.x.x or later (SBE version
  was ...)"*. The SBE health tests are then **skipped** for this operation.

`<OperationType>` in the check name is the operation being validated, so the concrete on-box names you
will see are `Test-Version-Supports-PreUpdate-Tests` (and, on some builds,
`Test-Version-Supports-PreUpdateJIT-Tests`). This check is **Informational** and always SUCCESS: it
never fails or blocks the update. It is a heads-up that the SBE is too old for its health tests to run,
so you can update the SBE to get that coverage.

## Before you start: who should do this, and is it safe?

- **Who owns this.** This is a Solution Builder Extension / update task, owned by the person running
  the update together with the **hardware partner (OEM)** who provides the SBE. It is **not** a generic
  Windows task and **not** a networking task.
- **This is safe to investigate read-only.** Reading the check result, the event log, and the installed
  SBE version changes nothing.
- **It does not restart nodes or bounce running workloads.** This is a pre-update validation notice, not
  a runtime operation. Reading it and updating the SBE do not restart cluster nodes or move running VMs.
- **You do not have to act immediately.** Because the check is Informational and never blocks, you can
  proceed with the operation; the trade-off is that the SBE's own health tests are skipped until the SBE
  is updated to 4.1.x.x or later.

## Where this failure appears

You can see this notice in two places, the Azure portal and the node itself.

### In the Azure portal

When you run update readiness (or update validation) from the portal, the validation phase runs the
Environment Checker and surfaces SBE health results on the cluster's **Updates** view. A
`Test-Version-Supports-<OperationType>-Tests` result appears there under the SBE health checks with the
"Skipping tests ... only supported with version 4.1.x.x or later" detail.

### On the node

The Environment Checker writes each check result to the `AzStackHciEnvironmentChecker` event log as the
JSON body of an **Event ID 17205** entry, and to the cluster-wide `HealthCheckResult.*.json` on the
infrastructure share. Read this check's most recent result on a node with:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    ForEach-Object {
        $r = $_.Message | ConvertFrom-Json
        $r | Add-Member -NotePropertyName Time -NotePropertyValue $_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture) -PassThru
    } |
    Where-Object { $_.Name -like '*Test-Version-Supports*' } |
    Select-Object -First 1 Name, Time,
        @{n='Status';e={$_.AdditionalData.Status}},
        @{n='Detail';e={$_.AdditionalData.Detail}}
```

The `Name` on the node carries a domain prefix (`AzStackHci_SBEHealth_`), the operation type, and can
carry a node suffix, so the query uses `-like '*Test-Version-Supports*'` (leading and trailing wildcard)
to match it. In this JSON the human-readable status and message live under `AdditionalData` (the
top-level `Status` and `Severity` are numeric enums, and the top-level `Description` is a generic check
description), which is why the query projects `AdditionalData.Status` and `AdditionalData.Detail`. The
`AdditionalData.Status` is `SUCCESS` (this check never fails), and the `AdditionalData.Detail` names the
too-old SBE version and says *"only supported with version 4.1.x.x or later"*.

`Time` is when the result was written, in UTC. The notice stays in the event log after the SBE is
updated, because a new enough SBE writes no result for this check that would replace it. So a notice
from before your last SBE update or health check run doesn't show the current state; step 4 reads
only the results of the latest run.

When collecting this remotely, do not chase the `SUCCESS` status as a failure: this check is
SUCCESS-only, and there is no positive result once the SBE is new enough, so the **expected "fixed"
signal is the absence of this result** (the skip-notice stops appearing and the SBE health checks
report their own results instead).

## Troubleshooting Steps

### 1. Read the notice and the installed SBE version

Run the Event ID 17205 query above (or open the `HealthCheckResult.*.json`) and read the
`AdditionalData.Detail`. It states the SBE version the check saw and that 4.1.x.x or later is required.
Confirm the installed SBE version directly on the node:

```powershell
[pscustomobject]@{
    SBEInstalledMetadata = [System.Environment]::GetEnvironmentVariable('SBEInstalledMetadata','Machine')
    SBEInstallVersion    = [System.Environment]::GetEnvironmentVariable('SBEInstallVersion','Machine')
    SBEStageVersion      = [System.Environment]::GetEnvironmentVariable('SBEStageVersion','Machine')
}
```

If the version shown is earlier than `4.1`, that is why the SBE health tests are being skipped.

### 2. Update the Solution Builder Extension to 4.1.x.x or later

The remediation is to move the cluster onto an SBE that is version 4.1.x.x or later. Obtain the updated
SBE from your hardware partner (OEM) and add it through the same Azure Local update / Solution Builder
Extension flow you use to apply an SBE update, so the installed/staged SBE version becomes 4.1.x.x or
later. If your OEM does not yet publish a 4.1.x.x or later SBE for this hardware, the SBE health tests
remain skipped until they do; that is an OEM dependency, not a cluster fault. See the Solution Builder
Extension guidance under **Related** for the per-solution steps.

### 3. Re-run the pre-update check

Re-run the same pre-update / system health check that surfaced this notice so it re-evaluates the SBE
version. First, record when you start the re-run, so step 4 reads only the results of this run. The
results are written on the node that runs the health check, which may not be the node you're signed in
to, so run this block on every node of the cluster, right before you start the re-run, whether you start
it here or from the portal. It replaces any start time an earlier attempt left on the node.

**Changes:** creates the folder `AzureLocal-SBEVersionSupportsCheck` under `$env:ProgramData` with one
file, `rerun-start.txt`, that holds the current time. Nothing else changes. Step 5 removes it.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $folder = Join-Path $env:ProgramData 'AzureLocal-SBEVersionSupportsCheck'
    $file = Join-Path $folder 'rerun-start.txt'
    New-Item -ItemType Directory -Path $folder -Force | Out-Null
    $start = (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture)
    Set-Content -LiteralPath $file -Value $start -Encoding ASCII
    # Read it back, so an old time that couldn't be replaced is never taken for this run's start.
    if ((Get-Content -LiteralPath $file -Raw).Trim() -ne $start) { throw "The start time wasn't saved to $file." }
    Write-Output "SBE_RERUN_START_RECORDED: $start"
}
```

It prints `SBE_RERUN_START_RECORDED` only after the time is saved. If it prints an error on any node instead, don't start the re-run: fix the error (for example, run PowerShell as an administrator) and run the block again on that node.

When every node has printed `SBE_RERUN_START_RECORDED`, start the re-run. On one node, trigger a fresh system health check with `Invoke-SolutionUpdatePrecheck
-SystemHealth`. (Running update readiness again from the cluster's **Updates** page in the Azure portal starts the same check.)

**Changes:** starts a system health check. It changes no configuration.

```powershell
# Trigger a fresh system health check (this re-runs the SBE health checks)
Invoke-SolutionUpdatePrecheck -SystemHealth
```

The command returns as soon as the health check starts. The health check takes a while to finish; step 4 checks when it
has finished.

The `-SystemHealth` switch is what actually re-runs the health checks (a bare
`Invoke-SolutionUpdatePrecheck` does not re-run them).

### 4. Verify the fix

The health check takes a while to finish. Wait until it finishes, then run this check on the node where
you started the re-run. It reads only the SBE health results written since the time step 3 recorded, so an
older skip notice doesn't count. The health check writes its built-in SBE results first, then runs the
hardware partner's health tests, which can take 30 minutes or more, and writes their results at the end.
So the check also reads whether the health check has finished since step 3. It changes nothing:

```powershell
& {
    $file = Join-Path $env:ProgramData 'AzureLocal-SBEVersionSupportsCheck\rerun-start.txt'
    if (-not (Test-Path -LiteralPath $file)) {
        Write-Output 'SBE_RERUN_START_MISSING'
        return
    }
    $start = [datetime]::Parse((Get-Content -LiteralPath $file -Raw).Trim(), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind).ToUniversalTime()
    $since = $start.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', [Globalization.CultureInfo]::InvariantCulture)
    $state = "$((Get-SolutionUpdateEnvironment -ErrorAction Stop).HealthState)"
    if ($state -eq 'InProgress') {
        Write-Output 'SBE_RERUN_IN_PROGRESS'
        return
    }
    try {
        $events = @(Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath "*[System[(EventID=17205) and TimeCreated[@SystemTime>='$since']]]" -ErrorAction Stop)
    } catch {
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') { throw }
        $events = @()
    }
    # Every SBE health result has the result type SBEHealth, whatever its name.
    $results = @($events | ForEach-Object { $_.Message | ConvertFrom-Json } |
        Where-Object { "$($_.TargetResourceType)" -eq 'SBEHealth' -or "$($_.Name)" -like '*SBEHealth*' })
    $notices = @($results | Where-Object { "$($_.Name)" -like '*Test-Version-Supports*' })
    # The built-in checks are named AzStackHci_SBEHealth_*; the partner names its own results.
    $partner = @($results | Where-Object { "$($_.Name)" -notlike 'AzStackHci_SBEHealth_*' })
    $show = @()
    if ($notices.Count -gt 0) {
        Write-Output 'SKIP_NOTICE_STILL_PRESENT'
        $show = @($notices | Select-Object -First 1)
    } elseif ($partner.Count -gt 0) {
        Write-Output "SBE_HEALTH_TESTS_RAN: $($partner.Count) partner health results since $since, no skip notice"
    } elseif ($results.Count -gt 0) {
        # Finished means a health check completed after step 3: the system health check, or an update's readiness check.
        $finished = @(@((Get-SolutionUpdateEnvironment -ErrorAction Stop).HealthCheckDate) |
            Where-Object { $_ -and ([datetime]$_).ToUniversalTime() -ge $start }).Count -gt 0
        if (-not $finished) {
            try {
                $finished = @(Get-SolutionUpdate -ErrorAction Stop | ForEach-Object { $_.HealthCheckDate } |
                    Where-Object { $_ -and ([datetime]$_).ToUniversalTime() -ge $start }).Count -gt 0
            } catch {
                # The update list isn't available right now; treat the run as not finished.
                $finished = $false
            }
        }
        if ($finished) {
            Write-Output "SBE_PARTNER_TESTS_NOT_RUN: $since"
        } else {
            Write-Output "SBE_PARTNER_TESTS_PENDING: $since"
        }
        $show = $results
    } else {
        Write-Output "SBE_NO_RESULTS_SINCE_RERUN: $since"
    }
    foreach ($r in $show) {
        $status = switch ("$($r.Status)") { '0' { 'SUCCESS' } '1' { 'FAILURE' } '2' { 'ERROR' } default { "$($r.Status)" } }
        Write-Output "  $($r.Name): $status. $($r.AdditionalData.Detail)"
    }
}
```

| Result | What to do |
|---|---|
| `SBE_HEALTH_TESTS_RAN` | Fixed. The partner's own SBE health tests ran and no skip notice was written. Confirm the installed SBE version from step 1 shows `4.1` or later, then go to step 5. |
| `SBE_RERUN_IN_PROGRESS` or `SBE_NO_RESULTS_SINCE_RERUN` | The health check hasn't finished or hasn't written SBE results on this node yet. Run the check again every 10 minutes, up to 6 times. The results are on the node that ran the health check, so also run it on the other nodes. If no node prints another result after the last time, contact Microsoft Support. |
| `SBE_PARTNER_TESTS_PENDING` | Only the built-in SBE checks have written results so far, and no health check has finished since step 3, so the partner's health tests may still be running. This isn't a final result. Run the check again every 10 minutes, up to 12 times. If it still prints `SBE_PARTNER_TESTS_PENDING` after the last time, contact Microsoft Support. |
| `SBE_PARTNER_TESTS_NOT_RUN` | A health check finished after step 3, and only the built-in SBE checks that run before the partner's tests wrote results, so the partner's health tests didn't run and the fix isn't shown. The lines after it list those results. If one is a `FAILURE`, follow its troubleshooting guide under **Related**. If they all report `SUCCESS`, for example a skip because the SBE doesn't provide health tests, contact your hardware partner (OEM). Don't treat this as fixed. |
| `SKIP_NOTICE_STILL_PRESENT` | The re-run wrote the skip notice again. If step 1 still shows a version older than `4.1`, finish step 2. If it shows `4.1` or later, see **When to escalate**. |
| `SBE_RERUN_START_MISSING` | Step 3's start time isn't recorded on this node. Run the step 3 record block on every node, re-run the health check, then run this check again. |

If you re-ran with `-SystemHealth`, also confirm the overall result with `Get-SolutionUpdateEnvironment |
Format-List HealthState, HealthCheckDate`.

### 5. Clean up

When you're done with this article, whatever the result (fixed, escalated, or stopped), run this on
every node. A start time left on a node would let a later use of this article count results from before
that later fix.

**Changes:** removes the `AzureLocal-SBEVersionSupportsCheck` folder that step 3 created under
`$env:ProgramData`, if it's there. Nothing else changes.

```powershell
& {
    $folder = Join-Path $env:ProgramData 'AzureLocal-SBEVersionSupportsCheck'
    if (Test-Path -LiteralPath $folder) { Remove-Item -LiteralPath $folder -Recurse -Force -ErrorAction Stop }
    if (Test-Path -LiteralPath $folder) { throw "The folder $folder is still there." }
    Write-Output 'SBE_CHECK_FOLDER_REMOVED'
}
```

It prints `SBE_CHECK_FOLDER_REMOVED` when the folder is gone from that node.

## When to escalate

When you escalate, also run step 5 on every node once you're done with this article.

- The installed SBE is already reported as 4.1.x.x or later, but step 4 prints `SKIP_NOTICE_STILL_PRESENT`. That is a
  version-detection inconsistency; escalate with the Event ID 17205 detail and the installed SBE version
  values from step 1.
- Your hardware partner (OEM) does not provide a 4.1.x.x or later SBE for this hardware. That is an OEM
  dependency; engage the OEM to obtain a supported SBE version. Until then the SBE health tests remain
  skipped (the update itself is not blocked by this check).
- The sibling SBE health checks also report problems (see **Related**), which can indicate a broader SBE
  configuration issue rather than just an old version.

## Related

- **Rerun a deployment / update after fixing prerequisites** (Azure Local deployment troubleshooting):
  https://learn.microsoft.com/azure/azure-local/manage/troubleshoot-deployment#restart-the-deployment-via-azure-portal
- **Solution Builder Extension** overview and partner content:
  https://learn.microsoft.com/azure/azure-local/update/solution-builder-extension
- Sibling SBE health checks that validate other parts of the same SBE:
  `Test-Installed-SBE-Env-Vars` (the installed-SBE environment variables are consistent),
  `Test-Endpoint-Connectivity` (the node can reach the SBE manifest endpoint),
  `Test-Endpoint-Matches-ModelSKU` (the SBE manifest lists this hardware model and SKU), and
  `Test-SolutionExtensionModule` (the staged SBE `SolutionExtension` module is present, integrity-intact,
  and signed).
