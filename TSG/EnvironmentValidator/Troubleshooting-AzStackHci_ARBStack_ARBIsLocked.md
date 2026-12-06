# AzStackHci_ARBStack_ARBIsLocked

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 200px;">Name</th>
    <td><strong>AzStackHci_ARBStack_ARBIsLocked</strong></td>
  </tr>
  <tr>
    <th style="text-align:left;">Validator / test</th>
    <td><code>Test-ARBIsNotLocked</code> (run with <code>Invoke-AzStackHciARBStackValidation</code>)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Component</th>
    <td>ARB Stack (Environment Validator / Environment Checker)</td>
  </tr>
  <tr>
    <th style="text-align:left;">Severity</th>
    <td><strong>Informational</strong> severity. A lock reports a <strong>FAILURE</strong> status, but that doesn't stop an update from starting: the update fails later, at its ARB upgrade step. See the detection note.</td>
  </tr>
</table>

> **At a glance**
> - **What it is:** an Environment Validator (Environment Checker) check that confirms the **Arc Resource Bridge (ARB)** appliance resource in Azure has **no resource lock** on it.
> - **Why it matters:** a `ReadOnly` or `CanNotDelete` lock on the ARB blocks the ARB upgrade step of an Azure Local solution update, which fails with `ApplianceResourceScopeLocked`. This check surfaces that condition **before** the update so you can clear it first.
> - **Owner:** operator / whoever applied the Azure resource lock. This is not an Azure Local software defect; the fix is to remove the lock.
> - **Read the Status and Detail:** this check reports a **FAILURE** status when the ARB is locked (or when it cannot sign in to Azure to check). The result **Detail** names the condition. See the detection note below.

## Overview

The Arc Resource Bridge (ARB) is represented in Azure as a `Microsoft.ResourceConnector/appliances` resource. When an Azure resource **lock** (`ReadOnly` or `CanNotDelete`) is placed on that appliance (or on its resource group or subscription, since locks are inherited), the ARB upgrade that runs during an Azure Local solution update is blocked and fails with `ApplianceResourceScopeLocked`. This check runs `az lock list` against the ARB appliance and reports a failure if any lock is present, so the lock can be removed before the update runs.

- **Severity:** the check is defined at Informational severity. It reports a **FAILURE status** when a lock is found, but an Informational result doesn't fail the health check (`HealthState` changes only for Critical and Warning results) and doesn't stop a solution update from starting. The update then fails when it reaches the ARB upgrade step (`UpgradeArbAndExtensions`) with `ApplianceResourceScopeLocked`. Treat a failure as actionable, and remove the lock before you start the update.
- **When it runs:** the ARB Stack validator runs this check during **Update** and **Upgrade** readiness (it is intentionally skipped for initial **Deployment**, when no ARB exists yet). In practice you see it as part of a pre-update health check.
- **Read the Status and Detail (IMPORTANT).** A healthy node reports Status SUCCESS with Detail `ARB is not locked as expected.`. A node needs attention when the Status is **FAILURE** and the Detail reads `ARB is locked, <N> locks found...`. A FAILURE whose Detail mentions signing in to Azure is a different problem (see step 2).
- **Who owns the fix.** Whoever applied the lock (often applied intentionally to protect the resource, or inherited from a resource-group or subscription lock). The operator removes the lock from every scope that applies it, then re-runs the readiness check.

## Requirements

- Access to the Azure subscription that contains the ARB appliance, with permission to view and delete resource locks (removing a lock requires `Microsoft.Authorization/locks/delete`, which is included in the **Owner** and **User Access Administrator** roles).
- The Azure CLI (`az`), or the Azure portal, to view and remove the lock.
- The ARB appliance's name and resource group (this guide shows how to find them).

## Troubleshooting Steps

### 1. Confirm the failure and see where it appears

