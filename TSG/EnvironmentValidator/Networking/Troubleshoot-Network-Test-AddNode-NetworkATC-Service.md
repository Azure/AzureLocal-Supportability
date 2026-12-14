# AzStackHci_Network_Test_Network_AddNode_NetworkATC_Service

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_Network_AddNode_NetworkATC_Service</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td><strong>Add-Server</strong></td>
  </tr>
</table>

## Overview

This validator checks that the NetworkATC feature and service are properly installed and running on the new node being added to the cluster. Network ATC is required to manage network intents on Azure Local nodes.

## Requirements

The new node must meet one of the following requirements:
1. NetworkATC feature is installed AND the NetworkATC service is running, OR
2. NetworkATC feature is available for installation (not yet installed)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for information about the NetworkATC feature and service status. The `Source` field identifies the new node.

```json
{
  "Name": "AzStackHci_Network_Test_Network_AddNode_NetworkATC_Service",
  "DisplayName": "Test NetworkATC service is running on new node",
  "Title": "Test NetworkATC service is running on new node",
  "Status": 1,
  "Severity": 2,
  "Description": "Check NetworkATC service is running on new node",
  "Remediation": "https://learn.microsoft.com/azure-stack/hci/deploy/deployment-tool-checklist",
  "TargetResourceID": "NetworkATCService",
  "TargetResourceName": "NetworkATCService",
  "TargetResourceType": "NetworkATCService",
  "Timestamp": "<timestamp>",
  "AdditionalData": {
    "Source": "NODE4",
    "Resource": "AddNodeNewNodeNetworkATCServiceCheck",
    "Detail": "NetworkATC feature/service status: Feature Installed Service Stopped on NODE4",
    "Status": "FAILURE",
    "TimeStamp": "<timestamp>"
  }
}
```

### Check the current NetworkATC state

Run this on the node you are adding. The node isn't a cluster member yet, so run it there, not on the existing cluster nodes. It reads the NetworkATC feature and service as they are now, not from event logs, so after a fix it reports the new state. It changes nothing.

```powershell
& {
    $feature = $null
    $featureError = $null
    try {
        $feature = Get-WindowsFeature -Name NetworkATC -ErrorAction Stop
    }
    catch {
        $featureError = $_.Exception.Message
    }
    $service = Get-Service -Name NetworkATC -ErrorAction SilentlyContinue
    $installState = if ($feature) { [string]$feature.InstallState } else { '' }

    if (($featureError -and -not $service) -or (-not $featureError -and (-not $feature -or $installState -in @('Removed', 'Unknown')))) {
        'NETWORKATC_FEATURE_UNAVAILABLE'
        "The NetworkATC feature isn't available on $env:COMPUTERNAME (InstallState: '$installState')."
    }
    elseif (($featureError -or $installState -eq 'Installed') -and (-not $service -or [string]$service.Status -ne 'Running')) {
        'NETWORKATC_SERVICE_STOPPED'
        if ($service) {
            "The NetworkATC service on $env:COMPUTERNAME is $($service.Status), and its startup type is $($service.StartType)."
        }
        else {
            "The NetworkATC feature is installed on $env:COMPUTERNAME, but the NetworkATC service doesn't exist."
        }
    }
    elseif (-not $featureError -and $installState -notin @('Installed', 'Available')) {
        'NETWORKATC_FEATURE_PENDING'
        "The NetworkATC feature on $env:COMPUTERNAME is $installState. This check passes only when the feature is Installed with the service running, or Available."
    }
    else {
        'NETWORKATC_READY'
        if ($service) {
            "The NetworkATC service on $env:COMPUTERNAME is $($service.Status), and its startup type is $($service.StartType)."
        }
        else {
            "The NetworkATC feature on $env:COMPUTERNAME is $installState; Add-Server installs it."
        }
    }

    if ($featureError) {
        "Couldn't read the NetworkATC feature on $env:COMPUTERNAME, so the result above comes from the service alone. Error: $featureError"
    }

    if ($service -and [string]$service.Status -eq 'Running') {
        try {
            $intents = @(Get-NetIntent -ErrorAction Stop)
            "Get-NetIntent answered on $env:COMPUTERNAME with $($intents.Count) intent(s)."
            if ($intents.Count -gt 0) {
                Get-NetIntentStatus -ErrorAction Stop |
                    Select-Object Host, IntentName, ConfigurationStatus, ProvisioningStatus |
                    Format-Table -AutoSize | Out-String
            }
        }
        catch {
            "Get-NetIntent failed on $env:COMPUTERNAME: $($_.Exception.Message)"
        }
    }
}
```

