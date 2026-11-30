# AzStackHci_Network_Test_StorageAdapterReadiness

<table border="1" cellpadding="6" cellspacing="0" style="border-collapse:collapse; margin-bottom:1em;">
  <tr>
    <th style="text-align:left; width: 180px;">Name</th>
    <td><strong>AzStackHci_Network_Test_StorageAdapterReadiness</strong></td>
  </tr>
  <tr>
    <th style="text-align:left; width: 180px;">Severity</th>
    <td><strong>Critical</strong>: This validator will block operations until remediated.</td>
  </tr>
  <tr>
    <th style="text-align:left;">Applicable Scenarios</th>
    <td>
      <ul style="margin:0; padding-left:1.2em;">
        <li><strong>Deployment</strong> with a separate Storage Network Intent</li>
        <li><strong>Add Node</strong> operation with a separate Storage Network Intent</li>
      </ul>
    </td>
  </tr>
</table>

## Overview

This environment validator checks that the Storage Adapters are properly configured for Azure Local Deployment and Add Node scenarios. For this requirement, **Storage Adapter** refers to the network adapters for the Storage Network Intent.

_This validator only applies to Azure Local deployments with a separate Storage Network Intent._

### Requirements

All Storage Adapters on every node in the cluster must:

- Not have any IP addresses configured manually or via DHCP
- Support VLANID (the adapter must expose the VLANID property)
- Not have a VLANID configured (the value should be blank or zero)
- Have a unique name per node (no duplicate adapter names on the same node)

## Troubleshooting Steps

### Review Environment Validator Output

Review the Environment Validator output JSON, here is an example:

```json
{
  "Name": "AzStackHci_Network_Test_StorageAdapterReadiness",
  "DisplayName": "Validate that the Storage Adapters are ready for deployment",
  "Tags": {},
  "Title": "Validate that the Storage Adapters are ready for deployment",
  "Status": 1,
  "Severity": 2,
  "Description": "Validates that the Storage adapters on the node do not have Manual/DHCP IP Addresses or VLANID configured. There should not be multiple Storage adapters with the same name on the same node.",
  "Remediation": "https://aka.ms/azurelocal/envvalidator/storageadapterreadiness",
  "TargetResourceID": "AZLOC-NODE1, ethernet 3",
  "TargetResourceName": "AZLOC-NODE1, ethernet 3",
  "TargetResourceType": "StorageAdapter",
  "Timestamp": "/Date(1747080202442)/",
  "AdditionalData": {
    "Detail": "1) Adapter has the following IP address(es) configured: [ x.x.x.x ]. The Storage adapter should not have any Manual/DHCP IP addresses configured and DHCP should be disabled. 2) Adapter has the following VLANID configured: [ y ]. The Storage adapter should support VLANID, but not have a value configured.",
    "Status": "FAILURE",
    "TimeStamp": "05/12/2025 20:03:22",
    "Resource": "StorageAdapter",
    "Source": "AZLOC-NODE1, ethernet 3"
  },
  "HealthCheckSource": "Manual\\Standard\\Medium\\Network\\041bd958"
}
```

Check the AdditionalData field for summary of which Storage Adapters are not configured properly. Then refer to the remediation steps below. You can identify the resource by the `TargetResourceID` field. The format is `NodeName, AdapterName`. In this example, the node name is `AZLOC-NODE1` and the adapter name is `ethernet 3`.

In this example, the Storage Adapter on node `AZLOC-NODE1` with the name `ethernet 3` has two issues. It has an IP address configured and a VLANID configured.

### Before you start the remediation steps

These steps are for results whose `Name` is `AzureLocal_Network_Test_StorageAdapterReadiness` (`AzStackHci_Network_Test_StorageAdapterReadiness` on older releases) and whose `TargetResourceType` is `StorageAdapter`. If your result's `Name` is `AzureLocal_Network_Test_SanClusterNetworkAdapterReadiness` and its `TargetResourceType` is `SanClusterNetworkAdapter`, stop and don't run these steps. That test checks the cluster network adapters of a storage area network (SAN) deployment. On an Internet Small Computer Systems Interface (iSCSI) SAN deployment, those adapters need their IP address and VLAN ID, and these steps remove both. The result's own `Description` and `AdditionalData.Detail` fields state what that adapter needs.

Each failing result names one Storage Adapter on one node. The remediation steps change only that adapter, so take the node and the adapter name from your own failing result, not from this example.

Use a result from the deployment or add-node validation that you're running now. This test checks the Storage Adapters before Network ATC configures them. After Network ATC configures the storage intent on a node, the Storage Adapters there need the IP addresses and VLAN IDs that Network ATC set, so don't run these steps on that node. Step 3 checks this.

1. In your failing result, find the `TargetResourceID` field. Its value has the form `<node>, <adapter>`: the node, a comma and a space, then the adapter name. The node is shown as the name or IP address that the validator used to connect to it. If the node is `localhost`, the result is for the machine where the validator ran.

   The validator also records each result as event ID 17205 in the `AzStackHciEnvironmentChecker` event log of the machine where it ran. On that machine, this command reads the newest result of this test for each node and adapter, and lists the ones that failed, with their `TargetResourceID` and `Detail`. A failure that a later run of the test passed isn't listed. Check that `TimeCreated` is from the validation that you're running now. The command changes nothing.
   ```powershell
   Get-WinEvent -LogName AzStackHciEnvironmentChecker -FilterXPath "*[System[EventID=17205]]" |
       ForEach-Object { $_.Message | ConvertFrom-Json | Add-Member -NotePropertyName TimeCreated -NotePropertyValue $_.TimeCreated -PassThru } |
       Where-Object { $_.Name -like "*_Network_Test_StorageAdapterReadiness" } |
       Group-Object TargetResourceID | ForEach-Object { $_.Group[0] } |
       Where-Object { $_.AdditionalData.Status -eq "FAILURE" } |
       Format-Table TimeCreated, TargetResourceID, @{ Label = "Detail"; Expression = { $_.AdditionalData.Detail } } -Wrap
   ```