Read the check result and confirm the Status is FAILURE with a lock Detail. Read the newest health-check result file and flag the ARB lock check:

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
    Write-Warning "No HealthCheck result on this node; use the az lock query below or read the AzStackHciEnvironmentChecker event log (Event ID 17205)."
} else {
    (Get-Content $latest.FullName -Raw | ConvertFrom-Json) | ForEach-Object { $_ } |
        Where-Object { $_.Name -like '*ARBIsLocked*' } |
        ForEach-Object {
            [pscustomobject]@{
                Status = $_.AdditionalData.Status
                Detail = $_.AdditionalData.Detail
            }
        }
}
```

The same record is on the Windows event log as Event ID 17205 in `AzStackHciEnvironmentChecker`. For the other places the result appears, see the table below.

**Confirm directly against Azure (authoritative).** List the locks on the ARB appliance. First find the appliance, then list its locks:

```powershell
# Find the ARB appliance (name + resource group)
az resource list --resource-type "Microsoft.ResourceConnector/appliances" --query "[].{name:name, rg:resourceGroup}" -o table

# List locks on it (replace <arbName> and <arbRG> from the line above)
az lock list --resource "<arbName>" --resource-type "Microsoft.ResourceConnector/appliances" --resource-group "<arbRG>" -o table
```

Any rows returned are the locks that trip this check. No rows means the ARB is not locked.

#### Where this failure appears

The system health check runs on one machine, the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group** role (**ECE Windows Service Cluster Group** on older clusters), and for that run the check's event and report files are written only there. A standalone Environment Checker run writes its own files under `%USERPROFILE%\.AzStackHci` on the node where it runs. `Get-ClusterGroup | Where-Object Name -in 'Azure Stack HCI Orchestrator Service Cluster Group', 'ECE Windows Service Cluster Group'` shows the current owner under either name. If the role has moved since the check ran, look on each machine.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The step 1 block prints the check's `Status` and `Detail` from the newest system health check result file, `Updates\HealthCheck\System\HealthCheckResult.EnvironmentChecker.<timestamp>.json` on the infrastructure share. That file is written only by the daily system health check and `Invoke-SolutionUpdatePrecheck -SystemHealth`. A run that fails still writes it if it reached the Environment Checker step (a validator exception adds an `Environment Validator Exception` record with `Status` `ERROR`), and only the newest few runs are kept. A pre-update health check for a specific update writes to `Updates\HealthCheck\<update name>\` instead, and a standalone Environment Checker run writes no file. Not every run includes every check, so the newest file may have no record for this one. If there is no file, or no record for the check, use Event ID 17205 on the machine that ran the check. |
| Azure portal | absent | Not characterized. |
| Windows event logs | shown | Log `AzStackHciEnvironmentChecker`, provider `AzStackHciEnvironmentChecker/Telemetry`, Event ID 17205, on the machine that ran the health check only. Every check writes Event ID 17205, so filter on the check name: convert the message from JSON and compare its `Name` with `AzStackHci_ARBStack_ARBIsLocked`, or search the message text for the name in quotes, `"AzStackHci_ARBStack_ARBIsLocked"`. The message puts two spaces after `"Name":`, so a search for `"Name": "AzStackHci_ARBStack_ARBIsLocked"` finds nothing. A failure is logged at level Warning with `AdditionalData.Status` `FAILURE`, and a pass at level Information with `SUCCESS`. |
| Cluster logs (`Get-ClusterLog`) | not-evident | The check writes nothing to the cluster log: the cluster log of every machine, generated for a period that includes a health check, has no line naming the check, `EnvironmentChecker` or the ARB. A resource lock is set in Azure, not on a cluster resource, so the cluster service never sees it. |
| Windows Failover Cluster Manager | not-evident | During a health check, the check doesn't change the state of any role, resource or node on any machine, and it logs no event in `Microsoft-Windows-FailoverClustering/Operational` and no failover clustering event in the System log, so Failover Cluster Manager shows nothing for it. A failover clustering warning or error, or a role or resource that isn't online, has another cause: investigate it separately. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |
| Component / tool log files (on disk) | shown | On the machine that ran the health check, each run writes a report pair, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentReport_<yyyyMMdd-HHmmss>.json` and `.xml`. The JSON holds the check's record under `ARBStack`, with `Name` `AzStackHci_ARBStack_ARBIsLocked`, its `Status` and `AdditionalData.Detail`. The run's log on the same machine, `$env:LocalRootFolderPath\MASLogs\AzStackHciEnvironmentChecker_<yyyyMMdd-HHmmss>.log`, has lines tagged `[Test-ARBIsNotLocked]` for the validator's steps (signing in to Azure with the managed identity, then looking for locks) and, when the check fails, an `[ERROR]` line with the failure Detail (`ARB is locked, <N> locks found...` or `Failed to login to Azure using MSI...`). A passing run logs no result line. |

