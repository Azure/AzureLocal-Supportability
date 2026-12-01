<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "troubleshoot",
  "products": ["Azure Local lifecycle management using .NET 10"],
  "detector": {
    "type": "command",
    "signal": "dotnet.exe --list-runtimes; Get-Service ECEAgent; Get-ClusterGroup *orch*"
  }
}
-->

# Troubleshoot a missing .NET 10 runtime on Azure Local

Use this guide when a required .NET 10 runtime is missing on an Azure Local node and an update or lifecycle-management component fails to start.

In short: find the nodes that lost a runtime, reinstall the .NET 10 runtimes from the installer package on those nodes, and confirm that the services run again. An Azure Local administrator can do this without restarting the node.

## Table of contents

- [Symptoms](#symptoms)
- [Where this failure appears](#where-this-failure-appears)
- [Diagnosis](#diagnosis)
- [Recovery](#recovery)
- [Verification](#verification)
- [Escalation](#escalation)

## Symptoms

- A required x64 .NET 10 runtime, `Microsoft.NETCore.App` or `Microsoft.AspNetCore.App`, is missing from the node, or `dotnet.exe` is missing.
- `ECEAgent`, the Enterprise Cloud Engine agent service that runs on every node, is not running, or the HCI Orchestrator role (cluster group `Azure Stack HCI Orchestrator Service Cluster Group`) is not online or failed to start.

Other Azure Local services on the node that run on .NET 10 can fail to start for the same reason. Running VMs keep running: Hyper-V and the cluster service don't use .NET 10. This is a software issue on the node, so no hardware, firmware, driver or network change is needed.

It was reported that .NET 10 was removed after updating from 10.0.6 to 10.0.15. We investigated and found that there was a known bug in older versions of the .NET installer in which, after an update, the next two administrator sign-ins removed both the old and the new version.

To find the exact versions impacted we did internal testing and found that versions of .NET 10.0.10 and below had the issue. These were installed for Azure Local versions from 2604 to 2607 inclusive. You should only see the issue when updating to 2610 or 2611, because those releases changed how updates are done in a way that exposes this bug. It will be fixed for 2701.

We have not validated that .NET 8 has the bug, but just in case, the steps include notes on what to do if .NET 8 is missing and you need it installed.

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The [Diagnosis](#diagnosis) check prints `dotnet.exe is missing` or `Required .NET 10 runtime Microsoft.AspNetCore.App is missing` (or `Microsoft.NETCore.App`) under the node's name. On the node, `dotnet --list-runtimes` lists no `Microsoft.NETCore.App 10.0` or no `Microsoft.AspNetCore.App 10.0` line. |
| Windows event logs | shown | Each time a service that needs the missing runtime tries to start, the .NET host writes an Error to the **Application** log on that node, with source `.NET Runtime` and Event ID **1023**. The message starts with `Description: A .NET application failed.`, names the service's executable on the `Application:` line, and says `You must install or update .NET to run this application.` Its `Framework:` line names the missing runtime and the version the service needs, in the form `Framework: 'Microsoft.AspNetCore.App', version '<version>' (x64)`, and the message then lists the versions it found. The command after this table lists these events. Service Control Manager entries in the System log were not characterized. |
| Windows Failover Cluster Manager | shown | Under **Roles**, the `Azure Stack HCI Orchestrator Service Cluster Group` role and its `Azure Stack HCI Orchestrator Service` resource show the same state that `Get-ClusterGroup` returns in the Diagnosis. The orchestrator service needs both .NET 10 runtimes, so it can't come online on a node that is missing one. Other roles whose services run on .NET 10 can fail the same way. An online role doesn't show that every node has the runtimes. |
| Component / tool log files | not-evident | The failing service writes nothing to its own log files, because the .NET host stops before the service's code runs. Logs of other components that call the service were not characterized. |
| Azure portal | not-evident | The Azure Local instance and machine pages don't list a node's .NET runtimes, its services or its Application log, so they can't show which runtime is missing. An update or other operation that needs one of the services above can fail or stop making progress there without naming the runtime. Use the [Diagnosis](#diagnosis) on the nodes, or the **Events** and **Services** tools in Windows Admin Center in the Azure portal, to find the cause. |
| Cluster logs (`Get-ClusterLog`) | shown | The cluster log records each state change of a cluster resource, such as the `Azure Stack HCI Orchestrator Service` resource going to `Failed` because its service can't start. It doesn't name the missing runtime, so use the event command after this table for the reason. `ECEAgent` is a node service, not a cluster resource, so the cluster log has no entry for it. |
| Windows Admin Center (standalone host) | shown | In a connection to a node, the **Events** tool lists the Application log's `.NET Runtime` Event ID 1023 errors described in the event log row, and the **Services** tool shows the state of `ECEAgent` and the other services. Neither tool lists the installed .NET runtimes; use the Diagnosis for that. |
| Windows Admin Center in the Azure portal | shown | Windows Admin Center in the Azure portal has the same **Events** and **Services** tools, with the same results as the standalone host. It needs the Windows Admin Center extension installed on the cluster. |

To list these events for the last 30 days, run this block from elevated Windows PowerShell on each node:

```powershell
& {
    $events = @()
    $readError = $null
    try {
        # 2592000000 milliseconds is 30 days
        $events = @(Get-WinEvent -LogName 'Application' -FilterXPath "*[System[Provider[@Name='.NET Runtime'] and (EventID=1023) and TimeCreated[timediff(@SystemTime) <= 2592000000]]]" -ErrorAction Stop |
            Where-Object { $_.Message -like '*You must install*' })
    } catch {
        # Get-WinEvent reports "no matching events" as an error; any other error means the log couldn't be read
        if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') { $readError = $_.Exception.Message }
    }
    if ($readError) {
        "READ_ERROR on ${env:COMPUTERNAME}: $readError"
    } elseif ($events.Count -eq 0) {
        "No .NET Runtime event 1023 for a missing runtime on $env:COMPUTERNAME in the last 30 days."
    } else {
        $events | Select-Object -First 10 -Property TimeCreated, MachineName, Message | Format-List
    }
}
```

Each event shows when it was written, the node and the full message. If the node has no such event in that period, the block says so in one line. If it prints `READ_ERROR` and a message, it couldn't read the log, so the result says nothing about the events. This happens, for example, in a session that isn't running as an administrator. Run it again from elevated Windows PowerShell, and resolve the error before you rely on this check.

## Diagnosis

From elevated x64 Windows PowerShell (Run as administrator) on a cluster node, run this check to inspect each node:

```powershell
$ErrorActionPreference = 'Stop'
$nodes = $null
$hciOrc = $null
$impacted_nodes = @()
$nodes = (Get-ClusterNode).Name
foreach ($node in $nodes) {
    try {
        $impacted = Invoke-Command -ComputerName $node -ScriptBlock {
            $ErrorActionPreference = 'Stop'
            Write-Host "`nChecking node: $env:COMPUTERNAME"
            $foundIssue = $false
            $dotnet = Join-Path $env:ProgramW6432 'dotnet\dotnet.exe'
            $dotnet_exists = Test-Path -LiteralPath $dotnet -PathType Leaf
            if (!$dotnet_exists) {
                Write-Host "dotnet.exe is missing; issue detected on $env:COMPUTERNAME."
                $foundIssue = $true
            }

            if ($dotnet_exists) {
                $runtimes = @(& $dotnet --list-runtimes)
                foreach ($framework in 'Microsoft.NETCore.App', 'Microsoft.AspNetCore.App') {
                    if (-not ($runtimes -like "$framework 10.0.*")) {
                        Write-Host "Required .NET 10 runtime $framework is missing; issue detected on $env:COMPUTERNAME."
                        $foundIssue = $true
                    }
                }
            }

            $service = Get-Service -Name 'ECEAgent'
            if ($service.Status -ne 'Running') {
                Write-Host "ECEAgent is $($service.Status) on $env:COMPUTERNAME; node could be impacted."
                $foundIssue = $true
            }

            if ($foundIssue) {
                Write-Host "Issues found on node $env:COMPUTERNAME"
            } else {
                Write-Host "No Issues found on node $env:COMPUTERNAME"
            }

            return $foundIssue
        }

        if ($impacted) {
            $impacted_nodes += @($node)
        }
    } catch {
        Write-Warning "Unable to assess node '$node': $($_.Exception.Message)"
    }
}

$hciOrc = @(Get-ClusterGroup -Name '*HCI Orchestrator*' | Where-Object { $_ })
if ($null -ne $hciOrc -and $hciOrc.Count -eq 0) {
    Write-Output "HCI Orchestrator cluster group not found; cluster could be impacted."
}
foreach ($group in $hciOrc) {
    if ($group.State -ne 'Online') {
        Write-Output "HCI Orchestrator '$($group.Name)' on owner '$($group.OwnerNode)' is $($group.State); cluster could be impacted."
    }
}
```

On a healthy node, the check prints `No Issues found on node` and the node's name. On a node that lost a runtime, the output looks like this:

```text
Checking node: NODE02
Required .NET 10 runtime Microsoft.AspNetCore.App is missing; issue detected on NODE02.
Issues found on node NODE02
```

Review the output under each node name:

- `dotnet.exe is missing` or `Required .NET 10 runtime Microsoft.AspNetCore.App is missing` (or `Microsoft.NETCore.App`): the node lost a runtime. This confirms the runtime-loss issue but does not prove which installer caused it. Services such as `ECEAgent` need two .NET 10 runtimes, `Microsoft.NETCore.App` and `Microsoft.AspNetCore.App`, so the check looks for each one and names any that is missing. If `dotnet.exe` is missing, the runtimes can't be listed on that node, so treat its .NET 10 runtimes as missing. The .NET Runtime installer in the package also installs `dotnet.exe`.
- `ECEAgent is Stopped on NODE02; node could be impacted.`, or an HCI Orchestrator line that ends in `cluster could be impacted.`: the node or cluster could be impacted, but neither alone confirms runtime loss. The orchestrator query is cluster-wide and is not expected to show a running group on every node. If the `ECEAgent` service or orchestrator group is missing (`Unable to assess node` with a message that the service can't be found, or `HCI Orchestrator cluster group not found`), contact Microsoft Support because this indicates a broader issue.
- `Unable to assess node`: the check didn't reach that node, and it isn't in `$impacted_nodes`. Resolve the error in that message before you rely on the result.

A successful remote check adds the node to `$impacted_nodes` when it detects a missing `dotnet.exe`, a missing .NET 10 runtime or a stopped `ECEAgent`; treat this as a candidate list, not an installer target list. The check accepts any 10.0 version. If a `.NET Runtime` event 1023 on a node names a newer 10.0 version than `dotnet --list-runtimes` lists there, treat that runtime as missing on that node too. The script also does not check `$LASTEXITCODE` after `--list-runtimes`, so verify the inventory command succeeds before relying on its result: on the node, `& "$env:ProgramW6432\dotnet\dotnet.exe" --list-runtimes` should print one line per runtime and leave `$LASTEXITCODE` at `0`.

For .NET 8, you should only see that no .NET 8 runtime is installed: `dotnet --list-runtimes` lists no `8.0` runtime. The check above doesn't test for .NET 8.

## Recovery

The package-inspection and installer blocks run remotely on every node in `$impacted_nodes`; the diagnosis itself checks every cluster node and is read-only. Before running the installer block, review this candidate list and retain only nodes where `dotnet.exe` or a required .NET 10 runtime is reported missing. To do that, set the list to those nodes by name in the same PowerShell window, for example `$impacted_nodes = @('NODE02', 'NODE03')`. A stopped `ECEAgent` alone means the node could be impacted, not that the runtime is missing. The installer block runs on every node left in the list, so do not include candidates without confirmed runtime absence. Installing the runtime does not require a restart.

`Get-ASArtifactPath` resolves the latest `Microsoft.DotNet10.Runtime.Installer` package on the node. The next block lists its executable installers, such as `aspnetcore-runtime-<version>-win-x64.exe` and `dotnet-runtime-<version>-win-x64.exe`, and checks them. The version depends on the Azure Local build: the first 2610 builds carry an earlier 10.0 version than later builds. Any package at version 10.0.11 or later includes the fix for the .NET installer bug described in [Symptoms](#symptoms), so it's fine to reinstall. What matters is that the `dotnet-runtime` and `aspnetcore-runtime` installers are present and that every installer in the package has the same version.

Expected result: for each node, the list of installers and then `Package version <version> on <node> can be installed.` If the block prints an error or a warning instead, stop and contact Microsoft Support.

For .NET 8 you would use the 'Microsoft.DotNet8.Runtime.Installer' package name. The block checks a .NET 8 package the same way, without the 10.0.11 minimum.

```powershell
foreach ($node in $impacted_nodes) {
    Invoke-Command -ComputerName $node -ScriptBlock {
        Write-Host "Inspecting the runtime package on $env:COMPUTERNAME"

        $ErrorActionPreference = 'Stop'

        $packagePath = Get-ASArtifactPath -NugetName 'Microsoft.DotNet10.Runtime.Installer' -ErrorAction Stop
        if (!$packagePath) {
            Write-Warning "The package 'Microsoft.DotNet10.Runtime.Installer' was not found on $($env:COMPUTERNAME). Stop and contact Microsoft Support."
            return
        }

        $installers = @(Get-ChildItem -LiteralPath $packagePath -Recurse -Filter '*.exe' -File -ErrorAction Stop)
        if ($installers.Count -eq 0) {
            Write-Warning "No executable installers were found on $($env:COMPUTERNAME). Stop and contact Microsoft Support."
            return
        }

        $installers | Select-Object FullName, @{ Name = 'ProductVersion'; Expression = { $_.VersionInfo.ProductVersion } } | Format-Table -AutoSize | Out-String -Width 400

        $versions = @($installers | ForEach-Object { if ($_.Name -match '-(\d+\.\d+\.\d+)-win-x64\.exe$') { $Matches[1] } } | Where-Object { $_ } | Sort-Object -Unique)
        $unversioned = @($installers | Where-Object { $_.Name -notmatch '-\d+\.\d+\.\d+-win-x64\.exe$' })
        $missing = @('dotnet-runtime', 'aspnetcore-runtime' | Where-Object { $prefix = $_; -not ($installers | Where-Object { $_.Name -like "$prefix-*" }) })
        if ($versions.Count -ne 1 -or $unversioned.Count -gt 0 -or $missing.Count -gt 0) {
            Write-Warning "The installers on $($env:COMPUTERNAME) don't all have one version, or an installer is missing (versions: $($versions -join ', '); missing: $($missing -join ', '); other files: $($unversioned.Name -join ', ')). Stop and contact Microsoft Support."
            return
        }
        $packageVersion = [version]$versions[0]
        if ($packageVersion.Major -eq 10 -and $packageVersion -lt [version]'10.0.11') {
            Write-Warning "The package on $($env:COMPUTERNAME) is version $($versions[0]), older than 10.0.11. Stop and contact Microsoft Support."
            return
        }
        "Package version $($versions[0]) on $($env:COMPUTERNAME) can be installed."
    }
}
```

After confirming the installer list, run each executable with `/install /quiet /norestart`. On each node, the installers usually finish in less than a minute.

**Changes:** installs the .NET runtimes from the package on each node in `$impacted_nodes`. The installers add only .NET components and don't restart the node.

```powershell
foreach ($node in $impacted_nodes) {
    Invoke-Command -ComputerName $node -ScriptBlock {
        Write-Host "Installing the approved runtime on $env:COMPUTERNAME"

        $packagePath = Get-ASArtifactPath -NugetName 'Microsoft.DotNet10.Runtime.Installer' -ErrorAction Stop
        $installers = @(Get-ChildItem -LiteralPath $packagePath -Recurse -Filter '*.exe' -File -ErrorAction Stop)

        foreach ($installer in $installers) {
            $process = Start-Process -FilePath $installer.FullName -ArgumentList '/install', '/quiet', '/norestart' -Wait -PassThru -ErrorAction Stop
            if ($process.ExitCode -ne 0) {
                Write-Warning "Installer $($installer.Name) failed or requested a reboot on $env:COMPUTERNAME (exit code $($process.ExitCode)). Stop and contact Microsoft Support."
                return
            }
        }
    }
}
```

Expected result: every installer exits with code `0`, and the block prints no warning. If an installer fails or requests a reboot, the block skips the remaining installers on that node and goes on to the next node. Do not reboot or repeatedly retry; preserve the warning, with its installer name and exit code, and contact Microsoft Support.

## Verification

Rerun the Diagnosis commands. Expected result: each node prints `No Issues found on node` and its name, and no line reports the HCI Orchestrator.

Also check every other service or cluster role that failed because of this issue, such as a service whose executable an event 1023 names on its `Application:` line, or a role that Failover Cluster Manager showed as failed. Each should now be running or online.

If `ECEAgent` is stopped on a node, or the orchestrator group or another of those components isn't running or online, start only that component.

**Changes:** starts the stopped service or cluster group. Nothing else changes.

- `ECEAgent`: on the node where it's stopped, run `Start-Service -Name ECEAgent`.
- HCI Orchestrator: run `Get-ClusterGroup "*HCI Orchestrator*" | Start-ClusterGroup`.
- Another service or cluster role: run `Start-Service -Name '<service name>'` on its node, or `Start-ClusterGroup -Name '<role name>'`.

Then rerun the Diagnosis. If you used the event check in [Where this failure appears](#where-this-failure-appears), run it again on each node where you started a service: it should list no event newer than the start. If it prints `READ_ERROR`, it couldn't read the log, and the start isn't confirmed. If a component still does not start, stop and contact Microsoft Support. When everything is running, retry the operation that first failed, such as the update. If it fails again, contact Microsoft Support.

## Escalation

Contact Microsoft Support if the package is unavailable, an installer fails or requests a reboot, a required runtime remains missing, or a component remains unhealthy. Provide the Azure Local solution version, affected node, runtime listing, service and cluster-group status, installer names and exit codes, the `.NET Runtime` Event ID 1023 events from the Application log (see [Where this failure appears](#where-this-failure-appears)), and any start/restart errors.

For background, see the Microsoft-maintained [ASP.NET Core issue 67128](https://github.com/dotnet/aspnetcore/issues/67128). It is not required to reproduce the issue before restoring a confirmed missing runtime.
