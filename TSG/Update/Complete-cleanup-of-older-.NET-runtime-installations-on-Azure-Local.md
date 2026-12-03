# Complete cleanup of older .NET runtime installations on Azure Local

## Summary

Older .NET runtime files can remain on Azure Local nodes when post-update cleanup is pending. Completing a restart might not be sufficient: an administrator sign-in may be required to trigger the pending cleanup action.

The preferred resolution is to sign in interactively to each affected node using an administrator account. Remote RunOnce processing is an alternative if you have a large number of clusters or nodes. A final option of last resort is to delete the files manually, or through script.

Before you use any of these options, [check for pending .NET uninstall entries](#check-for-pending-net-uninstall-entries). On some nodes, signing in or processing RunOnce removes the .NET 10 runtime that Azure Local services need.

## Symptoms

- Older .NET runtime patch-version folders remain after an update and the required restart.
- Multiple patch versions of the same runtime are present.
- Security scanning tools might flag older installs.

The presence of multiple versions alone does not establish that cleanup is required. Applications can require different .NET versions to be installed side by side. Older patch versions may be cleanup candidates, but their presence alone does not establish that they are unused or safe to remove.

A security finding does not necessarily indicate leftover files or multiple installed versions. The installed runtime itself may require an update. Check the reported version and installation path, and confirm that the applicable Azure Local updates have been installed before choosing a cleanup method.

## Before you begin

- Confirm that this issue applies to your Azure Local release.
- Complete the update and any required restart using the supported Azure Local maintenance procedure.
- Use an account with administrator rights on each affected node.
- Record the installed runtime versions before making changes.
- For remote execution, use your organization's approved PowerShell remoting configuration and administrative access.

> **Important:** Do not remove an older major version solely because a newer major version is installed. Applications and platform components may still require it.

> [!WARNING]
> Check for pending .NET uninstall entries before you use any option in this article. .NET 10 installers at version 10.0.10 and earlier have a known issue. When a pending entry uninstalls one of these older versions, the older installer also schedules removal of the newer .NET 10 version, and the next administrator sign-in removes it. Azure Local services need .NET 10, so they then can't start. Signing in, processing RunOnce, and deleting folders don't avoid this, because the pending entry still runs at the next administrator sign-in. For background, see [ASP.NET Core issue 67128](https://github.com/dotnet/aspnetcore/issues/67128). If a required .NET 10 runtime is already missing, see [Troubleshoot a missing .NET 10 runtime on Azure Local](./Troubleshoot-DotNet10-Missing-Runtime.md).

You can check if there are multiple installed versions using the following scripts,

```powershell
# Replace these with real names
$servers = @("ServerA", "ServerB", "etc")

# Default 64-bit paths
[string[]]$folders = @(
    "C:\Program Files\dotnet\shared\Microsoft.NETCore.App\",
    "C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App\",
    "C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App\"
)

# This will print out the machine / folder / and versions
Invoke-Command -ComputerName $servers -ScriptBlock {
    param($folders)
    $existing_folders = $folders | Where-Object { Test-Path $_ }
    foreach ($folder in $existing_folders) {
        $sub_folders = Get-ChildItem -Path $folder -Directory
        if ($sub_folders.Count -gt 1) {
            $as_versions = $sub_folders | Foreach-Object { try { [version]$_.Name } catch {} }
            $grouped_versions = $as_versions | Group-Object -Property Major
            $grouped_versions | ForEach-Object {
                if ($_.Count -gt 1) {
                    Write-Verbose "[$env:COMPUTERNAME] Found $($_.Count) runtime-version folders found for major version $($_.Name) under $folder" -Verbose
                    $_.Group | ForEach-Object {
                        Write-Verbose "`t`tVersion: $($_)" -Verbose
                    }
                }
            }
        }
    }
} -ArgumentList @(, $folders)
```

## Check for pending .NET uninstall entries

When removal of a previous .NET version is deferred until the next administrator sign-in, the .NET installer writes an uninstall command to the RunOnce registry key. For more information, see [Choose when previous versions are removed](https://learn.microsoft.com/dotnet/core/install/windows#choose-when-previous-versions-are-removed). The command runs the cached installer of the version it removes with `/uninstall`, so the installer's file name shows which product, version and architecture that is.

The check compares that version with the runtime inventory for the same architecture: `%ProgramFiles%\dotnet` for x64 installers and `%ProgramFiles(x86)%\dotnet` for x86 installers. It labels an entry `OK` only when the command uninstalls a runtime of .NET 10 or earlier and the check finds a strictly newer installed version of every runtime that the installer removes. A version counts as installed only when its folder holds the runtime's `.deps.json` file, so an empty or partial folder left behind by an earlier removal doesn't count. Anything it can't prove is labeled `REVIEW`.

Run this check from elevated Windows PowerShell. Replace the example names with your nodes. It reads the registry and changes nothing.

```powershell
$servers = @('Node01', 'Node02')

$pendingDotNetCheck = {
    param([bool]$RemoveStop)
    $runOnceKeys = @(
        'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\RunOnce',
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce'
    )
    # Shared frameworks that each installer type puts in the runtime inventory.
    $frameworks = @{
        'dotnet-runtime'         = @('Microsoft.NETCore.App')
        'aspnetcore-runtime'     = @('Microsoft.AspNetCore.App')
        'windowsdesktop-runtime' = @('Microsoft.NETCore.App', 'Microsoft.WindowsDesktop.App')
        'dotnet-hosting'         = @('Microsoft.NETCore.App', 'Microsoft.AspNetCore.App')
    }
    # Inventory root for each installer architecture. Only x64 machines are covered.
    $roots = @{}
    $nativeArch = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
    if ($nativeArch -eq 'AMD64') {
        $roots['x64'] = Join-Path $env:ProgramW6432 'dotnet'
        if (${env:ProgramFiles(x86)}) { $roots['x86'] = Join-Path ${env:ProgramFiles(x86)} 'dotnet' }
    }
    $found = 0
    $removed = 0
    foreach ($key in $runOnceKeys) {
        # A missing key has no entries. Any other read error stops the check on this node.
        try { $item = Get-Item -LiteralPath $key -ErrorAction Stop } catch [System.Management.Automation.ItemNotFoundException] { continue }
        foreach ($name in @($item.GetValueNames() | Where-Object { $_ })) {
            $command = [string]$item.GetValue($name)
            if ($command -notmatch '(?i)dotnet|aspnetcore|windowsdesktop|\.NET|Package Cache') { continue }
            $found++
            $isUninstall = $command -match '(?i)(^|\s)[/-]uninstall(\s|$)'
            $result = "REVIEW: not a recognized .NET runtime uninstall; don't sign in to the node or process RunOnce. Contact Microsoft Support"
            if ($isUninstall -and $command -match '(?i)(dotnet-runtime|aspnetcore-runtime|windowsdesktop-runtime|dotnet-hosting|dotnet-sdk)-(\d+)\.(\d+)\.(\d+)(-win-([a-z0-9]+))?') {
                $family = $Matches[1].ToLowerInvariant()
                $version = [version]"$($Matches[2]).$($Matches[3]).$($Matches[4])"
                $arch = "$($Matches[6])".ToLowerInvariant()
                # The hosting bundle installs both runtimes for x64 and, by default, for x86.
                $archs = @($arch)
                if ($family -eq 'dotnet-hosting') { $archs = @('x64', 'x86') }
                $line = "$($version.Major).$($version.Minor)"
                $newestSame = @()
                $notNewer = @()
                $uncovered = @()
                $newerFound = @()
                if ($family -ne 'dotnet-sdk') {
                    foreach ($a in $archs) {
                        if (-not $roots.ContainsKey($a)) { $uncovered += $(if ($a) { $a } else { 'none in file name' }); continue }
                        foreach ($fw in $frameworks[$family]) {
                            $path = Join-Path $roots[$a] "shared\$fw"
                            $installed = @()
                            if (Test-Path -LiteralPath $path) {
                                # A version folder without the framework's .deps.json file is a remnant, not an installed runtime.
                                $installed = @(Get-ChildItem -LiteralPath $path -Directory |
                                    Where-Object { Test-Path -LiteralPath (Join-Path $_.FullName "$fw.deps.json") } |
                                    ForEach-Object { $v = $null; if ([version]::TryParse($_.Name, [ref]$v)) { $v } } |
                                    Where-Object { $_ -and $_.Major -eq $version.Major -and $_.Minor -eq $version.Minor })
                            }
                            # The hosting bundle skips x86 when installed with OPT_NO_X86, so an empty x86 inventory is not checked.
                            if ($family -eq 'dotnet-hosting' -and $a -eq 'x86' -and $installed.Count -eq 0) { continue }
                            $newest = $installed | Sort-Object -Descending | Select-Object -First 1
                            if ($newest -and $newest -gt $version) {
                                $newerFound += "$fw $newest ($a)"
                            } elseif ($newest -and $newest -eq $version) {
                                $newestSame += "$fw ($a)"
                            } else {
                                $notNewer += "$fw ($a)"
                            }
                        }
                    }
                }
                if ($family -ne 'dotnet-sdk' -and $version.Major -eq 10 -and $version.Minor -eq 0 -and $version.Build -le 10) {
                    $result = 'STOP: runs a .NET 10 installer at 10.0.10 or earlier'
                } elseif ($newestSame.Count -gt 0) {
                    $result = "STOP: removes $version, the newest installed $($newestSame -join ', ')"
                } elseif ($family -eq 'dotnet-sdk') {
                    $result = 'REVIEW: SDK uninstall; the check does not compare SDK versions'
                } elseif ($version.Major -gt 10) {
                    $result = "REVIEW: .NET $($version.Major) installer; the check can't confirm that it is free of the known issue"
                } elseif ($uncovered.Count -gt 0) {
                    $result = "REVIEW: installer architecture not covered by the check ($($uncovered -join ', '))"
                } elseif ($notNewer.Count -gt 0) {
                    $result = "REVIEW: no newer $line version installed for $($notNewer -join ', ')"
                } elseif ($family -eq 'dotnet-hosting') {
                    $result = 'REVIEW: hosting bundle; it also removes the ASP.NET Core Module for IIS, which the check cannot confirm is replaced'
                } else {
                    $result = "OK: removes older version $version; newer installed: $($newerFound -join ', ')"
                }
            }
            if ($RemoveStop -and $result -like 'STOP*') {
                Remove-ItemProperty -LiteralPath $key -Name $name -ErrorAction Stop
                $removed++
                $result = "REMOVED, was $result"
            }
            "$env:COMPUTERNAME | $result | $key | $name | $command"
        }
    }
    if ($found -eq 0) {
        "$env:COMPUTERNAME | No pending .NET uninstall entries in RunOnce"
    }
    if ($RemoveStop) {
        "$env:COMPUTERNAME | Removed $removed STOP entries"
    }
}

Invoke-Command -ComputerName $servers -ScriptBlock $pendingDotNetCheck -ArgumentList $false
```

Expected result: one line for each pending .NET entry, or one line for a node that has none. For example:

```text
NODE01 | No pending .NET uninstall entries in RunOnce
NODE02 | STOP: runs a .NET 10 installer at 10.0.10 or earlier | HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\RunOnce | {00000000-0000-0000-0000-000000000000} | "C:\ProgramData\Package Cache\{00000000-0000-0000-0000-000000000000}\aspnetcore-runtime-10.0.6-win-x64.exe" /uninstall /quiet
```

Act on the result for each node:

| Result | What it means | What to do |
| --- | --- | --- |
| `No pending .NET uninstall entries` | Nothing is waiting for an administrator sign-in. Options 1 and 2 don't remove any .NET version on this node. | Leave the older version in place, or follow [Option 3](#option-3-delete-net-folders-last-resort). |
| `OK` only | Each entry uninstalls an older version of .NET 10 or earlier with an installer that isn't affected by the known issue, and a newer version of each runtime it removes is installed for the same architecture. | Continue with Option 1 or Option 2. |
| `STOP` | The entry runs an affected .NET 10 installer, or it would remove the newest installed version of a runtime for that architecture. | Don't sign in to the node, don't process RunOnce, and don't delete folders. Remove the `STOP` entries as described next, then run the check again. If an older .NET 10 version that you want removed is still installed, contact Microsoft Support. |
| `REVIEW` | The check can't show that the entry is safe. For example: the command doesn't run a .NET installer with `/uninstall`; no newer version of that runtime and architecture is installed; the installer is for .NET 11 or later, or for an architecture the check doesn't cover, such as Arm64; it's a .NET SDK installer; or it's an ASP.NET Core Hosting Bundle, which also installs the ASP.NET Core Module for Internet Information Services (IIS). | Don't sign in to the node, don't process RunOnce, and don't delete folders. Contact Microsoft Support. The check labels the entry `REVIEW` on every run, and the removal step doesn't remove it, so Options 1, 2 and 3 stay closed on this node. |

If the check can't reach a node, or can't read a RunOnce key on it, it prints an error for that node instead of a result, and that node is not checked. Resolve the error and run the check again.

### Remove pending STOP entries

**Changes:** deletes the RunOnce values that the check labels `STOP` on each node in `$servers`. No .NET version is installed or removed. `OK` and `REVIEW` entries and other RunOnce values are not changed.

> [!WARNING]
> A deleted RunOnce value can't be recovered from the system. Before you run this block, save the output of the check: it lists each `STOP` entry with its key, name, and command, so you have a record even if this block is interrupted. The block also prints each value that it deletes. To restore a value, add it back on that node as a string value (`New-ItemProperty -PropertyType String`) with the same key, name, and command.

Run this block in the same PowerShell window as the check, because it uses the check's `$pendingDotNetCheck` script block. Set `$servers` to the nodes where the check reported `STOP`:

```powershell
$servers = @('Node02')

Invoke-Command -ComputerName $servers -ScriptBlock $pendingDotNetCheck -ArgumentList $true
```

Expected result: a `REMOVED, was STOP` line for each deleted value, the `OK` and `REVIEW` lines unchanged, and then `Removed <n> STOP entries` for each node. If the block reports an error, stop: values that it hasn't reached are unchanged. Run the check again. Each node should report no `STOP` line.

## Option 1: Sign in as an administrator

1. Identify each affected Azure Local node.
2. Run [Check for pending .NET uninstall entries](#check-for-pending-net-uninstall-entries) on those nodes. Continue only on nodes that report no `STOP` or `REVIEW` line.
3. Sign in interactively to the node using an account that is a member of the local Administrators group.

   **Changes:** the sign-in runs every pending RunOnce command on this node, including the .NET uninstall commands, which remove those .NET versions. Other nodes are not changed.
4. Allow the pending RunOnce cleanup action to execute.
5. Verify that the intended obsolete patch-version artifacts have been removed and required runtimes remain installed.
6. Run the check again before anyone signs in to the node again. If it reports a `STOP` line, remove that entry as described in [Remove pending STOP entries](#remove-pending-stop-entries) before the next sign-in. If it reports a `REVIEW` line, don't sign in to the node or process RunOnce again, and contact Microsoft Support. A runtime inventory alone doesn't show this case, because the newest version stays installed until that next sign-in.
7. Validate the health of affected services and applications.

Repeat these steps on each affected node. Signing in to one node does not process RunOnce on other nodes.

## Option 2: Process RunOnce remotely

For environments with many nodes, interactive sign-in to every node may be impractical. The following procedure invokes the 64-bit RunOnce executable and, when present, the 32-bit executable through PowerShell remoting. This invokes RunOnce processing remotely without performing a full interactive administrator sign-in.

Run [Check for pending .NET uninstall entries](#check-for-pending-net-uninstall-entries) first, and target only nodes that report no `STOP` or `REVIEW` line. After this procedure, run the check again before you run the procedure a second time or anyone signs in to the node. Each run processes pending entries again. If it reports a `STOP` line, remove that entry as described in [Remove pending STOP entries](#remove-pending-stop-entries). If it reports a `REVIEW` line, don't sign in to the node or process RunOnce again, and contact Microsoft Support.

> **Caution:** RunOnce processing is not limited to .NET cleanup. Other eligible pending RunOnce actions may also execute. User-specific actions run in the remote session's account context, which may differ from an interactive sign-in.
>
> Review pending actions and their impact before proceeding. Validate the procedure on one representative node before considering a wider rollout.

**Changes:** runs every pending RunOnce command on each node in `$servers`, including the .NET uninstall commands, which remove those .NET versions. Nodes not in `$servers` are not changed.

`runonce.exe` returns before the commands it starts have finished, and closing the remote session ends them, so the block waits until RunOnce processing on each node is done.

Replace the example names with your approved target nodes:

```powershell
$servers = @('Node01', 'Node02')

Invoke-Command -ComputerName $servers -ScriptBlock {
    # Process eligible RunOnce actions using the 64-bit executable.
    & "$env:SystemRoot\System32\runonce.exe" /Explorer

    # Process eligible RunOnce actions using the 32-bit executable, if present.
    $runOnce32 = "$env:SystemRoot\SysWOW64\runonce.exe"

    if (Test-Path -LiteralPath $runOnce32 -PathType Leaf) {
        & $runOnce32 /Explorer
    }

    # Wait for RunOnce processing in this session to finish before the session closes.
    $session = (Get-Process -Id $PID).SessionId
    Get-Process -Name runonce -ErrorAction SilentlyContinue | Where-Object { $_.SessionId -eq $session } | Wait-Process -Timeout 1800
}
```

If the block reports on a node that a `runonce` process "is not stopped in the specified time-out", RunOnce processing on that node was still running after 30 minutes, and closing the session ended it. RunOnce deletes each entry before it runs the command, so that cleanup won't run again by itself. Don't process RunOnce on that node again. Run the check on it, verify its runtime inventory, and contact Microsoft Support with both outputs.

Command completion alone does not establish that .NET cleanup succeeded. Verify the runtime inventory and remaining artifacts on every target node.

## Option 3: Delete .NET Folders (last resort)

Use manual removal only after the exact obsolete versions have been reviewed and confirmed safe to remove. For installer-managed installations, deleting folders is not a general substitute for uninstalling .NET.

The default 64-bit shared-runtime locations are:

```text
C:\Program Files\dotnet\shared\Microsoft.NETCore.App\<Version>
C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App\<Version>
C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App\<Version>
```

If you know the exact version that is impacting you then you can use this to find the machines that are impacted. In addition, there is a single line that you can uncomment if you want to have the script do the cleanup. I would first do this with the line commented out and once you feel confident then you can run it with the line uncommented.

Before removing a version folder:

1. Run [Check for pending .NET uninstall entries](#check-for-pending-net-uninstall-entries). If it reports `STOP`, remove those entries first. If it reports `REVIEW`, stop and contact Microsoft Support. Deleting a folder doesn't remove a pending entry, which still runs at the next administrator sign-in.
2. Confirm that a newer patch is installed within the same major/minor version line, runtime family, and architecture.
3. Confirm that applications and platform components no longer require the exact older version, including applications configured not to roll forward.
4. Confirm that the runtime is not currently in use.
5. Follow the approved maintenance and recovery procedure.
6. Remove only the specific obsolete version folder that has been approved for removal.
7. Complete the verification steps in this article.

Do not:

- Remove an entire runtime-family directory.
- Remove an older major version merely because a newer major version exists.
- Delete SDKs, host components, or unrelated .NET files.
- Force deletion of files that remain in use.

If there is uncertainty about a version or its dependencies, contact Microsoft Support before removing it.

The script does not determine whether removal is safe. Complete the dependency and maintenance checks before enabling deletion.

**Changes:** as written, nothing, because the `Remove-Item` line is commented out. With that line uncommented, it deletes the `$version` folder of each of the three shared runtimes on each node in `$servers` where the folder exists. Nodes not in `$servers` are not changed. Paste or run the whole block at once: it is wrapped in `& { }`, so a missing or malformed `$version` stops all of it, and each node refuses to act without an exact version or on a runtime folder itself.

> [!WARNING]
> A deleted runtime folder can't be recovered from the node. To restore that version, reinstall it.

```powershell
& {
    $version = "<Exact version you want to check. example: 10.0.15>"

    if ($version -notmatch '^\d+\.\d+\.\d+$') {
        throw 'Specify an exact stable runtime version, such as 10.0.14.'
    }

    # Replace these
    $servers = @("ServerA", "ServerB")

    [string[]]$roots = @(
        "C:\Program Files\dotnet\shared\Microsoft.NETCore.App",
        "C:\Program Files\dotnet\shared\Microsoft.AspNetCore.App",
        "C:\Program Files\dotnet\shared\Microsoft.WindowsDesktop.App"
    )

    Invoke-Command -ComputerName $servers -ScriptBlock {
        param([string[]]$roots, [string]$version)
        # Second guard: never act without an exact version, or on a runtime folder itself.
        if ([string]::IsNullOrWhiteSpace($version) -or $version -notmatch '^\d+\.\d+\.\d+$') {
            throw "$($env:COMPUTERNAME): no exact version was given, so nothing was checked or removed."
        }
        foreach ($root in $roots) {
            $folder = Join-Path $root $version
            if ((Split-Path -Leaf $folder) -ne $version -or $folder.TrimEnd('\') -eq $root.TrimEnd('\')) {
                Write-Warning "$($env:COMPUTERNAME): $folder is not a version folder, so it was skipped."
                continue
            }
            Write-Verbose "Checking $folder on $($env:COMPUTERNAME)" -Verbose
            if (Test-Path -LiteralPath $folder -PathType Container) {
                Write-Verbose "$($env:COMPUTERNAME) contains the specified version folder: $($folder)" -Verbose

                # IF YOU ARE VERY CONFIDENT YOU CAN UNCOMMENT OUT THE FOLLOWING LINE TO DO THE CLEANUP
                # Remove-Item -LiteralPath $folder -Recurse -Force
            }
        }
    } -ArgumentList $roots, $version
}
```

## Verify installed runtimes

Where the relevant .NET host is installed, collect its runtime inventory:

```powershell
dotnet --list-runtimes
```

Record the runtime family, version, and installation path. Check each relevant architecture and installation root; a single invocation might not describe every .NET installation on the node.

### Collect inventory remotely

The following example collects runtime information from the default 64-bit installation. It does not perform cleanup.

```powershell
$servers = @('Node01', 'Node02')

$inventory = Invoke-Command -ComputerName $servers -ScriptBlock {
    $dotnet = Join-Path $env:ProgramFiles 'dotnet\dotnet.exe'

    if (-not (Test-Path -LiteralPath $dotnet -PathType Leaf)) {
        throw 'The default 64-bit .NET host was not found. Check the installation path and architecture.'
    }

    $runtimeList = & $dotnet --list-runtimes

    if ($LASTEXITCODE -ne 0) {
        throw ".NET runtime inventory failed with exit code $LASTEXITCODE."
    }

    foreach ($line in $runtimeList) {
        [pscustomobject]@{
            Node    = $env:COMPUTERNAME
            Runtime = $line
        }
    }
}

$inventory | Select-Object Node, Runtime
```

Review errors for each node. Missing output or a connection failure is not evidence that a runtime is absent or that cleanup succeeded.

To filter successfully collected results for an exact version:

```powershell
$versionToCheck = '8.0.12'
$versionPattern = '^\S+\s+' + [regex]::Escape($versionToCheck) + '\s+\['

$inventory |
    Where-Object { $_.Runtime -match $versionPattern } |
    Select-Object Node, Runtime
```

This filter identifies matching entries only within the inventory successfully collected. It does not inspect other architectures or installation roots.

## Which versions should remain?

Evaluate each runtime family, architecture, and major/minor version line separately. For example, evaluate `8.0.x` patch versions separately from `10.0.x`.

An older patch is a cleanup candidate only when a replacement patch is installed and the older patch is confirmed no longer required. Applications configured to require an exact version need additional review.

The following examples are illustrative, not a list of affected versions:

| Versions in the same runtime family and architecture | Potential cleanup candidate, subject to dependency review | Retain              |
| ---------------------------------------------------- | --------------------------------------------------------- | ------------------- |
| `10.0.14`, `10.0.15`, `8.0.32`                       | `10.0.14`                                                 | `10.0.15`, `8.0.32` |
| `8.0.32`, `10.0.15`                                  | None based on this comparison                             | Both                |
| `9.0.10`, `10.0.15`                                  | None based on this comparison                             | Both                |

**Do not remove .NET 8 or .NET 9 solely because .NET 10 is installed.**

Retaining a required major version does not remove the need to keep it on an appropriate supported and serviced release.

## Verify cleanup

After attempting cleanup:

1. Compare the runtime inventory and remaining version folders with the pre-cleanup record.
2. Confirm that only the intended obsolete patch versions were removed.
3. Confirm that required runtimes remain installed.
4. Validate the health of affected services and applications.

## If cleanup does not complete

Collect the following for Microsoft Support:

- Azure Local release and update version.
- Affected node names.
- Runtime inventories before and after the attempt.
- Relevant remaining 64-bit runtime-folder paths.
- Whether the update and required restart completed.
- Whether an interactive administrator sign-in occurred on each node.
- Which cleanup method was attempted.
- The output of [Check for pending .NET uninstall entries](#check-for-pending-net-uninstall-entries) on each node, before and after the attempt.
- Command output, errors, and relevant installer logs.

Share diagnostic information through your approved support channel.

## References

- [Run and RunOnce registry keys](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)
- [Remove the .NET runtime and SDK](https://learn.microsoft.com/en-us/dotnet/core/install/remove-runtime-sdk-versions)