### 2. What it looks like: example failure signatures

A healthy node reads:

```
ARB is not locked as expected.
```

A node that needs attention reads (Status FAILURE), naming the lock count and the ARB:

```
ARB is locked, 1 locks found. Please remove all the locks for the ARB (cluster-<id>-arcbridge) to proceed with the operation.
```

A different FAILURE mode is a sign-in problem rather than a lock (the check could not authenticate to Azure to look):

```
Failed to login to Azure using MSI. Error: <error text>
```

What each state means:

- **`ARB is locked, <N> locks found`**: one or more Azure resource locks are present on the ARB appliance (or inherited from its resource group or subscription). Remove them (step 5). This is the condition that blocks the ARB upgrade with `ApplianceResourceScopeLocked`.
- **`Failed to login to Azure using MSI`**: the check could not sign in to Azure to read the locks. This is a managed-identity or connectivity problem, not a lock. Resolve the sign-in issue first. See [Troubleshooting MSI Does Not Have Access to Subscription](./Troubleshooting-MSI-Does-Not-Have-Access-To-Subscription.md).

### 3. Identify the lock and the scope that applies it

Locks are inherited, so a lock on the ARB can live on the appliance itself, on its resource group, or on the subscription. List the locks so you remove the right one. The table view of `az lock list` leaves out each lock's ID, and the ID is what shows where the lock is defined, so these commands print it as `scope`:

```powershell
$arb = '<arbName>'; $rg = '<arbRG>'
# Locks on the appliance
az lock list --resource $arb --resource-type "Microsoft.ResourceConnector/appliances" --resource-group $rg --query "[].{name:name, level:level, scope:id}" -o table
# Locks on the resource group
az lock list --resource-group $rg --query "[].{name:name, level:level, scope:id}" -o table
# Every lock in the subscription
az lock list --query "[].{name:name, level:level, scope:id}" -o table
```

The resource group and subscription lists also show locks on other resources, which don't apply to the ARB: leave those alone. Read where each lock is defined from the part of `scope` before `/providers/Microsoft.Authorization/locks/`, and compare it without regard to case. Only these locks apply to the ARB:

- the appliance or a resource under it: that part is exactly the appliance's ID, `/subscriptions/<subscription-id>/resourceGroups/<arbRG>/providers/Microsoft.ResourceConnector/appliances/<arbName>`, or starts with that ID followed by `/`;
- its resource group: that part is exactly `/subscriptions/<subscription-id>/resourceGroups/<arbRG>`;
- the subscription: that part is exactly `/subscriptions/<subscription-id>`.

The same lock can appear in more than one list. Note each applicable lock's `name`, `level` (`ReadOnly` or `CanNotDelete`) and `scope`. You remove it at the scope where it is defined.

### 4. Consequences if you do not fix this

The Azure Local solution update will fail at the ARB upgrade step (`UpgradeArbAndExtensions`) with an `ApplianceResourceScopeLocked` error, because the update cannot modify the locked appliance. The update is blocked until the lock is removed. There is no data loss; the lock is protecting the resource, so confirm with whoever applied it before removing.

### 5. Remediation

Remove the lock from the scope where it is defined so the ARB upgrade can proceed.

**Most common fix (start here):** the block is usually a single `CanNotDelete` or `ReadOnly` lock on the ARB appliance (or inherited from its resource group). Delete that lock (portal Locks blade, or `az lock delete` below), then re-run the update. Removing a lock is an Azure metadata change: it does **not** restart the ARB or disrupt running VMs or AKS workloads. Coordinate with whoever applied the lock first (locks are often applied deliberately by a governance or resource-protection policy, or inherited from a subscription or resource-group lock set by a platform team).

**Remove the lock (Azure portal):**

1. Navigate to the ARB appliance resource in the Azure portal (resource type `Microsoft.ResourceConnector/appliances`), or to its resource group / subscription if the lock is defined there.
2. Under **Settings**, select **Locks**.
3. Identify the `ReadOnly` or `CanNotDelete` lock.
4. Click the delete (trash) icon next to the lock to remove it.

**Remove the lock (Azure CLI):**

