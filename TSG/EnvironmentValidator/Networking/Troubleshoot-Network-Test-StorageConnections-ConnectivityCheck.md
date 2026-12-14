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

### Review Environment Validator Output

Review the Environment Validator output JSON. Check the `AdditionalData.Detail` field for summary of which Hosts are not configured properly. You can identify the host by the `TargetResourceID` field.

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
    "Detail": "azloc-node3 (0/2 checks passed): ethernet 4[169.254.138.15] to azloc-node1/ethernet 4[169.254.38.73] = FAIL, ethernet 3[169.254.74.115] to azloc-node1/ethernet 3[169.254.246.79] = FAIL",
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
azloc-node3 (0/2 checks passed): ethernet 4[169.254.138.15] to azloc-node1/ethernet 4[169.254.38.73] = FAIL, ethernet 3[169.254.74.115] to azloc-node1/ethernet 3[169.254.246.79] = FAIL
```

This example has two failures, both involving azloc-node3 attempting to reach azloc-node1. Here is the breakdown of the first failure:

- Source Host: `azloc-node3`
- Source Adapter: `ethernet 4`
- Source IP: `169.254.138.15`
- Target Host: `azloc-node1`
- Target Adapter: `ethernet 4`
- Target IP: `169.254.38.73`

#### Example (converged Compute and Storage Intent)

```text
azloc-node1 (1/2 checks passed): vStorage(ethernet)[169.254.0.1] to azloc-node2/vStorage(ethernet)[169.254.0.3] = FAIL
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

If Storage cannot be configured at Layer 2 only, then the APIPA address (169.254.0.0/16) space must be temporarily included in the Storage VLANs address space.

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

The simplest way to validate any configuration changes is to run the storage connection check locally. Which command runs it depends on the version of the AzStackHci.EnvironmentChecker module on the machine:

| AzStackHci.EnvironmentChecker version | Command that runs this check | Parameters it needs |
| --- | --- | --- |
| 10.2505 to 10.2510 | `Invoke-AzStackHciNetworkValidation`, the network validator, which runs this check with its other network tests | `-DeployAnswerFile`, `-PSSession`, and `-ProxyEnabled` |
| 10.2601 | `Invoke-AzureLocalNetworkStorageConnectionValidation` | `-DeployAnswerFile` and `-PSSession` |
| 10.2605 to 10.2610 | `Invoke-AzStackHciNetworkStorageConnectionValidation` | `-DeployAnswerFile` and `-PSSession` |

`-DeployAnswerFile` is the deployment answer file, `-PSSession` is a PowerShell session to every machine in the deployment, and `-ProxyEnabled` says whether the deployment uses a proxy. All three commands also take `-PassThru`, which returns the results instead of printing them. The 10.2601 and later commands test storage connections only when they get sessions to at least two machines. For other versions, and for the network validator's other parameters, see the `Network` tab on [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker).

Run the following block on one machine in the deployment, in an elevated Windows PowerShell session. It finds the newest installed AzStackHci.EnvironmentChecker module and picks the command for that version. It uses the newest deployment answer file in `C:\MASLogs` (named `Unattended-<date>.json`); to use another answer file, put its full path on the `$answerFilePath` line. It opens a session to each machine listed in the answer file, by the machine name in the answer file, with the account you're signed in with, runs the check, and removes the sessions. It never prompts. To use another account, such as the machines' local administrator, change the `$credential` line to `$credential = Get-Credential` before you run the block. If your deployment uses a proxy, set `$proxyEnabled` to `$true`; only the 10.2505 to 10.2510 command uses it. On converged deployments the check, like the deployment validation, creates a temporary virtual switch on the storage adapters and test network adapters on it, then removes them. On other deployments it temporarily sets the storage VLAN and a test IP address on each storage adapter, then removes them. Either change can briefly interrupt traffic on the storage adapters, so make sure you can reach each machine through another management interface, such as its BMC, before you run the block.

**Changes:** on converged deployments the validator creates a temporary virtual switch and test network adapters on the storage adapters of every machine; on other deployments it sets the storage VLAN and a test IP address on each storage adapter. It removes them when it finishes. It doesn't change other adapters.

**Plan for:** a time when storage traffic on these machines can be briefly interrupted, and access to each machine through its BMC.

> [!WARNING]
> If the block is stopped partway, or the session to a machine is lost while the check runs, the validator may not remove its changes, and storage traffic on that machine can stay interrupted. Before you run the block, record each machine's storage adapter settings with the read-only block below, and run it again afterwards. If anything differs, set it back (`Set-NetAdapterAdvancedProperty -Name <adapter> -RegistryKeyword VLANID -RegistryValue <recorded value>`, `Remove-NetIPAddress` for a test address that remains), or follow the cleanup step for your deployment type under **Manual Validation**.

