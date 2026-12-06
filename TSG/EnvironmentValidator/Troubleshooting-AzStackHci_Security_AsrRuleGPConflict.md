# AzStackHci_Security_AsrRuleGPConflict

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_Security_AsrRuleGPConflict</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-AsrRuleGPConflict</code> (run with <code>Invoke-AzStackHciSecurityValidation</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>Security (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Informational</strong>: the status is always SUCCESS. A Group Policy-managed ASR rule reports a <strong>WARNING</strong> (the actionable signal), not an outage.</td>
  </tr>
</table>

> **At a glance**
> - **What it is:** an Environment Validator (Environment Checker) security check that reports whether Windows Defender **Attack Surface Reduction (ASR)** rules are also managed by **Group Policy** on a node.
> - **Why it matters:** on Azure Local the Defender settings (including ASR) are meant to be governed by the platform's **OSConfig security baseline**. An ASR rule set through Group Policy **overrides** the OSConfig-managed Defender configuration, and that conflict can cause a **Solution Update to fail**.
> - **Owner:** operator configuration. This is not an Azure Local software defect; the fix is to remove the ASR settings from Group Policy so the OSConfig baseline applies.
> - **Read the Detail and Severity, not the Status:** this validator is informational and always reports a SUCCESS status. The actionable state is a **WARNING** severity with a **Detail** that lists the Group Policy-managed ASR rules and their scopes. See the detection note below.

## Overview

Azure Local applies its Microsoft Defender Antivirus configuration (including Attack Surface Reduction rules) through the platform **OSConfig security baseline**. This check looks for ASR rules that are **also** configured by Group Policy. When both configure ASR, Group Policy wins, so the OSConfig-managed Defender document no longer reflects the effective state, and a Solution Update that expects the OSConfig baseline can fail.

The check inspects the node's **Resultant Set of Policy (RSoP)** for any of the known ASR rule GUIDs applied under the ASR policy registry key, and reports each rule it finds together with the **scope** that applied it (the Group Policy scope of management, such as an Active Directory organizational unit, or `Local` for a local group policy).

- **Severity:** Informational status. The check does not fail with an error status; it reports posture. A node with Group Policy-managed ASR settings reports severity **WARNING**. Decide from the Detail, as the detection note says.
- **When it runs:** the Environment Checker runs this check as part of the **Security** readiness checks, during **pre-deployment readiness** and during the **pre-update health check**. Because the conflict specifically risks a Solution Update failure, you will most often see it surface in a pre-update readiness run.
- **Read the Detail and Severity, not the Status (IMPORTANT).** This validator always reports a SUCCESS status, so a filter that looks for a non-success status finds nothing. A node needs attention when its **Detail** reads `Group Policy-managed ASR settings were found` (severity WARNING), or reports that the check or its RSoP query failed. Only the exact Detail `No Group Policy-managed ASR settings were found.` means the node is clean. That healthy Detail contains the words of the warning, so don't search the Detail for them. The steps below read the Detail.
- **Who owns the fix.** Whoever manages the Group Policy that configures ASR (a domain administrator for a domain GPO, or the node's local administrator for a local group policy). The operator's role is to remove the ASR configuration from Group Policy so the OSConfig-managed Defender baseline applies, then re-run the readiness check.

## Requirements

- Administrative (local administrator) access to each Azure Local node.
- Access to view and edit the Group Policy that configures ASR: the Group Policy Management Console (GPMC) and rights on the reported scope for a **domain** GPO, or `gpedit.msc` on the node for a **local** group policy.
- Familiarity with your Azure Local security baseline (the OSConfig-managed Defender configuration). See the [manage the security baseline](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline) guidance.

## Troubleshooting Steps

### 1. Confirm the failure and see where it appears

Because this check always reports a SUCCESS status, confirm it by reading the result **Detail** and **Severity**, not the status. Read the newest health-check result file and flag any node whose Detail reports Group Policy-managed ASR settings:

```powershell
$base = 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck\System'
if (-not (Test-Path $base)) {
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
}
$latest = $null
if ($base) {
    $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
        Sort-Object LastWriteTime -Descending | Select-Object -First 1
}
if (-not $latest) {
    Write-Warning "No HealthCheck result on this node; use the RSoP query below or read the AzStackHciEnvironmentChecker event log (Event ID 17205)."
} else {
    (Get-Content $latest.FullName -Raw | ConvertFrom-Json) | ForEach-Object { $_ } |
        Where-Object { $_.Name -like '*AsrRuleGPConflict*' } |
        ForEach-Object {
            $d = $_.AdditionalData.Detail
            [pscustomobject]@{
                Node = $_.TargetResourceName
                NeedsAttention = ($d -ne 'No Group Policy-managed ASR settings were found.')
                Detail = $d
            }
        } | Format-List
}
```

The same record is on the Windows event log as Event ID 17205 in `AzStackHciEnvironmentChecker` (read `AdditionalData.Detail` the same way). The Azure portal doesn't show this check; see the table below.

**Read the exact surface the check reads (immediate, on-node).** The check inspects the node's RSoP for ASR rules applied under the ASR policy key. Query it directly to see each Group Policy-managed ASR rule and the scope that applied it:

```powershell
$asrKey = 'Software\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules'
try {
    $rows = $null
    $rows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
        Where-Object { $_.RegistryKey -eq $asrKey -and -not [string]::IsNullOrWhiteSpace($_.ValueName) } |
        Select-Object ValueName, SOMID)
    if ($rows.Count -gt 0) {
        $rows
        Write-Output 'ASR_GP_RULES_FOUND'
    }
    else {
        Write-Output 'ASR_GP_RULES_NONE'
    }
} catch {
    Write-Output "ASR_GP_RULES_ERROR: $($_.Exception.Message)"
}
```

> **Why this query does not use `-Filter`.** A WQL filter treats the backslash as an
> escape character, so passing the registry path into `-Filter` is rejected by the CIM
> provider with `Invalid query`. Paired with `-ErrorAction SilentlyContinue` that error is
> swallowed and the query returns no rows, which is indistinguishable from a clean node.
> Retrieving the class and matching `RegistryKey` in PowerShell avoids the escaping problem,
> and `-ErrorAction Stop` makes a genuine RSoP failure visible instead of silent.

Each `ValueName` is an ASR rule GUID and each `SOMID` is the Group Policy scope that applied it (an Active Directory distinguished name for a domain GPO, or `Local` for a local group policy). RSoP can also hold a row with an empty `ValueName` next to the rules from the same scope; it is not a rule, so the query leaves it out, as the check does. The last line gives the result:

- `ASR_GP_RULES_FOUND`: the node has Group Policy-managed ASR rules (listed above it). Continue with step 3.
- `ASR_GP_RULES_NONE`: the node has no Group Policy-managed ASR rules.
- `ASR_GP_RULES_ERROR`: the node's RSoP could not be read (the error follows the marker). That is not a clean result: resolve the RSoP error, then run the check once more. If it still prints `ASR_GP_RULES_ERROR`, contact Microsoft support.

#### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The first step 1 block prints `Node`, `NeedsAttention` and the `Detail` for each node from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. A pre-update health check for a specific update writes to `Updates\HealthCheck\<update name>\` instead, and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check. The RSoP query in step 1 needs no health check: it reads the Group Policy state that the check reads, on the node where you run it. |
| Azure portal | not-evident | The health check results on the cluster's **Updates** tab list, for every node, only the checks whose status was Failed in the newest system health check, and the list changes each time a system health check runs. This check's `Status` is always `SUCCESS`, even when it finds Group Policy-managed ASR rules (it reports those as severity WARNING), so it is never listed there. To see which nodes have them, use step 1, or the event log or report files below. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter on the check name: convert the message from JSON and compare its `Name` with `AzStackHci_Security_AsrRuleGPConflict`, or search the message text for the name in quotes, `"AzStackHci_Security_AsrRuleGPConflict"`. The message puts two spaces after `"Name":`, so a search for `"Name": "AzStackHci_Security_AsrRuleGPConflict"` finds nothing. Each run logs one record per node, and `TargetResourceName` is the node it describes. Every record is logged at level Information, including one that finds Group Policy-managed ASR rules, because the status stays `SUCCESS`. So read `Severity` and `AdditionalData.Detail` rather than the level: only the exact Detail `No Group Policy-managed ASR settings were found.` means the node is clean. Any other Detail, such as one that lists Group Policy-managed rules and their scope (step 2) or one that reports the RSoP query failed, means the node needs attention. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check or `EnvironmentChecker`. The check reads each node's Group Policy result, not a cluster resource, so the cluster service has nothing to record. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it, even when it finds Group Policy-managed ASR rules. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | shown | Connected to the machine that ran the check, **Events** lists the check's result in the `AzStackHciEnvironmentChecker` log: Event ID 17205 from `AzStackHciEnvironmentChecker/Telemetry`, at level Information like every result of this check. Its message names `AzStackHci_Security_AsrRuleGPConflict`. When Group Policy manages ASR rules on the node, `Tags.TestResult` is `ASRGroupPolicyFound` and `AdditionalData.Detail` lists each Group Policy-managed rule with its scope. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport_<yyyyMMdd-HHmmss>.json` and `.xml`. The JSON holds one record per node under `Security`, with `Name` `AzStackHci_Security_AsrRuleGPConflict`, `Severity` and `AdditionalData.Detail`. The run's log on the same machine, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker_<yyyyMMdd-HHmmss>.log`, has one line per node tagged `[Test-AsrRuleGPConflict]` with the same Detail. |

### 2. What it looks like: example failure signatures

The Detail is a single composite line. A healthy node reads:

```
No Group Policy-managed ASR settings were found.
```

A node that needs attention reads (severity WARNING), listing each rule and its scope:

```
Group Policy-managed ASR settings were found. These settings can override OSConfig DefenderAV settings. Configured entries: ASRBlockOfficeApplicationsFromCreatingChildProcesses (d4f940ab-401b-4efc-aadc-ad5f3c50688a) Scope(s)=[OU=Hci001,DC=contoso,DC=com]
```

Multiple rules and scopes are separated by `;`, for example:

```
Group Policy-managed ASR settings were found. These settings can override OSConfig DefenderAV settings. Configured entries: ASRBlockOfficeApplicationsFromCreatingChildProcesses (d4f940ab-401b-4efc-aadc-ad5f3c50688a) Scope(s)=[OU=Hci001,DC=contoso,DC=com]; ASRBlockProcessCreationFromPSExecAndWMICommands (d1e49aac-8f56-4280-b9ba-993a6d77406c) Scope(s)=[Local]
```

What each part means:

- **`Configured entries`** lists each ASR rule GUID (with its friendly name) that Group Policy currently sets.
- **`Scope(s)=[...]`** is where each rule was applied from: an Active Directory distinguished name (a domain or organizational-unit GPO scope), or `Local` for a local group policy on the node. This is the scope you remediate in Step 5.
- If the Detail instead reports that the RSoP query did not complete, resolve the query error (RSoP availability, permissions) and re-evaluate.

### 3. Identify the affected nodes and scopes

Run the RSoP query across every node so you know which nodes carry a Group Policy-managed ASR rule and from which scopes:

```powershell
$asrKey = 'Software\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules'
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
        Where-Object { $_.RegistryKey -eq $using:asrKey -and -not [string]::IsNullOrWhiteSpace($_.ValueName) } |
        Select-Object ValueName, SOMID
} | Sort-Object PSComputerName | Select-Object PSComputerName, ValueName, SOMID
```

Collect the distinct `SOMID` scopes: those are the Group Policy objects (or the local policy) you remove the ASR configuration from in Step 5.

**Resolve a domain scope to the owning Group Policy object.** The `SOMID` is the scope (an organizational-unit or domain distinguished name), not the GPO display name. To find the exact GPO that set the ASR rule at that scope, generate a Resultant Set of Policy report on an affected node and read the winning GPO for the ASR setting:

```powershell
gpresult /scope computer /h C:\rsop.html /f
```

`/f` overwrites a report left by an earlier run; without it, gpresult refuses and the old report stays in place. Open `C:\rsop.html` and, under Computer Configuration, find the Attack Surface Reduction setting; the report lists the **winning GPO** name. Edit that GPO in Step 5. (For a `Local` scope there is no domain GPO: the setting is the node's local group policy, edited with `gpedit.msc`.)

### 4. Consequences if you do not fix this

There is no imminent impact: nodes keep booting and running, and Defender still enforces the effective ASR rules. But because Group Policy overrides the OSConfig-managed Defender configuration, the node is no longer on the Azure Local security baseline for ASR, and a **Solution Update can fail** when it validates or applies the OSConfig Defender document. The finding will keep surfacing in readiness and pre-update health checks until the ASR configuration is removed from Group Policy.

### 5. Remediation

Remove the Attack Surface Reduction configuration from **every Group Policy scope the check reported** so that the Azure Local OSConfig security baseline manages Defender ASR again. Use the scopes from Step 3.

**Most common fix (start here):** in the great majority of cases the finding comes from a domain Group Policy object that a directory administrator applied to the nodes' organizational unit. Edit that GPO (Step 5.1), set the ASR policy to **Not Configured**, then run `gpupdate /force` on each node (Step 5.3). This is a configuration change only: it does **not** restart nodes or bounce running VMs.

> [!WARNING]
> A domain GPO can also apply to computers outside this Azure Local instance. Those computers don't get the Azure Local security baseline, so clearing the ASR setting in a shared GPO leaves them without those ASR rules. If the GPO applies to other computers, don't clear the setting in it. Work with the GPO owner instead. If the GPO sets only ASR, exclude the Azure Local machines from it (for example, with its security filtering). If it also sets other policy, such as firewall or audit settings, excluding the machines removes all of those settings from them too, so have the owner move the ASR setting into a separate GPO that doesn't apply to the Azure Local machines.

1. **For a domain scope (a `SOMID` that is an Active Directory distinguished name, for example `OU=Hci001,DC=contoso,DC=com`):** in the Group Policy Management Console, edit the Group Policy object linked at that scope (the GPO name from the `gpresult` report in Step 3) and clear the ASR configuration at:

   `Computer Configuration > Policies > Administrative Templates > Windows Components > Microsoft Defender Antivirus > Microsoft Defender Exploit Guard > Attack Surface Reduction > Configure Attack Surface Reduction rules`

   Set it to **Not Configured** (or remove the specific rule entries). If the GPO exists only to set ASR on these nodes, unlinking it from the scope has the same effect. Before you change it, back up the GPO in the Group Policy Management Console (right-click the GPO, then **Back Up**), so its owner can restore it if the change has to be undone. Restoring a backup doesn't re-create the GPO's links, so if you unlink the GPO instead, record each scope it was linked to so the links can be re-created.

2. **For a local scope (`SOMID` is `Local`):** on the affected node, open `gpedit.msc` and set the same policy to **Not Configured**:

   `Computer Configuration > Administrative Templates > Windows Components > Microsoft Defender Antivirus > Microsoft Defender Exploit Guard > Attack Surface Reduction > Configure Attack Surface Reduction rules`

3. **Apply the change on each affected node and let it re-evaluate:**

   ```powershell
   gpupdate /force /target:computer
   ```

   Re-run the RSoP query from Step 1 and confirm the last line is `ASR_GP_RULES_NONE`. `ASR_GP_RULES_ERROR` means the check did not run.

Let the Azure Local security baseline (OSConfig) manage Defender ASR rather than configuring ASR through Group Policy on these nodes. See [Manage the Azure Local security baseline](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline) and the [Azure Local security features overview](https://learn.microsoft.com/azure/azure-local/concepts/security-features) for how the baseline governs Defender and Attack Surface Reduction.

> **Note:** the Remediation link that this check prints (`aka.ms/azurelocalsecuritydefenderpolicyTSG`) does not currently resolve to a document. Use the guidance in this TSG and the security-baseline links above.

**Changes:** for a domain scope, editing the GPO changes the ASR setting on every computer the GPO applies to, not only these nodes, and unlinking the GPO removes all of its settings from that scope. For a `Local` scope, it changes only that node. `gpupdate /force /target:computer` re-applies all computer policy on the node where you run it, not only ASR. Nodes don't restart and running VMs are not affected. Coordinate with whoever owns the reported GPO, and confirm the OSConfig security baseline is the intended source of the Defender configuration for these nodes.

### 6. Verification: prove the failure cleared

On each remediated node, confirm the RSoP no longer carries a Group Policy-managed ASR rule:

```powershell
$asrKey = 'Software\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules'
try {
    $rows = $null
    $rows = @(Get-CimInstance -Namespace 'root\rsop\computer' -ClassName 'RSOP_RegistryPolicySetting' -ErrorAction Stop |
        Where-Object { $_.RegistryKey -eq $asrKey -and -not [string]::IsNullOrWhiteSpace($_.ValueName) })
    if (-not $rows) { 'Clean: no Group Policy-managed ASR rules' } else { $rows | Select-Object ValueName, SOMID }
} catch {
    "ASR_GP_RULES_ERROR: $($_.Exception.Message)"
}
```

That query is the proof for each node. `ASR_GP_RULES_ERROR` means the node's RSoP could not be read, so the node is not proven clean: resolve the error and run the query once more. If it still prints `ASR_GP_RULES_ERROR`, contact Microsoft support.

**Operator step: refresh the cluster's readiness result.** After every affected node shows the clean result, the cluster operator starts a system health check on one node so the validator re-evaluates cluster-wide. It runs the full set of system health checks across the instance and replaces their stored results; it doesn't install anything. `Invoke-SolutionUpdatePrecheck -SystemHealth` returns as soon as the health check starts, and the health check itself takes several minutes or longer. The block below starts it and waits for it to finish, checking once a minute for up to 90 minutes. If a health check is already running, the block waits for that one to finish first and then starts a new one, because a run that started before your fix can still report the old result. This step changes no configuration; the health check writes new result files and events.

```powershell
& {
    $waitUntil = (Get-Date).AddMinutes(90)
    $state = @(Get-SolutionUpdateEnvironment)[0]
    while ("$($state.HealthState)" -eq 'InProgress' -and (Get-Date) -lt $waitUntil) {
        Start-Sleep -Seconds 60
        $state = @(Get-SolutionUpdateEnvironment)[0]
    }
    if ($null -eq $state) {
        'HEALTH_CHECK_STATE_UNKNOWN: Get-SolutionUpdateEnvironment returned nothing.'
        return
    }
    if ("$($state.HealthState)" -eq 'InProgress') {
        'HEALTH_CHECK_BUSY: a health check that was already running had not finished after 90 minutes.'
        return
    }
    $before = $state.HealthCheckDate
    if ($null -eq $before) { $before = [datetime]::MinValue }
    $startedUtc = [datetime]::UtcNow
    try {
        $null = Invoke-SolutionUpdatePrecheck -SystemHealth -ErrorAction Stop
    } catch {
        "HEALTH_CHECK_NOT_STARTED: $($_.Exception.Message)"
        return
    }
    $sawRun = $false
    while ((Get-Date) -lt $waitUntil) {
        Start-Sleep -Seconds 60
        $state = @(Get-SolutionUpdateEnvironment)[0]
        if ($null -eq $state) { continue }
        if ("$($state.HealthState)" -eq 'InProgress') { $sawRun = $true; continue }
        if ($state.HealthCheckDate -gt $before) {
            $ic = [Globalization.CultureInfo]::InvariantCulture
            $folder = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
                ForEach-Object { Join-Path $_.FullName 'Shares\SU1_Infrastructure_1\Updates\HealthCheck\System' } |
                Where-Object { Test-Path $_ } | Select-Object -First 1
            $file = $null
            if ($folder) {
                $file = Get-ChildItem $folder -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
                    Where-Object { $_.LastWriteTimeUtc -gt $startedUtc } | Sort-Object LastWriteTimeUtc -Descending | Select-Object -First 1
            }
            if (-not $file) {
                "HEALTH_CHECK_NO_CHECKER_RESULT: the health check finished but wrote no Environment Checker result file after $($startedUtc.ToString('yyyy-MM-dd HH:mm:ss', $ic)) UTC."
                return
            }
            "HEALTH_CHECK_FINISHED: HealthState $($state.HealthState), started $($startedUtc.ToString('yyyy-MM-dd HH:mm:ss', $ic)) UTC, result file $($file.Name)"
            return
        }
        if ($sawRun) {
            'HEALTH_CHECK_ENDED_NO_RESULT: the health check stopped without writing a new result.'
            return
        }
    }
    'HEALTH_CHECK_NOT_FINISHED: the health check had not finished after 90 minutes.'
}
```

The block prints one of these:

- `HEALTH_CHECK_FINISHED`: the new health check finished and wrote a new Environment Checker result file, named in the output. Continue below.
- `HEALTH_CHECK_BUSY` or `HEALTH_CHECK_NOT_FINISHED`: there's no new result yet. Check whether an update or another operation is running on the cluster, and run the block once more after it finishes.
- `HEALTH_CHECK_NOT_STARTED`: the cmdlet couldn't start the health check, and the text after the marker says why. Resolve that, then run the block once more.
- `HEALTH_CHECK_STATE_UNKNOWN`: the block couldn't read the health check state; any error above the marker says why. Resolve that, then run the block once more.
- `HEALTH_CHECK_ENDED_NO_RESULT` or `HEALTH_CHECK_NO_CHECKER_RESULT`: the health check stopped without writing a new Environment Checker result, so the result files hold only older runs. Contact Microsoft support.

If the second run also prints something other than `HEALTH_CHECK_FINISHED`, contact Microsoft support.

Then read the result with the first step 1 block. It reads the newest result file, which is now the one the block named. Every node should show `NeedsAttention` `False`, with the Detail `No Group Policy-managed ASR settings were found.` If the step 1 block prints nothing, this run has no record for the check: read Event ID 17205 on the machine that ran the health check, as the table in step 1 describes, and use only records written after the start time the block printed. That time is in UTC; Event Viewer shows local time. Don't judge this check by `HealthState`: it's `Failure` only when a Critical check fails and `Warning` only when a Warning-severity check fails. This check's `Status` is always `SUCCESS`, so it never changes `HealthState`, and a `Warning` or `Failure` there comes from other checks.

> **Note:** the Azure portal readiness view and the cluster-wide health-check result refresh only when a full health check or `Invoke-SolutionUpdatePrecheck` runs, not on a targeted per-node re-test, so confirm the fix on-node with the RSoP query above rather than waiting on the portal.

## Glossary

- **ASR (Attack Surface Reduction):** a set of Microsoft Defender rules (each identified by a GUID) that block or audit common attack behaviors, such as Office applications spawning child processes.
- **OSConfig security baseline:** the Azure Local platform's managed security configuration, including the Defender settings, applied and maintained by the platform. On Azure Local this is the intended source of the Defender/ASR configuration. See [Manage the Azure Local security baseline](https://learn.microsoft.com/azure/azure-local/manage/manage-secure-baseline).
- **Group Policy conflict:** when ASR is configured by both Group Policy and the OSConfig baseline, Group Policy wins, so the effective state no longer matches the OSConfig-managed configuration. That mismatch is what this check reports.
- **RSoP (Resultant Set of Policy):** the computed result of all Group Policy applied to a node. This check reads RSoP (WMI namespace `root\rsop\computer`) to see which ASR rules Group Policy set and from where.
- **Scope / SOM (scope of management):** where a Group Policy setting was applied from, reported as an Active Directory distinguished name (a domain or organizational-unit GPO) or `Local` for a local group policy on the node.
