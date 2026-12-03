# Known Issue: Test-WdacEnablement Fails with Null-Reference Error During Upgrade Validation

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Component</th>
    <td><strong>Environment Validator (EnvironmentValidatorUpgrade)</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Upgrade (23H2 to 24H2 brownfield upgrade readiness validation)</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected Versions</th>
    <td><strong>10.2509.0.2010 and later</strong> (Fixed in 2607)</td>
  </tr>
</table>

## Overview

During upgrade readiness validation for Azure Stack HCI 23H2 to 24H2, the `Test-WdacEnablement` check may crash with a "You cannot call a method on a null-valued expression" error. This happens on brownfield clusters where a platform component has placed a supplemental WDAC policy file in the Code Integrity folder, but the standard inbox base policy is not present.

The error **does not indicate an actual WDAC enforcement problem**. The supplemental policy file is safe and expected - the validator simply does not handle this configuration correctly.

## Symptoms

The upgrade readiness validation fails with an error similar to:

```
[ERROR] [Invoke-AzStackHciUpgradeValidation] You cannot call a method on a null-valued expression.
[ERROR] [Invoke-AzStackHciUpgradeValidation] at <ScriptBlock>, AzStackHciUpgrade\AzStackHci.Upgrade.Helpers.psm1: line 1060
```

**Observable behaviors:**

- `Invoke-AzStackHciUpgradeValidation` fails at the WDAC enablement check
- The error references a "null-valued expression" - this is a code defect, not a real WDAC problem
- The cluster is healthy, operational, and does not have customer-configured WDAC enforcement
- The `root\Microsoft\Windows\CI` WMI namespace exists and is accessible

### Where this failure appears