2. Sign in to that node and open a PowerShell window. Run all the remediation steps for this result on that node and in that same window, because they use the variables that the next step sets.
3. Set the node and the adapter name from the result, and check them. Replace `<TargetResourceID>` with the value of `TargetResourceID` from your result, exactly as it appears, for example `AZLOC-NODE1, ethernet 3`. If the node is `localhost`, replace `localhost` with the name of this machine. This step changes nothing.
   ```powershell
   $targetResourceId = "<TargetResourceID>"
   $nodeName, $adapterName = ($targetResourceId -split ", ", 2).Trim()
   $atcState = try { "$((Get-WindowsFeature -Name NetworkATC -ErrorAction Stop).InstallState)" } catch { "unknown ($($_.Exception.Message))" }
   $atcIntent = $null
   $atcError = if ($atcState -notin @("Installed", "Available")) { "the NetworkATC feature state is '$atcState'" }
   if ($atcState -eq "Installed") {
       try {
           $atcIntent = Get-NetIntent -ErrorAction Stop | Where-Object { ((@($_.NetAdapterNamesAsList) -join ",") -split "," | ForEach-Object { $_.Trim() }) -contains $adapterName }
       } catch {
           $atcError = $_.Exception.Message
       }
   }
   if ($nodeName -notin @($env:COMPUTERNAME) + @(Get-NetIPAddress).IPAddress) {
       $adapterName = $null
       "This machine isn't $nodeName. Sign in to $nodeName and run this step again."
   } elseif ($atcError) {
       $adapterName = $null
       "Couldn't check the Network ATC intents on this machine: $atcError. Don't run the remediation steps."
   } elseif ($atcIntent) {
       "Network ATC intent $($atcIntent.IntentName) already configures $adapterName on this machine. Don't run the remediation steps."
       $adapterName = $null
   } else {
       Get-NetAdapter -Name $adapterName
   }
   ```

   Expected result: one adapter whose `Name` is the adapter name from your result. In three cases the step prints a message, clears `$adapterName` so that the remediation commands change nothing on this machine, and you stop:
   - `This machine isn't <node>`: you're signed in to another node. Sign in to the node that the result names and run this step again.
   - `Couldn't check the Network ATC intents on this machine`: the step couldn't tell whether Network ATC configures the adapter, so it doesn't let the remediation steps change it. Fix the problem that the message names, for example with `Get-NetIntent` and `Get-WindowsFeature -Name NetworkATC`, and then run this step again.
   - `Network ATC intent <intent> already configures <adapter>`: Network ATC already configured this adapter, and it needs the configuration that Network ATC set. Don't remove it. Check that your result is from the validation that you're running now.

   If `Get-NetAdapter` returns an error, stop and check that you pasted the whole `TargetResourceID` value exactly as the result shows it.

If a remediation command returns `Cannot validate argument on parameter 'Name'. The argument is null.`, the variables aren't set in this PowerShell window, or step 3 stopped you. Run step 3 again on the node that the result names, and continue only if it shows the adapter.

If more than one result failed, follow these steps and the remediation steps for each failing result.

When you have fixed every failing result, run the validation again from where you started the operation, for example with **Try again** on the **Validation** tab of an Azure portal deployment, and check that this test passes.

---

### Failure: Adapter has the following IP address(es) configured: [ x.x.x.x ]. The Storage adapter should not have any Manual/DHCP IP addresses configured and DHCP should be disabled.

NetworkATC will configure the Storage Adapter IP addresses as part of the deployment process. The Storage Adapters should not have any IP addresses configured and DHCP should be disabled. To remediate this issue, follow these steps for each node and Storage Adapter that is listed.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Remove any IP Addresses configured on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetIPAddress -AddressFamily IPv4 -PrefixOrigin @("Manual", "DHCP") | Remove-NetIPAddress
   ```
2. Disable DHCP on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Set-NetIPInterface -Dhcp Disabled
   ```
3. Verify that the Storage Adapter does not have any IP addresses configured.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetIPAddress -AddressFamily IPv4 -PrefixOrigin @("Manual", "DHCP")
   ```

   Expected result: no addresses. On an adapter that has none, PowerShell returns the error `No matching MSFT_NetIPAddress objects found`, which means the same thing. If an address is listed, run steps 1 and 2 again.

### Failure: Adapter has the following VLANID configured: [ y ]. The Storage adapter should support VLANID, but not have a value configured.

The Storage Adapter should support VLANID, but not have a value configured. Network ATC will configure the VLANID as part of the deployment process. To remediate this issue, follow these steps for each node and Storage Adapter that is listed.

#### Remediation Steps

Run these steps on the node that your result names, after you set the variables in [Before you start the remediation steps](#before-you-start-the-remediation-steps).

1. Remove any VLANID configured on the Storage Adapter.
   ```powershell
   Get-NetAdapter -Name $adapterName | Set-NetAdapterAdvancedProperty -RegistryKeyword "VLANID" -RegistryValue 0
   ```
2. Verify that the Storage Adapter does not have any VLANID configured.
   ```powershell
   Get-NetAdapter -Name $adapterName | Get-NetAdapterAdvancedProperty -RegistryKeyword "VLANID"
   ```

   Expected result: one row for the adapter whose `RegistryValue` is `{0}`.

### Failure: Adapter does not support VLANID. The Storage adapter should support VLANID.

Storage Adapters must support VLANID.