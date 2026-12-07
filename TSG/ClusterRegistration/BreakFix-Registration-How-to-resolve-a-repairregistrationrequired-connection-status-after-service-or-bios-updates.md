After installing certain updates (including BIOS), Azure Stack HCI clusters may report `RepairRegistrationRequired` and show a stale connection state.

**Severity:** Critical. If the cluster stays disconnected until it's out of policy, new clustered roles and resources can't be created until the registration is repaired.

# Symptoms

* `Get-AzureStackHCI` returns **RepairRegistrationRequired**
* Azure Portal shows **Connection status** as “Not recently connected” (>48 hrs)
* **Admin Channel Event ID 591** in the HciSvc Admin log:
  > *Azure Stack HCI failed to connect with Azure. If you continue to see this error, try running `Register-AzStackHCI` again with the `-RepairRegistration` parameter.*
* Attempting to create a new clustered role or resource fails with:
  > *Failed to create the clustered role `<ClusteredRole>` because Azure Stack HCI is out of policy. Azure Stack HCI requires an Azure subscription and needs to regularly connect to the cloud. Register now or troubleshoot your connection. See aka.ms/register-hci for more information.*

  > *Failed to create the clustered resource `<ResourceName>` because Azure Stack HCI is out of policy. Azure Stack HCI requires an Azure subscription and needs to regularly connect to the cloud. Register now or troubleshoot your connection. See aka.ms/register-hci for more information.*

# Issue Validation

To confirm this scenario, check for any of these:

1. **Run:**

   ```powershell
   Get-AzureStackHCI
   ```

   Verify **ConnectionStatus** = `RepairRegistrationRequired`.

2. **Check Admin Events:**

   ```powershell
   Get-WinEvent "Microsoft-AzureStack-Hci/Admin"
   ```

   Look for **Error Event ID 591**.

3. **Portal Verification:** HCI Cluster resource connection status in Azure is stale (>48 hrs last connected time).

4. **Azure Stack HCI Registration Status Check.** This step changes nothing.

    ```powershell
    & {
        try {
            $status = "$((Get-AzureStackHCI -ErrorAction Stop).ConnectionStatus)"
            try {
                $event591 = Get-WinEvent -LogName 'Microsoft-AzureStack-Hci/Admin' -FilterXPath '*[System[EventID=591]]' -MaxEvents 1 -ErrorAction Stop
            } catch {
                if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $event591 = $null } else { throw }
            }
        } catch {
            'CHECK_FAILED'
            "Couldn't read the registration status or the Azure Stack HCI event log: $($_.Exception.Message)"
            return
        }
        if ($status -eq 'Connected') {
            'REGISTRATION_CONNECTED'
            "Status: $status; cluster connected - no action needed."
        } elseif ($status -eq 'RepairRegistrationRequired' -and $event591) {
            'REPAIR_REGISTRATION_REQUIRED'
            "Status: $status; event 591 found (newest: $($event591.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC). Follow the mitigation steps."
        } else {
            'REGISTRATION_STATUS_OTHER'
            "Status: $status; event 591 found: $([bool]$event591). Try the mitigation steps; if they don't return the status to Connected, further investigation is required."
        }
    }
    ```

    `CHECK_FAILED` means the check couldn't read the status, which isn't evidence either way. Fix the error it prints, for example by running PowerShell as an administrator, and run the check again before you change anything.

# Cause

Updates or BIOS FW affecting SecureBoot or VBS encryption keys, the connection to Azure must be repaired.

# Mitigation Details

## Step 1: Repair registration

**Operator action.** A person with **HciDeployment**/**HciRegistration** permissions runs the command below on one machine and completes the device-code sign-in that it starts, in a browser on a management machine. Done when the command finishes without an error and Step 2 prints `REGISTRATION_CONNECTED`.

**Changes:** replaces the registration certificates on every machine and in the cluster's Microsoft Entra app, which renews the cluster's connection to Azure. The resource group, resource name, and other registration choices are kept. Workloads are not affected.

Replace `<region>` with the Azure region of the cluster's existing Azure resource (its **Location** in the Azure portal).

```powershell
Register-AzStackHCI -SubscriptionId "<subscription_ID>" -TenantId "<tenant_ID>" -Region "<region>" -RepairRegistration -UseDeviceAuthentication
```

## Step 2: Verify the fix

Run this on the same machine. It should print `REGISTRATION_CONNECTED`. This step changes nothing.

```powershell
& {
    try {
        $status = "$((Get-AzureStackHCI -ErrorAction Stop).ConnectionStatus)"
        try {
            $event591 = Get-WinEvent -LogName 'Microsoft-AzureStack-Hci/Admin' -FilterXPath '*[System[EventID=591]]' -MaxEvents 1 -ErrorAction Stop
        } catch {
            if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $event591 = $null } else { throw }
        }
    } catch {
        'CHECK_FAILED'
        "Couldn't read the registration status or the Azure Stack HCI event log: $($_.Exception.Message)"
        return
    }
    if ($status -eq 'Connected') {
        'REGISTRATION_CONNECTED'
        "Status: $status; cluster connected - no action needed."
    } elseif ($status -eq 'RepairRegistrationRequired' -and $event591) {
        'REPAIR_REGISTRATION_REQUIRED'
        "Status: $status; event 591 found (newest: $($event591.TimeCreated.ToUniversalTime().ToString('yyyy-MM-dd HH:mm:ss', [Globalization.CultureInfo]::InvariantCulture)) UTC). The repair didn't return the status to Connected. Contact Microsoft Support."
    } else {
        'REGISTRATION_STATUS_OTHER'
        "Status: $status; event 591 found: $([bool]$event591). The repair didn't return the status to Connected. Contact Microsoft Support."
    }
}
```

If it prints `CHECK_FAILED`, fix the error it prints and run it again. If it prints anything other than `REGISTRATION_CONNECTED` after Step 1 succeeded, contact Microsoft Support.

## Step 3: Sync with Azure (optional)

This uploads the current status so the Azure portal shows **Connected** without waiting for the next scheduled sync.

**Changes:** uploads the cluster's status to Azure. Workloads are not affected.

```powershell
Sync-AzureStackHCI
```
