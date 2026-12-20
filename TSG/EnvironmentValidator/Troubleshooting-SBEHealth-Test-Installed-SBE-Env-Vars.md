# AzStackHci_SBEHealth_Test-Installed-SBE-Env-Vars

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_SBEHealth_Test-Installed-SBE-Env-Vars</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Display name</th>
    <td>Installed Solution Builder Extension environment variables consistency ("Validate Installed SBE Env Vars")</td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-Installed-SBE-Env-Vars</code> (an SBE health check emitted during pre-update validation)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>SBEHealth (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Warning</strong>: the check flags an inconsistent installed-SBE state so you can reconcile it. It does not fail the check or block the operation, but the mismatch should be cleared before the next update.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Requirement</th>
    <td>The machine environment variables that record the installed Solution Builder Extension (<code>SBEInstalledContent</code> and <code>SBEInstalledMetadata</code>), together with the SBE version read from <code>oemMetadata.xml</code>, must be internally consistent: either a complete installed SBE (both set and a version resolves), or no SBE (the version is <code>1.0</code>).</td>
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

If you just want the short version: this warning means the machine environment variables
that record the **installed** Solution Builder Extension (SBE) are in a half-set,
mismatched state on this node, usually left behind by an interrupted or partial SBE
update. Reconcile it by re-running the Solution Builder Extension update to completion so
the platform re-populates those variables consistently (**"Update to latest available
Solution Builder Extension to restore consistent SBE state"**), then re-run the pre-update
check. Full detail and how to verify the fix are below.

## Overview

A **Solution Builder Extension (SBE)** is the hardware partner (OEM) content that ships
alongside the Azure Local solution: drivers, firmware, and a partner module that can
contribute health tests during deployment and updates. When an SBE is installed, the
platform records where it lives on the node in two **machine environment variables**:

- `SBEInstalledContent`: the path to the installed SBE content.
- `SBEInstalledMetadata`: the path to the installed SBE metadata (which contains
  `oemMetadata.xml`, the file the SBE **version** is read from).

During **pre-update** validation, the SBE health check reads those two variables and the
derived version, and reports the installed-SBE state as one of three outcomes:

- **Installed (SUCCESS).** Both variables are set and a version resolves. The version is read
  from `oemMetadata.xml` under the metadata path; it is `1.0` when that file is absent. The
  detail reads *"Detected SBE `<version>` is installed."*
- **No SBE (SUCCESS).** Otherwise, the version is `1.0`: neither variable is set, or the
  metadata path has no `oemMetadata.xml` (or one that gives version `1.0`). A content path set
  with no metadata path is also reported this way. There is no installed SBE, which is a valid
  state; SBE health checks are simply skipped. The detail reads *"No SBE installed."*
- **Inconsistent (WARNING).** Anything else: the metadata path gives a version other than `1.0`
  while the content path is unset, or `oemMetadata.xml` exists but has no version. The detail reads *"Inconsistent
  SBE ENV vars!!"* and lists the content path, metadata path, and version it saw. The
  remediation is *"Update to latest available Solution Builder Extension to restore
  consistent SBE state."*

Only the **Inconsistent** outcome is actionable, and it is a **Warning**, not a hard
failure: the check does not block the deployment or update. It is an early guard. An
inconsistent installed-SBE state most often comes from an SBE stage or update that was
interrupted or only partially applied, leaving one variable updated and the other stale. If
that mismatch is carried into the next update it can cause downstream "new plus old" SBE
path problems, so the check surfaces it now so you can reconcile it first.

## Before you start: who should do this, and is it safe?

- **Who owns this.** This is a Solution Builder Extension / update task, owned by the person
  running the update, together with the **hardware partner (OEM)** whose SBE is in use if
  the SBE itself needs to be re-staged. It is **not** a generic Windows task and **not** a
  networking task, so do not route it to the network team.
- **This is safe to investigate read-only.** Reading the check result, the event log, and
  the two environment variables changes nothing.
- **It does not restart nodes or bounce running workloads.** This is a pre-update validation
  signal, not a runtime operation. Reading the check and re-running the SBE update do not
  restart cluster nodes or move running VMs.
- **Do not hand-edit these environment variables to "make the warning go away."** They are
  meant to be a faithful record of the installed SBE. Set them by hand and you can hide a
  real half-staged SBE and cause a later update to run against the wrong content. The
  supported fix is to reconcile the installed SBE itself (re-run the SBE update), which sets
  the variables correctly as a side effect.

## Where this failure appears

You can see this warning in two places, the Azure portal and the node itself.

### In the Azure portal

When you run update readiness (or update validation) from the portal, the validation phase
runs the Environment Checker and surfaces SBE health results on the cluster's **Updates**
view. An inconsistent `Test-Installed-SBE-Env-Vars` appears there as a warning under the SBE
health checks, with the "Inconsistent SBE ENV vars" detail.

### On the node

The Environment Checker writes each check result to the `AzStackHciEnvironmentChecker` event
log as the JSON body of an **Event ID 17205** entry, and to the cluster-wide
`HealthCheckResult.*.json` on the infrastructure share. Read this check's most recent result
on a node with:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath '*[System[(EventID=17205)]]' -MaxEvents 2000 |
    ForEach-Object { $_.Message | ConvertFrom-Json } |
    Where-Object { $_.Name -like '*Test-Installed-SBE-Env-Vars*' } |
    Select-Object -First 1 Name,
        @{n='Status';e={$_.AdditionalData.Status}},
        Severity,
        @{n='Detail';e={$_.AdditionalData.Detail}}
```

The `Name` on the node carries a domain prefix (`AzStackHci_SBEHealth_`) and can carry a node
suffix, so the query uses `-like '*Test-Installed-SBE-Env-Vars*'` (leading and trailing
wildcard) to match it. In this JSON the human-readable status and message live under
`AdditionalData` (the top-level `Status` and `Severity` are numeric enums, and the top-level
`Description` is a generic check description). This check keeps `AdditionalData.Status` =
`SUCCESS` even when the state is inconsistent, flagging the problem through the numeric `Severity`
(a non-zero Warning value) and the detail, so the reliable signal is `AdditionalData.Detail`
reading *"Inconsistent SBE ENV vars!! content: [...], metadata: [...], sbeVersion [...]"*, which
tells you exactly which paths and version the check saw.

You can also read the two environment variables directly on the node to see the mismatch:

```powershell
[pscustomobject]@{
    SBEInstalledContent  = [System.Environment]::GetEnvironmentVariable('SBEInstalledContent','Machine')
    SBEInstalledMetadata = [System.Environment]::GetEnvironmentVariable('SBEInstalledMetadata','Machine')
}
```

A consistent node shows **both** values populated (an installed SBE) or **both** empty (no
SBE). Any other combination is the inconsistency this check warns about.

These are **per-node** machine variables, so the state is evaluated on each node
independently: an inconsistency can exist on one node while the others are fine. Read the two
variables on each node to see which nodes are affected. You do not reconcile them node by node
by hand; re-running the Solution Builder Extension update (step 2) is a cluster-level operation
that re-stages the SBE and re-populates these variables consistently across the nodes.

## Requirements

A consistent installed-SBE state is one of:

- **A complete installed SBE:** `SBEInstalledContent` and `SBEInstalledMetadata` are both set,
  and a version resolves. The version comes from `oemMetadata.xml` under the metadata path, and
  is `1.0` when that file is absent.
- **No SBE:** otherwise, the version is `1.0`. That covers both variables unset, and a metadata
  path with no `oemMetadata.xml` (or one that gives version `1.0`).

The check warns in every other case: a metadata path whose `oemMetadata.xml` gives a version
other than `1.0` while the content path is unset, or an `oemMetadata.xml` that has no version.

## Troubleshooting Steps

### 1. Read the warning detail and the two variables

Run this read-only check on each node. It decides by the same rule as the health check (see [Requirements](#requirements)), so it works even when the node has no recent health check result. It prints one result line first, then the two values and the version:

```powershell
& {
    $content = [System.Environment]::GetEnvironmentVariable('SBEInstalledContent', 'Machine')
    $metadata = [System.Environment]::GetEnvironmentVariable('SBEInstalledMetadata', 'Machine')
    $version = '1.0'
    if ($null -ne $metadata) {
        try {
            $oem = Join-Path -Path $metadata -ChildPath 'oemMetadata.xml' -ErrorAction Stop
            if (Test-Path -Path $oem) {
                [xml]$oemXml = Get-Content -Path $oem -ErrorAction Stop
                $version = $oemXml.UpdatePackageManifest.UpdateInfo.Version
            }
        } catch {
            'SBE_ENV_CHECK_FAILED: cannot read oemMetadata.xml under ' + $metadata + ': ' + $_.Exception.Message
            return
        }
    }
    if ($null -ne $content -and $null -ne $metadata -and $null -ne $version) {
        "SBE_ENV_CONSISTENT: SBE $version is installed on $env:COMPUTERNAME"
    } elseif ($version -eq '1.0') {
        "SBE_ENV_CONSISTENT: no SBE is installed on $env:COMPUTERNAME"
    } else {
        "SBE_ENV_INCONSISTENT: the variables and the SBE version disagree on $env:COMPUTERNAME"
    }
    "SBEInstalledContent: $content"
    "SBEInstalledMetadata: $metadata"
    "SBE version: $version"
}
```

| The check prints | What it means | What to do |
| --- | --- | --- |
| `SBE_ENV_INCONSISTENT` | The variables and the version are in the state the check warns about. This node has the problem in this article. | Read the warning detail below, then go to [2. Reconcile the installed SBE by re-running the update](#2-reconcile-the-installed-sbe-by-re-running-the-update). |
| `SBE_ENV_CONSISTENT` | A complete installed SBE, or no SBE. | This node does not have the problem. |
| `SBE_ENV_CHECK_FAILED` | The check cannot read `oemMetadata.xml` under the metadata path. The Environment Checker fails on the same file. | Contact Microsoft Support with the message the check printed. |

Then run the Event ID 17205 query above (or open the `HealthCheckResult.*.json`) and read the
`Detail`, then read the two environment variables directly (the second snippet above).
Confirm the mismatch and note which side is stale: for example `SBEInstalledContent` empty
while `SBEInstalledMetadata` still points at a metadata directory that has a real
`oemMetadata.xml` version, or a content or metadata path that no longer exists on disk.

### 2. Reconcile the installed SBE by re-running the update

First check whether an update is in a failed state, because that decides which update to run: finish the failed one, or start the latest Solution Builder Extension update. Run this read-only check on one machine in the cluster.

```powershell
& {
    $updates = $null
    try {
        $updates = @(Get-SolutionUpdate -ErrorAction Stop)
    }
    catch {
        Write-Output "UPDATE_STATE_UNAVAILABLE: Get-SolutionUpdate failed on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    $failed = @($updates | Where-Object { "$($_.State)" -like '*Failed' })
    if ($failed.Count -gt 0) {
        Write-Output "FAILED_UPDATE_FOUND: $($failed.Count) update(s) in a failed state."
        foreach ($u in $failed) { Write-Output "  $($u.DisplayName) | $($u.State) | $($u.ResourceId)" }
    }
    else {
        Write-Output "NO_FAILED_UPDATE: no update is in a failed state."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `FAILED_UPDATE_FOUND` | An update is in a failed state. | Continue with this step: re-run that update to completion, because another update can't start while it's failed. If it isn't a Solution Builder Extension update or a combined solution and SBE update, then also install the latest available Solution Builder Extension update and let it run to completion. |
| `NO_FAILED_UPDATE` | No update is in a failed state. | Continue with this step: install the latest available Solution Builder Extension update and let it run to completion. |
| `UPDATE_STATE_UNAVAILABLE` | The update state couldn't be read. | Fix the error it prints and run the check once more. If it prints `UPDATE_STATE_UNAVAILABLE` again, go to **When to escalate**. |

Do not edit the environment variables by hand. Instead, re-run the **Solution Builder
Extension update** to completion so the platform re-stages the SBE and re-populates
`SBEInstalledContent` and `SBEInstalledMetadata` consistently. This is the verbatim
remediation the check gives: *"Update to latest available Solution Builder Extension to
restore consistent SBE state."*

- Re-add or re-download the SBE through the same channel you used to add it (the Azure Local
  update / Solution Builder Extension flow), and let the update finish rather than cancelling
  it partway.
- Confirm the SBE version matches what the cluster expects, and that the transfer completed
  (no partial extraction).
- If the referenced content or metadata **path does not exist** on disk, the earlier stage
  was incomplete. Re-stage the correct partner (OEM) package from your source, then re-run
  the update. If you did not stage this SBE yourself (most customers do not; the update or
  partner engineer, or the OEM, does), hand this off to them along with the two environment
  variable values and the SBE version. For the exact per-solution steps, see the Solution
  Builder Extension guidance under **Related**.

### 3. Re-run the pre-update check

Re-run the same **update readiness** check that first surfaced this warning, and let it
re-evaluate SBE health. If you are not sure what that means: in the Azure portal, open the
cluster's **Updates** page and run the update readiness (validation) check again; or on a node,
an administrator can trigger a fresh system health check with `Invoke-SolutionUpdatePrecheck
-SystemHealth`. Run it once from one node of the cluster, in a PowerShell session you keep open, because it first notes the
`HealthCheckDate` of the last check so that the next block can tell when the new check has finished:

```powershell
# Note when the last health check finished, then trigger a fresh system health check (this re-runs the SBE health checks)
. {
    Remove-Variable -Name healthCheckBefore -ErrorAction SilentlyContinue
    try {
        $current = Get-SolutionUpdateEnvironment -ErrorAction Stop
    } catch {
        "HEALTH_CHECK_STATE_UNAVAILABLE: couldn't read the update environment, so nothing was recorded and no check was started. Error: $($_.Exception.Message)"
        return
    }
    if ($null -eq $current) {
        "HEALTH_CHECK_STATE_UNAVAILABLE: the update environment returned nothing, so nothing was recorded and no check was started."
        return
    }
    if ("$($current.HealthState)" -eq 'InProgress') {
        'HEALTH_CHECK_ALREADY_RUNNING: a health check is running now. Wait until HealthState is no longer InProgress, then run this block again.'
        return
    }
    if ($null -eq $current.HealthCheckDate -or $current.HealthCheckDate -eq [datetime]::MinValue) {
        $healthCheckBefore = [datetime]::UtcNow
        "HealthCheckDate before the check: none (no earlier result); noted the current UTC time instead: $healthCheckBefore"
    } else {
        $healthCheckBefore = $current.HealthCheckDate
        "HealthCheckDate before the check: $healthCheckBefore"
    }
    Invoke-SolutionUpdatePrecheck -SystemHealth
}
```

- `HealthCheckDate before the check:` followed by a date: the value is recorded and the check has
  started. Continue with the next block. If it says `none (no earlier result)`, the update service
  had no earlier result (it reports the placeholder date 1/1/0001), so the block noted the current
  UTC time instead and the next block waits for a result written after it.
- `HEALTH_CHECK_ALREADY_RUNNING`: a check that may have read the variables before your repair is still
  running. Nothing was recorded or started. Wait for that check to finish, then run this block again.
- `HEALTH_CHECK_STATE_UNAVAILABLE`: the update environment couldn't be read. Nothing was recorded or
  started. Fix the error it shows and run this block again; if it prints this a second time, contact
  Microsoft Support.

The check usually takes a few minutes. Wait, then read the health state in the same session:

```powershell
& {
    if (-not (Get-Variable -Name healthCheckBefore -ErrorAction SilentlyContinue)) {
        'HEALTH_CHECK_START_NOT_RECORDED'
        'Run the previous block in this session first.'
        return
    }
    if ($null -eq $healthCheckBefore) {
        'HEALTH_CHECK_START_NOT_RECORDED'
        'Run the previous block in this session first.'
        return
    }
    try {
        $updateEnvironment = Get-SolutionUpdateEnvironment -ErrorAction Stop
    } catch {
        "HEALTH_CHECK_STATE_UNAVAILABLE: couldn't read the update environment. Error: $($_.Exception.Message)"
        return
    }
    if ($null -eq $updateEnvironment -or $null -eq $updateEnvironment.HealthCheckDate -or $updateEnvironment.HealthCheckDate -eq [datetime]::MinValue) {
        'HEALTH_CHECK_NOT_FINISHED'
        "HealthState: $($updateEnvironment.HealthState)"
        'HealthCheckDate: none yet'
        return
    }
    if ("$($updateEnvironment.HealthState)" -ne 'InProgress' -and $updateEnvironment.HealthCheckDate -gt $healthCheckBefore) {
        'HEALTH_CHECK_FINISHED'
    } else {
        'HEALTH_CHECK_NOT_FINISHED'
    }
    "HealthState: $($updateEnvironment.HealthState)"
    "HealthCheckDate: $($updateEnvironment.HealthCheckDate)"
    "HealthCheckDate before the check: $healthCheckBefore"
}
```

- `HEALTH_CHECK_FINISHED`: `HealthState` isn't `InProgress` and `HealthCheckDate` is later than
  before the check, so the result shown is from the new check.
- `HEALTH_CHECK_NOT_FINISHED`: the check hasn't finished. Wait and run the block again. The update
  service can wait up to two hours before the check starts, and `HealthCheckDate` doesn't change
  while it waits. `HealthCheckDate` is a UTC time, so compare it only with the value noted before
  the check, not with your local clock. If it still hasn't changed after about five hours, run
  `Invoke-SolutionUpdatePrecheck -SystemHealth` once more; if it doesn't change after that either,
  contact Microsoft Support.
- `HEALTH_CHECK_STATE_UNAVAILABLE`: the update environment couldn't be read, so this result says nothing
  about the check. Fix the error it shows and run the block again; if it prints this a second time,
  contact Microsoft Support.
- `HEALTH_CHECK_START_NOT_RECORDED`: the session doesn't hold the value noted before the check, or the
  previous block stopped with `HEALTH_CHECK_ALREADY_RUNNING`. Run the previous block in this session
  until it starts a check, then run this block again.

The `-SystemHealth` switch is what actually re-runs the health checks (a bare
`Invoke-SolutionUpdatePrecheck` does not re-evaluate them); it re-reads the two environment
variables and re-classifies the installed-SBE state. See the Azure Local update troubleshooting
guidance under **Related** for more on the readiness / precheck step.

### 4. Verify the fix

Re-read the Event ID 17205 result (step 1). A reconciled node reports `Test-Installed-SBE-Env-Vars`
with an `AdditionalData.Detail` of either *"Detected SBE `<version>` is installed."* (both variables
now set) or *"No SBE installed."* (both now cleared), and no longer the *"Inconsistent SBE ENV vars"*
detail (the numeric `Severity` returns to its non-warning value). The check in step 1 prints
`SBE_ENV_CONSISTENT` on every node.
If you re-ran the check with `-SystemHealth` (step 3), confirm the overall result with
`Get-SolutionUpdateEnvironment | Format-List HealthState, HealthCheckDate` and check that
`HealthState` is `Success` (not `Failure`). In the portal, the SBE health warning clears on the
next validation pass.

## When to escalate

The operator owns the first fix: re-running the SBE update to completion (step 2). It becomes
the **hardware partner (OEM)'s** problem only when that clean, completed re-run cannot produce
a consistent state. Specifically:

- A **completed** SBE update still leaves the variables inconsistent. That points at a
  staging or update-engine problem rather than an interrupted run; escalate with the two
  environment variable values, the SBE version, and the Event ID 17205 detail.
- The content or metadata path is set but points at a location that does not exist and cannot
  be re-created by re-running the update. Escalate to the hardware partner (OEM) to re-supply
  the correct SBE package. The package must install so that, on every node, the end-state is
  consistent: `SBEInstalledContent` and `SBEInstalledMetadata` are both set to paths that
  exist, and the metadata path carries an `oemMetadata.xml` with a resolvable version. That is
  the exact end-state the OEM should confirm before handing the package back.
- The sibling SBE health checks also warn or fail (see **Related**), which can indicate a
  broader SBE configuration problem rather than just a stale environment variable.

## Related

- **Rerun a deployment / update after fixing prerequisites** (Azure Local deployment
  troubleshooting): https://learn.microsoft.com/azure/azure-local/manage/troubleshoot-deployment#restart-the-deployment-via-azure-portal
- **Solution Builder Extension** overview and partner content:
  https://learn.microsoft.com/azure/azure-local/update/solution-builder-extension
- Sibling SBE health checks that validate other parts of the same SBE:
  `Test-SolutionExtensionModule` (the staged SBE `SolutionExtension` module is present,
  integrity-intact, and signed), `Test-SBEPropertiesValid` (partner property values match the
  SBE manifest), and `Test-SBECredentialsValid` (SBE credentials in the secret store match the
  SBE manifest).
