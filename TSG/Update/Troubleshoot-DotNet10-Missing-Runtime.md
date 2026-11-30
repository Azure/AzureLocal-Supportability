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

## Table of contents

- [Symptoms](#symptoms)
- [Where this failure appears](#where-this-failure-appears)
- [Diagnosis](#diagnosis)
- [Recovery](#recovery)
- [Verification](#verification)
- [Escalation](#escalation)

## Symptoms

- The required x64 .NET 10 runtime is missing from the node.
- `ECEAgent` is not running, or HCI Orchestrator is not online or failed to start.

It was reported that .NET 10 was removed after updating from 10.0.6 to 10.0.15. We investigated and found that there was a known bug in older versions of the .NET installer in which after updating and logging out and back in two the old and new version of the installer would be removed.

To find the exact versions impacted we did internal testing and found that versions of .NET 10.0.10 and below had the issue. These were installed for Azure Local versions from 2604 to 2607 inclusive. You should only see the issue when updating to 2610 or 2611 as we changed how updates were done that expose this bug and will be fixed for 2701.

We have not validated that .NET 8 has the bug but just incase I have included some notes for each step on how to mitigate if you are missing .NET 8 and need it installed.

## Where this failure appears

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | The [Diagnosis](#diagnosis) check prints `dotnet.exe is missing` or `Required .NET 10 runtime Microsoft.AspNetCore.App is missing` (or `Microsoft.NETCore.App`) under the node's name. On the node, `dotnet --list-runtimes` lists no `Microsoft.NETCore.App 10.0` or no `Microsoft.AspNetCore.App 10.0` line. |
| Windows event logs | shown | Each time a service that needs the missing runtime tries to start, the .NET host writes an Error to the **Application** log on that node, with source `.NET Runtime` and Event ID **1023**. The message starts with `Description: A .NET application failed.`, names the service's executable on the `Application:` line, and says `You must install or update .NET to run this application.` Its `Framework:` line names the missing runtime and the version the service needs, such as `Framework: 'Microsoft.AspNetCore.App', version '10.0.0' (x64)`, and the message then lists the versions it found. The command after this table lists these events. Service Control Manager entries in the System log were not characterized. |
| Windows Failover Cluster Manager | shown | Under **Roles**, the `Azure Stack HCI Orchestrator Service Cluster Group` role and its `Azure Stack HCI Orchestrator Service` resource show the same state that `Get-ClusterGroup` returns in the Diagnosis. The orchestrator service needs both .NET 10 runtimes, so it can't come online on a node that is missing one. An online role doesn't show that every node has the runtimes. |
| Component / tool log files | not-evident | The failing service writes nothing to its own log files, because the .NET host stops before the service's code runs. Logs of other components that call the service were not characterized. |
| Azure portal | absent | Not characterized. |
| Cluster logs (`Get-ClusterLog`) | absent | Not characterized. |
| Windows Admin Center (standalone host) | absent | Not characterized. |
| Windows Admin Center in the Azure portal | absent | Not characterized. |

To list these events for the last 30 days, run this on each node:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = '.NET Runtime'; Id = 1023; StartTime = (Get-Date).AddDays(-30) } -ErrorAction SilentlyContinue |
    Where-Object { $_.Message -like '*You must install*' } |
    Select-Object -First 10 -Property TimeCreated, MachineName, Message |
    Format-List
```

Each event shows when it was written, the node and the full message. No output means no such event on that node in that period.

## Diagnosis

From elevated x64 PowerShell on a cluster node, run this **[READ-ONLY]** check to inspect each node:

```powershell
$ErrorActionPreference = 'Stop'
$nodes = (Get-ClusterNode).Name
$impacted_nodes = $()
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

$hciOrc = Get-ClusterGroup -Name '*HCI Orchestrator*'
if ($hciOrc.State -ne 'Online') {
    Write-Output "HCI Orchestrator '$($hciOrc.Name)' on owner '$($hciOrc.OwnerNode)' is $($hciOrc.State); cluster could be impacted."
}
```

Review the output under each node name. A missing .NET 10 runtime confirms the runtime-loss issue but does not prove which installer caused it. A stopped `ECEAgent` or offline HCI Orchestrator means the node or cluster could be impacted; neither alone confirms runtime loss. Services such as `ECEAgent` need two .NET 10 runtimes, `Microsoft.NETCore.App` and `Microsoft.AspNetCore.App`, so the check looks for each one and names any that is missing. A successful remote check adds the node to `$impacted_nodes` when it detects a missing `dotnet.exe`, a missing .NET 10 runtime or a stopped `ECEAgent`; treat this as a candidate list, not an installer target list. If `dotnet.exe` is missing, the runtimes can't be listed on that node, so treat its .NET 10 runtimes as missing. The .NET Runtime installer in the package also installs `dotnet.exe`. The script also does not check `$LASTEXITCODE` after `--list-runtimes`, so verify the inventory command succeeds before relying on its result. The orchestrator query is cluster-wide and is not expected to show a running group on every node. If the `ECEAgent` service or orchestrator group is missing, contact Microsoft Support because this indicates a broader issue.

For .NET 8 you should only see that there is no .NET 8 runtimes installed.

## Recovery

The package-inspection and installer blocks run remotely on every node in `$impacted_nodes`; the diagnosis itself checks every cluster node and is read-only. Before running the installer block, review this candidate list and retain only nodes where `dotnet.exe` or a required .NET 10 runtime is reported missing. A stopped `ECEAgent` alone means the node could be impacted, not that the runtime is missing. The installer block runs on every node left in the list, so do not include candidates without confirmed runtime absence. Installing the runtime does not require a restart.

`Get-ASArtifactPath` resolves the latest `Microsoft.DotNet10.Runtime.Installer` package. List its executable installers and confirm they are the expected package contents:

For .NET 8 you would use the 'Microsoft.DotNet8.Runtime.Installer' package name.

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

        $installers | Select-Object FullName, @{ Name = 'ProductVersion'; Expression = { $_.VersionInfo.ProductVersion } }
    }
}
```

After confirming the installer list, run each executable with `/install /quiet /norestart`:

```powershell
foreach ($node in $impacted_nodes) {
    Invoke-Command -ComputerName $node -ScriptBlock {
        Write-Host "Installing the approved runtime on $env:COMPUTERNAME"

        $packagePath = Get-ASArtifactPath -NugetName 'Microsoft.DotNet10.Runtime.Installer' -ErrorAction Stop
        $installers = @(Get-ChildItem -LiteralPath $packagePath -Recurse -Filter '*.exe' -File -ErrorAction Stop)

        foreach ($installer in $installers) {
            $process = Start-Process -FilePath $installer.FullName -ArgumentList '/install', '/quiet', '/norestart' -Wait -PassThru -ErrorAction Stop
            if ($process.ExitCode -ne 0) {
                Write-Warning "Installer failed or requested a reboot (exit code $($process.ExitCode)). Stop and contact Microsoft Support."
                return
            }
        }
    }
}
```

Expected result: every installer exits with code `0`. Do not reboot or repeatedly retry if an installer fails or requests a reboot; preserve its exit code and contact Microsoft Support.

## Verification

Rerun the Diagnosis commands. Confirm the required x64 runtime is listed and `ECEAgent` and the orchestrator group are healthy. If either component is stopped or offline, start only the affected component using `Start-Service ECEAgent` and `Get-ClusterGroup "*HCI Orchestrator*" | Start-ClusterGroup` . If it does not start, please stop and contact Microsoft Support.

## Escalation

Contact Microsoft Support if the package is unavailable, an installer fails or requests a reboot, a required runtime remains missing, or a component remains unhealthy. Provide the Azure Local solution version, affected node, runtime listing, service and cluster-group status, installer names and exit codes, the `.NET Runtime` Event ID 1023 events from the Application log (see [Where this failure appears](#where-this-failure-appears)), and any start/restart errors.

For background, see the Microsoft-maintained [ASP.NET Core issue 67128](https://github.com/dotnet/aspnetcore/issues/67128). It is not required to reproduce the issue before restoring a confirmed missing runtime.
