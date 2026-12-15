# Update fails at CauPreRequisites: cannot remove an item in C:\UpdateDistribution, access denied

## Symptoms

A solution update fails at the **CauPreRequisites** step with an error like this one. The file named after `C:\UpdateDistribution\` differs from one failure to the next.

```text
Type 'CauPreRequisites' of Role 'CAU' raised an exception: Could not finish cau prerequisites due to error 'Cannot remove item C:\UpdateDistribution\staging\metadata\Windows11.0-KB5046618-x64\amd64_composition-core-merged-deployment_31bf3856ad364e35_10.0.25398.1251_none_ccd3faae2a7089dd.manifest: Access to the path is denied.'
```

## Where this failure appears

These results were read on the machine that had an `UpdateDistribution` folder with a file held open by a process, while it was held, and on the other machine of the cluster. A file left in this folder doesn't change anything else on the machine until an update's **CauPreRequisites** step tries to delete it, so most surfaces don't show it before that.

| Surface | Status | Evidence |
| --- | --- | --- |
| PowerShell on an Azure Local node | shown | On the machine that has the folder, the Step 1 check prints `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED` and a row for each process that holds a file, with its name, process ID, and an example file. `Remove-Item -LiteralPath C:\UpdateDistribution -Recurse -Force` fails on that machine with `The process cannot access the file '<file>' because it is being used by another process.` |
| Azure portal | not-evident | Scope checked: a system health check of every machine, run while the file was held (`Invoke-SolutionUpdatePrecheck -SystemHealth`, read with `Get-SolutionUpdateEnvironment -FullHealthCheckDetails`), which is what the **Updates** page shows as the readiness check. None of its results names `UpdateDistribution`, because the health check doesn't look at this folder; only the update's **CauPreRequisites** step does. |
| Windows event logs | not-evident | Scope checked: on the machine that has the folder, every event written while the file was held in the Environment Checker, Azure Stack, health, update, deployment, failover clustering, Application, System, and PowerShell logs. None names `UpdateDistribution`, because holding a file open, and a delete that fails, write no event. |
| Cluster logs using Get-ClusterLog | not-evident | Scope checked: `Get-ClusterLog -TimeSpan` for every machine, over the minutes the file was held. No line names `UpdateDistribution`, because the folder isn't a cluster resource. |
| Windows Failover Cluster Manager | not-evident | Scope checked: the state of every machine, role, and resource while the file was held, compared with just before. Nothing changed state and no failover clustering warning or error named the folder, because the folder isn't part of any role. |
| Windows Admin Center (standalone host) | not-evident | Scope checked: the data that Windows Admin Center's own tools receive from the machine that has the folder while the file was held: the **Events** tool (Application, System, and AzStackHciEnvironmentChecker logs), the cluster **Updates** tool, and the cluster dashboard **Alerts**. None names `UpdateDistribution`, because they read event logs, update records, and health faults, and the folder appears in none of them. This comes from the data Windows Admin Center's own tool scripts return on a node, not from a view of the rendered page. |
| Windows Admin Center in the Azure portal | not-evident | From documented behavior, not observed live. Windows Admin Center in the Azure portal gives the same tools as Windows Admin Center on premises, including the **Events** tool and the cluster dashboard ([Manage Azure Local clusters using Windows Admin Center in Azure](https://learn.microsoft.com/windows-server/manage/windows-admin-center/azure/manage-hci-clusters)), and the dashboard shows active cluster health faults as alerts ([Network HUD health faults and events](https://learn.microsoft.com/windows-server/networking/network-hud-overview#network-hud-health-faults-and-events)). A file held in the `UpdateDistribution` folder writes no event and raises no health fault, as the rows above show, so these tools don't show it either, on any machine, while the file is held. |
| Component / tool log files (on disk) | not-evident | Scope checked: on the machine that has the folder, files written while the file was held under every profile's `.AzStackHci` folder, `C:\CloudDeployment\Logs`, `C:\MASLogs`, and the infrastructure share's `Updates\HealthCheck` folder. None names `UpdateDistribution`, because nothing writes about the folder until an update's **CauPreRequisites** step fails to delete it, as shown in [Symptoms](#symptoms). |

## Cause

Before Cluster-Aware Updating starts, the **CauPreRequisites** step checks for an `UpdateDistribution` folder on the system drive (`C:\UpdateDistribution`). This folder is left over from an earlier update attempt. If it exists, the step deletes it and everything in it. If any file in it can't be deleted, the step stops with the error above, and the update fails.

The error message shows what stopped the delete:

- "The process cannot access the file ... because it is being used by another process" means a process has the file open and doesn't allow others to delete it.
- "Access to the path is denied", the error in this article, has other causes: a process has the file mapped into memory, the file is already marked for deletion while a process still has it open, or the file's permissions don't allow the delete.

A process can have a file open and still allow it to be deleted. So a process that Step 1 lists as a holder might be an unrelated reader, not the process that stops the delete.

In the reported cases, the file named in the error is a `.manifest` file under `C:\UpdateDistribution\staging\metadata\`. Each machine has its own `UpdateDistribution` folder, so check every machine in the cluster.

## Before you start

- Run every step in an elevated Windows PowerShell 5.1 session (**Run as administrator**) on the machine the step names. Paste or run each code block as a whole.
- Run Steps 1 to 4 on **each machine** in the cluster.
- Steps 5 to 7 act on the whole cluster, so they run only on the machine that owns the **Cluster Group**. On any other machine they change nothing and print a result that ends in `_SKIPPED_NOT_OWNER` and names the owner. To see the owner, run `Get-ClusterGroup -Name 'Cluster Group'`.
- Don't resume the update until Step 4 prints `CAU_UPDATEDISTRIBUTION_CLEAN` on every machine.

## Mitigation

### Step 1: Find the processes that hold files in the UpdateDistribution folder

Run this read-only check on each machine. It doesn't delete, stop, or change anything, and it never prompts.

It asks the Windows Restart Manager which processes have the files in the folder open, and it lists files that other computers have open over the network (`Get-SmbOpenFile`). Both are built into Windows; no extra tools are needed. This use of the Restart Manager hasn't been tested on every configuration. The other built-in tools can't answer the question:

- `tasklist /m` and the `Modules` list of `Get-Process` show only DLLs and executables a process loaded as code. A `.manifest` or other data file never appears there.
- `openfiles /query` lists local open files only after the **Maintain Objects List** flag is turned on with `openfiles /local on`. That flag is off by default, and a change to it applies only at the next boot.
- `Get-CimInstance Win32_Process` shows command lines but not which files a process has open.

Limits of the check:

- To call the Restart Manager, the check compiles a small helper with `Add-Type`. That needs a session in FullLanguage mode. When App Control for Business enforces ConstrainedLanguage mode, `Add-Type` is blocked. The check then looks only for files open over the network: it prints `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED` if it finds any, and `CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE` otherwise, with a note that says why.
- It registers files only, not folders. A process whose current folder is inside `UpdateDistribution`, such as a Command Prompt window after `cd C:\UpdateDistribution`, holds that folder, and the check doesn't show it.
- It stops after 240 seconds. If the folder holds so many files that the check runs out of time, it prints `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED` when it already found a holder, and `CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE` when it found none. A note says how many files it checked.

```powershell
& {
    $folder = Join-Path -Path $env:SystemDrive -ChildPath 'UpdateDistribution'
    if (-not (Test-Path -LiteralPath $folder -PathType Container)) {
        Write-Output 'CAU_UPDATEDISTRIBUTION_FOLDER_ABSENT'
        Write-Output ('Machine {0}: {1} does not exist. Nothing to clean on this machine.' -f $env:COMPUTERNAME, $folder)
        return
    }

    $notes = @()
    $holders = @()
    $complete = $true

    # Files opened over the network from another computer. This needs no Windows API call, so it runs in every language mode.
    if (Get-Command -Name Get-SmbOpenFile -ErrorAction SilentlyContinue) {
        try {
            $prefix = $folder + '\'
            foreach ($open in @(Get-SmbOpenFile -ErrorAction Stop)) {
                $path = "$($open.Path)"
                if ($path.Length -le $prefix.Length -or $path.Substring(0, $prefix.Length) -ne $prefix) { continue }
                # New-Object, not a [pscustomobject] cast, so that this also works in ConstrainedLanguage mode.
                $holders += New-Object -TypeName PSObject -Property @{
                    Source      = 'Network'
                    ProcessId   = $null
                    Name        = 'Client ' + $open.ClientComputerName
                    Type        = 'SMB open file'
                    Service     = ''
                    Session     = $open.ClientUserName
                    ExampleFile = $path.Substring($prefix.Length)
                    CommandLine = ''
                }
            }
        }
        catch {
            $complete = $false
            $notes += ('Get-SmbOpenFile failed: {0}' -f $_.Exception.Message)
        }
    }

    # Finding local processes needs a Windows API call, which only FullLanguage mode allows.
    $localCheck = $ExecutionContext.SessionState.LanguageMode -eq 'FullLanguage'
    $limitSeconds = 240
    $timedOut = $false
    $checked = 0
    $files = @()
    $listErrors = @()
    if (-not $localCheck) {
        $complete = $false
        $notes += ('This session runs in {0} mode, which blocks the Windows API call that finds local processes. Only files open over the network were checked.' -f $ExecutionContext.SessionState.LanguageMode)
    }
    else {
        # List every file in the folder, within the time limit.
        $clock = [System.Diagnostics.Stopwatch]::StartNew()
        $files = New-Object System.Collections.Generic.List[string]
        try {
            Get-ChildItem -LiteralPath $folder -Recurse -Force -File -ErrorAction SilentlyContinue -ErrorVariable listErrors |
                ForEach-Object {
                    if ($clock.Elapsed.TotalSeconds -ge $limitSeconds) { throw 'Time limit reached.' }
                    $files.Add($_.FullName)
                }
        }
        catch {
            if ($clock.Elapsed.TotalSeconds -ge $limitSeconds) {
                $timedOut = $true
            }
            else {
                $complete = $false
                $notes += ('Listing the folder failed: {0}' -f $_.Exception.Message)
            }
        }
    }
    if (@($listErrors).Count -gt 0) {
        $complete = $false
        $notes += ('Could not list {0} item(s) in the folder. First error: {1}' -f @($listErrors).Count, $listErrors[0].Exception.Message)
    }

    # Ask Windows Restart Manager which processes have these files open. It only reads; it stops nothing.
    if ($localCheck -and $files.Count -gt 0 -and -not $timedOut) {
        try {
            if (-not ('AzureLocalTsg.FileHolders' -as [type])) {
                Add-Type -ErrorAction Stop -TypeDefinition @'
using System;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using System.Text;

namespace AzureLocalTsg
{
    public static class FileHolders
    {
        [StructLayout(LayoutKind.Sequential)]
        private struct RM_UNIQUE_PROCESS
        {
            public int dwProcessId;
            public System.Runtime.InteropServices.ComTypes.FILETIME ProcessStartTime;
        }

        [StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode)]
        private struct RM_PROCESS_INFO
        {
            public RM_UNIQUE_PROCESS Process;
            [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 256)] public string strAppName;
            [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 64)] public string strServiceShortName;
            public int ApplicationType;
            public uint AppStatus;
            public uint TSSessionId;
            [MarshalAs(UnmanagedType.Bool)] public bool bRestartable;
        }

        [DllImport("rstrtmgr.dll", CharSet = CharSet.Unicode)]
        private static extern int RmStartSession(out uint pSessionHandle, int dwSessionFlags, StringBuilder strSessionKey);

        [DllImport("rstrtmgr.dll")]
        private static extern int RmEndSession(uint pSessionHandle);

        [DllImport("rstrtmgr.dll", CharSet = CharSet.Unicode)]
        private static extern int RmRegisterResources(uint pSessionHandle, uint nFiles, string[] rgsFilenames,
            uint nApplications, IntPtr rgApplications, uint nServices, string[] rgsServiceNames);

        [DllImport("rstrtmgr.dll")]
        private static extern int RmGetList(uint dwSessionHandle, out uint pnProcInfoNeeded, ref uint pnProcInfo,
            [In, Out] RM_PROCESS_INFO[] rgAffectedApps, ref uint lpdwRebootReasons);

        // Returns one tab-separated line per process: id, name, service, type, session.
        public static string[] Find(string[] paths)
        {
            uint session;
            StringBuilder key = new StringBuilder(64);
            int rc = RmStartSession(out session, 0, key);
            if (rc != 0) { throw new System.ComponentModel.Win32Exception(rc); }
            try
            {
                rc = RmRegisterResources(session, (uint)paths.Length, paths, 0, IntPtr.Zero, 0, null);
                if (rc != 0) { throw new System.ComponentModel.Win32Exception(rc); }
                RM_PROCESS_INFO[] info = new RM_PROCESS_INFO[0];
                uint needed = 0;
                uint count = 0;
                uint reasons = 0;
                for (int attempt = 0; attempt < 5; attempt++)
                {
                    count = (uint)info.Length;
                    rc = RmGetList(session, out needed, ref count, info, ref reasons);
                    if (rc != 234) { break; }
                    info = new RM_PROCESS_INFO[needed + 4];
                }
                if (rc != 0) { throw new System.ComponentModel.Win32Exception(rc); }
                List<string> lines = new List<string>();
                for (int i = 0; i < count; i++)
                {
                    lines.Add(String.Join("\t", new string[] {
                        info[i].Process.dwProcessId.ToString(), info[i].strAppName, info[i].strServiceShortName,
                        info[i].ApplicationType.ToString(), info[i].TSSessionId.ToString() }));
                }
                return lines.ToArray();
            }
            finally
            {
                RmEndSession(session);
            }
        }
    }
}
'@
            }
            $typeNames = @{ '0' = 'Unknown'; '1' = 'Application'; '2' = 'Application'; '3' = 'Service'; '4' = 'Explorer'; '5' = 'Console'; '1000' = 'Critical' }
            function ConvertTo-HolderRow([string]$Line, [string]$ExampleFile) {
                $parts = $Line -split "`t"
                $proc = Get-CimInstance -ClassName Win32_Process -Filter ('ProcessId = {0}' -f [int]$parts[0]) -ErrorAction SilentlyContinue
                $commandLine = "$($proc.CommandLine)"
                if ($commandLine.Length -gt 120) { $commandLine = $commandLine.Substring(0, 120) + '...' }
                return [pscustomobject]@{
                    Source      = 'Process'
                    ProcessId   = [int]$parts[0]
                    Name        = $(if ($proc) { $proc.Name } else { $parts[1] })
                    Type        = $typeNames[$parts[3]]
                    Service     = $parts[2]
                    Session     = $parts[4]
                    ExampleFile = $ExampleFile
                    CommandLine = $commandLine
                }
            }
            $seen = @{}
            for ($i = 0; $i -lt $files.Count -and -not $timedOut; $i += 100) {
                if ($clock.Elapsed.TotalSeconds -ge $limitSeconds) { $timedOut = $true; break }
                $batch = $files.GetRange($i, [Math]::Min(100, $files.Count - $i)).ToArray()
                $found = @([AzureLocalTsg.FileHolders]::Find($batch))
                $checked += $batch.Count
                if ($found.Count -eq 0) { continue }
                # Find one example file for each new holder in this batch.
                foreach ($file in $batch) {
                    if ($clock.Elapsed.TotalSeconds -ge $limitSeconds) { $timedOut = $true; break }
                    foreach ($line in @([AzureLocalTsg.FileHolders]::Find([string[]]@($file)))) {
                        $processId = ($line -split "`t")[0]
                        if ($seen.ContainsKey($processId)) { continue }
                        $seen[$processId] = $true
                        $holders += ConvertTo-HolderRow -Line $line -ExampleFile $file.Substring($folder.Length + 1)
                    }
                    $pending = @($found | Where-Object { -not $seen.ContainsKey(($_ -split "`t")[0]) })
                    if ($pending.Count -eq 0) { break }
                }
                # Holders this batch reported but that were not matched to one file (time limit reached, or released meanwhile).
                foreach ($line in $found) {
                    $processId = ($line -split "`t")[0]
                    if ($seen.ContainsKey($processId)) { continue }
                    $seen[$processId] = $true
                    $holders += ConvertTo-HolderRow -Line $line -ExampleFile '(not matched to a file)'
                }
            }
        }
        catch {
            $complete = $false
            $notes += ('Restart Manager query failed: {0}' -f $_.Exception.Message)
        }
    }

    if ($timedOut) {
        $complete = $false
        $notes += ('The check stopped after {0} seconds. It listed {1} file(s) and asked Restart Manager about {2} of them; the rest were not checked, so the holder list may be incomplete.' -f $limitSeconds, $files.Count, $checked)
    }

    if ($holders.Count -gt 0) {
        Write-Output 'CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED'
    }
    elseif (-not $complete) {
        Write-Output 'CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE'
    }
    else {
        Write-Output 'CAU_UPDATEDISTRIBUTION_LOCK_NONE'
    }
    Write-Output ('Machine {0}: {1} of {2} listed files checked in {3}.' -f $env:COMPUTERNAME, $checked, $files.Count, $folder)
    if ($holders.Count -gt 0) {
        $holders | Format-Table -AutoSize -Property Source, ProcessId, Name, Type, Service, Session, ExampleFile, CommandLine |
            Out-String -Width 400 | Write-Output
    }
    foreach ($note in $notes) { Write-Output ('Note: {0}' -f $note) }
}
```

The check prints exactly one of these results on the first line, then the machine name and how many files it checked. When it found holders, it prints a table with one row for each process or network client that holds files: the process ID, name, type (application, service, console, Explorer), service name, session, one example file, and the start of the command line.

| Result | What it means | What to do |
| --- | --- | --- |
| `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED` | At least one process, or another computer over the network, has files in the folder open. A listed process might only be reading a file in a way that still allows the delete, so it isn't necessarily the one that stops it. If the check ran out of time or couldn't look for local processes, a `Note:` line says so, and the list may be incomplete. | Go to [Step 2](#step-2-release-the-files). |
| `CAU_UPDATEDISTRIBUTION_LOCK_NONE` | The folder exists, the Windows Restart Manager reports no process that has its files open, and no other computer has them open over the network. | Go to [Step 3](#step-3-remove-the-folder). |
| `CAU_UPDATEDISTRIBUTION_FOLDER_ABSENT` | There's no `UpdateDistribution` folder on this machine. Nothing to clean here. | Go to [Step 4](#step-4-verify-that-the-folder-is-gone-on-every-machine). |
| `CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE` | The check couldn't finish: it couldn't list every file, couldn't call Restart Manager (for example, in ConstrainedLanguage mode), couldn't read the network open files, or ran out of time, and it found no holder before it stopped. The `Note:` lines say which. | Go to [Step 3](#step-3-remove-the-folder). If Step 3 prints `CAU_UPDATEDISTRIBUTION_REMOVE_FAILED`, go to [Escalation](#escalation). |

### Step 2: Release the files

Do this step only on a machine where Step 1 printed `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED`.

**Stop here and confirm.** The administrator who manages the cluster decides how to release each holder in the Step 1 table, using the table below, and acts on this machine or on the client computer the table names. Ending a process you don't recognize can interrupt a workload, so no process is ended until its owner agrees. The administrator also makes sure nobody retries or starts an update on this cluster until it's resumed at the end of this procedure. After each change, the administrator runs the Step 1 check on this machine again, at most three times, 15 minutes apart; if it still prints `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED` after the third time, go to [Escalation](#escalation). Done when the Step 1 check prints `CAU_UPDATEDISTRIBUTION_LOCK_NONE` or `CAU_UPDATEDISTRIBUTION_FOLDER_ABSENT` on this machine.

| Holder in the Step 1 table | What it is | What usually releases it |
| --- | --- | --- |
| `powershell.exe`, `pwsh.exe`, or `wsmprovhost.exe` | A PowerShell window, or a remote PowerShell session on this machine. | Closing that window, or ending the remote session from the computer that opened it. |
| `explorer.exe` | A File Explorer window. | Closing the File Explorer windows that show the folder or a file in it. |
| `TiWorker.exe`, or the `TrustedInstaller` service | Windows Modules Installer, which is still servicing Windows with these files. | Time. It isn't safe to end it; the next Step 1 check, 15 minutes later, shows whether it finished. |
| An antivirus or backup program | A scan or backup job that is reading the files. | The scan or job finishing. |
| A row with **Source** `Network` | A program on the client computer in the **Name** column that has the file open over the network. | Closing that program on that computer. |
| Any other process or service | A program this article doesn't cover. | A decision by its owner. If it can't be stopped safely, a restart of this machine in a maintenance window, with its roles drained first. |

### Step 3: Remove the folder

Do this step on each machine where Step 1 printed `CAU_UPDATEDISTRIBUTION_LOCK_NONE` or `CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE`, or where Step 2 is done.

**Changes:** Deletes the `UpdateDistribution` folder on the system drive of this machine and everything in it, but only while no solution update is downloading, preparing, health checking, installing, or scheduled to install, no update schedule is pending or starting, and `Get-CauRun` reports `RunNotInProgress` or `RunFailed`; otherwise it deletes nothing. The **CauPreRequisites** step deletes this folder itself whenever it exists, so this is the same change the update makes. It doesn't change any other folder, service, or cluster setting. If the delete fails partway, the files it already removed stay removed.

```powershell
& {
    if ([string]::IsNullOrWhiteSpace($env:SystemDrive)) {
        Write-Output 'CAU_UPDATEDISTRIBUTION_REMOVE_FAILED: the SystemDrive environment variable is empty.'
        return
    }
    $folder = Join-Path -Path $env:SystemDrive -ChildPath 'UpdateDistribution'
    if (-not (Test-Path -LiteralPath $folder -PathType Container)) {
        Write-Output 'CAU_UPDATEDISTRIBUTION_ALREADY_ABSENT'
        return
    }
    # Don't delete files that a running update may be using.
    try {
        $active = @(Get-SolutionUpdate -ErrorAction Stop | Where-Object { "$($_.State)" -in 'Downloading', 'Preparing', 'HealthChecking', 'Installing', 'ScheduledToInstall' })
        $schedules = @()
        if (Get-Command Get-SolutionUpdateSchedule -ErrorAction SilentlyContinue) {
            $schedules = @(Get-SolutionUpdateSchedule -ErrorAction Stop | Where-Object { "$($_.State)" -in 'Pending', 'NotReady', 'Triggering' })
        }
        $cauRun = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output ('CAU_UPDATEDISTRIBUTION_REMOVE_NOT_RUN: could not read the update state, so nothing was deleted: {0}' -f $_.Exception.Message)
        return
    }
    $cauState = if ($cauRun.Count -gt 0) { "$($cauRun[0])" } else { 'nothing' }
    if ($active.Count -gt 0 -or $schedules.Count -gt 0 -or @('RunNotInProgress', 'RunFailed') -notcontains $cauState) {
        Write-Output ('CAU_UPDATEDISTRIBUTION_REMOVE_NOT_RUN: an update may be running or about to start ({0} solution update(s) in progress or scheduled; {1} update schedule(s) pending or starting; Get-CauRun reports {2}), so nothing was deleted.' -f $active.Count, $schedules.Count, $cauState)
        return
    }
    try {
        Remove-Item -LiteralPath $folder -Recurse -Force -ErrorAction Stop
        Write-Output 'CAU_UPDATEDISTRIBUTION_REMOVED'
    }
    catch {
        Write-Output ('CAU_UPDATEDISTRIBUTION_REMOVE_FAILED: {0}' -f $_.Exception.Message)
    }
}
```

| Result | What to do |
| --- | --- |
| `CAU_UPDATEDISTRIBUTION_REMOVED` or `CAU_UPDATEDISTRIBUTION_ALREADY_ABSENT` | Go to [Step 4](#step-4-verify-that-the-folder-is-gone-on-every-machine). |
| `CAU_UPDATEDISTRIBUTION_REMOVE_NOT_RUN` | Nothing was deleted. If the line says the state couldn't be read, go to [Escalation](#escalation). Otherwise an update is running or about to start: don't retry or start one. If an update is running, wait until `Get-SolutionUpdate` shows it as failed or finished. If an update or an update schedule is waiting to start, wait until it has run, or ask the person who scheduled it to cancel or move it. Then run this step again once. If it prints this result again, go to [Escalation](#escalation). |
| `CAU_UPDATEDISTRIBUTION_REMOVE_FAILED` | Run [Step 1](#step-1-find-the-processes-that-hold-files-in-the-updatedistribution-folder) again on this machine, once. If it prints `CAU_UPDATEDISTRIBUTION_LOCK_CONFIRMED`, go to [Step 2](#step-2-release-the-files). If it prints anything else, the cause is likely one Step 1 can't see: a file mapped into memory, a file already marked for deletion, the file's permissions, or a process whose current folder is inside `UpdateDistribution` (for example, a Command Prompt window after `cd C:\UpdateDistribution`). Go to [Escalation](#escalation). |

### Step 4: Verify that the folder is gone on every machine

Run this read-only check on each machine in the cluster.

```powershell
& {
    $folder = Join-Path -Path $env:SystemDrive -ChildPath 'UpdateDistribution'
    try {
        $null = Get-Item -LiteralPath $folder -Force -ErrorAction Stop
        Write-Output 'CAU_UPDATEDISTRIBUTION_STILL_PRESENT'
    }
    catch {
        if ("$($_.FullyQualifiedErrorId)" -like 'PathNotFound*') {
            Write-Output 'CAU_UPDATEDISTRIBUTION_CLEAN'
        }
        else {
            Write-Output ('CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        }
    }
    Write-Output ('Machine {0}, folder {1}' -f $env:COMPUTERNAME, $folder)
}
```

| Result | What to do |
| --- | --- |
| `CAU_UPDATEDISTRIBUTION_CLEAN` on every machine | Go to [Step 5](#step-5-check-for-a-leftover-cluster-aware-updating-run). |
| `CAU_UPDATEDISTRIBUTION_STILL_PRESENT` | Run [Step 1](#step-1-find-the-processes-that-hold-files-in-the-updatedistribution-folder) to Step 4 on that machine once more. If Step 4 still prints `CAU_UPDATEDISTRIBUTION_STILL_PRESENT`, go to [Escalation](#escalation). |
| `CAU_UPDATEDISTRIBUTION_CHECK_UNAVAILABLE` | Go to [Escalation](#escalation). |

### Step 5: Check for a leftover Cluster-Aware Updating run

Run this read-only check. It runs only on the machine that owns the Cluster Group; any other machine prints `CAU_RUN_CHECK_SKIPPED_NOT_OWNER` and the owner's name.

The check reads `Get-CauRun`. It reports a failed run when the first thing `Get-CauRun` returns is `RunFailed`, which is the state the update's own Cluster-Aware Updating health check looks for. It counts a run as in progress only when `Get-CauRun` returns a run ID.

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output ('CAU_RUN_CHECK_UNAVAILABLE: could not read which machine owns the Cluster Group: {0}' -f $_.Exception.Message)
        return
    }
    if ([string]::IsNullOrWhiteSpace($owner)) {
        Write-Output 'CAU_RUN_CHECK_UNAVAILABLE: the Cluster Group has no owner machine.'
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output ('CAU_RUN_CHECK_SKIPPED_NOT_OWNER: {0} owns the Cluster Group. Run this step there.' -f $owner)
        return
    }
    try {
        $run = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output ('CAU_RUN_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if ($run.Count -eq 0 -or $null -eq $run[0]) {
        Write-Output 'CAU_RUN_STATE_EMPTY'
        Write-Output 'Get-CauRun returned nothing, so this check cannot tell whether a run holds the cluster.'
        return
    }
    if ("$($run[0])" -eq 'RunFailed') {
        Write-Output 'CAU_RUN_FAILED_STATE'
    }
    elseif ("$($run[0])" -eq 'RunNotInProgress') {
        Write-Output 'CAU_RUN_NOT_IN_PROGRESS'
        return
    }
    elseif (-not [string]::IsNullOrWhiteSpace("$($run.RunId)")) {
        Write-Output 'CAU_RUN_PRESENT'
    }
    else {
        Write-Output 'CAU_RUN_STATE_UNKNOWN'
    }
    $run | Format-List -Property * | Out-String -Width 200 | Write-Output
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `CAU_RUN_NOT_IN_PROGRESS` | No Cluster-Aware Updating run is in progress and none is recorded as failed. | Go to [Step 7](#step-7-resume-the-update). |
| `CAU_RUN_FAILED_STATE` | `Get-CauRun` reports a failed run. | Go to the confirmation below, then [Step 6](#step-6-recover-from-the-failed-run). |
| `CAU_RUN_PRESENT` | A run with a run ID is recorded on the cluster. | Don't run Step 6. Go to [Escalation](#escalation). |
| `CAU_RUN_STATE_EMPTY` | `Get-CauRun` returned nothing, so the run state is unknown. | Go to [Escalation](#escalation). |
| `CAU_RUN_STATE_UNKNOWN` | `Get-CauRun` returned something that is none of the states above. The check prints what it returned. | Go to [Escalation](#escalation). |
| `CAU_RUN_CHECK_SKIPPED_NOT_OWNER` | This machine doesn't own the Cluster Group. | Run this step on the machine the result names. |
| `CAU_RUN_CHECK_UNAVAILABLE` | `Get-ClusterGroup` or `Get-CauRun` failed. | Go to [Escalation](#escalation). |

**Stop here and confirm.** Only if the check printed `CAU_RUN_FAILED_STATE`: the administrator who manages the cluster confirms that nobody else is running or starting an update on this cluster, and agrees to run the recovery for the failed run. Done when the administrator agrees.

### Step 6: Recover from the failed run

Do this step only after Step 5 printed `CAU_RUN_FAILED_STATE` and the administrator agreed. It runs only on the machine that owns the Cluster Group, and only while `Get-CauRun` still reports `RunFailed`; it checks both again before it changes anything. It runs the recovery that the update's Cluster-Aware Updating health check runs when it finds a failed run: `Invoke-CauRun -ForceRecovery -Force`. On operating system build 26100 (version 24H2) or later it adds `-ClearCorruptReports`, as current updates do. Earlier builds' `Invoke-CauRun` doesn't have that parameter, so the step leaves it out there.

> [!WARNING]
> `Invoke-CauRun -ForceRecovery` overrides the mechanism that keeps two update coordinators from updating the cluster at the same time. Run it only after Step 5 printed `CAU_RUN_FAILED_STATE`, and never while a run is in progress.

**Changes:** Runs Cluster-Aware Updating's recovery from the failed run that `Get-CauRun` reports, with `-ClearCorruptReports` on build 26100 or later. It doesn't change the `UpdateDistribution` folder. On a machine that doesn't own the Cluster Group, or when `Get-CauRun` no longer reports `RunFailed`, it changes nothing.
**Plan for:** Running it once, on the machine that owns the Cluster Group, while no update is running.

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output ('CAU_RECOVERY_NOT_RUN: could not read which machine owns the Cluster Group: {0}' -f $_.Exception.Message)
        return
    }
    if ([string]::IsNullOrWhiteSpace($owner)) {
        Write-Output 'CAU_RECOVERY_NOT_RUN: the Cluster Group has no owner machine.'
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output ('CAU_RECOVERY_SKIPPED_NOT_OWNER: {0} owns the Cluster Group. Run this step there.' -f $owner)
        return
    }
    try {
        $run = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output ('CAU_RECOVERY_NOT_RUN: could not read the run state: {0}' -f $_.Exception.Message)
        return
    }
    if ($run.Count -eq 0 -or "$($run[0])" -ne 'RunFailed') {
        Write-Output 'CAU_RECOVERY_NOT_RUN: Get-CauRun no longer reports RunFailed. Nothing was changed.'
        return
    }
    try {
        # Like the update's own recovery: Invoke-CauRun has -ClearCorruptReports only on build 26100 (24H2) and later.
        if ([Environment]::OSVersion.Version.Build -ge 26100) {
            Invoke-CauRun -ForceRecovery -ClearCorruptReports -Force -ErrorAction Stop | Out-Null
            Write-Output 'CAU_RECOVERY_DONE: ran Invoke-CauRun -ForceRecovery -ClearCorruptReports -Force'
        }
        else {
            Invoke-CauRun -ForceRecovery -Force -ErrorAction Stop | Out-Null
            Write-Output 'CAU_RECOVERY_DONE: ran Invoke-CauRun -ForceRecovery -Force'
        }
    }
    catch {
        Write-Output ('CAU_RECOVERY_FAILED: {0}' -f $_.Exception.Message)
    }
}
```

| Result | What to do |
| --- | --- |
| `CAU_RECOVERY_DONE` | Run the read-only check below. |
| `CAU_RECOVERY_SKIPPED_NOT_OWNER` | Run this step on the machine the result names. |
| `CAU_RECOVERY_NOT_RUN` or `CAU_RECOVERY_FAILED` | Go to [Escalation](#escalation). |

Then verify the result with this read-only check, which also runs only on the machine that owns the Cluster Group:

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output ('CAU_RUN_CHECK_UNAVAILABLE: could not read which machine owns the Cluster Group: {0}' -f $_.Exception.Message)
        return
    }
    if ([string]::IsNullOrWhiteSpace($owner)) {
        Write-Output 'CAU_RUN_CHECK_UNAVAILABLE: the Cluster Group has no owner machine.'
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output ('CAU_RUN_CHECK_SKIPPED_NOT_OWNER: {0} owns the Cluster Group. Run this check there.' -f $owner)
        return
    }
    try {
        $run = @(Get-CauRun -ErrorAction Stop)
    }
    catch {
        Write-Output ('CAU_RUN_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if ($run.Count -gt 0 -and "$($run[0])" -eq 'RunNotInProgress') {
        Write-Output 'CAU_RUN_NOT_IN_PROGRESS'
    }
    else {
        Write-Output 'CAU_RUN_NOT_CLEAR'
        $run | Format-List -Property * | Out-String -Width 200 | Write-Output
    }
}
```

| Result | What to do |
| --- | --- |
| `CAU_RUN_NOT_IN_PROGRESS` | Go to [Step 7](#step-7-resume-the-update). |
| `CAU_RUN_CHECK_SKIPPED_NOT_OWNER` | Run this check on the machine the result names. |
| `CAU_RUN_NOT_CLEAR` or `CAU_RUN_CHECK_UNAVAILABLE` | Go to [Escalation](#escalation). |

### Step 7: Resume the update

Do this step after Step 4 printed `CAU_UPDATEDISTRIBUTION_CLEAN` on every machine, and Step 5 (or the check after Step 6) printed `CAU_RUN_NOT_IN_PROGRESS`. It runs only on the machine that owns the Cluster Group.

**Changes:** Restarts the failed solution update. The update continues from the step that failed, and its state changes from `InstallationFailed` to `Installing`. From here the update runs as usual, including any restarts it plans. On a machine that doesn't own the Cluster Group it changes nothing.
**Plan for:** The rest of the update's maintenance window.

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output ('SOLUTION_UPDATE_CHECK_UNAVAILABLE: could not read which machine owns the Cluster Group: {0}' -f $_.Exception.Message)
        return
    }
    if ([string]::IsNullOrWhiteSpace($owner)) {
        Write-Output 'SOLUTION_UPDATE_CHECK_UNAVAILABLE: the Cluster Group has no owner machine.'
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output ('SOLUTION_UPDATE_RESUME_SKIPPED_NOT_OWNER: {0} owns the Cluster Group. Run this step there.' -f $owner)
        return
    }
    try {
        $updates = @(Get-SolutionUpdate -ErrorAction Stop)
    }
    catch {
        Write-Output ('SOLUTION_UPDATE_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    $failed = @($updates | Where-Object { $_.State -eq 'InstallationFailed' })
    if ($failed.Count -ne 1) {
        Write-Output ('SOLUTION_UPDATE_NOT_EXACTLY_ONE_FAILED: {0} updates are in the InstallationFailed state; this step expects exactly one.' -f $failed.Count)
        $updates | Format-Table -AutoSize -Property Version, State | Out-String -Width 200 | Write-Output
        return
    }
    try {
        $failed[0] | Start-SolutionUpdate -ErrorAction Stop | Out-Null
        Write-Output ('SOLUTION_UPDATE_RESUMED: version {0}' -f $failed[0].Version)
    }
    catch {
        Write-Output ('SOLUTION_UPDATE_RESUME_FAILED: {0}' -f $_.Exception.Message)
    }
}
```

| Result | What to do |
| --- | --- |
| `SOLUTION_UPDATE_RESUMED` | Run the read-only check below. |
| `SOLUTION_UPDATE_RESUME_SKIPPED_NOT_OWNER` | Run this step on the machine the result names. |
| `SOLUTION_UPDATE_NOT_EXACTLY_ONE_FAILED` | The table it printed shows each update's state. If an update is `Installing`, it's already running; run the read-only check below. Otherwise, go to [Escalation](#escalation). |
| `SOLUTION_UPDATE_RESUME_FAILED` or `SOLUTION_UPDATE_CHECK_UNAVAILABLE` | Go to [Escalation](#escalation). |

Then verify that the update is running, on the machine that owns the Cluster Group:

```powershell
& {
    try {
        $owner = "$((Get-ClusterGroup -Name 'Cluster Group' -ErrorAction Stop).OwnerNode.Name)"
    }
    catch {
        Write-Output ('SOLUTION_UPDATE_CHECK_UNAVAILABLE: could not read which machine owns the Cluster Group: {0}' -f $_.Exception.Message)
        return
    }
    if ([string]::IsNullOrWhiteSpace($owner)) {
        Write-Output 'SOLUTION_UPDATE_CHECK_UNAVAILABLE: the Cluster Group has no owner machine.'
        return
    }
    if ($owner -ne $env:COMPUTERNAME) {
        Write-Output ('SOLUTION_UPDATE_CHECK_SKIPPED_NOT_OWNER: {0} owns the Cluster Group. Run this check there.' -f $owner)
        return
    }
    try {
        $updates = @(Get-SolutionUpdate -ErrorAction Stop)
    }
    catch {
        Write-Output ('SOLUTION_UPDATE_CHECK_UNAVAILABLE: {0}' -f $_.Exception.Message)
        return
    }
    if (@($updates | Where-Object { $_.State -eq 'Installing' }).Count -gt 0) {
        Write-Output 'SOLUTION_UPDATE_INSTALLING'
    }
    else {
        Write-Output 'SOLUTION_UPDATE_NOT_INSTALLING'
    }
    $updates | Format-Table -AutoSize -Property Version, State | Out-String -Width 200 | Write-Output
}
```

| Result | What to do |
| --- | --- |
| `SOLUTION_UPDATE_INSTALLING` | The update is running. If it fails again at **CauPreRequisites** with the same error, start again at Step 1, once. If it fails that way a second time, go to [Escalation](#escalation). |
| `SOLUTION_UPDATE_CHECK_SKIPPED_NOT_OWNER` | Run this check on the machine the result names. |
| `SOLUTION_UPDATE_NOT_INSTALLING` or `SOLUTION_UPDATE_CHECK_UNAVAILABLE` | Go to [Escalation](#escalation). |

If the Cluster Group moves to another machine while you work through Steps 5 to 7, continue on the new owner. Each step checks the owner again when it starts.

## Escalation

If the folder can't be removed after Step 2, or a step sends you here, open a support request. Include:

- the full error text from the failed update,
- the output of Step 1 and Step 3 from each machine where the folder remains,
- the output of Steps 5 to 7 from the machine that owns the Cluster Group.

To collect logs, see [Collect diagnostic logs for Azure Local](https://learn.microsoft.com/azure/azure-local/manage/collect-logs).
