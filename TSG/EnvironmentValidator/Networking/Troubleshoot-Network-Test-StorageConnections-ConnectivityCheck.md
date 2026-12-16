# AzStackHci_Network_Test_StorageConnections_ConnectivityCheck

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_StorageConnections_ConnectivityCheck</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Deployment</strong></td>
  </tr>
</table>

## Overview

This validation check fails when the Storage Adapters (network adapters used in the Storage Network Intent) do not have the expected network connectivity. Common causes include:

- Storage Adapters are incorrectly cabled
- TOR (Top of Rack) switch is misconfigured

## Requirements

The Storage Adapters must be able to reach each other, based on the configurations below. This is validated using Ping (ICMP) and the Storage Adapter's APIPA address.

### Switchless Storage Configuration

Identify your network reference pattern and ensure that the Storage Adapters are properly cabled and configured according to the requirements:

- [2 Node, Storage Switchless](https://learn.microsoft.com/en-us/azure/azure-local/plan/two-node-switchless-two-switches)
- [3 Node, Storage Switchless, Dual TOR, Single link](https://learn.microsoft.com/en-us/azure/azure-local/plan/three-node-switchless-two-switches-single-link)
- [3 Node, Storage Switchless, Dual TOR, Dual link](https://learn.microsoft.com/en-us/azure/azure-local/plan/three-node-switchless-two-switches-two-links)
- [4 Node, Storage Switchless, Dual TOR, Dual link](https://learn.microsoft.com/en-us/azure/azure-local/plan/four-node-switchless-two-switches-two-links)

### Switch-based Storage Configuration

Identify your network reference pattern and ensure that the Storage Adapters are properly cabled and that the VLAN and TOR switch are configured according to the requirements:

- [2 Node, Storage Switched, Non-Converged](https://learn.microsoft.com/en-us/azure/azure-local/plan/two-node-switched-non-converged)
- [2 Node, Storage Switched, Fully-Converged](https://learn.microsoft.com/en-us/azure/azure-local/plan/two-node-switched-converged)

### Reference TOR Configurations

- [2 Node, Switchless Storage TOR Configuration](../../Networking/Top-Of-Rack-Switch/Reference-TOR-2Node-Switchless-Storage.md)
- [Disaggregated Switched Storage TOR Configuration](../../Networking/Top-Of-Rack-Switch/Reference-TOR-Disaggregated-Switched-Storage.md)
- [Fully Converged Storage TOR Configuration](../../Networking/Top-Of-Rack-Switch/Reference-TOR-Fully-Converged-Storage.md)


## Troubleshooting Steps

### Check whether this issue applies

Run this read-only check on each machine in the cluster, in an elevated Windows PowerShell session. It only reads records that Environment Checker left on the machine. It doesn't run the validator, doesn't connect to other machines, doesn't change any setting, and never prompts.

Environment Checker records each storage connectivity result on the machine that ran the validation, in two places:

- The `AzStackHciEnvironmentChecker` event log, as event ID 17205. Each event holds one result. A result that didn't pass is written as a warning event, and a result that passed as an information event.
- The report file `AzStackHciEnvironmentReport.json`. Deployment validation writes it to the `MASLogs` folder on the system drive (`C:\MASLogs`). When you run the validator yourself without `-OutputPath`, it writes it to the `.AzStackHci` folder in your user profile. Each result in it carries the time it was recorded.

The check reads the newest storage connectivity results from both places and uses the newer of the two. Only the machine that ran the validation has these records, so the other machines print `STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE`. The check also prints `STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE` when it can't read the event log, or a report file newer than the event log's results, because either could hold newer results.

Environment Checker cuts very long event messages short, so a result in the event log can be unreadable. The check counts an unreadable result written within a minute of the newest run's readable results as part of that run: one written as a warning counts as not passed, and one it can't classify makes the result `STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE`. An unreadable result written after the newest readable run can belong to a later run, so it also makes the result `STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE`.

```powershell
& {
    $checkName = '*_Network_Test_StorageConnections_ConnectivityCheck'

    function ConvertFrom-CheckerJson([string]$Text) {
        try {
            return ($Text | ConvertFrom-Json -ErrorAction Stop)
        }
        catch {
            # Some records hold both "value" and "Value" keys, which ConvertFrom-Json rejects.
            if ("$($_.Exception.Message)" -match 'duplicated keys|different casing') {
                return ([regex]::Replace($Text, '"value"\s*:', '"lowerCaseValue":') | ConvertFrom-Json -ErrorAction Stop)
            }
            throw
        }
    }

    function Get-CheckStatus($Result) {
        $status = $null
        if ($Result.AdditionalData -and $Result.AdditionalData.Status) {
            $status = $Result.AdditionalData.Status
        }
        else {
            $status = $Result.Status
            if ($status -is [System.Management.Automation.PSCustomObject] -and $status.PSObject.Properties['Value']) {
                $status = $status.Value
            }
        }
        $text = "$status".Trim().ToUpperInvariant()
        if ($text -eq '0') { $text = 'SUCCESS' }
        return $text
    }

    function Get-ResultTime($Result) {
        # The UTC time recorded in the result, or $null.
        $value = $Result.Timestamp
        if ($value -is [datetime]) { return $value.ToUniversalTime() }
        $text = "$value"
        if ($text -match 'Date\((-?\d+)([+-]\d+)?\)') { return [DateTimeOffset]::FromUnixTimeMilliseconds([long]$Matches[1]).UtcDateTime }
        $parsed = [datetime]::MinValue
        $styles = [System.Globalization.DateTimeStyles]'AdjustToUniversal, AssumeUniversal'
        if ($text -and [datetime]::TryParse($text, [System.Globalization.CultureInfo]::InvariantCulture, $styles, [ref]$parsed)) { return $parsed }
        return $null
    }

    try {
        # 1. Newest storage connectivity results in the AzStackHciEnvironmentChecker event log.
        $events = @()
        try {
            $events = @(Get-WinEvent -LogName 'AzStackHciEnvironmentChecker' -FilterXPath '*[System[EventID=17205]]' -MaxEvents 5000 -ErrorAction Stop)
        }
        catch {
            $errorId = "$($_.FullyQualifiedErrorId)"
            if ($errorId -notlike 'NoMatchingEventsFound*' -and $errorId -notlike 'NoMatchingLogsFound*') {
                "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: the AzStackHciEnvironmentChecker event log on $env:COMPUTERNAME couldn't be read, so newer results in it can't be ruled out. Error: $($_.Exception.Message)"
                return
            }
        }
        $parsed = @()
        $unparsed = @()
        foreach ($record in $events) {
            $text = $null
            if ($record.Properties.Count -gt 0) { $text = [string]$record.Properties[0].Value }
            if (-not $text) { $text = [string]$record.Message }
            if ($text -notlike '*_Network_Test_StorageConnections_ConnectivityCheck*') { continue }
            $result = $null
            try { $result = ConvertFrom-CheckerJson $text } catch { $result = $null }
            if ($null -eq $result) {
                $unparsed += [pscustomobject]@{ Time = $record.TimeCreated; Level = $record.Level; RecordId = $record.RecordId }
            }
            elseif ("$($result.Name)" -like $checkName) {
                $parsed += [pscustomobject]@{ Time = $record.TimeCreated; Run = "$($result.HealthCheckSource)"; Result = $result }
            }
        }
        $eventPick = $null
        if ($parsed.Count + $unparsed.Count -gt 0) {
            # Keep the newest run: results of one validation run within 30 minutes of the newest matching event.
            $newestTime = @(@($parsed) + @($unparsed) | Sort-Object -Property Time -Descending)[0].Time
            $windowStart = $newestTime.AddMinutes(-30)
            $inWindow = @($parsed | Where-Object { $_.Time -ge $windowStart } | Sort-Object -Property Time -Descending)
            $runResults = @()
            $unreadableAfter = $windowStart.AddTicks(-1)
            $runUnreadable = @()
            $newerUnreadable = @()
            if ($inWindow.Count -gt 0) {
                $run = $inWindow[0].Run
                $runResults = @($inWindow | Where-Object { $_.Run -eq $run } | ForEach-Object { $_.Result })
                # A run writes its results together, so an unreadable result no newer than the last result of an earlier run belongs to that earlier run.
                $earlier = @($inWindow | Where-Object { $_.Run -ne $run })
                if ($earlier.Count -gt 0) { $unreadableAfter = $earlier[0].Time }
                # An unreadable result counts for this run only if it was written within a minute of the run's readable results.
                $runTimes = @($inWindow | Where-Object { $_.Run -eq $run } | ForEach-Object { $_.Time } | Sort-Object)
                $burstStart = $runTimes[0].AddMinutes(-1)
                $burstEnd = $runTimes[$runTimes.Count - 1].AddMinutes(1)
                $candidates = @($unparsed | Where-Object { $_.Time -gt $unreadableAfter })
                $runUnreadable = @($candidates | Where-Object { $_.Time -ge $burstStart -and $_.Time -le $burstEnd })
                # A newer unreadable result can belong to a later run whose results can't be read.
                $newerUnreadable = @($candidates | Where-Object { $_.Time -gt $burstEnd })
            }
            else {
                $runUnreadable = @($unparsed | Where-Object { $_.Time -gt $unreadableAfter })
            }
            $eventPick = [pscustomobject]@{
                Time       = $newestTime.ToUniversalTime()
                Results    = $runResults
                Unreadable = $runUnreadable
                Newer      = $newerUnreadable
                Source     = 'the AzStackHciEnvironmentChecker event log'
            }
        }

        # 2. The newest report file that has storage connectivity results, if it is newer than the event log's results.
        $folders = @()
        if ($env:LocalRootFolderPath) { $folders += Join-Path -Path $env:LocalRootFolderPath -ChildPath 'MASLogs' }
        $folders += Join-Path -Path $env:SystemDrive -ChildPath 'MASLogs'
        $folders += @(Get-ChildItem -Path (Join-Path -Path $env:SystemDrive -ChildPath 'Users') -Directory -Force -ErrorAction SilentlyContinue |
            ForEach-Object { Join-Path -Path $_.FullName -ChildPath '.AzStackHci' })
        $files = @($folders |
            ForEach-Object { Get-Item -LiteralPath (Join-Path -Path $_ -ChildPath 'AzStackHciEnvironmentReport.json') -Force -ErrorAction SilentlyContinue } |
            Where-Object { $_ } | Sort-Object -Property FullName -Unique | Sort-Object -Property LastWriteTimeUtc -Descending)
        $reportPick = $null
        # A file can be rewritten later with older results, so read every file newer than the event log's results and use the newest results.
        foreach ($file in $files) {
            if ($eventPick -and $file.LastWriteTimeUtc -le $eventPick.Time) { break }
            if ($reportPick -and $file.LastWriteTimeUtc -le $reportPick.Time) { break }
            try {
                $report = ConvertFrom-CheckerJson (Get-Content -LiteralPath $file.FullName -Raw -ErrorAction Stop)
            }
            catch {
                "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: the report file $($file.FullName) on $env:COMPUTERNAME, written $($file.LastWriteTime.ToString('yyyy-MM-dd HH:mm:ss')) (local time), couldn't be read, so newer results in it can't be ruled out. Error: $($_.Exception.Message)"
                return
            }
            # Current module versions write NetworkStorageConnection; older ones wrote Network. Use the first that has results.
            $inFile = @()
            foreach ($propertyName in @('NetworkStorageConnection', 'Network')) {
                $property = $report.PSObject.Properties[$propertyName]
                if ($null -eq $property -or $null -eq $property.Value) { continue }
                $inFile = @(@($property.Value) | Where-Object { $_ -and "$($_.Name)" -like $checkName })
                if ($inFile.Count -gt 0) { break }
            }
            if ($inFile.Count -gt 0) {
                $times = @($inFile | ForEach-Object { Get-ResultTime $_ } | Where-Object { $_ } | Sort-Object -Descending)
                $timeNote = ''
                if ($times.Count -gt 0) {
                    $reportTime = $times[0]
                }
                else {
                    $reportTime = $file.LastWriteTimeUtc
                    $timeNote = ' (the results carry no time, so the file time is used)'
                }
                if (-not $reportPick -or $reportTime -gt $reportPick.Time) {
                    $reportPick = [pscustomobject]@{ Time = $reportTime; Results = $inFile; Unreadable = @(); Newer = @(); Source = "the report file $($file.FullName)$timeNote" }
                }
            }
        }

        # 3. Use the newer of the two.
        $pick = $eventPick
        if ($reportPick -and (-not $eventPick -or $reportPick.Time -gt $eventPick.Time)) { $pick = $reportPick }
        if (-not $pick) {
            "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: no storage connectivity result from Environment Checker is recorded on $env:COMPUTERNAME."
            return
        }

        if (@($pick.Newer).Count -gt 0) {
            "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: $(@($pick.Newer).Count) storage connectivity result(s) on $env:COMPUTERNAME, recorded after the newest readable run in $($pick.Source), couldn't be read, so the newest run's result can't be determined. Rerun the validation, then this check."
            return
        }
        $results = @($pick.Results)
        $unreadable = @($pick.Unreadable)
        $failed = @($results | Where-Object { (Get-CheckStatus $_) -ne 'SUCCESS' })
        $warned = @($unreadable | Where-Object { $_.Level -eq 3 })
        $unclassified = @($unreadable | Where-Object { $_.Level -ne 3 -and $_.Level -ne 4 })
        $total = $results.Count + $unreadable.Count
        $when = $pick.Time.ToLocalTime().ToString('yyyy-MM-dd HH:mm:ss')
        $readNote = ''
        if ($unreadable.Count -gt 0) {
            $information = $unreadable.Count - $warned.Count - $unclassified.Count
            $readNote = " $($unreadable.Count) of them couldn't be read ($($warned.Count) written as warnings, $information as information events, $($unclassified.Count) with no usable level)."
        }
        if ($failed.Count + $warned.Count -gt 0) {
            "STORAGE_CONNECTIVITY_ISSUE_CONFIRMED: $($failed.Count + $warned.Count) of $total storage connectivity result(s) on $env:COMPUTERNAME didn't pass. Recorded $when (local time) in $($pick.Source).$readNote"
            foreach ($result in $failed) {
                $detail = if ($result.AdditionalData -and $result.AdditionalData.Detail) { $result.AdditionalData.Detail } else { '(no detail recorded)' }
                "  $($result.TargetResourceID): $detail"
            }
            foreach ($entry in $warned) {
                "  (unreadable result in event record $($entry.RecordId), $($entry.Time.ToString('yyyy-MM-dd HH:mm:ss'))): written as a warning, so it didn't pass."
            }
        }
        elseif ($unclassified.Count -gt 0) {
            "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: $($unclassified.Count) of $total storage connectivity result(s) on $env:COMPUTERNAME couldn't be read or classified. Recorded $when (local time) in $($pick.Source).$readNote"
        }
        else {
            "STORAGE_CONNECTIVITY_ISSUE_NONE: all $total storage connectivity result(s) on $env:COMPUTERNAME passed. Recorded $when (local time) in $($pick.Source).$readNote"
        }
    }
    catch {
        "STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE: the recorded results on $env:COMPUTERNAME couldn't be read. Error: $($_.Exception.Message)"
    }
}
```

The check prints one result line. After `STORAGE_CONNECTIVITY_ISSUE_CONFIRMED`, it also prints one line for each failed result: the machine the test ran from, then the result's `Detail`. A failed result that couldn't be read gets a line with its event record number instead.

| Result | What it means | What to do |
| --- | --- | --- |
| `STORAGE_CONNECTIVITY_ISSUE_CONFIRMED` | In the newest storage connectivity results on this machine, at least one didn't pass. The lines after it name the storage adapters that couldn't reach each other. | This article applies. Read the `Detail` lines as described in [Review Environment Validator Output](#review-environment-validator-output), then follow the [Remediation Steps](#remediation-steps) for those connections. After you make changes, confirm them with [How to validate storage connectivity](#how-to-validate-storage-connectivity). |
| `STORAGE_CONNECTIVITY_ISSUE_NONE` | The newest storage connectivity results on this machine all passed. | If no machine prints `STORAGE_CONNECTIVITY_ISSUE_CONFIRMED`, the most recent recorded validation found no storage connectivity problem, and this article doesn't apply to it. The record read may be old or incomplete: rerun the validation, then this check. |
| `STORAGE_CONNECTIVITY_CHECK_UNAVAILABLE` | No storage connectivity result is recorded on this machine, or the event log, a newer report file, or a result couldn't be read. The line says which. | This is expected on machines that didn't run the validation. If every machine prints it, there's no result to check: use [How to validate storage connectivity](#how-to-validate-storage-connectivity) to run the check. |

If more than one machine prints a result, the one with the later time is the current one. If you changed cabling, switch configuration, or adapter settings after the time printed, the result is out of date: run the validation again before you rely on it.

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for summary of which Hosts are not configured properly. You can identify the host by the `TargetResourceID` field. The check in [Check whether this issue applies](#check-whether-this-issue-applies) prints these two fields for each failed result, and names the event log or report file it read them from.

Here is an example:

```json
{
  "Name": "AzStackHci_Network_Test_StorageConnections_ConnectivityCheck",
  "DisplayName": "Validate that the Storage Adapters on each node can reach their connected adapters on other nodes.",
  "Tags": {},
  "Title": "Validate that the Storage Adapters on each node can reach their connected adapters on other nodes.",
  "Status": 1,
  "Severity": 2,
  "Description": "The Storage Adapters on each node must be able to reach their connected adapters on other nodes, based on the expected network topology. This topology is determined by the Intent and Switch/Switchless configuration. Connectivity is tested using ICMP (ping) between the APIPA addresses of the Storage Adapters.",
  "Remediation": "https://aka.ms/azurelocal/envvalidator/storageconnections",
  "TargetResourceID": "azloc-node3",
  "TargetResourceName": "azloc-node3",
  "TargetResourceType": "StorageAdapterConnection",
  "Timestamp": "/Date(1749592635804)/",
  "AdditionalData": {
    "Detail": "azloc-node3 (0/2 checks passed): ethernet 4[<node3-eth4-IP>] to azloc-node1/ethernet 4[<node1-eth4-IP>] = FAIL, ethernet 3[<node3-eth3-IP>] to azloc-node1/ethernet 3[<node1-eth3-IP>] = FAIL",
    "Status": "FAILURE",
    "TimeStamp": "06/10/2025 21:57:15",
    "Resource": "StorageAdapterConnection",
    "Source": "azloc-node3"
  },
  "HealthCheckSource": "Manual\\Standard\\Medium\\Network\\13d8dbb9"
}
```

### Failure: `hostname (x/x checks passed): adapter1[x.x.x.x] to hostname/adapter2[x.x.x.x] = FAIL`

This indicates that the storage adapter on host 'hostname' (e.g., ethernet 4) is unable to ping the other storage adapter (e.g., ethernet 3) at the specified IP address.

#### Example (separate Storage Intent)

```text
azloc-node3 (0/2 checks passed): ethernet 4[<node3-eth4-IP>] to azloc-node1/ethernet 4[<node1-eth4-IP>] = FAIL, ethernet 3[<node3-eth3-IP>] to azloc-node1/ethernet 3[<node1-eth3-IP>] = FAIL
```

This example has two failures, both involving azloc-node3 attempting to reach azloc-node1. Here is the breakdown of the first failure:

- Source Host: `azloc-node3`
- Source Adapter: `ethernet 4`
- Source IP: `<node3-eth4-IP>`
- Target Host: `azloc-node1`
- Target Adapter: `ethernet 4`
- Target IP: `<node1-eth4-IP>`

#### Example (converged Compute and Storage Intent)

```text
azloc-node1 (1/2 checks passed): vStorage(ethernet)[<node1-vStorage-IP>] to azloc-node2/vStorage(ethernet)[<node2-vStorage-IP>] = FAIL
```

In converged Compute and Storage Intent environments, on each node, a temporary Virtual Switch is created using the Storage Adapters. A Virtual Network Interface is created using the Virtual Switch, and connectivity is validated through this interface. The switch and interface are removed after the validation is complete.

#### Remediation Steps

Work through the following flow chart, focussing on the connections that failed:

```mermaid
flowchart TD
    Start["Storage Connections Validator<br>is failing"]
    SWBranch["Is the Storage <br>Switched (TOR) <br>or<br> Switchless (direct connection between adapters)?"]

    Start --> SWBranch
    SWBranch -- Switchless --> Switchless
    SWBranch -- Switched --> Switched

    subgraph Switchless
        direction TB
        Cabling["Are the Storage Adapters connected together as expected?<br><br>Refer to the TSG Section 2 and reference topologies for examples."]
    end

    subgraph Switched
        direction TB
        Converged["Is the Storage Intent <br>Fully Converged (ManagementComputeStorage) <br>or<br> Separate?"]

        Separate["Some physical adapters are dedicated to Storage.<br>No teaming or virtual adapters are used for storage traffic."]
        FullyConverged["Each physical adapter carries all traffic.<br><br>On the host, virtual storage adapters are created and configured with the Storage VLANs. <br><br>On the Switch, interfaces must be configured in trunk mode."]

        CablingTOR["Are the storage adapters connected to the correct switch ports?"]
        CablingTORFix["Connect adapters to correct switch ports"]

        VLANConfiguration["Are the storage interfaces on the switch configured as a trunk with the correct storage VLANs?"]
        VLANConfigurationFix["Configure the storage interfaces as a trunk with the correct storage VLANs<br>(e.g., Cisco: switchport mode trunk)"]

        Layer2["Is the Storage VLAN configured as Layer 2 only?<br><br>An interface with an IP Address space will be Layer 3"]
        Layer2Fix1["Can the Storage VLAN be configured as Layer 2 only?"]
        Layer2Fix2["Reconfigure VLAN as <br>Layer 2 only<br>(Remove SVI)"]
        Layer2NoFix["See TSG section 1A"]

        DAIEnabled["Is Dynamic ARP Inspection or similar feature blocking ARP/APIPA?"]
        DAIEnabledNoFix["See TSG section 1B"]

        Converged -- "Fully Converged" --> FullyConverged
        Converged -- "Separate" --> Separate
        FullyConverged --> CablingTOR
        Separate --> CablingTOR

        CablingTOR -- Yes, the cabling is correct --> VLANConfiguration
        CablingTOR -- No --> CablingTORFix
        VLANConfiguration -- Yes, the interfaces are configured as trunk with the correct VLANs --> Layer2
        VLANConfiguration -- No --> VLANConfigurationFix
        Layer2 -- Yes, Storage is L2 --> DAIEnabled
        Layer2 -- No, Storage is L3 --> Layer2Fix1
        Layer2Fix1 -- Yes --> Layer2Fix2
        Layer2Fix1 --No, this does not meet our requirements --> Layer2NoFix
        DAIEnabled -- Yes, DAI is enabled --> DAIEnabledNoFix
    end

    classDef action stroke:#dc2626,stroke-width:3px,fill:none;
    classDef warning stroke:#ea580c,stroke-width:3px,fill:none;
    classDef decision stroke:#2563eb,stroke-width:3px,fill:none;
    classDef success stroke:#059669,stroke-width:3px,fill:none;

    class CablingTORFix,VLANConfigurationFix,Layer2Fix2,DAIEnabledFix,CablingFix warning;
    class DAIEnabledNoFix,Layer2NoFix,CablingFixed,ARPTableTime action;
    class Cabling,SWBranch,Converged,CablingTOR,VLANConfiguration,Layer2,Layer2Fix1,DAIEnabled,DAIEnabledFix decision;
```

#### Section 1) Troubleshoot Storage Switched Configurations

**1A) Storage cannot be configured as Layer 2 only**

If Storage cannot be configured at Layer 2 only, then the APIPA (link-local, 169.254.x.x) address space must be temporarily included in the Storage VLANs address space.

As soon as deployment completes, this configuration can be removed.

**1B) Dynamic ARP Inspection (DAI) is enabled**

Dynamic ARP Inspection (DAI) is a Cisco feature that prevents ARP spoofing by validating ARP packets. If DAI is enabled, it may block the APIPA addresses used by the Storage Adapters. Other vendors have similar features. Since the APIPA protocol relies on ARP, this will cause the StorageConnections_PingMesh validation to fail.

To mitigate this issue, you can temporarily trust the Storage Interfaces. On Cisco switches, this can be done with the command `ip arp inspection trust` on the Storage Interfaces.

As soon as deployment completes, this configuration can be removed.

---

#### Section 2) Troubleshoot Storage Switchless Configurations (direct connections between Storage NICs)

In Switchless deployments, the Storage Traffic is sent directly between NICs. This reduces load on the TOR and is easier to manage. Scale Out operations are not supported on switchless environments.

If this validator is failing, it is likely because the PNICs are not correctly cabled. Review the reference diagrams from the [Requirements](#requirements) section to ensure proper cabling.

## How to validate storage connectivity

### Run Environment Validator Locally

The simplest way to validate any configuration changes is to run the storage connection check locally. This block connects to every machine in the deployment and changes storage adapter settings while it runs, so use it to confirm a fix, not to find out whether this issue applies. To find that out, use [Check whether this issue applies](#check-whether-this-issue-applies), which reads only the machine it runs on. Which command runs it depends on the version of the AzStackHci.EnvironmentChecker module on the machine:

| AzStackHci.EnvironmentChecker version | Command that runs this check | Parameters it needs |
| --- | --- | --- |
| 10.2505 to 10.2510 | `Invoke-AzStackHciNetworkValidation`, the network validator, which runs this check with its other network tests | `-DeployAnswerFile`, `-PSSession`, and `-ProxyEnabled` |
| 10.2601 | `Invoke-AzureLocalNetworkStorageConnectionValidation` | `-DeployAnswerFile` and `-PSSession` |
| 10.2605 and later | `Invoke-AzStackHciNetworkStorageConnectionValidation` | `-DeployAnswerFile` and `-PSSession` |

`-DeployAnswerFile` is the deployment answer file, `-PSSession` is a PowerShell session to every machine in the deployment, and `-ProxyEnabled` says whether the deployment uses a proxy. All three commands also take `-PassThru`, which returns the results instead of printing them. The 10.2601 and later commands test storage connections only when they get sessions to at least two machines. For other versions, and for the network validator's other parameters, see the `Network` tab on [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker).

Run the following block on one machine in the deployment, in an elevated Windows PowerShell session. It finds the newest installed AzStackHci.EnvironmentChecker module and picks the command for that version. It uses the newest deployment answer file in `C:\MASLogs` (named `Unattended-<date>.json`); to use another answer file, put its full path on the `$answerFilePath` line. It opens a session to each machine listed in the answer file, by the machine name in the answer file, with the account you're signed in with, runs the check, and removes the sessions. It doesn't prompt, with one exception: if a storage adapter has a default route, the validator asks for confirmation before it removes that route. So run the block in an interactive PowerShell window, where you can answer, or remove the default route from the storage adapters before you run it (the compare block below shows each adapter's default route). Where the validator can't ask, its step fails on that machine, the route stays, and that machine isn't tested; the block then prints `STORAGE_CHECK_NOT_TESTED`. To use another account, such as the machines' local administrator, change the `$credential` line to `$credential = Get-Credential` before you run the block. If your deployment uses a proxy, set `$proxyEnabled` to `$true`; only the 10.2505 to 10.2510 command uses it. On converged deployments the check, like the deployment validation, creates a temporary virtual switch on the storage adapters and test network adapters on it, then removes them. On other deployments it sets the storage VLAN on each storage adapter, which restarts the adapter, removes the adapter's IPv4 addresses, and adds a test IP address, which turns DHCP off. When it finishes, it removes the test address. With AzStackHci.EnvironmentChecker 10.2610, the storage VLAN stays set and DHCP stays off on the storage adapters afterwards, and Windows gives each adapter its link-local (169.254.x.x) address back within seconds. On any version, compare the settings before and after the check, as the warning below describes. Either change can briefly interrupt traffic on the storage adapters, so make sure you can reach each machine through another management interface, such as its BMC, before you run the block.

**Changes:** on converged deployments the validator creates a temporary virtual switch and test network adapters on the storage adapters of every machine, and removes them when it finishes. On other deployments it sets the storage VLAN on each storage adapter, replaces the adapter's IPv4 addresses with a test address, and turns DHCP off; when it finishes, it removes the test address. With AzStackHci.EnvironmentChecker 10.2610, the storage VLAN stays set and DHCP stays off afterwards, and each adapter gets its link-local address back. It doesn't change other adapters.

**Plan for:** a time when storage traffic on these machines can be briefly interrupted, and access to each machine through its BMC.

> [!WARNING]
> If the block is stopped partway, or the session to a machine is lost while the check runs, the validator may not remove its changes, and storage traffic on that machine can stay interrupted. Even when the check finishes, the storage adapters can keep the storage VLAN and have DHCP off. Before you run the block, record each machine's adapter settings with the compare block below, and run that block again afterwards. For each setting that differs, it prints the command that sets it back. Run those commands only for the storage adapters you want back as they were. Or follow the cleanup step for your deployment type under **Manual Validation**.

Run this block on each machine, before and after the check. Its first run on a machine saves the VLAN, DHCP state, IPv4 addresses, and default routes (with their metrics, whether DHCP assigned them, and their metric in the active and the persistent route store) of every adapter to `adapter-settings-before.json` in the `AzureLocal-StorageConnectionsCheck` folder under `$env:ProgramData`, and prints `STORAGE_SETTINGS_RECORDED`. Each later run compares the adapters with that record.

**Changes:** the first run creates the `AzureLocal-StorageConnectionsCheck` folder under `$env:ProgramData` and saves one file in it. No adapter or network setting changes.

```powershell
& {
    $folder = Join-Path -Path $env:ProgramData -ChildPath 'AzureLocal-StorageConnectionsCheck'
    $recordPath = Join-Path -Path $folder -ChildPath 'adapter-settings-before.json'
    $quote = { param($Text) "'" + ("$Text" -replace "'", "''") + "'" }
    # Runs one query. "No matching object" means the adapter has none of that setting; any other error stops the block.
    $read = {
        param([scriptblock]$Query)
        try { & $Query }
        catch {
            if ("$($_.CategoryInfo.Category)" -eq 'ObjectNotFound') { return }
            throw
        }
    }
    try {
        $now = @(Get-NetAdapter -ErrorAction Stop | Sort-Object -Property Name | ForEach-Object {
            $name = "$($_.Name)"
            $vlan = @(& $read { Get-NetAdapterAdvancedProperty -Name $name -RegistryKeyword VLANID -ErrorAction Stop })
            $ipInterface = @(& $read { Get-NetIPInterface -InterfaceAlias $name -AddressFamily IPv4 -ErrorAction Stop })
            [pscustomobject]@{
                Name          = $name
                VlanId        = $(if ($vlan.Count -gt 0) { "$(@($vlan[0].RegistryValue)[0])" } else { '' })
                Dhcp          = $(if ($ipInterface.Count -gt 0) { "$($ipInterface[0].Dhcp)" } else { '' })
                Addresses     = @(& $read { Get-NetIPAddress -InterfaceAlias $name -AddressFamily IPv4 -ErrorAction Stop } | ForEach-Object { '{0}/{1}|{2}' -f $_.IPAddress, $_.PrefixLength, $_.PrefixOrigin } | Sort-Object)
                # Each default route is saved once per store: the active store holds the routes in use now, the persistent store the ones that come back after a restart.
                DefaultRoutes = @(@(& $read { Get-NetRoute -InterfaceAlias $name -AddressFamily IPv4 -DestinationPrefix '0.0.0.0/0' -PolicyStore ActiveStore -ErrorAction Stop } | ForEach-Object { '{0}|{1}|{2}|Active' -f $_.NextHop, $_.RouteMetric, $_.Protocol }) + @(& $read { Get-NetRoute -InterfaceAlias $name -AddressFamily IPv4 -DestinationPrefix '0.0.0.0/0' -PolicyStore PersistentStore -ErrorAction Stop } | ForEach-Object { '{0}|{1}|{2}|Persistent' -f $_.NextHop, $_.RouteMetric, $_.Protocol }) | Sort-Object)
            }
        })
        $switches = @()
        if (Get-Command -Name Get-VMSwitch -ErrorAction SilentlyContinue) { $switches = @(Get-VMSwitch -ErrorAction Stop | ForEach-Object { "$($_.Name)" } | Sort-Object) }
    }
    catch {
        "STORAGE_SETTINGS_UNAVAILABLE: the adapter settings on $env:COMPUTERNAME couldn't all be read, so nothing was saved or compared. Error: $($_.Exception.Message)"
        return
    }
    $lines = @()
    if (-not (Test-Path -LiteralPath $recordPath -PathType Leaf)) {
        try {
            $null = New-Item -Path $folder -ItemType Directory -Force -ErrorAction Stop
            $record = [pscustomobject]@{ RecordFormat = 5; Computer = $env:COMPUTERNAME; RecordedUtc = [DateTime]::UtcNow.ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture); Adapters = $now; Switches = $switches }
            ConvertTo-Json -InputObject $record -Depth 4 | Set-Content -LiteralPath $recordPath -Encoding UTF8 -ErrorAction Stop
        }
        catch {
            "STORAGE_SETTINGS_UNAVAILABLE: the adapter settings couldn't be saved to $recordPath. Error: $($_.Exception.Message)"
            return
        }
        $result = "STORAGE_SETTINGS_RECORDED: the adapter settings of $env:COMPUTERNAME are saved in $recordPath. Run this block again after the check."
    }
    else {
        try {
            $before = Get-Content -LiteralPath $recordPath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
        }
        catch {
            "STORAGE_SETTINGS_UNAVAILABLE: $recordPath couldn't be read. Error: $($_.Exception.Message)"
            return
        }
        if ("$($before.RecordFormat)" -ne '5') {
            "STORAGE_SETTINGS_UNAVAILABLE: $recordPath was saved by another version of this block and lacks settings this one compares, so nothing was compared. Remove the record and run this block again before the next check."
            return
        }
        $oldAdapters = @($before.Adapters | Where-Object { $null -ne $_ })
        foreach ($old in $oldAdapters) {
            $name = "$($old.Name)"
            $match = @($now | Where-Object { $_.Name -eq $name })
            if ($match.Count -eq 0) { $lines += "  ${name}: this adapter isn't found now. Find out why before you continue."; continue }
            $new = $match[0]
            if ("$($old.VlanId)" -ne "$($new.VlanId)") {
                $lines += "  ${name}: VLAN was '$($old.VlanId)', now '$($new.VlanId)'."
                if ("$($old.VlanId)" -ne '') { $lines += "    To set it back (this restarts the adapter): Set-NetAdapterAdvancedProperty -Name $(& $quote $name) -RegistryKeyword VLANID -RegistryValue $(& $quote $old.VlanId)" }
            }
            # The DHCP command is printed last for each adapter. Windows turns DHCP off when a manual address is added, and removes manual addresses when DHCP is turned on.
            $dhcpBack = $null
            if ("$($old.Dhcp)" -ne "$($new.Dhcp)" -and "$($old.Dhcp)" -in @('Enabled', 'Disabled')) {
                $lines += "  ${name}: DHCP was $($old.Dhcp), now $($new.Dhcp)."
                $dhcpBack = "$($old.Dhcp)"
            }
            # Each address is saved as <address>/<prefix length>|<origin>.
            # DHCP restores the addresses and routes it assigned, so no command is printed for those; a manual one gets a command.
            $dhcpDifference = $false
            $oldAddresses = @($old.Addresses | Where-Object { $_ })
            $newAddresses = @($new.Addresses | Where-Object { $_ })
            $oldKeys = @($oldAddresses | ForEach-Object { ("$_" -split '\|')[0] })
            $newKeys = @($newAddresses | ForEach-Object { ("$_" -split '\|')[0] })
            foreach ($entry in $newAddresses) {
                $address, $origin = "$entry" -split '\|'
                if ($address -in $oldKeys) { continue }
                $lines += "  ${name}: has address $address ($origin), which it didn't have before."
                if ($origin -eq 'Dhcp') { $dhcpDifference = $true }
                elseif ($origin -ne 'WellKnown') { $lines += "    To remove it: Remove-NetIPAddress -InterfaceAlias $(& $quote $name) -IPAddress $(& $quote ($address -split '/')[0]) -Confirm:`$false" }
            }
            foreach ($entry in $oldAddresses) {
                $address, $origin = "$entry" -split '\|'
                if ($address -in $newKeys) { continue }
                $lines += "  ${name}: no longer has address $address ($origin)."
                # Automatic link-local addresses (origin WellKnown) come back by themselves; a manual one, 169.254.x.x included, gets a command.
                if ($origin -eq 'Dhcp') { $dhcpDifference = $true }
                elseif ($origin -eq 'WellKnown') { }
                elseif ("$($old.Dhcp)" -eq 'Enabled') {
                    $lines += "    It had DHCP on together with this manual address. Adding a manual address turns DHCP off, and turning DHCP on removes manual addresses, so no command is printed: find out how this adapter was set up before you change it."
                }
                else {
                    $ip, $length = $address -split '/'
                    $lines += "    To add it back: New-NetIPAddress -InterfaceAlias $(& $quote $name) -IPAddress $(& $quote $ip) -PrefixLength $length"
                }
            }
            # Each default route is <next hop>|<metric>|<protocol>|<Active or Persistent>, once per store. Each store is compared and put back as it was.
            $oldRoutes = @($old.DefaultRoutes | Where-Object { $_ })
            $newRoutes = @($new.DefaultRoutes | Where-Object { $_ })
            $hops = @(@($oldRoutes) + @($newRoutes) | ForEach-Object { ("$_" -split '\|')[0] } | Sort-Object -Unique)
            foreach ($hop in $hops) {
                $was = @{}; $is = @{}; $wasProtocol = ''; $isProtocol = ''
                foreach ($route in $oldRoutes) { $h, $m, $p, $s = "$route" -split '\|'; if ($h -eq $hop) { $was[$s] = $m; $wasProtocol = $p } }
                foreach ($route in $newRoutes) { $h, $m, $p, $s = "$route" -split '\|'; if ($h -eq $hop) { $is[$s] = $m; $isProtocol = $p } }
                $wasText = @(@('Active', 'Persistent') | Where-Object { $was.ContainsKey($_) } | ForEach-Object { "$_ store metric $($was[$_])" }) -join ', '
                $isText = @(@('Active', 'Persistent') | Where-Object { $is.ContainsKey($_) } | ForEach-Object { "$_ store metric $($is[$_])" }) -join ', '
                if ($wasText -eq $isText -and $wasProtocol -eq $isProtocol) { continue }
                $lines += "  ${name}: the default route through ${hop} was $(if ($wasText) { "$wasText ($wasProtocol)" } else { 'not there' }), and is now $(if ($isText) { "$isText ($isProtocol)" } else { 'not there' })."
                if ($wasProtocol -eq 'Dhcp' -or $isProtocol -eq 'Dhcp') { $dhcpDifference = $true; continue }
                if ($wasProtocol -and $isProtocol -and $wasProtocol -ne $isProtocol) { $lines += "    It was set by $wasProtocol, and now by $isProtocol. Find out why before you change it."; continue }
                $target = "-InterfaceAlias $(& $quote $name) -DestinationPrefix '0.0.0.0/0' -NextHop $(& $quote $hop)"
                $sameStores = (@($was.Keys | Sort-Object) -join ',') -eq (@($is.Keys | Sort-Object) -join ',')
                if ($sameStores -and $was['Persistent'] -eq $is['Persistent']) {
                    # Only the active-store metric differs, and it can be set on its own.
                    $lines += "    To set it back: Set-NetRoute $target -PolicyStore ActiveStore -RouteMetric $($was['Active'])"
                    continue
                }
                # Otherwise remove the route from each store it is in now, then add it back to the stores it was in, with their metrics.
                # New-NetRoute adds a route to both stores, or with -PolicyStore ActiveStore to the active store only; Set-NetRoute can't set the persistent store alone.
                $steps = @()
                if ($is.ContainsKey('Active')) { $steps += "Remove-NetRoute $target -PolicyStore ActiveStore -Confirm:`$false" }
                if ($is.ContainsKey('Persistent')) { $steps += "Remove-NetRoute $target -PolicyStore PersistentStore -Confirm:`$false" }
                if ($was.ContainsKey('Active') -and $was.ContainsKey('Persistent')) {
                    $steps += "New-NetRoute $target -RouteMetric $($was['Persistent'])"
                    if ($was['Active'] -ne $was['Persistent']) { $steps += "Set-NetRoute $target -PolicyStore ActiveStore -RouteMetric $($was['Active'])" }
                }
                elseif ($was.ContainsKey('Active')) { $steps += "New-NetRoute $target -RouteMetric $($was['Active']) -PolicyStore ActiveStore" }
                elseif ($was.ContainsKey('Persistent')) { $steps += "New-NetRoute $target -RouteMetric $($was['Persistent'])"; $steps += "Remove-NetRoute $target -PolicyStore ActiveStore -Confirm:`$false" }
                $label = if ($was.Count -eq 0) { 'To remove it' } elseif ($is.Count -eq 0) { 'To add it back' } else { 'To set it back (this removes the route for a moment)' }
                $lines += "    ${label}: $($steps -join '; ')"
            }
            if ($dhcpBack) {
                $lines += "    To set DHCP back (after the other commands for ${name}): Set-NetIPInterface -InterfaceAlias $(& $quote $name) -AddressFamily IPv4 -Dhcp $dhcpBack"
            }
            if ($dhcpDifference) {
                $lines += "    DHCP assigned the addresses or default routes marked (Dhcp) on ${name}, so no command is printed for them. To confirm the lease after DHCP is on (read-only): Get-NetIPAddress -InterfaceAlias $(& $quote $name) -AddressFamily IPv4 | Format-Table IPAddress, PrefixOrigin, ValidLifetime"
            }
        }
        $oldNames = @($oldAdapters | ForEach-Object { "$($_.Name)" })
        foreach ($new in $now) { if ($new.Name -notin $oldNames) { $lines += "  $($new.Name): this adapter didn't exist before the check. Follow the cleanup step for your deployment type under Manual Validation." } }
        $oldSwitches = @($before.Switches | Where-Object { $_ })
        foreach ($switch in $switches) { if ($switch -notin $oldSwitches) { $lines += "  Virtual switch ${switch} didn't exist before the check. Follow the cleanup step for your deployment type under Manual Validation." } }

        if ($lines.Count -eq 0) { $result = "STORAGE_SETTINGS_UNCHANGED: the adapter settings of $env:COMPUTERNAME match the record saved at $($before.RecordedUtc) UTC." }
        else { $result = "STORAGE_SETTINGS_CHANGED: $(@($lines | Where-Object { $_ -notlike '    *' }).Count) difference(s) on $env:COMPUTERNAME since the record saved at $($before.RecordedUtc) UTC. The lines below name each one, and the command that sets it back where one applies." }
    }

    $result
    $lines
    $now | Format-Table Name, VlanId, Dhcp, @{n='IPv4 addresses';e={@($_.Addresses | ForEach-Object { ("$_" -split '\|')[0] }) -join ', '}}, @{n='Default route (metric)';e={@($_.DefaultRoutes | ForEach-Object { $hop, $metric, $protocol, $store = "$_" -split '\|'; "$hop ($store $metric)" }) -join ', '}} -AutoSize | Out-Host
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `STORAGE_SETTINGS_RECORDED` | This was the first run on this machine. It saved the current settings. | Run the storage connection check, then run this block again on this machine. |
| `STORAGE_SETTINGS_UNCHANGED` | Every adapter has the settings that were recorded before the check. | Nothing to set back on this machine. |
| `STORAGE_SETTINGS_CHANGED` | At least one setting differs from the record. The lines after it name each difference. | For each storage adapter you want back as it was, run the commands its lines print, in the order printed, then run this block again, once. A VLAN command restarts the adapter. On a deployed cluster, Network ATC can put the storage adapter settings back by itself within a few minutes: a command that fails with `already exists` means that setting is already back. Only an automatic link-local address that changed, marked `(WellKnown)`, needs no step. For an address or default route marked `(Dhcp)`, DHCP assigned it, so no command is printed: run the DHCP command if one is printed, then the read-only lease check the block prints. Don't add or remove those by hand. An adapter that isn't found now: find out why, for example whether it was disabled or renamed, before you continue; don't run the storage connection check again until it's back. An adapter or virtual switch that didn't exist before: the check left it behind; follow the cleanup step for your deployment type under [Manual Validation](#manual-validation). If a setting you set back is still listed, follow that cleanup step too. |
| `STORAGE_SETTINGS_UNAVAILABLE` | A setting couldn't be read, the record couldn't be read or saved, or the record was saved by another version of this block. The block saved no record and printed no command, so an incomplete record can't lead to a wrong command. The line shows the error. | Fix the cause in the error, then run the block again, once. If it prints `STORAGE_SETTINGS_UNAVAILABLE` again, compare the settings by hand with `Get-NetAdapterAdvancedProperty`, `Get-NetIPInterface`, `Get-NetIPAddress`, and `Get-NetRoute`. |

After the check, the cluster networks for the storage subnets can swap their numbers (for example, `Cluster Network 1` and `Cluster Network 2` in the `Get-ClusterNetwork` output); this is harmless if both are `Up`.

The record stays until you remove it. Remove it when you're done, and before you check again later, so that the next first run records fresh settings:

**Changes:** removes only the `AzureLocal-StorageConnectionsCheck` folder that the compare block created. No adapter setting changes.

```powershell
Remove-Item -LiteralPath (Join-Path -Path $env:ProgramData -ChildPath 'AzureLocal-StorageConnectionsCheck') -Recurse -Force -ErrorAction SilentlyContinue
```

Run this block on one machine in the deployment; it connects to every machine itself.

```powershell
& {
    # Settings you can change before you run the block:
    $answerFilePath = ''     # full path of the deployment answer file; empty uses the newest C:\MASLogs\Unattended-*.json
    $proxyEnabled = $false   # $true if the deployment uses a proxy (10.2505 to 10.2510 only)
    $credential = $null      # $null uses your current account; set a PSCredential to use another account

    $module = Get-Module -ListAvailable -Name AzStackHci.EnvironmentChecker | Sort-Object Version -Descending | Select-Object -First 1
    if (-not $module) {
        'STORAGE_CHECK_NO_MODULE: the AzStackHci.EnvironmentChecker module isn''t installed on this machine.'
        return
    }
    $version = $module.Version
    $command = $null
    if ($version.Major -eq 10 -and $version.Minor -ge 2505 -and $version.Minor -le 2510) {
        $command = 'Invoke-AzStackHciNetworkValidation'
    }
    elseif ($version.Major -eq 10 -and $version.Minor -eq 2601) {
        $command = 'Invoke-AzureLocalNetworkStorageConnectionValidation'
    }
    elseif ($version.Major -eq 10 -and $version.Minor -ge 2605) {
        $command = 'Invoke-AzStackHciNetworkStorageConnectionValidation'
    }
    if (-not $command) {
        "STORAGE_CHECK_VERSION_NOT_COVERED: AzStackHci.EnvironmentChecker $($version) is installed. This article gives the command for versions 10.2505 to 10.2510, 10.2601, and 10.2605 and later only, so the block ran nothing. For this version, see the Network tab of 'Evaluate the deployment readiness of your environment for Azure Local' on Microsoft Learn, or run the deployment validation again."
        return
    }

    if (-not $answerFilePath) {
        $newest = Get-ChildItem -Path 'C:\MASLogs' -Filter 'Unattended-*.json' -File -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
        if ($newest) { $answerFilePath = $newest.FullName }
    }
    if (-not $answerFilePath -or -not (Test-Path -Path $answerFilePath -PathType Leaf)) {
        "STORAGE_CHECK_NO_ANSWER_FILE: no deployment answer file was found ('$answerFilePath'). Put the full path of the answer file on the `$answerFilePath line of the block and run it once more."
        return
    }
    $nodes = @()
    try {
        $answer = Get-Content -Path $answerFilePath -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
        $nodes = @($answer.scaleUnits[0].deploymentData.physicalNodes | Where-Object { $null -ne $_ })
    }
    catch {
        "STORAGE_CHECK_NO_ANSWER_FILE: $answerFilePath couldn't be read as a deployment answer file. Error: $($_.Exception.Message)"
        return
    }
    if ($nodes.Count -lt 2) {
        "STORAGE_CHECK_NOT_RUN: $answerFilePath lists $($nodes.Count) machine(s). The storage connection check needs at least two."
        return
    }

    try {
        Import-Module -Name AzStackHci.EnvironmentChecker -RequiredVersion $version -ErrorAction Stop
    }
    catch {
        "STORAGE_CHECK_NO_MODULE: AzStackHci.EnvironmentChecker $($version) couldn't be loaded. Error: $($_.Exception.Message)"
        return
    }
    $commandInfo = Get-Command -Name $command -Module AzStackHci.EnvironmentChecker -ErrorAction SilentlyContinue
    if (-not $commandInfo) {
        "STORAGE_CHECK_VERSION_NOT_COVERED: AzStackHci.EnvironmentChecker $($version) doesn't have $command, so the block ran nothing. Run the deployment validation again instead."
        return
    }
    $missing = @('DeployAnswerFile', 'PSSession') | Where-Object { -not $commandInfo.Parameters.ContainsKey($_) }
    if ($missing) {
        "STORAGE_CHECK_VERSION_NOT_COVERED: in AzStackHci.EnvironmentChecker $($version), $command doesn't take -$($missing -join ' or -'), so the block ran nothing. Run the deployment validation again instead."
        return
    }

    $sessions = @()
    try {
        foreach ($node in $nodes) {
            $target = if ($node.name) { [string]$node.name } else { [string]$node.ipv4Address }
            try {
                if ($credential) {
                    $sessions += New-PSSession -ComputerName $target -Credential $credential -ErrorAction Stop
                }
                else {
                    $sessions += New-PSSession -ComputerName $target -ErrorAction Stop
                }
            }
            catch {
                "STORAGE_CHECK_SESSION_FAILED: couldn't open a PowerShell session to $target ($($node.name)), so the check didn't run. Error: $($_.Exception.Message)"
                'To open the sessions with another account, change the $credential line at the top of the block to $credential = Get-Credential, then run the block once more.'
                return
            }
        }

        $parameters = @{
            DeployAnswerFile = $answerFilePath
            PSSession        = $sessions
            PassThru         = $true
        }
        if ($command -eq 'Invoke-AzStackHciNetworkValidation') {
            $parameters.ProxyEnabled = $proxyEnabled
        }
        $results = @(& $command @parameters | Where-Object { "$($_.Name)" -like '*_Network_Test_StorageConnections_*' })
        $failed = @($results | Where-Object { "$($_.Status)" -ne 'SUCCESS' })
        # A result whose Detail says (0/0 checks passed) ran no test on that machine, so it isn't a pass.
        $notTested = @($results | Where-Object { "$($_.Status)" -eq 'SUCCESS' -and "$($_.AdditionalData.Detail)" -match '\(\s*\d+\s*/\s*0\s+checks?\s+passed' })
        if ($results.Count -eq 0) {
            "STORAGE_CHECK_NO_RESULT: $command (AzStackHci.EnvironmentChecker $($version)) returned no storage connection result."
        }
        elseif ($failed.Count -gt 0) {
            "STORAGE_CHECK_FAILED: $($failed.Count) of $($results.Count) storage connection result(s) from $command (AzStackHci.EnvironmentChecker $($version)) didn't pass.$(if ($notTested.Count -gt 0) { " $($notTested.Count) more ran no test (0/0 checks passed)." })"
        }
        elseif ($notTested.Count -gt 0) {
            "STORAGE_CHECK_NOT_TESTED: $($notTested.Count) of $($results.Count) storage connection result(s) from $command (AzStackHci.EnvironmentChecker $($version)) say 0/0 checks passed, so the validator tested nothing on: $(@($notTested | ForEach-Object { "$($_.TargetResourceID)" }) -join ', ')."
        }
        else {
            "STORAGE_CHECK_PASSED: all $($results.Count) storage connection result(s) from $command (AzStackHci.EnvironmentChecker $($version)) passed."
        }
        $results |
            Select-Object Name, Status, TargetResourceID, @{n='Detail';e={$_.AdditionalData.Detail}} |
            Format-List | Out-String
    }
    finally {
        if ($sessions.Count -gt 0) { $sessions | Remove-PSSession }
    }
}
```

The block prints one result line, then each storage connection result with its `Detail`:

| Result | What it means | What to do |
| --- | --- | --- |
| `STORAGE_CHECK_PASSED` | Every storage connection result passed, and none says `0/0 checks passed`. | Run the deployment validation again. |
| `STORAGE_CHECK_FAILED` | At least one storage connection result failed. The `Detail` of each failed result names the adapters that couldn't reach each other. | Follow the [Remediation Steps](#remediation-steps) for those connections, then run the block once more. |
| `STORAGE_CHECK_NOT_TESTED` | No result failed, but at least one result says `SUCCESS` with a `Detail` of `0/0 checks passed`. The validator tested nothing on that machine, so this isn't a pass. One cause is a default route on that machine's storage adapter when the block runs where the validator can't ask for confirmation. | On each machine the line names, run the compare block above, and set back what it lists. Remove the default route from its storage adapters, or run the block in an interactive PowerShell window and answer the prompt. Then run the block once more. If it prints `STORAGE_CHECK_NOT_TESTED` again, use [Manual Validation](#manual-validation). |
| `STORAGE_CHECK_NO_RESULT` | The command ran but returned no storage connection result, for example because the storage intent didn't need the test. | Run the deployment validation again; it shows whether the check applies. |
| `STORAGE_CHECK_NO_MODULE` | The AzStackHci.EnvironmentChecker module isn't installed or couldn't be loaded. | Run the deployment validation again instead. |
| `STORAGE_CHECK_VERSION_NOT_COVERED` | The installed module version isn't in the table above, or that version doesn't have the command in the table or doesn't take its parameters. The block ran nothing. | See the `Network` tab on [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker), or run the deployment validation again. |
| `STORAGE_CHECK_NO_ANSWER_FILE` | The block couldn't find or read the deployment answer file. | Put the full path of the answer file on the `$answerFilePath` line and run the block once more. |
| `STORAGE_CHECK_NOT_RUN` | The answer file lists fewer than two machines, so the check doesn't apply. | Nothing to test with this check. |
| `STORAGE_CHECK_SESSION_FAILED` | A PowerShell session to one machine couldn't be opened, so nothing was tested. | Fix the cause in the error. If your account can't open the session, change the `$credential` line to `$credential = Get-Credential` and enter an account that is an administrator on every machine. Then run the block once more. If it prints `STORAGE_CHECK_SESSION_FAILED` again, use [Manual Validation](#manual-validation). |

### Manual Validation

In some cases you may need to validate the Storage Connectivity manually. Refer to the steps below for guidance.

#### Converged (ComputeManagementStorage) deployments

In converged deployments, the Storage Connections validator will create a temporary VM Switch and VM Network Adapters to test connectivity. To replicate this:

1. Create a Temporary VM Switch, teaming the two physical NICs. Note that this may cause network disruption. Make sure you have access to the host via another management interface, such as iDRAC or BMC.

   ```powershell
   $adapters = @("ethernet", "ethernet 2") # <-- replace with your physical NIC names
   $switchName = "Test-Switch"
   New-VMSwitch -Name $switchName -NetAdapterName $adapters -EnableEmbeddedTeaming $true -AllowManagementOS $true
   Get-VMSwitch $switchName
   ```

2. On each host, create the VM Network Adapters for each PNIC

   ```powershell
   $storageVlans = @("711", "712") # <-- replace with your storage VLANs
   $switchName = "Test-Switch"

   foreach ($vlan in $storageVlans) {
       $tmpStorageVNIC = "VMNet-$vlan"
       Add-VMNetworkAdapter -ManagementOS -SwitchName $switchName -Name $tmpStorageVNIC
       Get-NetAdapter -name "vEthernet ($($tmpStorageVNIC))" -ErrorAction SilentlyContinue | Rename-NetAdapter -NewName $tmpStorageVNIC
       Set-NetIPInterface -InterfaceAlias $tmpStorageVNIC -Dhcp Disabled
       Set-DnsClient -InterfaceAlias $tmpStorageVNIC -RegisterThisConnectionsAddress $false
       Set-VMNetworkAdapterIsolation -ManagementOS -VMNetworkAdapterName $tmpStorageVNIC -IsolationMode Vlan -AllowUntaggedTraffic $true -DefaultIsolationID $vlan
   }
   Get-VMNetworkAdapter -ManagementOS | Format-Table Name, SwitchName, MacAddress
   ```

3. On each host, from each VM Network Adapter, ping the other host's _corresponding_ VM Network Adapter using its APIPA IP Address. For example, Host1 VMNet-711 should ping Host2 VMNet-711, and Host1 VMNet-712 should ping Host2 VMNet-712. Run this block in the same PowerShell session as step 2, so that it reuses `$storageVlans`. It reads this host's address on each `VMNet-<VLAN>` adapter, reads the address of the adapter with the same name on each other machine over PowerShell remoting, and pings it from this host's address. It tests the machines you name on the `$otherMachines = @()` line. It skips an entry for this machine, whether it's this machine's name, FQDN, or IP address, or `localhost`. It skips this machine in the answer file and the cluster too, and it reads them only when the line is empty. If you leave that line empty, it takes the other machines from the newest deployment answer file in `C:\MASLogs` (`Unattended-<date>.json`), or from the cluster if there is one. It only reads and pings, and changes nothing.

   ```powershell
   & {
       $adapterNames = @('VMNet-711', 'VMNet-712'); if ($storageVlans) { $adapterNames = @($storageVlans | ForEach-Object { "VMNet-$_" }) }
       $sameAdapterOnly = $true   # $true: ping only the adapter with the same name on each other machine
       $otherMachines = @()   # names of all the other machines to test; leave empty to read them from the answer file or the cluster
       $self = @($env:COMPUTERNAME, 'localhost') + @(Get-NetIPAddress -ErrorAction SilentlyContinue | ForEach-Object { "$($_.IPAddress)" })
       $notSelf = { param($Names) @($Names | ForEach-Object { "$_".Trim() } | Where-Object { $_ -and ($_ -split '\.')[0] -notin $self -and $_ -notin $self }) }
       $given = @($otherMachines | ForEach-Object { "$_".Trim() } | Where-Object { $_ })
       $otherMachines = @(& $notSelf $given)
       if ($given.Count -eq 0) {
           # Only when the line is empty: read the other machines from the newest answer file, or from the cluster.
           $newest = Get-ChildItem -Path 'C:\MASLogs' -Filter 'Unattended-*.json' -File -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
           if ($newest) {
               try {
                   $answer = Get-Content -Path $newest.FullName -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
                   $otherMachines = @(& $notSelf @($answer.scaleUnits[0].deploymentData.physicalNodes | Where-Object { $_ } | ForEach-Object { $_.name }))
               }
               catch { }
           }
           if ($otherMachines.Count -eq 0) {
               $otherMachines = @(& $notSelf @(Get-ClusterNode -ErrorAction SilentlyContinue | ForEach-Object { $_.Name }))
           }
       }
       if ($otherMachines.Count -eq 0) {
           if ($given.Count -gt 0) {
               'STORAGE_PING_NOT_RUN: the $otherMachines = @() line lists only this machine. Put the names of all the other machines on that line, and run the block again.'
           }
           else {
               'STORAGE_PING_NOT_RUN: no other machine was found in the newest C:\MASLogs\Unattended-*.json answer file or in the cluster. Put the names of all the other machines on the $otherMachines = @() line at the top of this block, and run it again.'
           }
           return
       }
       $lines = @(); $failed = 0; $tested = 0; $adapterReached = @{}; $machineReached = @{}
       foreach ($name in $adapterNames) {
           $localIps = @(Get-NetIPAddress -InterfaceAlias $name -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
           $linkLocal = @($localIps | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $localIps = $linkLocal }
           if ($localIps.Count -eq 0) { $lines += "  $name on $env:COMPUTERNAME has no IPv4 address; not tested."; $failed++; continue }
           foreach ($machine in $otherMachines) {
               try {
                   $remote = @(Invoke-Command -ComputerName $machine -ErrorAction Stop -ArgumentList $name, $sameAdapterOnly, $adapterNames -ScriptBlock {
                       param($Name, $SameOnly, $Names)
                       $aliases = if ($SameOnly) { @($Name) } else { @($Names) }
                       foreach ($alias in $aliases) {
                           $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
                           $linkLocal = @($ips | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $ips = $linkLocal }
                           foreach ($ip in $ips) { '{0}|{1}' -f $alias, $ip }
                       }
                   })
               }
               catch { $lines += "  ${machine}: couldn't read its adapter addresses over PowerShell remoting: $($_.Exception.Message) To test it by hand, run Get-NetIPAddress -AddressFamily IPv4 on ${machine}. Then, for each storage adapter address it shows, run ping.exe with that address and -S $($localIps[0]) here."; $failed++; continue }
               if ($remote.Count -eq 0) { $lines += "  ${machine}: no IPv4 address on the matching adapter; not tested."; $failed++; continue }
               $reached = $false
               foreach ($entry in $remote) {
                   $remoteAlias, $remoteIp = "$entry" -split '\|', 2
                   $reply = @(ping.exe $remoteIp -S $localIps[0] -n 4 | Where-Object { $_ -match 'TTL=' }).Count -gt 0
                   $tested++
                   if ($reply) { $reached = $true; $adapterReached[$name] = $true; $machineReached[$machine] = $true }
                   $lines += '  {0} {1}[{2}] to {3}/{4}[{5}]: {6}' -f $env:COMPUTERNAME, $name, $localIps[0], $machine, $remoteAlias, $remoteIp, $(if ($reply) { 'reply' } else { 'no reply' })
               }
               if (-not $reached -and $sameAdapterOnly) { $failed++ }
           }
       }
       if (-not $sameAdapterOnly) {
           # Each adapter is cabled to one machine, so each adapter must reach some machine, and each machine must be reached.
           foreach ($name in $adapterNames) { if (-not $adapterReached[$name]) { $failed++; $lines += "  $name on $env:COMPUTERNAME reached no adapter on another machine." } }
           foreach ($machine in $otherMachines) { if (-not $machineReached[$machine]) { $failed++; $lines += "  No adapter on $env:COMPUTERNAME reached $machine." } }
       }
       if ($failed -eq 0) { "STORAGE_PING_ALL_OK: every adapter connection the check needs got a reply ($tested pings)." }
       else { "STORAGE_PING_FAILED: $failed adapter connection(s) got no reply or couldn't be tested. The lines below show which." }
       $lines
   }
   ```

   | Result | What it means | What to do |
   | --- | --- | --- |
   | `STORAGE_PING_ALL_OK` | Every adapter on this machine got a reply from the adapter with the same name on each other machine. | Run the block on each other machine too. |
   | `STORAGE_PING_FAILED` | At least one connection got no reply or couldn't be tested. The lines after it name each one. If a line says it couldn't read a machine's adapter addresses, PowerShell remoting to that machine failed, and the line shows how to test that machine by hand. | Go to step 4. |
   | `STORAGE_PING_NOT_RUN` | The block found no other machine. Before the cluster exists, only the machine the deployment runs from has the answer file. | Put the names of all the other machines on the `$otherMachines = @()` line and run the block again, once. If it still prints this result, the line is empty or lists only this machine (by its name, FQDN, IP address, or `localhost`): correct it. |

4. If any ping fails, check the following:

   - That the VLANs are correctly configured on the TOR switches. In a converged deployment, each storage VLAN should be configured on its respective ToR switch (Storage VLAN A on ToR-A, Storage VLAN B on ToR-B).
   - That physical NICs are connected to the correct ports on the TOR switches.
   - That no VLANs are configured on the physical NICs.
   - That no firewall rules or other configuration are blocking APIPA traffic.
   - Verify that the TOR switches have correctly learned the MAC addresses of the VM Network Adapters by checking their ARP or MAC address tables.

5. Cleanup the temporary VM Switch and Network Adapters after testing. Run this on each host in the same PowerShell session as steps 1 and 2, so that it reuses their `$switchName` and `$storageVlans` values.

   **Changes:** removes the `VMNet-<VLAN>` network adapters that step 2 created on the temporary switch, and the temporary switch that step 1 created. It doesn't remove other host network adapters or other virtual switches.

   ```powershell
   & {
       if (-not $switchName -or -not $storageVlans) {
           Write-Host "`$switchName and `$storageVlans aren't set in this session. No changes made. Set them to the values you used in steps 1 and 2, then run this again."
           return
       }
       foreach ($vlan in $storageVlans) {
           Get-VMNetworkAdapter -ManagementOS -Name "VMNet-$vlan" -ErrorAction SilentlyContinue | Where-Object SwitchName -eq $switchName | Remove-VMNetworkAdapter
       }
       Get-VMSwitch -Name $switchName | Remove-VMSwitch
   }
   ```

#### Separate Storage (ComputeManagement + Storage) deployments

1. Temporarily configure the Storage VLAN on each Storage Adapter on each node. Keep this PowerShell session open: step 3 uses the values it records.

   **Changes:** sets the VLAN ID on each adapter in `$storageAdapters`, and records and prints the VLAN ID each adapter had before. If any adapter's current VLAN ID can't be read, or this session still holds VLAN IDs from an earlier run of this step that step 3 hasn't restored, it changes no adapter. It doesn't change other adapters.

   ```powershell
   . {
       # Stop if an earlier run of this step recorded VLAN IDs that step 3 hasn't restored yet.
       if ($originalVlanIds -and $originalVlanIds.Count -gt 0) {
           $recorded = ($originalVlanIds.GetEnumerator() | ForEach-Object { "$($_.Key) = $($_.Value)" }) -join ', '
           "Step 1 already recorded VLAN IDs in this session ($recorded). No adapter was changed. Run step 3 first. If step 3 leaves an adapter unchanged, set that adapter's VLAN ID back by hand to the value step 1 printed for it, then run `$originalVlanIds = `$null and run this step again."
           return
       }
       $storageAdapters = @("ethernet 3", "ethernet 4") # <-- replace with your storage adapter names
       $storageVlans = @("711", "712") # <-- replace with your storage VLANs
       $originalVlanIds = @{}
       $readFailed = $false

       # Read every adapter's current VLAN ID first; change nothing unless all of them can be restored later.
       foreach ($adapterName in $storageAdapters) {
           $value = $null
           try { $value = @((Get-NetAdapterAdvancedProperty -Name $adapterName -RegistryKeyword "VLANID" -ErrorAction Stop).RegistryValue)[0] } catch { }
           if ([string]::IsNullOrEmpty([string]$value)) {
               Write-Host "$adapterName : couldn't read a VLAN ID to restore later. No adapter was changed. Set this adapter's VLAN ID explicitly (Set-NetAdapterAdvancedProperty -RegistryKeyword VLANID) and run this step again."
               $readFailed = $true
           } else {
               $originalVlanIds[$adapterName] = $value
           }
       }
       if ($readFailed) {
           $originalVlanIds = $null
       } else {
           foreach ($adapterName in $storageAdapters) {
               $vlanId = $storageVlans[$storageAdapters.IndexOf($adapterName)]
               Write-Host "$adapterName : VLAN ID was $($originalVlanIds[$adapterName]), setting it to $vlanId"
               Set-NetAdapterAdvancedProperty -Name $adapterName -RegistryKeyword "VLANID" -RegistryValue $vlanId
           }
       }
   }
   ```

2. Ping the corresponding adapter on each other node

   Use `ping` to verify that the Storage Adapters can reach each other. Run this block in the same PowerShell session as step 1, so that it reuses `$storageAdapters`. For each storage adapter, it reads this node's address and the address of the adapter with the same name on each other machine (over PowerShell remoting), and pings it from this node's address. Like the check, it uses an adapter's APIPA (169.254.x.x) address when the adapter has one, and its other IPv4 address otherwise. It tests the machines you name on the `$otherMachines = @()` line. It skips an entry for this machine, whether it's this machine's name, FQDN, or IP address, or `localhost`. It skips this machine in the answer file and the cluster too, and it reads them only when the line is empty. If you leave that line empty, it takes the other machines from the newest deployment answer file in `C:\MASLogs`, or from the cluster if there is one. It only reads and pings, and changes nothing.

   ```powershell
   & {
       $adapterNames = @('ethernet 3', 'ethernet 4'); if ($storageAdapters) { $adapterNames = @($storageAdapters) }
       $sameAdapterOnly = $true   # $true: ping only the adapter with the same name on each other machine
       $otherMachines = @()   # names of all the other machines to test; leave empty to read them from the answer file or the cluster
       $self = @($env:COMPUTERNAME, 'localhost') + @(Get-NetIPAddress -ErrorAction SilentlyContinue | ForEach-Object { "$($_.IPAddress)" })
       $notSelf = { param($Names) @($Names | ForEach-Object { "$_".Trim() } | Where-Object { $_ -and ($_ -split '\.')[0] -notin $self -and $_ -notin $self }) }
       $given = @($otherMachines | ForEach-Object { "$_".Trim() } | Where-Object { $_ })
       $otherMachines = @(& $notSelf $given)
       if ($given.Count -eq 0) {
           # Only when the line is empty: read the other machines from the newest answer file, or from the cluster.
           $newest = Get-ChildItem -Path 'C:\MASLogs' -Filter 'Unattended-*.json' -File -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
           if ($newest) {
               try {
                   $answer = Get-Content -Path $newest.FullName -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
                   $otherMachines = @(& $notSelf @($answer.scaleUnits[0].deploymentData.physicalNodes | Where-Object { $_ } | ForEach-Object { $_.name }))
               }
               catch { }
           }
           if ($otherMachines.Count -eq 0) {
               $otherMachines = @(& $notSelf @(Get-ClusterNode -ErrorAction SilentlyContinue | ForEach-Object { $_.Name }))
           }
       }
       if ($otherMachines.Count -eq 0) {
           if ($given.Count -gt 0) {
               'STORAGE_PING_NOT_RUN: the $otherMachines = @() line lists only this machine. Put the names of all the other machines on that line, and run the block again.'
           }
           else {
               'STORAGE_PING_NOT_RUN: no other machine was found in the newest C:\MASLogs\Unattended-*.json answer file or in the cluster. Put the names of all the other machines on the $otherMachines = @() line at the top of this block, and run it again.'
           }
           return
       }
       $lines = @(); $failed = 0; $tested = 0; $adapterReached = @{}; $machineReached = @{}
       foreach ($name in $adapterNames) {
           $localIps = @(Get-NetIPAddress -InterfaceAlias $name -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
           $linkLocal = @($localIps | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $localIps = $linkLocal }
           if ($localIps.Count -eq 0) { $lines += "  $name on $env:COMPUTERNAME has no IPv4 address; not tested."; $failed++; continue }
           foreach ($machine in $otherMachines) {
               try {
                   $remote = @(Invoke-Command -ComputerName $machine -ErrorAction Stop -ArgumentList $name, $sameAdapterOnly, $adapterNames -ScriptBlock {
                       param($Name, $SameOnly, $Names)
                       $aliases = if ($SameOnly) { @($Name) } else { @($Names) }
                       foreach ($alias in $aliases) {
                           $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
                           $linkLocal = @($ips | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $ips = $linkLocal }
                           foreach ($ip in $ips) { '{0}|{1}' -f $alias, $ip }
                       }
                   })
               }
               catch { $lines += "  ${machine}: couldn't read its adapter addresses over PowerShell remoting: $($_.Exception.Message) To test it by hand, run Get-NetIPAddress -AddressFamily IPv4 on ${machine}. Then, for each storage adapter address it shows, run ping.exe with that address and -S $($localIps[0]) here."; $failed++; continue }
               if ($remote.Count -eq 0) { $lines += "  ${machine}: no IPv4 address on the matching adapter; not tested."; $failed++; continue }
               $reached = $false
               foreach ($entry in $remote) {
                   $remoteAlias, $remoteIp = "$entry" -split '\|', 2
                   $reply = @(ping.exe $remoteIp -S $localIps[0] -n 4 | Where-Object { $_ -match 'TTL=' }).Count -gt 0
                   $tested++
                   if ($reply) { $reached = $true; $adapterReached[$name] = $true; $machineReached[$machine] = $true }
                   $lines += '  {0} {1}[{2}] to {3}/{4}[{5}]: {6}' -f $env:COMPUTERNAME, $name, $localIps[0], $machine, $remoteAlias, $remoteIp, $(if ($reply) { 'reply' } else { 'no reply' })
               }
               if (-not $reached -and $sameAdapterOnly) { $failed++ }
           }
       }
       if (-not $sameAdapterOnly) {
           # Each adapter is cabled to one machine, so each adapter must reach some machine, and each machine must be reached.
           foreach ($name in $adapterNames) { if (-not $adapterReached[$name]) { $failed++; $lines += "  $name on $env:COMPUTERNAME reached no adapter on another machine." } }
           foreach ($machine in $otherMachines) { if (-not $machineReached[$machine]) { $failed++; $lines += "  No adapter on $env:COMPUTERNAME reached $machine." } }
       }
       if ($failed -eq 0) { "STORAGE_PING_ALL_OK: every adapter connection the check needs got a reply ($tested pings)." }
       else { "STORAGE_PING_FAILED: $failed adapter connection(s) got no reply or couldn't be tested. The lines below show which." }
       $lines
   }
   ```

   | Result | What it means | What to do |
   | --- | --- | --- |
   | `STORAGE_PING_ALL_OK` | Every adapter on this machine got a reply from the adapter with the same name on each other machine. | Run the block on each other machine too. |
   | `STORAGE_PING_FAILED` | At least one connection got no reply or couldn't be tested. The lines after it name each one. If a line says it couldn't read a machine's adapter addresses, PowerShell remoting to that machine failed, and the line shows how to test that machine by hand. | Check each adapter that failed and its ToR configuration, as the next paragraph says. |
   | `STORAGE_PING_NOT_RUN` | The block found no other machine. Before the cluster exists, only the machine the deployment runs from has the answer file. | Put the names of all the other machines on the `$otherMachines = @()` line and run the block again, once. If it still prints this result, the line is empty or lists only this machine (by its name, FQDN, IP address, or `localhost`): correct it. |

   If one specific ping is failing, double review the flow chart above, focussing on the specific adapter and its TOR configuration.

3. Remove the temporary VLAN configuration from each Storage Adapter on each node. Run this in the same PowerShell session as step 1, so that it reuses `$storageAdapters`, `$storageVlans`, and the VLAN IDs that step 1 recorded.

   **Changes:** sets the VLAN ID on each adapter in `$storageAdapters` back to the value it had before step 1, only if the adapter still has the VLAN that step 1 set, and clears step 1's record for each adapter it sets back. It doesn't change other adapters, or adapters whose VLAN ID was changed after step 1.

   ```powershell
   & {
       if (-not $storageAdapters -or -not $storageVlans -or $null -eq $originalVlanIds) {
           Write-Host "The step 1 values aren't set in this session. No changes made. Set the VLAN ID on each storage adapter back to the value step 1 printed for it."
           return
       }
       foreach ($adapterName in $storageAdapters) {
           $testVlanId = $storageVlans[$storageAdapters.IndexOf($adapterName)]
           if (-not $originalVlanIds.ContainsKey($adapterName)) {
               Write-Host "$adapterName : no VLAN ID recorded by step 1. Not changed."
               continue
           }
           $currentVlanId = (Get-NetAdapterAdvancedProperty -Name $adapterName -RegistryKeyword "VLANID").RegistryValue[0]
           if ($currentVlanId -ne $testVlanId) {
               Write-Host "$adapterName : VLAN ID is $currentVlanId, not the $testVlanId that step 1 set. Not changed."
           } else {
               $restoreVlanId = $originalVlanIds[$adapterName]
               try {
                   Set-NetAdapterAdvancedProperty -Name $adapterName -RegistryKeyword "VLANID" -RegistryValue $restoreVlanId -ErrorAction Stop
                   $originalVlanIds.Remove($adapterName)
                   Write-Host "$adapterName : VLAN ID set back to $restoreVlanId"
               } catch {
                   "$adapterName : couldn't set the VLAN ID back to $restoreVlanId : $($_.Exception.Message)"
               }
           }
       }
   }
   ```

#### Switchless deployments

In switchless deployments, you can use ping to verify connectivity between the storage adapters. Reference the [Requirements](#requirements) section for the expected cabling. Depending on which Switchless topology you have deployed, which adapter connects to which other adapter will vary.

Put your storage adapter names on the `$adapterNames` line and run this block on each node. Because the cabling decides which adapter connects to which, it pings every storage adapter on each other machine from each adapter here, using an adapter's APIPA (169.254.x.x) address when it has one, as the check does; the lines it prints show which pairs reply. It tests the machines you name on the `$otherMachines = @()` line. It skips an entry for this machine, whether it's this machine's name, FQDN, or IP address, or `localhost`. It skips this machine in the answer file and the cluster too, and it reads them only when the line is empty. If you leave the line empty, it takes the other machines from the newest deployment answer file in `C:\MASLogs`, or from the cluster if there is one. It changes nothing.

   ```powershell
   & {
       $adapterNames = @('ethernet 3', 'ethernet 4') # your storage adapter names
       $sameAdapterOnly = $false   # $true: ping only the adapter with the same name on each other machine
       $otherMachines = @()   # names of all the other machines to test; leave empty to read them from the answer file or the cluster
       $self = @($env:COMPUTERNAME, 'localhost') + @(Get-NetIPAddress -ErrorAction SilentlyContinue | ForEach-Object { "$($_.IPAddress)" })
       $notSelf = { param($Names) @($Names | ForEach-Object { "$_".Trim() } | Where-Object { $_ -and ($_ -split '\.')[0] -notin $self -and $_ -notin $self }) }
       $given = @($otherMachines | ForEach-Object { "$_".Trim() } | Where-Object { $_ })
       $otherMachines = @(& $notSelf $given)
       if ($given.Count -eq 0) {
           # Only when the line is empty: read the other machines from the newest answer file, or from the cluster.
           $newest = Get-ChildItem -Path 'C:\MASLogs' -Filter 'Unattended-*.json' -File -ErrorAction SilentlyContinue | Sort-Object LastWriteTime -Descending | Select-Object -First 1
           if ($newest) {
               try {
                   $answer = Get-Content -Path $newest.FullName -Raw -ErrorAction Stop | ConvertFrom-Json -ErrorAction Stop
                   $otherMachines = @(& $notSelf @($answer.scaleUnits[0].deploymentData.physicalNodes | Where-Object { $_ } | ForEach-Object { $_.name }))
               }
               catch { }
           }
           if ($otherMachines.Count -eq 0) {
               $otherMachines = @(& $notSelf @(Get-ClusterNode -ErrorAction SilentlyContinue | ForEach-Object { $_.Name }))
           }
       }
       if ($otherMachines.Count -eq 0) {
           if ($given.Count -gt 0) {
               'STORAGE_PING_NOT_RUN: the $otherMachines = @() line lists only this machine. Put the names of all the other machines on that line, and run the block again.'
           }
           else {
               'STORAGE_PING_NOT_RUN: no other machine was found in the newest C:\MASLogs\Unattended-*.json answer file or in the cluster. Put the names of all the other machines on the $otherMachines = @() line at the top of this block, and run it again.'
           }
           return
       }
       $lines = @(); $failed = 0; $tested = 0; $adapterReached = @{}; $machineReached = @{}
       foreach ($name in $adapterNames) {
           $localIps = @(Get-NetIPAddress -InterfaceAlias $name -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
           $linkLocal = @($localIps | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $localIps = $linkLocal }
           if ($localIps.Count -eq 0) { $lines += "  $name on $env:COMPUTERNAME has no IPv4 address; not tested."; $failed++; continue }
           foreach ($machine in $otherMachines) {
               try {
                   $remote = @(Invoke-Command -ComputerName $machine -ErrorAction Stop -ArgumentList $name, $sameAdapterOnly, $adapterNames -ScriptBlock {
                       param($Name, $SameOnly, $Names)
                       $aliases = if ($SameOnly) { @($Name) } else { @($Names) }
                       foreach ($alias in $aliases) {
                           $ips = @(Get-NetIPAddress -InterfaceAlias $alias -AddressFamily IPv4 -ErrorAction SilentlyContinue | ForEach-Object { $_.IPAddress })
                           $linkLocal = @($ips | Where-Object { $_ -like '169.254.*' }); if ($linkLocal.Count -gt 0) { $ips = $linkLocal }
                           foreach ($ip in $ips) { '{0}|{1}' -f $alias, $ip }
                       }
                   })
               }
               catch { $lines += "  ${machine}: couldn't read its adapter addresses over PowerShell remoting: $($_.Exception.Message) To test it by hand, run Get-NetIPAddress -AddressFamily IPv4 on ${machine}. Then, for each storage adapter address it shows, run ping.exe with that address and -S $($localIps[0]) here."; $failed++; continue }
               if ($remote.Count -eq 0) { $lines += "  ${machine}: no IPv4 address on the matching adapter; not tested."; $failed++; continue }
               $reached = $false
               foreach ($entry in $remote) {
                   $remoteAlias, $remoteIp = "$entry" -split '\|', 2
                   $reply = @(ping.exe $remoteIp -S $localIps[0] -n 4 | Where-Object { $_ -match 'TTL=' }).Count -gt 0
                   $tested++
                   if ($reply) { $reached = $true; $adapterReached[$name] = $true; $machineReached[$machine] = $true }
                   $lines += '  {0} {1}[{2}] to {3}/{4}[{5}]: {6}' -f $env:COMPUTERNAME, $name, $localIps[0], $machine, $remoteAlias, $remoteIp, $(if ($reply) { 'reply' } else { 'no reply' })
               }
               if (-not $reached -and $sameAdapterOnly) { $failed++ }
           }
       }
       if (-not $sameAdapterOnly) {
           # Each adapter is cabled to one machine, so each adapter must reach some machine, and each machine must be reached.
           foreach ($name in $adapterNames) { if (-not $adapterReached[$name]) { $failed++; $lines += "  $name on $env:COMPUTERNAME reached no adapter on another machine." } }
           foreach ($machine in $otherMachines) { if (-not $machineReached[$machine]) { $failed++; $lines += "  No adapter on $env:COMPUTERNAME reached $machine." } }
       }
       if ($failed -eq 0) { "STORAGE_PING_ALL_OK: every adapter connection the check needs got a reply ($tested pings)." }
       else { "STORAGE_PING_FAILED: $failed adapter connection(s) got no reply or couldn't be tested. The lines below show which." }
       $lines
   }
   ```

   Pairs that aren't cabled to each other show `no reply`; that's expected. Name all the other machines on the `$otherMachines = @()` line or none: if you leave a machine off the list, the adapter cabled to it fails.

   | Result | What it means | What to do |
   | --- | --- | --- |
   | `STORAGE_PING_ALL_OK` | Every adapter on this machine got a reply from an adapter on another machine, and every other machine replied to at least one adapter on this machine. | Run the block on each other machine too, so that every cable is tested. |
   | `STORAGE_PING_FAILED` | An adapter on this machine reached no other machine, or another machine wasn't reached by any adapter here. The lines after it name each one. If a line says it couldn't read a machine's adapter addresses, PowerShell remoting to that machine failed, and the line shows how to test that machine by hand. | Check the cable on each adapter the lines name, against the expected cabling in [Requirements](#requirements). |
   | `STORAGE_PING_NOT_RUN` | The block found no other machine. Before the cluster exists, only the machine the deployment runs from has the answer file. | Put the names of all the other machines on the `$otherMachines = @()` line and run the block again, once. If it still prints this result, the line is empty or lists only this machine (by its name, FQDN, IP address, or `localhost`): correct it. |