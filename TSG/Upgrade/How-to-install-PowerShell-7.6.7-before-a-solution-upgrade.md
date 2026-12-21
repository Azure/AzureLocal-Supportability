<!-- tsg-metadata
{
  "schema": "azure-local-supportability/tsg-metadata/v2",
  "document_type": "how-to",
  "products": ["Azure Local"],
  "detector": {
    "type": "command",
    "signal": "Run C:\\Program Files\\PowerShell\\7\\pwsh.exe in a fresh process and check $PSVersionTable.PSVersion.ToString()."
  }
}
-->

# How to install PowerShell 7.6.7 before a solution upgrade

## Table of contents

- [Applies to](#applies-to)
- [Before you begin](#before-you-begin)
- [1. Check the installed version](#1-check-the-installed-version)
- [2. Install PowerShell 7.6.7](#2-install-powershell-767)
- [3. Verify before starting the upgrade](#3-verify-before-starting-the-upgrade)
- [Rollback and escalation](#rollback-and-escalation)
- [References](#references)

## Applies to

Azure Local solution upgrade on connected, hyperconverged deployments with x64 Windows nodes. Applicability to disconnected, disaggregated, or multi-rack deployments has not been validated; do not apply this procedure to those deployment types without Microsoft support guidance.

This guide describes **optional preinstallation** of PowerShell **7.6.7** on **each cluster node**, including the seed node, before starting the solution upgrade. Preinstallation avoids an interruption at **Prepare cluster upgrade > Install software dependencies**, where installing 7.6.7 terminates the running PowerShell process and causes the attempt to appear as **Cancelled**.

If the upgrade is already cancelled at that step, **manual installation is not required**: the dependency step has already installed PowerShell. Select **Resume deployment** as described in [Known issue: solution upgrade cancelled at Install software dependencies](./Known-issue-solution-upgrade-cancelled-at-Install-software-dependencies.md).

This is not a general PowerShell downgrade procedure or guidance for unrelated upgrade failures. The cancellation and recovery are documented in the linked known-issue article.

## Before you begin

- **Owner:** The cluster administrator runs this procedure with the maintenance owner's approval. Coordinate with anyone running PowerShell-based management or automation on the target nodes.
- Run the commands with **administrator permissions** on each target node, either locally or through a remote PowerShell session.
- Use this procedure before starting the upgrade, not while it is actively running or as a recovery requirement for the known cancellation. Save any work in the session: installation may terminate it.
- The installation block downloads the official x64 MSI from GitHub. The node must be able to reach the GitHub release download and its redirected asset host.
- The MSI installs machine-wide into `C:\Program Files\PowerShell\7`.
- **Impact:** Installing PowerShell can terminate existing PowerShell sessions and interrupt management scripts. Use an approved maintenance window. The block requests no restart; if the installer log indicates a reboot is required, follow the cluster maintenance procedure before starting the upgrade.

## 1. Check the installed version

**[READ-ONLY]** Risk is not applicable because this check does not change state.

Run this on each node. It starts a new PowerShell 7 process rather than reporting the version of the current shell:

```powershell
& {
    $pwsh = 'C:\Program Files\PowerShell\7\pwsh.exe'
    if (-not (Test-Path -LiteralPath $pwsh)) {
        'PWSH7_MISSING'
        return
    }
    try {
        $text = & $pwsh -NoLogo -NoProfile -NonInteractive -Command '$PSVersionTable.PSVersion.ToString()'
        $version = [version](("$text".Trim()) -replace '-.*$', '')
    } catch {
        "PWSH7_CHECK_FAILED: $($_.Exception.Message)"
        return
    }
    if ($version -ge [version]'7.6.7') { "PWSH7_CURRENT: $text" } else { "PWSH7_OLDER: $text" }
}
```

| The check prints | What to do |
| --- | --- |
| `PWSH7_CURRENT` | Installation is not required on that node. |
| `PWSH7_OLDER` | Continue to [2. Install PowerShell 7.6.7](#2-install-powershell-767). |
| `PWSH7_MISSING` | First check whether a PowerShell 7 is still registered on the node, as described in [Check for a registered PowerShell 7](#check-for-a-registered-powershell-7). |
| `PWSH7_CHECK_FAILED` | Stop and contact Microsoft support. Do not treat the error as evidence that installation is needed. |

### Check for a registered PowerShell 7

Use this check when step 1 prints `PWSH7_MISSING`. The 7.6.7 installer refuses to run when a newer PowerShell 7 is still registered on the node, even if its `pwsh.exe` is missing, and stops with **A newer version of PowerShell is already installed**. This check prints which case applies. It changes nothing:

```powershell
& {
    $keys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    $products = @(Get-ItemProperty -Path $keys -ErrorAction SilentlyContinue |
        Where-Object { "$($_.DisplayName)" -like 'PowerShell 7*-x64' -and "$($_.DisplayName)" -notlike '*preview*' -and $_.DisplayVersion })
    if ($products.Count -eq 0) {
        'PWSH7_NOT_REGISTERED'
        return
    }
    foreach ($p in $products) {
        $v = [version]"$($p.DisplayVersion)"
        $version = '{0}.{1}.{2}' -f $v.Major, $v.Minor, $v.Build
        if ([version]$version -ge [version]'7.6.7') {
            "PWSH7_767_OR_NEWER_REGISTERED: $version"
        } else {
            "PWSH7_OLDER_REGISTERED: $version"
        }
    }
}
```

| It prints | What it means | What to do |
|---|---|---|
| `PWSH7_NOT_REGISTERED` | No PowerShell 7 is registered. | Continue to [2. Install PowerShell 7.6.7](#2-install-powershell-767). |
| `PWSH7_OLDER_REGISTERED: <version>` | A version older than 7.6.7 is registered. | Continue to [2. Install PowerShell 7.6.7](#2-install-powershell-767). |
| `PWSH7_767_OR_NEWER_REGISTERED: <version>` | Version 7.6.7 or a newer version is registered, but its files are missing. | Go to [Repair a registered PowerShell 7](#repair-a-registered-powershell-7). Don't run the 7.6.7 installer: it refuses a newer registered version as a downgrade. |

If it prints more than one line, stop and contact Microsoft support with the output.

### Repair a registered PowerShell 7

Run this only on a node where the check above printed `PWSH7_767_OR_NEWER_REGISTERED`, the upgrade has not started, and the maintenance window is approved. The block finds the registered version itself, downloads the official MSI for that same version, checks its Microsoft signature, and reinstalls the files of the registered product. Run the whole block at once.

**Changes:** reinstalls the files of the PowerShell 7 version that is already registered in `C:\Program Files\PowerShell\7`. The version doesn't change. **Plan for:** the same maintenance window as the installation; the installer can end PowerShell 7 sessions and interrupt automation.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'

    $keys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
    $newer = @(Get-ItemProperty -Path $keys -ErrorAction SilentlyContinue |
        Where-Object { "$($_.DisplayName)" -like 'PowerShell 7*-x64' -and "$($_.DisplayName)" -notlike '*preview*' -and $_.DisplayVersion } |
        ForEach-Object { $v = [version]"$($_.DisplayVersion)"; '{0}.{1}.{2}' -f $v.Major, $v.Minor, $v.Build } |
        Where-Object { [version]$_ -ge [version]'7.6.7' })
    if ($newer.Count -ne 1) {
        throw "Expected exactly one registered PowerShell 7 at version 7.6.7 or later; found $($newer.Count). Run the check above again."
    }
    $version = $newer[0]

    $msi = Join-Path $env:TEMP "PowerShell-$version-win-x64.msi"
    $log = Join-Path $env:TEMP "PowerShell-$version-repair.log"

    Invoke-WebRequest -UseBasicParsing `
        -Uri "https://github.com/PowerShell/PowerShell/releases/download/v$version/PowerShell-$version-win-x64.msi" `
        -OutFile $msi

    $signature = Get-AuthenticodeSignature -LiteralPath $msi
    if ($signature.Status -ne 'Valid' -or
        $signature.SignerCertificate.Subject -notmatch '(^|,\s*)O=Microsoft Corporation(,|$)') {
        throw "MSI signature validation failed; a valid Microsoft signature is required. Status: $($signature.Status). File: $msi"
    }

    $arguments = "/i `"$msi`" /qn /norestart REINSTALL=ALL REINSTALLMODE=amus /L*v `"$log`""
    $process = Start-Process -FilePath "$env:SystemRoot\System32\msiexec.exe" `
        -ArgumentList $arguments -Wait -PassThru
    if ($process.ExitCode -in @(0, 3010)) {
        "PWSH7_REPAIR_RAN: $version exit code $($process.ExitCode) (log: $log)"
    } else {
        "PWSH7_REPAIR_FAILED: $version exit code $($process.ExitCode) (log: $log)"
    }
}
```

Then run the version check in [1. Check the installed version](#1-check-the-installed-version) again. Done when it prints the version the repair block printed. If the block printed `PWSH7_REPAIR_FAILED`, or the version check still reports that `pwsh.exe` is missing, inspect the log the block named and contact Microsoft support; don't run the repair a second time. Exit code 3010 means the repair needs a restart; follow the cluster maintenance procedure before starting the upgrade.

## 2. Install PowerShell 7.6.7

**[MEDIUM RISK]** This changes the machine-wide PowerShell installation and can interrupt management sessions or automation. Proceed only on nodes where step 1 found an older version, or a missing version with `PWSH7_NOT_REGISTERED` or `PWSH7_OLDER_REGISTERED`, the upgrade has not started, and the maintenance window is approved. Stop if any of these conditions is not met.

Paste or run the whole block at once in an administrator PowerShell session on each node that needs the installation. It checks the installed version first and changes nothing on a node that already runs 7.6.7 or later. **Expect that the session may terminate or disconnect during MSI installation.** Afterward, reopen or reconnect and verify the installed version as described below. The expected result is a fresh executable reporting **7.6.7**, not an uninterrupted installer session.

The block verifies that the MSI has a valid Microsoft signature before installation. If signature validation fails, **stop** and contact Microsoft support; do not skip the check or run the MSI manually.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'

    $version = '7.6.7'
    $pwsh = 'C:\Program Files\PowerShell\7\pwsh.exe'
    if (Test-Path -LiteralPath $pwsh) {
        $text = & $pwsh -NoLogo -NoProfile -NonInteractive -Command '$PSVersionTable.PSVersion.ToString()'
        if ([version](("$text".Trim()) -replace '-.*$', '') -ge [version]$version) {
            "PWSH7_INSTALL_NOT_NEEDED: $text"
            return
        }
    }
    $msi = Join-Path $env:TEMP "PowerShell-$version-win-x64.msi"
    $log = Join-Path $env:TEMP "PowerShell-$version-install.log"

    Invoke-WebRequest -UseBasicParsing `
        -Uri "https://github.com/PowerShell/PowerShell/releases/download/v$version/PowerShell-$version-win-x64.msi" `
        -OutFile $msi

    $signature = Get-AuthenticodeSignature -LiteralPath $msi
    if ($signature.Status -ne 'Valid' -or
        $signature.SignerCertificate.Subject -notmatch '(^|,\s*)O=Microsoft Corporation(,|$)') {
        throw "MSI signature validation failed; a valid Microsoft signature is required. Status: $($signature.Status). File: $msi"
    }

    $arguments = "/i `"$msi`" /qn /norestart ALLUSERS=1 REGISTER_MANIFEST=1 ADD_PATH=1 /L*v `"$log`""
    $process = Start-Process -FilePath "$env:SystemRoot\System32\msiexec.exe" `
        -ArgumentList $arguments -Wait -PassThru
    if ($process.ExitCode -in @(0, 3010)) {
        "PWSH7_INSTALL_RAN: exit code $($process.ExitCode) (log: $log)"
    } else {
        "PWSH7_INSTALL_FAILED: exit code $($process.ExitCode) (log: $log)"
    }
}
```

| The block prints | What to do |
| --- | --- |
| `PWSH7_INSTALL_NOT_NEEDED` | This node already runs 7.6.7 or later. Nothing changed. Go to [3. Verify before starting the upgrade](#3-verify-before-starting-the-upgrade). |
| `PWSH7_INSTALL_RAN` | The installer finished. Exit code 3010 means the installer asks for a restart: follow the cluster maintenance procedure before starting the upgrade. Go to [3. Verify before starting the upgrade](#3-verify-before-starting-the-upgrade). |
| `PWSH7_INSTALL_FAILED` | The installer failed. Inspect the log the line names and contact Microsoft support. Don't run the block again. |
| No result line, or the session ended | The installation may have ended the session. This is expected. Go to [3. Verify before starting the upgrade](#3-verify-before-starting-the-upgrade). |

If the download fails, stop and resolve access to the official download before retrying. For installation errors or an unresolved result, use the verification and escalation guidance below rather than immediately rerunning or uninstalling PowerShell.

## 3. Verify before starting the upgrade

**[READ-ONLY]** Risk is not applicable because version verification does not change state.

### Session termination or disconnect during installation

The MSI may terminate the current PowerShell session or interrupt the remoting connection. For example, `Enter-PSSession` may return to the local prompt and display **The I/O operation has been aborted because of either a thread exit or an application request**. This may happen during installation and is **not, by itself, an installation failure**.

Reopen PowerShell on the node, or reconnect if installing remotely, then run the check in [1. Check the installed version](#1-check-the-installed-version) again.

Run the version check on the **target node**, not the local client after a disconnect. Verification has passed when it prints `PWSH7_CURRENT`. **Do not rerun the installer just because the session ended or the remote connection dropped.**

If PowerShell cannot start or still reports an older version, allow any in-progress installation to finish and inspect `%TEMP%\PowerShell-7.6.7-install.log` on the node before retrying. Use the same account that started installation to locate the log. Stop and contact Microsoft support for an actual installation failure or unresolved outcome.

After verification on every node, use the [normal solution upgrade procedure](https://learn.microsoft.com/azure/azure-local/upgrade/install-solution-upgrade). These manual installation and verification steps are **not required** to recover the known cancelled attempt; use **Resume deployment** as described in the [known-issue TSG](./Known-issue-solution-upgrade-cancelled-at-Install-software-dependencies.md).

## Rollback and escalation

This guide does not provide a downgrade or uninstall rollback. Do not remove the required PowerShell version to recover a disconnected session. If verification fails, leave the solution upgrade unstarted and contact Microsoft support with the installed version or error, installation timestamp, and `%TEMP%\PowerShell-7.6.7-install.log` from the affected node.

## References

- [Install PowerShell on Windows](https://learn.microsoft.com/powershell/scripting/install/install-powershell-on-windows)
- [Get-AuthenticodeSignature](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/get-authenticodesignature)
- [Install solution upgrade on Azure Local](https://learn.microsoft.com/azure/azure-local/upgrade/install-solution-upgrade)
