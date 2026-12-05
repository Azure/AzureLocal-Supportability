<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local"],
  "detector": {
    "type": "envchecker",
    "signal": "AzStackHci_Subscription_State"
  }
}
-->

## Table of contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Troubleshooting steps](#troubleshooting-steps)
- [Glossary](#glossary)
- [Source articles](#source-articles)

# Revision History

| Date | Version | Summary |
| --- | --- | --- |
| 2026-12-05 | 2.2 | Step 1: read an update's health check state from `HealthState` and its own result folder, read the event log and log file on the machine that ran the health check (the orchestrator role's owner), and say when a result has no record of this check. Step 6: wait for the health check to finish and read this check's own record. |
| 2026-09-24 | 2.1 | Aligned the article with the current validator scope, cmdlet output, and public repository format. |
| 2026-09-18 | 2.0 | Added the publication contract and safe cloud-deployment recovery boundaries. |

# AzStackHci_Subscription_State

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_Subscription_State</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-AzureStackHCISubscriptionState</code> (run with <code>Invoke-AzStackHciArcIntegrationValidation</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>Arc Integration (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Critical</strong>. A non-active subscription reports a <strong>FAILURE</strong> status that blocks the solution update.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable scenarios</th>
    <td>Update and Upgrade readiness. The validator excludes this check during Deployment.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Affected versions</th>
    <td>All supported Azure Local versions</td>
  </tr>
</table>

> **At a glance**
> - **What it is:** an Environment Validator (Environment Checker) check that confirms the cluster's **Azure Stack HCI subscription is Active** in Azure. On each node it runs `Get-AzureStackHCISubscriptionStatus` and confirms the "Azure Stack HCI" subscription reports `Status = Active`.
> - **Why it matters:** if the subscription is not Active (disabled, warned, or deleted), or the node cannot reach Azure to check it, the cluster is losing or has lost its Azure management plane. The check surfaces that **before** a solution update so it can be fixed first.
> - **Owner:** depends on the sub-mode. A non-active subscription is an **Azure subscription / billing owner** action; a "cannot connect" failure is a **network / firewall / proxy** action; a "not registered" failure is an **operator re-registration** action.
> - **Read the Status and Detail:** this check reports a **FAILURE** status with a `Detail` string that names the exact sub-mode. Match the `Detail` to the right section below; each sub-mode has a different fix.

## Overview

Every node's Azure Stack HCI subscription must be **Active** for the cluster to stay connected to its Azure management plane. This check runs `Get-AzureStackHCISubscriptionStatus` on each node, selects the subscription whose name begins with `Azure Stack HCI`, and passes when that subscription's `Status` is `Active`. On current builds, if the cmdlet errors, the check also reads the local registration-state policy used by the Azure Local service. A readable Active policy can preserve a SUCCESS result while the cmdlet error is logged; if neither source gives a trustworthy state, the check fails closed.

- **Severity:** the check is defined at **Critical** severity. It reports a **FAILURE status** whenever the subscription is not Active or cannot be read, and that failure blocks the solution update. Treat a failure as actionable.
- **When it runs:** the Arc Integration validator runs this check during **Update** and **Upgrade** readiness. It explicitly excludes the check during Deployment because the cluster is not registered yet.
- **Excluded deployment type:** the validator excludes this check when the Azure environment is `Azure.local`, which covers disconnected operation. Use the disconnected-environment validation path instead.
- **The four failure sub-modes (IMPORTANT).** Read the `Detail` string and branch:
  1. **Subscription not Active:** `Azure Stack HCI Subscription is inactive on computer <NODE>.` The subscription exists but its state is not `Active`. This is an Azure-side subscription or billing problem.
  2. **Status unavailable:** `Cannot determine Azure Stack HCI subscription status on <NODE>. Error: Error executing Get-AzureStackHCISubscriptionStatus: <reason>.` The cmdlet failed and the local registration-state policy did not return a trustworthy state.
  3. **Required cmdlet missing:** `Error checking subscription status on <NODE>: Get-AzureStackHCISubscriptionStatus cmdlet not found...`. The installed Azure Local management surface is incomplete.
  4. **No Azure Stack HCI subscription found:** the cmdlet completed successfully but returned no subscription whose name begins with `Azure Stack HCI`.
- **Who owns the fix.** A non-active subscription is owned by whoever owns the Azure subscription and billing. A connectivity failure is owned by the network / firewall / proxy admin. A missing registration is owned by the operator who registers the cluster with Azure.

> **Most common in the field (start here).** In practice the most common actionable triggers are a node that cannot determine the state because both sources are unavailable, or a missing registration. A subscription that is genuinely disabled is less common. Read the current `Detail` string first and start with the matching sub-mode in step 5. A cmdlet error by itself is not proof that this validator failed on current builds; confirm the emitted Status and Detail.

## Requirements

- Access to the Azure subscription the cluster is registered to, in the Azure portal, with permission to view the subscription's state (and, if it is disabled, to reactivate it or engage the subscription owner).
- The cluster registered with Azure (Azure Arc), and outbound connectivity from every node to the Azure Stack HCI cloud endpoints.
- A cluster node session to run `Get-AzureStackHCISubscriptionStatus` (the same cmdlet the check runs) for authoritative confirmation.
- A connected Azure deployment. This check does not run for `Azure.local` disconnected deployments.

## Troubleshooting Steps

### 1. Confirm the failure and see where it appears

Every system health check (the daily one, or one you start with
`Invoke-SolutionUpdatePrecheck -SystemHealth`) writes a JSON result file to the
`Updates\HealthCheck\System` folder on the cluster's infrastructure share. The health
check that runs before a specific update writes to that update's own folder instead
(see the `Get-SolutionUpdate` block below). Read the newest file and flag the
subscription-state check:

```powershell
# 'System' reads the system health check. For a blocked update, set this to the update's Folder value from the Get-SolutionUpdate block below.
$folder = 'System'
$base = Join-Path 'C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\Updates\HealthCheck' $folder
if (-not (Test-Path $base)) {
    $base = Get-ChildItem 'C:\ClusterStorage' -Directory -ErrorAction SilentlyContinue |
        ForEach-Object { Join-Path $_.FullName "Shares\SU1_Infrastructure_1\Updates\HealthCheck\$folder" } |
        Where-Object { Test-Path $_ } | Select-Object -First 1
}
$latest = $null
if ($base) {
    $latest = Get-ChildItem $base -Filter 'HealthCheckResult.EnvironmentChecker.*.json' -ErrorAction SilentlyContinue |
        Sort-Object LastWriteTime -Descending | Select-Object -First 1
}
if (-not $latest) {
    Write-Warning "No HealthCheck result file found in the '$folder' folder; use the authoritative on-box check below, or read Event ID 17205 on the machine that ran the health check."
} else {
    Write-Host "Reading: $($latest.FullName) (written $($latest.LastWriteTimeUtc.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC)"
    $records = @((Get-Content $latest.FullName -Raw | ConvertFrom-Json) |
        Where-Object { $_.Name -like '*Subscription_State*' })
    if ($records.Count -eq 0) {
        Write-Warning "This file has no AzStackHci_Subscription_State record. That isn't a pass: use the authoritative on-box check below."
    }
    $records | ForEach-Object {
        [pscustomobject]@{
            Status = $_.AdditionalData.Status
            Source = $_.AdditionalData.Source
            Detail = $_.AdditionalData.Detail
        }
    }
}
```

The same record is in the Windows event log as Event ID 17205 in `AzStackHciEnvironmentChecker`, but only on the machine that ran the health check. It's also in the Azure portal on the cluster's **Updates** tab when a pre-update health check fails. When the cluster share is unreadable, read the same result straight from the event log.

The health check runs on the machine that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters) at the time. This shows its current owner:

```powershell
Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group' | Format-Table Name, OwnerNode, State
```

Run the next block on that machine. If it prints no rows (or a "No events were found" error), or only old ones, the role may have moved since the health check ran: run it on each node and use the newest records:

```powershell
Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath "*[System[(EventID=17205)]]" |
  ForEach-Object { try { $_.Message | ConvertFrom-Json } catch { } } |
  Where-Object { $_.Name -eq 'AzStackHci_Subscription_State' } |
  Sort-Object { $_.Timestamp } -Descending |
  Select-Object -First 10 @{n='Time (UTC)';e={$_.Timestamp.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)}}, @{n='Status';e={$_.AdditionalData.Status}}, @{n='Source';e={$_.AdditionalData.Source}}, @{n='Detail';e={$_.AdditionalData.Detail}}
```

Compare the `Time (UTC)` column across nodes, and with the update's `HealthCheckDate` if an update is blocked; the check's event is logged a few minutes before that time. No rows means this machine has no record of the check: either it didn't run the health check, or no health check has run the check. Neither is a pass.

**The Environment Checker also writes its own log and report on the machine that ran the health check.** A health check run writes to the log `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker.log` and the report pair `AzStackHciEnvironmentReport.json` and `.xml` in the same folder. A `_<yyyyMMdd-HHmmss>` suffix is added to their names only when the run's last step archives them, and a run in which this check fails stops before that step, so the newest files, and those of a run this check failed, can still have the plain names. The log has lines tagged `[Test-AzureStackHCISubscriptionState]`: one lists the subscription names and states the cmdlet returned (with more than one subscription, all the names come first, then all the states, in the same order), and a later one is the same `Detail` string. If the cmdlet failed, that line instead reads `No AllSubscriptions data returned from <NODE>`, followed by a warning line with the cmdlet's error. The report holds the `AzStackHci_Subscription_State` record; search it with `Select-String`, because `ConvertFrom-Json` in Windows PowerShell 5.1 can't read that file. The health check doesn't write this check to the `AzStackHciEnvironmentChecker.log` under a user's `%USERPROFILE%\.AzStackHci\` folder. These files are only on the machine that ran the health check (the role owner above), so read them there; the HealthCheckResult JSON above is the copy on the cluster share.

```powershell
$log = Get-ChildItem (Join-Path $env:LocalRootFolderPath 'MASLogs') -Filter 'AzStackHciEnvironmentChecker*.log' -ErrorAction SilentlyContinue |
    Where-Object { $_.Name -match '^AzStackHciEnvironmentChecker(_\d{8}-\d{6})?\.log$' } |
    Sort-Object LastWriteTime -Descending | Select-Object -First 1
if (-not $log) {
    Write-Warning "No Environment Checker log in MASLogs on this machine. Run this on the machine that ran the health check."
} else {
    Write-Host "Reading: $($log.FullName)"
    Select-String -Path $log.FullName -SimpleMatch '[Test-AzureStackHCISubscriptionState]' | ForEach-Object { $_.Line }
}
```

No lines means the newest log on this machine has no record of the check; it isn't a pass.

If the customer noticed this because a pending update will not start, confirm it is the blocker:

```powershell
Get-SolutionUpdate |
    Select-Object @{ n = 'Folder'; e = { ($_.ResourceId -split '/')[-1] } },
        DisplayName, Version, State, HealthState,
        @{ n = 'HealthCheckDate (UTC)'; e = { if ($_.HealthCheckDate -gt [datetime]::MinValue) { $_.HealthCheckDate.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture) } } } |
    Format-Table -AutoSize
```

An empty `HealthCheckDate (UTC)` means no health check has run for that update.
`HealthState = Failure` with a recent `HealthCheckDate` means the newest health check
for that update failed. To see whether this check is what failed, set `$folder` in the
first block in this step to the update's `Folder` value (for example
`$folder = '<Folder value>'`) and run it again. Its `Reading` line shows when that
result file was written, in UTC, so you can compare it with the update's
`HealthCheckDate`. If that folder has no result file, the file has no record for this
check, or the times don't match, use the authoritative on-box check below.

**Confirm directly on the node (authoritative).** Run the same cmdlet the check runs and read the "Azure Stack HCI" subscription's status:

```powershell
Get-AzureStackHCISubscriptionStatus | Where-Object SubscriptionName -like 'Azure Stack HCI*' |
    Select-Object SubscriptionName, Status
```

`Status = Active` is healthy. Any other value or no matching row is
actionable. A cmdlet error by itself is **inconclusive** on current builds because
the validator can still return `SUCCESS` from the independently readable Active
local-policy fallback. After any cmdlet error, use the refreshed validator result
and branch on its emitted `AdditionalData.Status` and `AdditionalData.Detail`.

**Where this does NOT appear.** This is an Azure registration/billing signal, not a Windows failover-cluster state, so do not spend time looking for it in the cluster tooling:

- **Cluster logs**: not evident in `Get-ClusterLog` (a subscription-state result is not a failover-cluster event and is never written there).
- **Windows Failover Cluster Manager**: not evident in Failover Cluster Manager (the subscription is not a clustered role, resource, or node property).
- **Windows Admin Center (standalone host)**: not evident for this check (a standalone Windows Admin Center may show a general Azure-connection or registration warning, but does not distinctly flag the `AzStackHci_Subscription_State` result; confirm via the on-box cmdlet above or the Azure portal).
- **Windows Admin Center in the Azure portal**: not evident for this check (use the cluster's **Updates** blade or the subscription's status in the Azure portal instead).

### 2. What it looks like: example failure signatures

A healthy node reads:

```
Azure Stack HCI Subscription is active on computer NODE01.
```

A node that needs attention reports Status FAILURE with one of the following `Detail` strings. Each maps to a different fix.

**Sub-mode 1: subscription not Active (the headline case).**

```
Azure Stack HCI Subscription is inactive on computer NODE01.
```

The subscription is registered but its Azure state is not `Active` (for example Disabled, Warned, or Deleted). Fix it in Azure (step 5, "Subscription not Active").

**Sub-mode 2: neither subscription source produced a trustworthy state.** The current fail-closed `Detail` begins:

```
Cannot determine Azure Stack HCI subscription status on NODE01. Error: Error executing Get-AzureStackHCISubscriptionStatus: Unable to connect to service.
```

- `Unable to connect to service.` / `Operation timed out.`: the cmdlet could not reach its service and the local registration policy was also unavailable. Work the connectivity path in step 5.
- A cmdlet error can still produce SUCCESS when the local policy independently reports Active. Always read the emitted Status and Detail rather than treating any command error as a validator failure.

**Sub-mode 3: the required cmdlet is missing.**

```
Error checking subscription status on NODE01: Get-AzureStackHCISubscriptionStatus cmdlet not found on NODE01
```

Preserve the installed module and solution versions and escalate. Do not install an arbitrary gallery module or copy a cmdlet from another cluster.

**Sub-mode 4: no Azure Stack HCI subscription found.**

```
Azure Stack HCI Subscription not found on computer NODE01.
```

The cmdlet completed successfully but returned no matching Azure Stack HCI
subscription. Use the support-led registration recovery boundary in step 5.

> A failure can occasionally appear with an **empty** `Detail` (a transient evaluation during Update or Upgrade). Re-run the readiness check (step 6). If it clears, it was transient. If it persists, run the authoritative on-box cmdlet in step 1 to see the real state, and branch on that.

### 3. Identify the affected nodes

The check runs per node, so confirm which nodes are failing and read each node's live subscription state:

```powershell
Invoke-Command -ComputerName (Get-ClusterNode).Name -ScriptBlock {
    try {
        $sub = Get-AzureStackHCISubscriptionStatus -ErrorAction Stop |
               Where-Object SubscriptionName -like 'Azure Stack HCI*'
        [pscustomobject]@{ Status = if ($sub) { $sub.Status } else { 'NotFound' }; Error = $null }
    } catch {
        [pscustomobject]@{ Status = 'Error'; Error = $_.Exception.Message }
    }
} | Sort-Object PSComputerName | Select-Object PSComputerName, Status, Error
```

Nodes reporting `Active` are healthy. Nodes reporting another `Status` or `NotFound`
need the matching remediation. An `Error` row is inconclusive by itself because the
validator can still return `SUCCESS` from the local-policy fallback. For an `Error`,
read the fresh emitted validator `AdditionalData.Status` and `AdditionalData.Detail`
before deciding that the node needs remediation.

### 4. Consequences if you do not fix this

If the subscription stays not-Active, the cluster loses its Azure management plane: Arc-managed updates stop arriving, and portal management degrades. Solution updates are blocked at this Arc Integration readiness check until it passes. The cluster keeps running its local VMs and workloads, but it is unmanaged from Azure until the subscription is Active again. A connectivity or registration failure has the same update-blocking effect until connectivity or registration is restored.

### 5. Remediation

Match the `Detail` string from step 2 to the sub-mode and apply the matching fix. All of these are Azure-side or network-side changes; none of them drain nodes or disrupt running VMs.

**Sub-mode: subscription not Active** (`... Subscription is inactive on computer <NODE>`).

1. In the Azure portal, open **Subscriptions** and find the subscription the cluster is registered to.
2. Check its **Status**. If it is Disabled, Warned, Past due, or Expired, the subscription itself needs to be returned to **Active**.
3. Resolve the underlying cause with the subscription owner or Azure Billing / Support: a lapsed payment method, a spending limit reached, a policy or manual disable, or an expired offer. This is not an Azure Local change; it is an Azure subscription change.
4. Once the subscription is Active again, re-run the readiness check (step 6).

Risk: [LOW RISK] on the cluster. Reactivating a subscription is an Azure billing / management action and does not change the cluster.

If the subscription is Active but the cluster registration is missing, stop and use
the separate [HIGH RISK] registration-recovery boundary under **Not registered** below.

**Sub-mode: cannot connect to Azure** (`Unable to connect to service` / `Operation timed out`).

1. From an affected node, confirm outbound connectivity to the required Azure Local endpoints (the same endpoints registration and Arc use). Firewall, proxy, or DNS changes are the usual cause. For the full list of required outbound endpoints and ports, see [Firewall requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/concepts/firewall-requirements).
2. If the cluster uses a proxy, confirm the proxy is configured and reachable. See [Troubleshooting External Connectivity Failures in Environment Checker](./Troubleshooting-External-Connectivity-Failures-in-Environment-Checker.md) and the connectivity guidance in [Troubleshooting Connectivity Test DNS](./Troubleshooting-Connectivity-Test-Dns.md).
3. Re-run `Get-AzureStackHCISubscriptionStatus` (step 1) from the node; when connectivity is restored it returns the subscription with a real `Status`.

Risk: [LOW RISK]. Restoring outbound connectivity or a proxy setting does not disrupt running workloads.

**Sub-mode: not registered** (`Azure Stack HCI is not registered with Azure`, or no subscription found).

1. Stop before running `Unregister-AzStackHCI`, `Register-AzStackHCI`, or
   `Register-AzStackHCI -RepairRegistration`. On a cloud-deployed Azure Local
   cluster, an out-of-band unregister or register attempt can remove or orphan the
   cluster resource while leaving the Arc Resource Bridge, custom location, Arc
   machines, and on-premises control plane in a state the manual cmdlet cannot
   safely adopt.
2. Capture the current registration and Azure footprint without changing it:

   ```powershell
   Get-AzureStackHCI |
       Select-Object ClusterStatus, RegistrationStatus, AzureResourceUri,
           AzureTenantId
   Get-AzureStackHCISubscriptionStatus
   azcmagent show
   ```

3. Open a Microsoft support case or engage the deployment owner with the captured
   output, the failing Event ID 17205 payload, and the deployment method. The safe
   recovery path depends on how the cluster was deployed and which Azure resources
   still exist. A cloud-deployed cluster can require the deployment orchestrator to
   recreate or repair the preconfigured Azure resource before registration can
   recover.
4. Run a registration command only when the applicable Microsoft procedure or
   support engineer has confirmed the current resource state, target subscription,
   resource group, tenant, and exact recovery command.
5. After the supported recovery completes, re-read
   `Get-AzureStackHCISubscriptionStatus` and rerun the readiness check.

Risk: [HIGH RISK]. Registration commands change the cluster's Azure identity and
control-plane binding. Do not use them as a generic troubleshooting reset.

> **Related:** if the `Detail` instead reads `The provided account MSI@... does not have access to subscription`, that is a different check (the Arc integration validator's access check), not this one. See [Troubleshooting MSI Does Not Have Access to Subscription](./Troubleshooting-MSI-Does-Not-Have-Access-To-Subscription.md).

### 6. Verification: prove the failure cleared

First run the block in step 3 again. Every node should have a row, and every row
should read `Active`. A missing row, `NotFound`, another status, or an `Error` row
means the fix isn't confirmed on that node.

Then run a system health check so the validator re-evaluates and refreshes the
cluster-wide readiness record. `Invoke-SolutionUpdatePrecheck` returns as soon as the
health check starts, so this block waits for it. It first waits for a health check
that is already running to finish, then starts a new one and waits until
`HealthState` is no longer `InProgress` and `HealthCheckDate` is newer than before.
Each wait stops after two hours. Paste or run the whole block at once.

```powershell
& {
    $deadline = (Get-Date).AddHours(2)
    $state = Get-SolutionUpdateEnvironment -ErrorAction Stop
    while ("$($state.HealthState)" -eq 'InProgress' -and (Get-Date) -lt $deadline) {
        Start-Sleep -Seconds 60
        $state = Get-SolutionUpdateEnvironment -ErrorAction Stop
    }
    if ("$($state.HealthState)" -eq 'InProgress') {
        'HEALTH_CHECK_NOT_FINISHED'
        return
    }
    $before = $state.HealthCheckDate
    Invoke-SolutionUpdatePrecheck -SystemHealth -ErrorAction Stop | Out-Null
    $deadline = (Get-Date).AddHours(2)
    do {
        Start-Sleep -Seconds 60
        $state = Get-SolutionUpdateEnvironment -ErrorAction Stop
        $done = "$($state.HealthState)" -ne 'InProgress' -and $state.HealthCheckDate -gt $before
    } while (-not $done -and (Get-Date) -lt $deadline)
    if (-not $done) {
        'HEALTH_CHECK_NOT_FINISHED'
    } else {
        'HEALTH_CHECK_FINISHED: HealthState ' + $state.HealthState + ', HealthCheckDate (UTC) ' +
            $state.HealthCheckDate.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)
    }
}
```

`HEALTH_CHECK_FINISHED` shows the overall result of the new health check. `HealthState`
covers every check in the run, not just this one. Because this check is Critical, its
failure makes `HealthState` `Failure`. A failure of another Critical check does the
same, and a `Warning` comes from checks of lower severity. So read this check's own
record: run the first block in step 1 with `$folder = 'System'`. Its `Reading` line
should show the time of `HealthCheckDate` or a few minutes before it (a run also writes
a second result file, and `HealthCheckDate` is the time of whichever was written
last), and every row should read `SUCCESS`.
If that file has no record of this check, this health check didn't run it, and the
step 3 result is your confirmation.

`HEALTH_CHECK_NOT_FINISHED` means a wait ran out after two hours: a health check that was
already running didn't finish, or the new one left no new result. Don't start
another health check. Contact Microsoft Support with the output of
`Get-SolutionUpdateEnvironment | Format-List HealthState, HealthCheckDate`.

If the block stops with an error instead, starting the health check or reading its state
failed. Run the block once more; it waits for a health check that is still running. If
it stops with an error again, contact Microsoft Support with both errors.

> **Note:** the Azure portal readiness view and the cluster-wide health-check result refresh only when a full health check or `Invoke-SolutionUpdatePrecheck` runs, not on a targeted per-node re-test, so confirm the fix with `Get-AzureStackHCISubscriptionStatus` on the nodes rather than waiting on the portal.

## Glossary

- **Azure Stack HCI subscription:** the Azure subscription the Azure Local cluster is registered to, which carries its Azure management plane and billing. The check passes only when this subscription reports `Status = Active`.
- **`Get-AzureStackHCISubscriptionStatus`:** the on-node cmdlet that returns the registered subscriptions and their status. This check runs it and reads the `Azure Stack HCI` subscription's `Status`.
- **Arc Integration validator:** the Environment Validator component (`Invoke-AzStackHciArcIntegrationValidation`, surfaced as `Test-AzStackHciArcIntegration`) that validates the cluster's Azure / Arc integration during Update and Upgrade readiness. This subscription-state check (`Test-AzureStackHCISubscriptionState`) is excluded during Deployment and for `Azure.local`.
- **Active:** the healthy subscription state. Disabled, Warned, Past due, Expired, or Deleted are non-active states that fail this check.

# Source Articles

- [Firewall requirements for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/concepts/firewall-requirements)
- [Azure Local registration overview](https://learn.microsoft.com/en-us/azure/azure-local/deploy/register-with-azure)