Run this on each machine, before and after the check. It changes nothing:

```powershell
Get-NetAdapterAdvancedProperty -RegistryKeyword VLANID -ErrorAction SilentlyContinue | Format-Table Name, RegistryValue -AutoSize | Out-Host
Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias, IPAddress, PrefixLength -AutoSize | Out-Host
Get-VMSwitch -ErrorAction SilentlyContinue | Format-Table Name, SwitchType -AutoSize | Out-Host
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
    elseif ($version.Major -eq 10 -and $version.Minor -ge 2605 -and $version.Minor -le 2610) {
        $command = 'Invoke-AzStackHciNetworkStorageConnectionValidation'
    }
    if (-not $command) {
        "STORAGE_CHECK_VERSION_NOT_COVERED: AzStackHci.EnvironmentChecker $($version) is installed. This article gives the command for versions 10.2505 to 10.2510, 10.2601, and 10.2605 to 10.2610 only, so the block ran nothing. For this version, see the Network tab of 'Evaluate the deployment readiness of your environment for Azure Local' on Microsoft Learn, or run the deployment validation again."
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
    if (-not (Get-Command -Name $command -Module AzStackHci.EnvironmentChecker -ErrorAction SilentlyContinue)) {
        "STORAGE_CHECK_VERSION_NOT_COVERED: AzStackHci.EnvironmentChecker $($version) doesn't have $command, so the block ran nothing. Run the deployment validation again instead."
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
        if ($results.Count -eq 0) {
            "STORAGE_CHECK_NO_RESULT: $command (AzStackHci.EnvironmentChecker $($version)) returned no storage connection result."
        }
        elseif ($failed.Count -gt 0) {
            "STORAGE_CHECK_FAILED: $($failed.Count) of $($results.Count) storage connection result(s) from $command (AzStackHci.EnvironmentChecker $($version)) didn't pass."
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
| `STORAGE_CHECK_PASSED` | Every storage connection result passed. | Run the deployment validation again. |
| `STORAGE_CHECK_FAILED` | At least one storage connection result failed. The `Detail` of each failed result names the adapters that couldn't reach each other. | Follow the [Remediation Steps](#remediation-steps) for those connections, then run the block once more. |
| `STORAGE_CHECK_NO_RESULT` | The command ran but returned no storage connection result, for example because the storage intent didn't need the test. | Run the deployment validation again; it shows whether the check applies. |
| `STORAGE_CHECK_NO_MODULE` | The AzStackHci.EnvironmentChecker module isn't installed or couldn't be loaded. | Run the deployment validation again instead. |
| `STORAGE_CHECK_VERSION_NOT_COVERED` | The installed module version isn't in the table above, so the block didn't pick a command. | See the `Network` tab on [Evaluate the deployment readiness of your environment for Azure Local](https://learn.microsoft.com/en-us/azure/azure-local/manage/use-environment-checker), or run the deployment validation again. |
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

3. On each host, from each VM Network Adapter, ping the other host's _corresponding_ VM Network Adapter using its APIPA IP Address. For example, Host1 VMNet-711 should ping Host2 VMNet-711, and Host1 VMNet-712 should ping Host2 VMNet-712.

   ```powershell
   # get the ipconfiguration of the VM Network Adapter
   Get-NetIPConfiguration -InterfaceAlias "VMNet*" | % { [pscustomobject]@{Alias=$_.InterfaceAlias;IP=$_.IPv4Address.IPAddress;MAC=(Get-NetAdapter -InterfaceIndex $_.InterfaceIndex).MacAddress} } | ft -AutoSize

   # Example for VMNet-711
   ping <VMNet-711 on Host2 IP> -S <VMNet-711 on Host1 IP> -n 10
   ```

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

   Use `ping` to verify that the Storage Adapters can reach each other. Environment Validator generates a mapping of each adapter's IP. When performing the validation manually, it's easiest to use the `ipconfig` command to find the IP addresses of the storage adapters.

   ```powershell
   # find the IP addresses of the storage adapters
   ipconfig

   # From azloc-node3 ethernet 4, ping azloc-node1 ethernet 4
   # -S specifies the source IP address
   ping 169.254.38.73 -S 169.254.138.15 -n 4
   ```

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

   ```powershell
   # find the IP addresses of the storage adapters
   ipconfig

   # Ping the corresponding adapter on the other node
   # -S specifies the source IP address
   ping 169.254.38.73 -S 169.254.138.15 -n 4
   ```