| Surface | Status | Where to look |
| --- | --- | --- |
| PowerShell on a node | shown | `Invoke-AzStackHciUpgradeValidation` prints `You cannot call a method on a null-valued expression.` in red, then the script stack trace, which points at `AzStackHci.Upgrade.Helpers.psm1` (the line number depends on the Environment Checker version), and stops with that error. Step 1 in this article prints `AFFECTED`, or `STOP` when a different policy file causes the error. |
| Windows event logs | shown | On the node that ran the validation: Event Viewer > Applications and Services Logs > **AzStackHciEnvironmentChecker**, source `AzStackHciEnvironmentChecker/Operational`, Event ID **17203**, level Error, with the message `You cannot call a method on a null-valued expression.` A second Event ID 17203 error holds the script stack trace. |
| Component / tool log files | shown | `AzStackHciEnvironmentChecker.log` in `%USERPROFILE%\.AzStackHci` for the account that ran the validation, or in the folder that you pass with `-OutputPath`, contains the `[ERROR] [Invoke-AzStackHciUpgradeValidation]` lines shown in [Symptoms](#symptoms). The run also writes `AzStackHciEnvironmentReport.json` to the same folder. |
| Windows Admin Center (standalone) | shown | Inferred from the Windows event logs row: on a connection to the node that ran the validation, the **Events** tool reads the same **AzStackHciEnvironmentChecker** log, so it shows the same Event ID 17203 errors. The cluster **Alerts** don't list this failure, because the check raises no Health Service fault. |
| Cluster logs (Get-ClusterLog) | not-evident | Not evident in the cluster logs. The check runs in the PowerShell session on each node: it reads the active policies folder, refreshes the App Control policies, and reads the Code Integrity event log. It doesn't use or change any cluster role, resource, or node. |
| Failover Cluster Manager | not-evident | Not evident in Failover Cluster Manager, for the same reason: the check isn't a cluster role, resource, or node state. |

## Resolution

### Step 1: Confirm this is the issue

The affected validator checks only the first GUID-named `.cip` file that `Get-ChildItem` returns from the Code Integrity active policies folder. When that file is a supplemental policy, the validator finds no Code Integrity policy event (ID 3099 or 3096) for it and fails with the null-valued expression error. On affected nodes, that file is `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip`. A platform telemetry component places this supplemental policy in the folder even when the base policy that it extends, the Azure Local App Control for Business (WDAC) base policy (file `{A6368F66-E2C9-4AA2-AB79-8743F6597683}.cip`), isn't deployed. Without its base policy, the supplemental policy has no effect.

This issue affects Environment Checker versions 10.2509.0.2010 through 2606. The first line of the validation output shows the version that ran, for example `Invoke-AzStackHciUpgradeValidation v10.2605.0.2006 started.` To see which version and folder a PowerShell session uses, run the following command in that session. It changes nothing.

```powershell
Get-Command -Name Invoke-AzStackHciUpgradeValidation | Select-Object -ExpandProperty Module | Select-Object Name, Version, ModuleBase
```

If the validation that failed ran version 10.2607 or later, this known issue doesn't explain the error, so don't continue with these steps.

Don't use the Code Integrity event log (`Microsoft-Windows-CodeIntegrity/Operational`) to check for this issue. The validator refreshes the policies first and reads the events from that refresh, and the log keeps only the most recent events, so older 3099 or 3096 events are often already gone on a healthy node.

On each cluster node, run the following script in an elevated PowerShell session. A remote session that you open with `Enter-PSSession -ComputerName <node name>` as a member of the node's local Administrators group also works. The script lists the GUID-named `.cip` files in the order that the validator reads them, shows how `CiTool.exe` reports each one, and prints a result for the node. This step changes nothing.

```powershell
$cipPath = "$env:SystemRoot\System32\CodeIntegrity\CiPolicies\Active"
$ciTool = "$env:SystemRoot\System32\CiTool.exe"
# Supplemental policy file from the telemetry component, and the ID of the Azure Local base policy it extends
$supplementalFile = '{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip'
$azureLocalBaseId = 'a6368f66-e2c9-4aa2-ab79-8743f6597683'

# Use the policy list only if CiTool ran and succeeded and listed at least one policy,
# each with a policy ID and a base policy ID in GUID format
$guid = '^[a-f0-9]{8}-([a-f0-9]{4}-){3}[a-f0-9]{12}\z'
$ciList = $null
if (Test-Path -LiteralPath $ciTool) {
    try {
        $output = & $ciTool -lp -json | Out-String
        if ($LASTEXITCODE -eq 0) { $ciList = $output | ConvertFrom-Json -ErrorAction Stop }
    } catch { $ciList = $null }
}
$entries = @($ciList.Policies)
$policies = @($entries | Where-Object { $_.PolicyID -match $guid -and $_.BasePolicyID -match $guid })
$listValid = $ciList.PSObject.Properties.Name -contains 'Policies' -and
    $entries.Count -gt 0 -and $policies.Count -eq $entries.Count
if (-not $listValid) { $policies = @() }
$baseIds = @($policies | Where-Object { $_.PolicyID -eq $_.BasePolicyID } | ForEach-Object { $_.PolicyID })
try {
    $cipFiles = Get-ChildItem -Path $cipPath -ErrorAction Stop |
        Where-Object { $_.Name -imatch "^\{[a-f0-9]{8}-([a-f0-9]{4}-){3}[a-f0-9]{12}\}\.cip$" }
    $folderRead = $true
} catch { $cipFiles = @(); $folderRead = $false }

$report = @(foreach ($file in $cipFiles) {
    $policy = $policies | Where-Object { $_.PolicyID -eq $file.BaseName.Trim('{}') } | Select-Object -First 1
    $type = if (-not $policy) { 'Not listed by CiTool' }
        elseif ($policy.PolicyID -eq $policy.BasePolicyID) { 'Base policy' }
        elseif ($baseIds -contains $policy.BasePolicyID) { 'Supplemental, base present' }
        else { 'Supplemental, base not present' }
    [pscustomobject]@{ File = $file.Name; Type = $type; FriendlyName = $policy.FriendlyName }
})
$report | Format-Table -AutoSize

$first = $report | Select-Object -First 1
if (-not $listValid) {
    "STOP: CiTool.exe didn't return a valid policy list on $env:COMPUTERNAME."
} elseif (-not $folderRead) {
    "STOP: couldn't read the active policies folder on $env:COMPUTERNAME."
} elseif (-not $first) {
    "NOT AFFECTED: no GUID-named .cip file on $env:COMPUTERNAME."
} elseif ($first.Type -eq 'Base policy') {
    "NOT AFFECTED: the first file on $env:COMPUTERNAME is a base policy."
} elseif ($first.File -ieq $supplementalFile -and $baseIds -notcontains $azureLocalBaseId -and
          $first.Type -in @('Supplemental, base not present', 'Not listed by CiTool')) {
    "AFFECTED: the first file on $env:COMPUTERNAME is $supplementalFile, and its base policy isn't present."
} else {
    "STOP: the first file on $env:COMPUTERNAME is $($first.File) ($($first.Type))."
}
```

The `Type` column shows `Base policy`, `Supplemental, base present`, `Supplemental, base not present`, or `Not listed by CiTool`. The last line is the result for the node:

- `AFFECTED`: the affected validator fails on this node. Continue with Step 2 on this node.
- `NOT AFFECTED`: the first file is a base policy, or there is no GUID-named file, so this issue doesn't occur on this node. Don't rename anything on it.
- `STOP`: the first file is a policy that this workaround doesn't cover, such as a supplemental policy whose base policy is present, or `CiTool.exe` didn't return a valid policy list, or the script couldn't read the active policies folder. Renaming that file could change App Control enforcement. Don't rename anything on this node, and contact Microsoft Support with the output.

If no node reports `AFFECTED`, don't continue with Step 2. If every node reports `NOT AFFECTED`, this known issue doesn't explain the error. A `STOP` result doesn't rule it out: the error can have the same cause, for example when another supplemental policy is the first file, but this workaround doesn't cover that case. Contact Microsoft Support with the Step 1 output from each node that reports `STOP`.

### Step 2: Temporarily rename the supplemental policy file

**Changes:** On the node where you run it, the script renames `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip` in the active policies folder to `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip.backup`, but only if the node still reports `AFFECTED` in the Step 1 test. It leaves every other policy file as it is, doesn't refresh App Control policies, and doesn't restart the node or affect running VMs. This supplemental policy has no effect while its base policy isn't deployed, so the rename doesn't change what App Control allows to run.

**Plan for:** running Step 3 right after you rename the file on every node that reports `AFFECTED`; no maintenance window is needed. The telemetry component copies the file back into the folder whenever it's installed. If that happens after the rename, the affected validator fails again, and Step 2 doesn't rename the file a second time because the backup from the first rename already exists. Keep both files and contact Microsoft Support.

> [!WARNING]
> Rename only `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip`, and only on a node where Step 1 reports `AFFECTED`. Don't rename a base policy file, such as `{A6368F66-E2C9-4AA2-AB79-8743F6597683}.cip`, or a supplemental policy file whose base policy is present. Renaming those changes App Control enforcement on the node: it can weaken protection or block software that the policy allows.

In an elevated PowerShell session on each node that reports `AFFECTED` in Step 1 (on other nodes, the script changes nothing), run:
```powershell
$cipPath = "$env:SystemRoot\System32\CodeIntegrity\CiPolicies\Active"
$ciTool = "$env:SystemRoot\System32\CiTool.exe"
$supplementalFile = '{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip'
$azureLocalBaseId = 'a6368f66-e2c9-4aa2-ab79-8743f6597683'

# Pre-check: repeat the Step 1 test and rename only if this node is affected
$guid = '^[a-f0-9]{8}-([a-f0-9]{4}-){3}[a-f0-9]{12}\z'
$ciList = $null
if (Test-Path -LiteralPath $ciTool) {
    try {
        $output = & $ciTool -lp -json | Out-String
        if ($LASTEXITCODE -eq 0) { $ciList = $output | ConvertFrom-Json -ErrorAction Stop }
    } catch { $ciList = $null }
}
$entries = @($ciList.Policies)
$policies = @($entries | Where-Object { $_.PolicyID -match $guid -and $_.BasePolicyID -match $guid })
$listValid = $ciList.PSObject.Properties.Name -contains 'Policies' -and
    $entries.Count -gt 0 -and $policies.Count -eq $entries.Count
if (-not $listValid) { $policies = @() }
$baseIds = @($policies | Where-Object { $_.PolicyID -eq $_.BasePolicyID } | ForEach-Object { $_.PolicyID })
$listed = $policies | Where-Object { "{$($_.PolicyID)}.cip" -ieq $supplementalFile } | Select-Object -First 1
try {
    $first = Get-ChildItem -Path $cipPath -ErrorAction Stop |
        Where-Object { $_.Name -imatch "^\{[a-f0-9]{8}-([a-f0-9]{4}-){3}[a-f0-9]{12}\}\.cip$" } |
        Select-Object -First 1
    $folderRead = $true
} catch { $first = $null; $folderRead = $false }

if (-not $listValid) {
    "NOT CHANGED: CiTool.exe didn't return a valid policy list on $env:COMPUTERNAME. Contact Microsoft Support with the Step 1 output."
} elseif (-not $folderRead) {
    "NOT CHANGED: couldn't read the active policies folder on $env:COMPUTERNAME. Contact Microsoft Support with the Step 1 output."
} elseif ($first.Name -ine $supplementalFile -or $baseIds -contains $azureLocalBaseId -or
    ($listed -and $baseIds -contains $listed.BasePolicyID)) {
    "NOT CHANGED: $env:COMPUTERNAME isn't affected. Run Step 1 on this node to see why."
} elseif (Test-Path -LiteralPath "$($first.FullName).backup") {
    "NOT CHANGED: $($first.Name).backup already exists on $env:COMPUTERNAME. Keep both files and contact Microsoft Support."
} else {
    Rename-Item -LiteralPath $first.FullName -NewName "$($first.Name).backup" -ErrorAction Stop
    "RENAMED: $($first.Name) -> $($first.Name).backup on $env:COMPUTERNAME"
}
```

Expected result: a `RENAMED:` line on each node that reported `AFFECTED`. If the script prints `NOT CHANGED`, follow the guidance in the message. If it prints an error, stop and contact Microsoft Support.

> [!IMPORTANT]
> Do **not** delete the `.cip` file. Renaming it with a `.backup` extension is sufficient and reversible; see [Roll back the rename](#roll-back-the-rename). This file is managed by a platform component and may be recreated during future operations.

### Step 3: Re-run upgrade readiness validation

After renaming the file on every affected node, re-run the upgrade validation:

```powershell
Invoke-AzStackHciUpgradeValidation
```

The `Test-WdacEnablement` check should now pass. If other validators fail, address those separately - this workaround only resolves the WDAC supplemental policy crash.

If `Test-WdacEnablement` fails with the null-valued expression error again, run Step 1 on every node. If a node reports `AFFECTED` again, the telemetry component copied the file back after the rename. Don't rename it again: keep both the `.cip` file and the `.cip.backup` file, and contact Microsoft Support with the Step 1 output. If no node reports `AFFECTED`, [roll back the rename](#roll-back-the-rename) and contact Microsoft Support.

### Step 4: Verify and continue

After successful validation, you can proceed with the upgrade. The renamed `.backup` file does not need to be restored - the platform component will recreate it if needed during subsequent lifecycle operations.

To verify the current WDAC policy state after the workaround, run the Step 1 script again on each node. Expected result: `NOT AFFECTED` on every node. Only `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip` is renamed; base policy files and other policy files stay in place. If a node reports `AFFECTED` or `STOP`, follow the guidance in Step 1.

### Roll back the rename

If `Test-WdacEnablement` still fails with the null-valued expression error after Step 2, or you need to undo the rename, run the following script in an elevated PowerShell session on each node where Step 2 printed `RENAMED`.

**Changes:** renames `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip.backup` back to `{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip` on the node where you run it. It doesn't change any other file, doesn't refresh App Control policies, and doesn't restart the node.

```powershell
$cipPath = "$env:SystemRoot\System32\CodeIntegrity\CiPolicies\Active"
$supplementalFile = '{E060CBBE-A530-479A-BFA5-AD9C2BA94150}.cip'
$original = Join-Path $cipPath $supplementalFile

if (-not (Test-Path -LiteralPath "$original.backup")) {
    "NOT CHANGED: there is no $supplementalFile.backup on $env:COMPUTERNAME."
} elseif (Test-Path -LiteralPath $original) {
    "NOT CHANGED: $supplementalFile is already back on $env:COMPUTERNAME. Leave both files in place."
} else {
    Rename-Item -LiteralPath "$original.backup" -NewName $supplementalFile -ErrorAction Stop
    "RESTORED: $supplementalFile on $env:COMPUTERNAME"
}
```

Expected result: `RESTORED:` and the file name. If it prints `NOT CHANGED`, there is nothing to restore on that node. With the file back, the affected validator fails with the null-valued expression error again on that node.

## Applicable Versions

- **Affected**: EnvironmentChecker 10.2509.0.2010 through 2606
- **Fixed in**: 2607 - the fix adds a null-check so supplemental-only policy configurations no longer crash the validator

## Related

- [Validate solution upgrade readiness for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/upgrade/validate-solution-upgrade-readiness)
- [Remove Windows Defender Application Control policies](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/windows-defender-application-control/deployment/disable-wdac-policies)
- [Troubleshooting updates for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/update/update-troubleshooting-23h2)
