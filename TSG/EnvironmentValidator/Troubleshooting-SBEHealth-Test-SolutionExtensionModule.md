# AzStackHci_SBEHealth_Test-SolutionExtensionModule

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_SBEHealth_Test-SolutionExtensionModule</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Display name</th>
    <td>Solution Builder Extension module health</td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-SolutionExtensionModule</code> (run with <code>Invoke-AzStackHciSBEHealthValidation</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>SBEHealth (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Critical</strong>: when the module cannot be validated the check fails and the operation (deployment or update) is blocked at SBE health validation.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Requirement</th>
    <td>The staged Solution Builder Extension (SBE) package must contain a valid, integrity-intact, correctly signed <code>SolutionExtension</code> module.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>Deployment and Update (SBE health validation), on solutions that ship a Solution Builder Extension.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td>Azure Local, version 23H2 and later.</td>
  </tr>
</table>

## Overview

A **Solution Builder Extension (SBE)** is the hardware partner (OEM) content that ships
alongside the Azure Local solution: drivers, firmware, and a partner **SolutionExtension**
PowerShell module that can contribute health tests during deployment and updates. This
validator checks that the staged SBE package contains a `SolutionExtension` module that can
be **validated** for health testing.

The check runs `Test-SolutionExtensionModule` against the SBE package path. It looks for the
module at `<SBE package>\Configuration\SolutionExtension`, runs an **SBE content integrity
check** (the staged content must match the SBE manifest), confirms the module is signed with a
valid partner certificate, and confirms it carries the `HealthServiceIntegration` tag. The
outcome is one of:

- **Validated (no result).** The module is present, intact, signed, and health-integration
  capable, so SBE health testing proceeds. The check writes no result of its own in this case.
  The results of the checks that run only after it validates show that it passed: the partner's
  own health results (named `SBEHealth_<test>`), or `Test-S2DFirmwareBinariesPresent` during an
  update. Two checks run before it, `Test-SBEPropertiesValid` and `Test-SBECredentialsValid`; if
  either fails, validation stops there and this check doesn't run.
- **SUCCESS (skipped).** There is no SBE, or the SBE does not implement health tests / does
  not carry the `HealthServiceIntegration` tag. This is a benign skip, not a failure.
- **FAILURE (Critical).** The module **could not be validated**: the staged SBE content
  failed its integrity check, the module is not correctly signed, or the SBE metadata expected
  for the installed SBE version could not be found. The detail reads *"The SolutionExtension
  module could not be validated"*.

A FAILURE blocks the operation at SBE health validation. This is almost always a problem with
the **staged SBE content** (corrupt, incomplete, hand-edited, or mismatched against the
manifest), not with the cluster hardware itself.

## Before you start: who should do this, and is it safe?

- **Who owns this.** This is a Solution Builder Extension / deployment task, owned by the
  person running the deployment or update together with the **hardware partner (OEM)** whose
  SBE is in use. It is **not** a generic Windows task and **not** a networking task, so do not
  route it to the network team.
- **Do not hand-edit the staged SBE content.** The integrity check compares the staged
  content against the SBE manifest, so editing, adding, or removing files under the SBE
  package will itself cause this check to fail. The fix is to re-stage the correct partner
  package, never to patch files inside it.
- **This is safe to investigate read-only.** Reading the validator result, the event log, and
  the integrity error report changes nothing. The remediation (re-staging the SBE and
  re-running the readiness check) is a normal deployment/update action.
- **It does not restart nodes or bounce running workloads.** This is a deployment/update
  validation gate, not a runtime operation. Reading the check and re-staging the SBE content do
  not restart cluster nodes or move running VMs. On an already-deployed cluster a failure blocks
  the in-progress update from proceeding, but it does not by itself disrupt running workloads.

## Where this failure appears

How this failure looks in each administrator tool. A `shown` row names the signal and where to find it, a `not-evident` row states the scoped check that found nothing, and an `absent` row is not characterized yet.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the node that ran the check, the Event ID 17205 query in this section (or `Get-SolutionUpdateEnvironment -FullHealthCheckDetails` after a system health check) returns `AzStackHci_SBEHealth_Test-SolutionExtensionModule_<node>` with `Status` `FAILURE` and `Detail` "The SolutionExtension module could not be validated. An exception occurred while validating the SolutionExtension module: SBE content integrity check failed. ...". |
| Azure portal | shown | In the Azure portal > your Azure Local instance > Settings > Updates, the system health check results list `SBE Test SolutionExtensionModule Health Check` as failed, with the detail "The SolutionExtension module could not be validated. An exception occurred while validating the SolutionExtension module: SBE content integrity check failed." The portal renders the update service's health check record; on a node, `Get-SolutionUpdateEnvironment -FullHealthCheckDetails` returns the same result. |
| Windows event logs | shown | Event Viewer > Applications and Services Logs > AzStackHciEnvironmentChecker (provider AzStackHciEnvironmentChecker/Telemetry), on the node that ran the check: Event ID 17205 at level Warning for the result, plus Event ID 17201 at level Error ("Invoke-AzStackHciSBEHealthValidation failed ... The SolutionExtension module could not be validated") and Event ID 17203 errors with the exception. Filter on `Name` = `AzStackHci_SBEHealth_Test-SolutionExtensionModule_<node>`: Event ID 17205 is written at level Warning for a failure and at level Information for a benign skip (`SUCCESS`). A module that is validated writes no result of its own, so no Event ID 17205 entry appears for it; step 4 shows how to confirm a pass. If you are not sure which node ran the check, check each one. |
| Cluster logs using Get-ClusterLog | not-evident | Not evident in the cluster logs: Get-ClusterLog for the period the failure was present contains no entry for it. Scope checked: `Get-ClusterLog` from every node for the period the failure is present. The check reads the SBE files on the infrastructure volume and writes an Environment Checker result; it doesn't change a cluster resource or write a failover clustering event, so the cluster log has nothing to record. |
| Windows Failover Cluster Manager | absent | Not characterized. |
| Windows Admin Center (standalone host) | shown | In Windows Admin Center, connect to the node that ran the check and open Events: the AzStackHciEnvironmentChecker log shows the Event ID 17201 error "Invoke-AzStackHciSBEHealthValidation failed ... The SolutionExtension module could not be validated" and the Event ID 17205 warning for the check. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | The system health check writes `HealthCheckResult.EnvironmentChecker.<timestamp>.json` to the infrastructure share's `Updates\HealthCheck\System` folder, listing `AzStackHci_SBEHealth_Test-SolutionExtensionModule_<node>` with the failure; the integrity check writes `SBEContentIntegrityErrors_<node>_<timestamp>.txt` next to the metadata of the SBE package it checked, naming the files that differ from the manifest. During an update that is the SBE in the update package on the infrastructure share, not the installed SBE in `$env:SBEInstalledMetadata`, so use the full path that the failure `Detail` names ("SBE content integrity check failed. See '<path>' for details."). |

The two subsections below show the most common ways to confirm it: the Azure portal and the node itself.

### In the Azure portal

When you deploy or update from the portal, the validation phase runs the Environment Checker
and surfaces failed checks on the cluster's **Updates** (or deployment **Validation**) view.
A failed `Test-SolutionExtensionModule` appears there in red, under the SBE health checks,
with the "could not be validated" detail.

### On the node

The Environment Checker writes each check result to the `AzStackHciEnvironmentChecker` event
log as the JSON body of an **Event ID 17205** entry, and to the cluster-wide
`HealthCheckResult.*.json` on the infrastructure share. Read this check's most recent result
on a node with:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    ForEach-Object { $_.Message | ConvertFrom-Json } |
    Where-Object { $_.Name -like '*Test-SolutionExtensionModule*' } |
    Select-Object -First 1 Name,
        @{n='Status';e={$r = $_; switch ("$($r.Status)") { '0' { 'SUCCESS' } '1' { 'FAILURE' } '2' { 'ERROR' } default { if ($r.AdditionalData.Status) { "$($r.AdditionalData.Status)" } else { "$($r.Status)" } } }}},
        @{n='Detail';e={$_.AdditionalData.Detail}}
```

In this JSON the top-level `Status` and `Severity` are numeric enums, and the top-level
`Description` is a generic check description. The query turns the numeric `Status` into its name
(`0` is `SUCCESS`, `1` is `FAILURE`), because that is the field the product keeps current, and
reads the message from `AdditionalData.Detail`. When the module cannot be validated, `Status` is
`FAILURE` and `Detail` reads *"The SolutionExtension module could not be validated ..."*.

When the failure is an **integrity** mismatch, the check also writes a detailed report next to
the SBE metadata, named `SBEContentIntegrityErrors_<NODE>_<timestamp>.txt`. The failure detail
points at that file and summarizes what it found (for example files with hash mismatches, or
extra or missing files). Read that report to see exactly which staged files diverged from the
manifest, which is the fastest way to tell a corrupt or hand-edited stage from an incomplete
one.

## Requirements

- The staged SBE package contains `Configuration\SolutionExtension\SolutionExtension.psd1` and
  `SolutionExtension.psm1`.
- The staged SBE content matches the SBE manifest (passes the content integrity check).
- The `SolutionExtension` module is signed with a valid partner (OEM) certificate.
- The SBE metadata for the installed SBE version is present and reachable.

## Troubleshooting Steps

### 1. Read the failure detail and classify it

Run the Event ID 17205 query above (or open the `HealthCheckResult.*.json`) and read the
`Detail`. Then classify the cause:

- **"SBE content integrity check failed"** (with a `SBEContentIntegrityErrors_*.txt` reference):
  the staged content does not match the manifest. Open the referenced report to see whether it
  is *hash mismatches* (files were changed or corrupted), *extra files* (content was added, for
  example a hand copied or partially extracted stage), or *missing files* (an incomplete stage).
- **"SolutionExtension content failed integrity check" after `Start-SolutionUpdate` for an update
  that includes a new SBE**, with a path under `SBE\Installed\Content` or `SBECache`: the update's
  health check can leave the `SBEStagedMetadata` machine environment variable pointing at the new
  SBE's metadata, so the SBE content being checked doesn't match it. Follow
  [SBE fails health check with content integrity issues](../SolutionExtension/HealthCheck-known-issues/SBE-HealthCheck-content-integrity-failure.md)
  instead of re-staging the package in step 2.
- **A certificate or module-load error:** the `SolutionExtension` module is present but is not
  correctly signed, or its manifest is malformed.
- **"could not find the SBE Metadata directory"** for an installed SBE version: the SBE is
  registered as installed but its staged metadata is missing.

### 2. Re-stage the correct partner SBE package

Do not patch the staged files. Replace the **whole** SBE package with the exact one your solution
expects from the hardware partner (OEM), staged through the same path the operation uses. Which
path depends on the operation:

- **During an update** (the SBE arrives as a solution update): when the update's readiness
  check fails like this, the update stays in `HealthCheckFailed`, and the check reads the SBE
  content that the update's preparation already extracted. Re-adding the SBE package doesn't
  replace that content and doesn't start preparation again, and for a combined Solution and SBE
  update the check reads the Solution update's own copy of the SBE. Contact Microsoft Support to
  re-stage the package, and give them the hardware partner's corrected package, the
  `SBEContentIntegrityErrors_*.txt` report, and the SBE version. Continue with step 3 once
  Support confirms that the corrected package is staged.
- **During deployment** (the SBE comes from your deployment media / source): replace the SBE
  content in that deployment source with the OEM-provided package.

In both cases, confirm the SBE version matches what the cluster expects and that the transfer
completed (no partial extraction, no added files). During deployment, if you did not stage this
SBE yourself (most customers do not; the deployment or partner engineer, or the OEM, does), hand
this off to them along with the `SBEContentIntegrityErrors_*.txt` report and the SBE version. For
the exact per-solution steps, see the Solution Builder Extension guidance under **Related**.

### 3. Record the rerun start time and re-run the check

Before you run the start-time block for a new failed update, check on every node whether
`sbe-rerun-update.txt` is still in `$env:LOCALAPPDATA` from an earlier incident whose fix you
already verified in step 4. If it is, remove it, and `sbe-rerun-start.txt` with it, as described
in [Clean up](#clean-up). Do this first: the clean-up also removes the start time, so cleaning up
after the start-time block would leave step 4 without one.

When the re-stage is complete (if someone else did it, once they confirm it's done), run this block
on every node right before you start the rerun, in the account you'll use for step 4. It records
the start time for step 4 and prints it. The file stays in place if you sign out or the node
restarts, so you can run step 4 from a new session.

**Changes:** writes one small file, `sbe-rerun-start.txt`, in your local application data folder
(`$env:LOCALAPPDATA`). Nothing else changes.

```powershell
$startFile = Join-Path $env:LOCALAPPDATA 'sbe-rerun-start.txt'
$rerunStart = (Get-Date).ToUniversalTime().ToString('o', [Globalization.CultureInfo]::InvariantCulture)
try {
    Set-Content -LiteralPath $startFile -Value $rerunStart -Encoding ASCII -ErrorAction Stop
    "SBE_RERUN_START_RECORDED: $rerunStart (UTC)"
}
catch {
    "SBE_RERUN_START_NOT_RECORDED: couldn't write $startFile ($($_.Exception.Message)). Make the file writable or delete it, then run this block again before you start the rerun."
}
```

| Result | Next step |
| --- | --- |
| `SBE_RERUN_START_RECORDED` | The start time is recorded on this node. When every node prints this, start the rerun below. |
| `SBE_RERUN_START_NOT_RECORDED` | Don't start the rerun yet: the file may still hold an older start time, and step 4 would read it. Follow the operator action below, then run this block again on this node. |

#### Fix: the start time wasn't recorded

**Operator action.** In a console or Remote Desktop session on each node that printed
`SBE_RERUN_START_NOT_RECORDED`, signed in with the same account, make `sbe-rerun-start.txt` in
`$env:LOCALAPPDATA` writable, or delete it, as the message says. Done when
the block above, run again on that node, prints `SBE_RERUN_START_RECORDED`.

#### Re-run the check

Re-run SBE health validation once. Start only one rerun, so step 4 can tie the results to it.

**During an update:** re-run the update's readiness check with the block below. Run it on the same
node and in the same account each time. It finds the solution update whose readiness check failed
(`State` `HealthCheckFailed`) and starts only when there is exactly one. It runs
`Start-SolutionUpdate -PrepareOnly` for that update, saves the update's ID with its `State` and
`HealthCheckDate` from before the rerun, and then checks its `State` every 30 seconds, for up to 120 minutes, until the readiness checks finish. If PowerShell
asks you to confirm, enter `Y`. When you run the block again, it can also rerun the update it saved
from `ReadyToInstall`, `DownloadFailed`, or `PreparationFailed`. If the block started a rerun of
that update and hasn't yet seen it finish, and the update is still running (`State` `Downloading`,
`Preparing`, or `HealthChecking`), the block waits for it instead of starting another run. If the
update has left those states, the block prints the rerun's result without starting another run, but
only when it shows the rerun ran: a `HealthCheckDate` later than the saved one, a `State` other than
the saved one, or the rerun seen in progress. Otherwise the update may still show its state from
before the rerun, so the block waits for the rerun, for up to 120 minutes. It doesn't
wait on any other run, including a run of the same update that it didn't start, and it starts
nothing while any update is installing (`State` `Installing`). Keep
`-PrepareOnly`: without it, the update installs once the checks pass.

Before every run of the block, including after `SBE_UPDATE_OTHER_RUNNING` and
`SBE_UPDATE_RERUN_NOT_FINISHED`, check the update you're fixing with
`Get-SolutionUpdate | Format-Table DisplayName, Version, State`. This changes nothing. If that update
shows `Ready`, don't run the block: another update's preparation cleared its preparation and the
content its readiness check reads, so the block can't rerun it, and the only update in
`HealthCheckFailed` may be a different one. Contact Microsoft Support with the list instead. The
block also starts nothing when the update it saved shows `Ready`, or when the only update in
`HealthCheckFailed` isn't the one it saved.

The rerun block saves the update's ID, so retries within one incident stay on the same update.
Don't remove the saved files while you're still fixing the update they saved.

**Changes:** starts the update's preparation and readiness checks again with `-PrepareOnly`, and
writes the update's ID, whether the block's rerun of it is still running, the update's `State` and
`HealthCheckDate` (UTC) from before the rerun, and whether the block saw the rerun in progress, to
`sbe-rerun-update.txt` next to `sbe-rerun-start.txt` in `$env:LOCALAPPDATA`. It installs nothing
and doesn't restart machines or move running VMs.

```powershell
& {
    $idFile = Join-Path $env:LOCALAPPDATA 'sbe-rerun-update.txt'
    try {
        $saved = @(Get-Content -LiteralPath $idFile -ErrorAction Stop)
    }
    catch [System.Management.Automation.ItemNotFoundException] {
        $saved = @()
    }
    catch {
        # A saved file that can't be read isn't the same as no saved update
        "SBE_UPDATE_SAVED_ID_UNREADABLE: couldn't read $idFile ($($_.Exception.Message)), so no rerun was started."
        return
    }
    $savedId = "$($saved | Select-Object -First 1)".Trim()
    # Line 2 is 'running' only between a successful start of this block's rerun and its result.
    # Lines 3 and 4 hold the update's HealthCheckDate (UTC) and State from before that start,
    # and line 5 is 'seen' once the block has seen the rerun in progress.
    $savedRunning = $saved.Count -gt 1 -and "$($saved[1])".Trim() -eq 'running'
    $hasBaseline = $saved.Count -gt 3
    $savedBefore = ''
    $savedInitial = ''
    if ($hasBaseline) { $savedBefore = "$($saved[2])".Trim(); $savedInitial = "$($saved[3])".Trim() }
    $savedSeen = $saved.Count -gt 4 -and "$($saved[4])".Trim() -eq 'seen'
    $culture = [Globalization.CultureInfo]::InvariantCulture
    $stamp = { param($d) if ($d -is [datetime]) { $d.ToUniversalTime().ToString('o', $culture) } elseif ($d) { "$d".Trim() } else { '' } }
    # True when the update's health check date is later than the one from before the rerun
    $isNewer = {
        param($d, $base)
        $now = & $stamp $d
        if (-not $now) { return $false }
        if (-not $base) { return $true }
        $a = [datetime]::MinValue
        $b = [datetime]::MinValue
        $style = [Globalization.DateTimeStyles]::RoundtripKind
        if ([datetime]::TryParse($now, $culture, $style, [ref]$a) -and [datetime]::TryParse($base, $culture, $style, [ref]$b)) { return $a.ToUniversalTime() -gt $b.ToUniversalTime() }
        $now -ne $base
    }
    $inProgress = 'Downloading', 'Preparing', 'HealthChecking'
    $all = @(Get-SolutionUpdate)
    $running = @($all | Where-Object { $inProgress -contains "$($_.State)" })
    # An installing update is never this block's rerun, so it always blocks a new one
    $installing = @($all | Where-Object { "$($_.State)" -eq 'Installing' })
    # The update this block saved, whatever its saved status
    $savedAny = $null
    if ($savedId) { $savedAny = @($all | Where-Object { "$($_.ResourceId)" -eq $savedId })[0] }
    $savedUpdate = $null
    if ($savedRunning) { $savedUpdate = @($all | Where-Object { "$($_.ResourceId)" -eq $savedId })[0] }
    # This block started a rerun earlier and stopped waiting before it saw the result
    $recover = $null -ne $savedUpdate -and @('ReadyToInstall', 'HealthCheckFailed', 'DownloadFailed', 'PreparationFailed') -contains "$($savedUpdate.State)"
    $candidates = @($all | Where-Object { "$($_.State)" -eq 'HealthCheckFailed' -or ($savedId -and "$($_.ResourceId)" -eq $savedId -and @('ReadyToInstall', 'DownloadFailed', 'PreparationFailed') -contains "$($_.State)") })
    $update = $null
    if ($recover) {
        $update = $savedUpdate
    } elseif ($savedAny -and "$($savedAny.State)" -eq 'Ready') {
        # Another update's preparation cleared this one's, so its readiness check can't be rerun
        "SBE_UPDATE_PREPARATION_CLEARED: $($savedAny.DisplayName) $($savedAny.Version) shows Ready, so no rerun was started."
    } elseif ($installing.Count -gt 0 -or ($running.Count -gt 0 -and -not ($running.Count -eq 1 -and $savedRunning -and "$($running[0].ResourceId)" -eq $savedId))) {
        'SBE_UPDATE_OTHER_RUNNING: another update run is in progress, so no rerun was started.'
    } elseif ($running.Count -eq 0 -and $candidates.Count -eq 1 -and $savedId -and "$($candidates[0].ResourceId)" -ne $savedId) {
        "SBE_UPDATE_NOT_SAVED_UPDATE: $($candidates[0].DisplayName) $($candidates[0].Version) is in HealthCheckFailed but isn't the update this block saved, so no rerun was started."
    } elseif ($running.Count -eq 0 -and $candidates.Count -eq 0) {
        'SBE_UPDATE_NOT_FOUND: no solution update is in HealthCheckFailed, so no rerun was started.'
    } elseif ($running.Count -eq 0 -and $candidates.Count -gt 1) {
        "SBE_UPDATE_MORE_THAN_ONE: $($candidates.Count) solution updates can be rerun, so no rerun was started."
    } elseif ($running.Count -eq 1) {
        $update = $running[0]
    } else {
        $update = $candidates[0]
    }
    if ($null -ne $update) {
        $id = "$($update.ResourceId)"
        $name = "$($update.DisplayName) $($update.Version)"
        if ($savedRunning -and $id -eq $savedId -and $hasBaseline) {
            $before = $savedBefore
            $initial = $savedInitial
            $sawRun = $savedSeen -or $inProgress -contains "$($update.State)"
        } else {
            $before = & $stamp $update.HealthCheckDate
            $initial = "$($update.State)"
            $sawRun = $inProgress -contains $initial
        }
        $persist = { param($status) $seen = ''; if ($sawRun) { $seen = 'seen' }; Set-Content -LiteralPath $idFile -Value @($id, $status, $before, $initial, $seen) -Encoding ASCII -ErrorAction SilentlyContinue }
        if (-not $recover -and -not $sawRun) {
            try {
                Set-Content -LiteralPath $idFile -Value @($id, 'done') -Encoding ASCII -ErrorAction Stop
                $null = $update | Start-SolutionUpdate -PrepareOnly -ErrorAction Stop
            }
            catch {
                "SBE_UPDATE_RERUN_NOT_STARTED: the rerun of $name didn't start ($($_.Exception.Message))."
                return
            }
            & $persist 'running'
        } elseif ($sawRun -and $savedRunning -and $id -eq $savedId -and $hasBaseline -and -not $savedSeen) {
            & $persist 'running'
        }
        $startedAt = Get-Date
        $current = $update
        $state = "$($update.State)"
        $ran = $false
        $result = $null
        # A recovery checks the update once before it waits
        $checkNow = $recover
        while (-not $result) {
            if (-not $checkNow) {
                if ((Get-Date) -ge $startedAt.AddMinutes(120)) { break }
                Start-Sleep -Seconds 30
                $current = @(Get-SolutionUpdate -Id $id)[0]
                if ($null -eq $current) { continue }
            }
            $checkNow = $false
            $state = "$($current.State)"
            if ($inProgress -contains $state) {
                if (-not $sawRun) { $sawRun = $true; & $persist 'running' }
                continue
            }
            # The update can still show the state and health check date it had before the rerun
            $ran = $sawRun -or ($initial -and $state -ne $initial) -or (& $isNewer $current.HealthCheckDate $before)
            if ($ran -and $state -eq 'ReadyToInstall') { $result = "SBE_UPDATE_CHECKS_PASSED: the readiness checks for $name passed." }
            elseif ($ran -and $state -eq 'HealthCheckFailed') { $result = "SBE_UPDATE_CHECKS_FAILED: the readiness checks for $name finished and failed." }
            elseif ($ran -and ($state -eq 'DownloadFailed' -or $state -eq 'PreparationFailed')) { $result = "SBE_UPDATE_PREPARATION_FAILED: $name shows $state, so the readiness checks didn't run." }
            elseif (-not $ran -and -not $recover -and (Get-Date) -gt $startedAt.AddMinutes(10)) { $result = "SBE_UPDATE_RERUN_NOT_STARTED: $name still shows $state 10 minutes later." }
        }
        if (-not $result) {
            if ($recover -and -not ($ran -or $sawRun)) {
                Set-Content -LiteralPath $idFile -Value @($id, 'done') -Encoding ASCII -ErrorAction SilentlyContinue
                "SBE_UPDATE_RERUN_NOT_CONFIRMED: $name still shows $state and the health check date from before the rerun after 120 minutes."
            } else {
                "SBE_UPDATE_RERUN_NOT_FINISHED: $name shows $state after 120 minutes."
            }
            return
        }
        Set-Content -LiteralPath $idFile -Value @($id, 'done') -Encoding ASCII -ErrorAction SilentlyContinue
        $result
        return
    }
    $all | Format-Table DisplayName, Version, State -AutoSize
}
```

The block prints one of these:

- `SBE_UPDATE_CHECKS_PASSED` or `SBE_UPDATE_CHECKS_FAILED`: your rerun finished. Go to step 4 to see
  whether the module check passed. `SBE_UPDATE_CHECKS_FAILED` can come from a different check, so
  step 4, not this result, tells you about the module.
- `SBE_UPDATE_RERUN_NOT_FINISHED`: the readiness checks are still running. Check the update you're
  fixing as described above the block, then run the block again. While
  your rerun is still running, the block waits for it; once it has finished, the block prints its
  result without starting another run.
- `SBE_UPDATE_RERUN_NOT_STARTED`: the rerun didn't start, and the text after the marker says what
  the block saw. Run the step 3 block again on the same nodes, then run this block again. The new
  start time keeps step 4 from counting anything written before it, such as a scheduled health
  check's results or a run that already finished, so this is still your one rerun.
- `SBE_UPDATE_RERUN_NOT_CONFIRMED`: the block started a rerun in an earlier session, but after 120
  minutes the update still shows the `State` and `HealthCheckDate` it had before that rerun, so
  nothing shows that the rerun ran. The block stops waiting for it. Run the step 3 block again on the
  same nodes, then run this block again; it starts a new rerun.
- `SBE_UPDATE_PREPARATION_FAILED`: preparation stopped before the readiness checks ran, so this
  rerun didn't check the module. Resolve that failure first (see **Update via PowerShell** under
  **Related**), then run both step 3 blocks again. The rerun block reruns the same update from
  `DownloadFailed` or `PreparationFailed`.
- `SBE_UPDATE_OTHER_RUNNING`: an update run that this block didn't start is in progress, for example
  a preparation started from the Azure portal, of this update or another one, or an update in
  `Installing`. The block started
  nothing and lists the solution updates and their `State`. Wait for that run to finish, check the
  update you're fixing as described above the block, then run both step 3 blocks again.
- `SBE_UPDATE_PREPARATION_CLEARED` or `SBE_UPDATE_NOT_SAVED_UPDATE`: the update this block saved shows
  `Ready`, or the only update in `HealthCheckFailed` isn't the one it saved, so a rerun wouldn't
  check the update you're fixing. The block started nothing and lists the solution updates and their
  `State`. If the saved update is from an earlier incident whose fix you already verified in step 4,
  remove the saved files as described in [Clean up](#clean-up), then run both step 3 blocks again.
  Otherwise, don't start a rerun by hand; contact Microsoft Support with the list.
- `SBE_UPDATE_SAVED_ID_UNREADABLE`: `sbe-rerun-update.txt` exists but couldn't be read, so the block
  can't tell which update it saved and started nothing. Restore read access to the file for the
  account you're using (for example, close any program that has it open, or fix its permissions),
  then run this block again. Don't delete the file while you're still fixing the update it saved.
- `SBE_UPDATE_NOT_FOUND` or `SBE_UPDATE_MORE_THAN_ONE`: the block started nothing and lists the
  solution updates and their `State`. The rerun needs exactly one update in `HealthCheckFailed`, or
  the update this block started before. Don't start a rerun by hand; contact Microsoft Support with
  the list.

After a `-PrepareOnly` run, start the update install from PowerShell, not the Azure portal (see
**Update via PowerShell** under **Related**). In the portal, **Try again** retries the readiness
checks and then resumes the update, which can restart machines, so don't use it for this rerun.

**During deployment:** re-run the deployment validation step (see the Azure Local deployment
troubleshooting guidance under **Related**). The rerun has finished when the validation step shows
its result.

Then confirm with step 4 that `Test-SolutionExtensionModule` no longer reports **FAILURE**. A
validated module writes no result of its own, and a benign skip writes **SUCCESS**.

### 4. Verify the fix

After your step 3 rerun finishes, and before you start another one, run this read-only block on
every node, in the same account that ran the step 3 start-time block. It reads the start time that step 3 recorded and reads the built-in
and partner SBE health results (Event ID 17205) written since then, so a result from an earlier
run can't count. It lists the results that show whether the module check ran and passed, and prints
one result line. If the start time wasn't recorded, it prints `SBE_NO_RERUN_START` and stops. If
the event log can't be read, it stops with the error instead of reporting a result.

```powershell
$startFile = Join-Path $env:LOCALAPPDATA 'sbe-rerun-start.txt'
$rerunStart = $null
try {
    $rerunStart = [datetime]::Parse((Get-Content -LiteralPath $startFile -ErrorAction Stop | Select-Object -First 1), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind)
}
catch {
    $rerunStart = $null
}
if (-not $rerunStart) {
    "SBE_NO_RERUN_START: $startFile is missing or unreadable. Run the block in step 3, re-run the check, and then run this block again."
} else {
    $xpath = "*[System[(EventID=17205) and TimeCreated[@SystemTime>='$($rerunStart.ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ss.fffZ', [Globalization.CultureInfo]::InvariantCulture))']]]"
    try {
        $events = @(Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath $xpath -ErrorAction Stop)
    }
    catch {
        if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $events = @() } else { throw }
    }
    # The numeric top-level Status is the one the product keeps current; AdditionalData.Status can be stale or missing
    $statusOf = { param($r) switch ("$($r.Status)") { '0' { 'SUCCESS' } '1' { 'FAILURE' } '2' { 'ERROR' } default { if ($r.AdditionalData.Status) { "$($r.AdditionalData.Status)" } else { "$($r.Status)" } } } }
    $sbeResults = @($events | ForEach-Object { $_.Message | ConvertFrom-Json } |
        Where-Object { $_.Name -like 'AzStackHci_SBEHealth_*' -or $_.Name -like 'SBEHealth_*' } |
        Select-Object Name, @{n='Status';e={& $statusOf $_}}, @{n='Detail';e={$_.AdditionalData.Detail}}, @{n='Run';e={"$($_.HealthCheckSource)"}})
    $module = @($sbeResults | Where-Object { $_.Name -like '*Test-SolutionExtensionModule*' })
    $before = @($sbeResults | Where-Object { $_.Name -like '*Test-SBEPropertiesValid*' -or $_.Name -like '*Test-SBECredentialsValid*' })
    $after = @($sbeResults | Where-Object { $_.Name -like 'SBEHealth_*' -or $_.Name -like '*Test-S2DFirmwareBinariesPresent*' -or $_.Name -like '*Copy-SBEContentLocalToNode*' -or $_.Name -like '*Test-SBEContentIntegrity*' -or $_.Name -like '*Import-SolutionExtensionModule*' -or $_.Name -like '*Get-SBEHealthCheckResult*' })
    $otherFailed = @($sbeResults | Where-Object { $_.Status -ne 'SUCCESS' -and $module -notcontains $_ -and $before -notcontains $_ -and $after -notcontains $_ })
    # Count only the SBE health runs' own IDs; earlier results can carry another validator's ID or partner text
    $runs = @($sbeResults | Where-Object { $_.Run -like '*\SBEHealth\*' } | Select-Object -ExpandProperty Run -Unique)
    if ($sbeResults.Count -eq 0) {
        'SBE_NO_RESULTS_YET: no SBE health result on this node since the start time.'
    } elseif (@($module | Where-Object { $_.Status -ne 'SUCCESS' }).Count -gt 0) {
        'SBE_MODULE_STILL_FAILING: Test-SolutionExtensionModule still reports a failure.'
    } elseif (@($before | Where-Object { $_.Status -ne 'SUCCESS' }).Count -gt 0) {
        'SBE_MODULE_NOT_CHECKED: an earlier SBE check failed, so Test-SolutionExtensionModule did not run.'
    } elseif ($runs.Count -gt 1) {
        "SBE_MORE_THAN_ONE_RUN: results from $($runs.Count) SBE health runs since the start time and no failure, so they can't be tied to your rerun."
    } elseif ($module.Count -gt 0) {
        'SBE_MODULE_SKIPPED: Test-SolutionExtensionModule skipped health testing, which is not a failure.'
    } elseif ($after.Count -gt 0) {
        'SBE_MODULE_VALIDATED: checks that run only after the module validates wrote results.'
    } else {
        'SBE_MODULE_RESULT_NOT_FOUND: no result from Test-SolutionExtensionModule or from a check that runs after it.'
    }
    "SBE health results since $($rerunStart.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC: $($sbeResults.Count)"
    @($before + $module + $after + $otherFailed) | Format-List Name, Status, Detail
}
```

Your rerun has finished when, during an update, the step 3 block printed `SBE_UPDATE_CHECKS_PASSED`
or `SBE_UPDATE_CHECKS_FAILED`. During deployment, it has finished when the validation step
shows its result.
The fix worked when your own rerun has finished and the block prints `SBE_MODULE_VALIDATED` or
`SBE_MODULE_SKIPPED`, and no node prints `SBE_MODULE_STILL_FAILING`. A validated module writes no
`Test-SolutionExtensionModule` result, so the block looks for results from the checks that run only
after it validates: the partner's `SBEHealth_*` results, `Test-S2DFirmwareBinariesPresent` during
an update, and the later SBE content steps. The block reads each result's top-level `Status`, the
field the product keeps current; partner results have no other status field. The list also shows any other SBE health result that isn't
`SUCCESS`; a failure there belongs to that check, not to this one. The other result lines:

- `SBE_MODULE_STILL_FAILING`: the module still can't be validated in at least one SBE health run
  since the start time. Go back to step 1 with the new `Detail`.
- `SBE_MODULE_NOT_CHECKED`: `Test-SBEPropertiesValid` or `Test-SBECredentialsValid` failed, so the
  module check didn't run. Fix that check first (see **Related**), then repeat step 3: run its block
  again right before you re-run the check, and re-run it once. You don't need to re-stage the
  package.
- `SBE_MORE_THAN_ONE_RUN`: more than one SBE health run, such as the scheduled daily health check,
  wrote results in the same window, and none of them failed the module, properties, or credentials
  check. A scheduled run checks the installed SBE, not the one you re-staged, so its results don't
  show that your rerun passed. For your next rerun, run the start-time block in step 3 again, then
  start the rerun as in step 3: during an update, run the rerun block again (it reruns the same
  update, also from `ReadyToInstall`); during deployment, re-run the deployment validation step.
- `SBE_NO_RESULTS_YET` or `SBE_MODULE_RESULT_NOT_FOUND` while your rerun is still running: it hasn't
  written its results yet. Wait for it to finish and run the block again.
- `SBE_NO_RESULTS_YET` after your rerun has finished: this node didn't run the check. The results
  of another node show whether the module check passed.
- `SBE_MODULE_RESULT_NOT_FOUND` after your rerun has finished, or no node shows a result: see
  [When to escalate](#when-to-escalate).

Also confirm that no new `SBEContentIntegrityErrors_*.txt` is written on the next run. In the
portal, the SBE health check clears from red on the next validation pass.

#### Clean up

After the fix worked, run this block on every node where you ran the step 3 blocks, in the same
account. It removes the files step 3 saved for this incident, so a later failed update starts from
a clean state instead of being refused as `SBE_UPDATE_NOT_SAVED_UPDATE`.

**Changes:** deletes `sbe-rerun-start.txt` and `sbe-rerun-update.txt` from `$env:LOCALAPPDATA` if
they exist. Nothing else changes.

```powershell
foreach ($name in 'sbe-rerun-start.txt', 'sbe-rerun-update.txt') {
    $file = Join-Path $env:LOCALAPPDATA $name
    if (Test-Path -LiteralPath $file) {
        try {
            Remove-Item -LiteralPath $file -Force -ErrorAction Stop
            "SBE_RERUN_FILE_REMOVED: $file"
        }
        catch {
            "SBE_RERUN_FILE_NOT_REMOVED: couldn't delete $file ($($_.Exception.Message)). Delete it by hand."
        }
    } else {
        "SBE_RERUN_FILE_ABSENT: $file"
    }
}
```

Done when each file prints `SBE_RERUN_FILE_REMOVED` or `SBE_RERUN_FILE_ABSENT`.

## When to escalate

- The **OEM-provided** SBE package fails the integrity check even after a clean re-stage from
  the partner source. That points at a bad partner package rather than a staging problem;
  escalate to the hardware partner (OEM) with the `SBEContentIntegrityErrors_*.txt` report and
  the SBE version. The package the OEM returns must satisfy all three of the module's validation
  requirements, which the OEM can confirm before handing it back: its content matches the SBE
  manifest (passes the integrity check), the `SolutionExtension` module is signed with a valid
  partner (OEM) certificate, and the module manifest (`SolutionExtension.psd1`) declares the
  `HealthServiceIntegration` tag.
- The module is present and intact but fails certificate validation. That is a partner signing
  issue; escalate to the OEM.
- The sibling SBE health checks also fail (see **Related**), which can indicate a broader SBE
  configuration or credential problem rather than a content-integrity one.
- A rerun finishes, but the verify block in step 4 prints `SBE_NO_RESULTS_YET` on every node, or
  `SBE_MODULE_RESULT_NOT_FOUND`. Include the rerun's own result (the update readiness check or the
  deployment validation step) and the output of the step 4 block from each node.

## Related

- **Rerun a deployment / update after fixing prerequisites** (Azure Local deployment
  troubleshooting): https://learn.microsoft.com/azure/azure-local/manage/troubleshoot-deployment#restart-the-deployment-via-azure-portal
- Sibling SBE health checks that validate other parts of the same SBE:
  `Test-SBEPropertiesValid` (partner property values match the SBE manifest; remediated with
  `Set-SolutionExtensionProperty`) and `Test-SBECredentialsValid` (SBE credentials in the secret
  store match the SBE manifest).
- **Update via PowerShell** (re-running the update readiness check with `-PrepareOnly`, and
  starting the install afterward):
  https://learn.microsoft.com/azure/azure-local/update/update-via-powershell-23h2#step-4-recommended-predownload-and-check-update-readiness
- **Solution Builder Extension** overview and partner content:
  https://learn.microsoft.com/azure/azure-local/update/solution-builder-extension