The first line of the output is the result:

| Result | What it means | What to do |
| --- | --- | --- |
| `NETWORKATC_SERVICE_STOPPED` | The feature is installed, but the service isn't running. | Follow [Failure: NetworkATC Service Not Running](#failure-networkatc-service-not-running). |
| `NETWORKATC_FEATURE_UNAVAILABLE` | The feature isn't installed and can't be installed. | Follow [Failure: NetworkATC Feature Not Installed](#failure-networkatc-feature-not-installed). |
| `NETWORKATC_FEATURE_PENDING` | A feature install or removal is waiting for a restart (InstallState `InstallPending` or `UninstallPending`). The check fails in this state. | Restart the node you are adding to finish the pending change, then run this block once more. |
| `NETWORKATC_READY` | The service is running, or the feature is available and Add-Server installs it. | The node meets this check's requirements. Retry the Add-Server operation. |

The lines after the result show the service state and, when the service is running, whether `Get-NetIntent` answers and the configuration and provisioning status of any intents the node already has. A new node often has no intents yet; that's expected.

---

### Failure: NetworkATC Service Not Running

**Error Message:**
```text
NetworkATC feature/service status: Feature Installed Service Stopped on NODE4
```

**Root Cause:** The NetworkATC feature is installed on the node, but the NetworkATC service is not running. This prevents Network ATC from managing network intents on the node.

#### Remediation Steps

1. Check the NetworkATC service status. Run this on the node you are adding.

   ```powershell
   # Run on the new node
   Get-Service -Name NetworkATC
   ```

2. Record the time, then start the NetworkATC service. Run this on the node you are adding. The block saves the current time in UTC on this node, so the event check in [Troubleshooting Service Start Failures](#troubleshooting-service-start-failures) reads only events from this start attempt on:

   ```powershell
   $recordFolder = Join-Path $env:ProgramData 'AzureLocal-NetworkATC-AddNode'
   New-Item -Path $recordFolder -ItemType Directory -Force | Out-Null
   [DateTime]::UtcNow.ToString('o', [Globalization.CultureInfo]::InvariantCulture) | Set-Content -Path (Join-Path $recordFolder 'service-start-utc.txt') -Encoding Ascii
   Start-Service -Name NetworkATC
   ```

3. Run the block in [Check the current NetworkATC state](#check-the-current-networkatc-state) once more, on the node you are adding. It reads the service as it is now, so it prints `NETWORKATC_READY` once the service is running. If it still prints `NETWORKATC_SERVICE_STOPPED`, follow [Troubleshooting Service Start Failures](#troubleshooting-service-start-failures).

4. Ensure the service is set to start automatically. Run this on the node you are adding.

   ```powershell
   Set-Service -Name NetworkATC -StartupType Automatic
   ```

5. Verify the service can communicate properly. Run this on the node you are adding.

   ```powershell
   # Check NetworkATC cmdlets are working
   Get-NetIntent -ErrorAction SilentlyContinue
   ```

6. Retry the Add-Server operation.

---

### Failure: NetworkATC Feature Not Installed

**Error Message:**
```text
NetworkATC feature not installed/available on NODE4
```

**Root Cause:** The NetworkATC Windows feature is not installed and not available on the system. This should not happen on a properly prepared Azure Local node.

#### Remediation Steps

1. Check if the NetworkATC feature is available. Run this on the node you are adding.

   ```powershell
   # Run on the new node
   Get-WindowsFeature -Name NetworkATC
   ```

2. Install the NetworkATC feature. Run this on the node you are adding.

   ```powershell
   Install-WindowsFeature -Name NetworkATC -IncludeManagementTools
   ```

3. Verify the installation. Run this on the node you are adding.

   ```powershell
   Get-WindowsFeature -Name NetworkATC | Select-Object Name, InstallState
   ```

4. Record the time, then start the NetworkATC service and set it to start automatically. Run this on the node you are adding.

   ```powershell
   $recordFolder = Join-Path $env:ProgramData 'AzureLocal-NetworkATC-AddNode'
   New-Item -Path $recordFolder -ItemType Directory -Force | Out-Null
   [DateTime]::UtcNow.ToString('o', [Globalization.CultureInfo]::InvariantCulture) | Set-Content -Path (Join-Path $recordFolder 'service-start-utc.txt') -Encoding Ascii
   Start-Service -Name NetworkATC
   Set-Service -Name NetworkATC -StartupType Automatic
   ```

5. Run the block in [Check the current NetworkATC state](#check-the-current-networkatc-state) once more, on the node you are adding. It prints `NETWORKATC_READY` once the service is running. If it still prints `NETWORKATC_SERVICE_STOPPED`, follow [Troubleshooting Service Start Failures](#troubleshooting-service-start-failures).

6. Retry the Add-Server operation.

> **Note**: If the NetworkATC feature is not available at all, this may indicate:
> - The operating system version is incorrect or incomplete
> - Required components were not installed during OS installation
> - The node needs to be rebuilt with the proper Azure Local OS image

### After the Add-Server operation succeeds

The blocks that start the service save a start time in a folder under `$env:ProgramData` on the node you are adding. Once the Add-Server operation has succeeded, remove that folder. Run this on the node you added.

```powershell
Remove-Item -Path (Join-Path $env:ProgramData 'AzureLocal-NetworkATC-AddNode') -Recurse -Force -ErrorAction SilentlyContinue
```

---

## Additional Information

### Understanding NetworkATC Feature States

The NetworkATC Windows feature can be in three states:

| InstallState | Description | Validator Result |
|-------------|-------------|-----------------|
| **Installed** | Feature is installed; service should be running | ✓ Pass (if service running) / ✗ Fail (if service stopped) |
| **Available** | Feature is available but not yet installed | ✓ Pass (will be installed during Add-Server) |
| **Removed** or **Unknown** | Feature not available on system | ✗ Fail |

### NetworkATC Service Status

When the feature is installed, the service must be running. To check it, run this on the node you are adding:

```powershell
# Check service status
Get-Service -Name NetworkATC | Format-List Name, Status, StartType, DisplayName

# Expected output:
# Name      : NetworkATC
# Status    : Running
# StartType : Automatic
```

### Common Causes of Service Failures

| Cause | Description | Resolution |
|-------|-------------|-----------|
| Service stopped manually | Administrator stopped the service | Start the service |
| Service crashed | Service encountered an error and stopped | Check event logs, restart service |
| Startup type disabled | Service set to Manual or Disabled | Set to Automatic and start |
| OS corruption | System files corrupted | Run SFC scan or reinstall OS |

### Troubleshooting Service Start Failures

If the service fails to start:

1. Check the event logs for this start attempt. Run this on the node you are adding. The block reads only events written on this node since the last time a block in this article recorded the time and started the service, so events from before your fix aren't shown. It changes nothing. Use it to see why a start failed; the current state comes from [Check the current NetworkATC state](#check-the-current-networkatc-state).

   ```powershell
   & {
       $recordFile = Join-Path $env:ProgramData 'AzureLocal-NetworkATC-AddNode\service-start-utc.txt'
       $since = $null
       if (Test-Path -Path $recordFile) {
           try {
               $since = [datetime]::Parse((Get-Content -Path $recordFile -Raw -ErrorAction Stop).Trim(), [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::RoundtripKind)
           }
           catch {
               $since = $null
           }
       }
       if (-not $since -or $since.Kind -ne [DateTimeKind]::Utc) {
           "No start time is recorded on $env:COMPUTERNAME, so no events were read. Run a block in this article that records the time and starts the service (for example, step 2 below), then run this block once more."
           return
       }
       $sinceUtc = $since.ToString('yyyy-MM-ddTHH:mm:ss.fffZ', [Globalization.CultureInfo]::InvariantCulture)
       $service = Get-Service -Name NetworkATC -ErrorAction SilentlyContinue
       $queries = @(
           @{ Log = 'Microsoft-Windows-Networking-NetworkATC/Operational'; XPath = "*[System[TimeCreated[@SystemTime>='$sinceUtc']]]" },
           @{ Log = 'System'; XPath = "*[System[Provider[@Name='Service Control Manager'] and TimeCreated[@SystemTime>='$sinceUtc']]]" }
       )
       foreach ($query in $queries) {
           $events = @()
           try {
               $events = @(Get-WinEvent -LogName $query.Log -FilterXPath $query.XPath -ErrorAction Stop)
           }
           catch {
               if ($_.FullyQualifiedErrorId -notlike 'NoMatchingEventsFound*') {
                   "Couldn't read the $($query.Log) log on $env:COMPUTERNAME. Error: $($_.Exception.Message)"
                   continue
               }
           }
           if ($query.Log -eq 'System') {
               $events = @($events | Where-Object { $_.Message -like '*NetworkATC*' -or ($service -and $_.Message -like "*$($service.DisplayName)*") })
           }
           "$($query.Log): $($events.Count) event(s) on $env:COMPUTERNAME since $sinceUtc (UTC)."
           if ($events.Count -gt 0) {
               $events |
                   Select-Object @{n='TimeCreatedUtc';e={$_.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)}}, Id, LevelDisplayName, Message |
                   Format-List | Out-String
           }
       }
   }
   ```

2. Record the time, then try starting the service with verbose error information. Run this on the node you are adding.

   ```powershell
   # Start service and capture any errors
   $recordFolder = Join-Path $env:ProgramData 'AzureLocal-NetworkATC-AddNode'
   New-Item -Path $recordFolder -ItemType Directory -Force | Out-Null
   [DateTime]::UtcNow.ToString('o', [Globalization.CultureInfo]::InvariantCulture) | Set-Content -Path (Join-Path $recordFolder 'service-start-utc.txt') -Encoding Ascii
   try {
       Start-Service -Name NetworkATC -ErrorAction Stop
       Write-Host "✓ Service started successfully" -ForegroundColor Green
   } catch {
       Write-Host "✗ Service failed to start" -ForegroundColor Red
       Write-Host "Error: $($_.Exception.Message)" -ForegroundColor Red
   }
   ```

3. Check if required modules are available. Run this on the node you are adding.

   ```powershell
   # NetworkATC requires PowerShell modules
   Get-Module -ListAvailable | Where-Object { $_.Name -like "*Network*" -or $_.Name -like "*ATC*" }
   ```

### Best Practices for Node Preparation

Before adding a server to the cluster:

1. **Verify OS installation**:
   - Use the correct Azure Local OS image
   - Complete all Windows updates
   - Install required features

2. **Verify NetworkATC readiness**. Run this on the node you are adding.
   ```powershell
   # Node preparation checklist
   Get-WindowsFeature -Name NetworkATC | Format-List Name, InstallState
   Get-Service -Name NetworkATC | Format-List Name, Status, StartType
   Get-NetIntent -ErrorAction SilentlyContinue  # Should not error
   ```

3. **Ensure service auto-starts**:
   - Set NetworkATC to Automatic startup
   - Verify it survives a reboot

### Related Documentation

- [Add servers to an Azure Local cluster](https://learn.microsoft.com/azure-stack/hci/manage/add-server)
- [Manage Network ATC](https://learn.microsoft.com/azure-stack/hci/manage/manage-network-atc)