```powershell
# Delete a lock defined on the appliance
az lock delete --name "<lockName>" --resource "<arbName>" --resource-type "Microsoft.ResourceConnector/appliances" --resource-group "<arbRG>"

# Or, if the lock is defined on the resource group or subscription:
az lock delete --name "<lockName>" --resource-group "<arbRG>"   # resource-group scope
az lock delete --name "<lockName>"                               # subscription scope

# Or, for any lock step 3 shows applies to the ARB, by its whole ID (its scope value):
az rest --method delete --url "<scope>?api-version=2016-09-01"
```

`az rest` prints nothing when the delete succeeds; step 6 confirms it. Use the `az rest` line for a lock on a resource under the appliance, which the `az lock delete` lines can't delete. Azure Resource Manager answers lock requests for an extension under the appliance with `NoRegisteredProviderFound`; if `az rest` fails that way for a lock that step 3 lists, contact Microsoft support.

After the lock is removed, re-run the Azure Local solution update; it will proceed past the scope-lock validation.

For the full background on the update-time failure this prevents (including the exact `ApplianceResourceScopeLocked` error and the retry step), see the canonical guides:

- [ARB upgrade fails with ApplianceResourceScopeLocked (appliance scope lock)](../Update/UpgradeArbAndExtensions_fails_ApplianceResourceScopeLocked.md)
- [Known issue: ScopeLockedError during ARB Upgrade](../Upgrade/Known-issue-ScopeLockedError-ARB-Upgrade.md)

**Changes:** deletes one Azure resource lock at the scope where it is defined. A lock on the appliance protects the ARB appliance resource and the extensions installed on it. A lock on the resource group or subscription also protects every other resource in that scope, so deleting it removes that protection from all of them, not only from the ARB. Nothing changes on the cluster machines, the ARB VM, or running VMs and AKS workloads. Confirm with the lock's owner first, since the lock may have been applied deliberately, and ask them whether to re-create it after the update finishes.

### 6. Verification: prove the failure cleared

Confirm no lock that applies to the ARB remains. This lists the locks on the appliance, the same list the check reads:

```powershell
az lock list --resource "<arbName>" --resource-type "Microsoft.ResourceConnector/appliances" --resource-group "<arbRG>" -o table
```

An empty result means the ARB is no longer locked. Then re-run the system health check so the validator re-evaluates. `Invoke-SolutionUpdatePrecheck -SystemHealth` returns as soon as the health check starts, and the health check itself takes several minutes or longer. The block below starts it and waits for it to finish, checking once a minute for up to 90 minutes. If a health check is already running, the block waits for that one to finish first and then starts a new one, because a run that started before your fix can still report the old result. This step changes no configuration; the health check writes new result files and events.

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

Then read the result with the step 1 block. It reads the newest result file, which is now the one the block named, and a healthy result reads `Status` `SUCCESS` with `Detail` `ARB is not locked as expected.`. If the step 1 block prints nothing, this run has no record for the check: read Event ID 17205 on the machine that ran the health check, as the table in step 1 describes, and use only records written after the start time the block printed. That time is in UTC; Event Viewer shows local time. Don't judge this check by `HealthState`: it's `Failure` only when a Critical check fails and `Warning` only when a Warning-severity check fails. This check is Informational, so it doesn't change `HealthState`, and a `Warning` or `Failure` there comes from other checks.

> **Note:** the cluster-wide health-check result refreshes only when a full health check or `Invoke-SolutionUpdatePrecheck -SystemHealth` runs, not on a targeted per-node re-test, so confirm the fix with `az lock list` rather than waiting for the next health check.

## Glossary

- **ARB (Arc Resource Bridge):** the on-cluster management appliance that projects Azure Local's Arc-enabled resources into Azure. It is represented in Azure as a `Microsoft.ResourceConnector/appliances` resource.
- **Resource lock:** an Azure Resource Manager control that prevents changes to a resource. A `CanNotDelete` lock blocks deletion; a `ReadOnly` lock blocks all writes. Locks are inherited, so a lock on a subscription or resource group also applies to the ARB inside it, and a lock on the ARB also applies to the extensions installed on it.
- **`ApplianceResourceScopeLocked`:** the error the ARB upgrade raises during a solution update when the appliance is locked; this check surfaces that lock ahead of the update.
