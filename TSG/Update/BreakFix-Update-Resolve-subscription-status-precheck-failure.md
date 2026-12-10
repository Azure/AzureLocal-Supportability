Azure Stack HCI cluster updates may fail pre-checks due to an invalid or inactive subscription/registration status.

**Severity:** Critical. The update can't start until this precheck passes.

# Symptoms

*   Portal or Windows Admin Center Update UI shows an error:
    > **The update identified 1 error(s) that you are required to address before restarting the update**
    
*   Precheck error indicates / Cluster update failure: 
    > **Failed precheck: HCI cluster and node registration validity failed due to Azure Stack HCI Subscription Status not in expected status Active**
    
    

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

3.  **Check Azure Portal Status**: Review your cluster resource in the Azure Portal or Windows Admin Center. Look for any errors or warning banners indicating the cluster is disconnected or its `subscription status` is inactive.

4. **Subscription and registration status check.** Run this on each machine in the cluster. The precheck reads the `Azure Stack HCI` entry of `Get-AzureStackHCISubscriptionStatus`, so this check reads it too. This step changes nothing.

    ```powershell
    & {
        try {
            $status = "$((Get-AzureStackHCI -ErrorAction Stop).ConnectionStatus)"
            $hci = @(Get-AzureStackHCISubscriptionStatus -ErrorAction Stop | Where-Object SubscriptionName -eq 'Azure Stack HCI')
            try {
                $event591 = Get-WinEvent -LogName 'Microsoft-AzureStack-Hci/Admin' -FilterXPath '*[System[EventID=591]]' -MaxEvents 1 -ErrorAction Stop
            } catch {
                if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $event591 = $null } else { throw }
            }
        } catch {
            'CHECK_FAILED'
            "Couldn't read the registration status, the subscription status or the Azure Stack HCI event log: $($_.Exception.Message)"
            return
        }
        $subscription = if ($hci.Count -eq 1) { "$($hci[0].Status)" } else { 'Unknown' }
        if ($subscription -eq 'Active' -and $status -eq 'Connected') {
            'SUBSCRIPTION_ACTIVE'
            "Azure Stack HCI subscription: $subscription; connection status: $status. This machine passes the precheck."
        } elseif ($status -eq 'RepairRegistrationRequired') {
            'REPAIR_REGISTRATION_REQUIRED'
            "Azure Stack HCI subscription: $subscription; connection status: $status; event 591 found: $([bool]$event591). Follow Mitigation Step 2."
        } elseif ($subscription -ne 'Active') {
            'SUBSCRIPTION_NOT_ACTIVE'
            "Azure Stack HCI subscription: $subscription; connection status: $status. Follow Mitigation Step 1; if you already ran Step 1, follow Step 3."
        } else {
            'NOT_CONNECTED'
            "Azure Stack HCI subscription: $subscription; connection status: $status. Follow Mitigation Step 1."
        }
    }
    ```

    `SUBSCRIPTION_ACTIVE` means this machine is not the cause; run the check on the other machines. `NOT_CONNECTED` means the subscription status is `Active` but the machine isn't connected to Azure; Step 1 syncs it. A `Connected` status alone doesn't mean the precheck passes: the subscription status can be inactive while the connection status is `Connected`. `CHECK_FAILED` means the check couldn't read a status, which isn't evidence either way; fix the error it prints, for example by running PowerShell as an administrator, and run the check again before you change anything.

# Cause

The precheck fails when the `Azure Stack HCI` subscription status on any machine isn't `Active`. Common reasons:

- The cluster hasn't synced with Azure recently. Azure Local must sync with Azure at least once every 30 days; see the [Azure Local FAQ](https://learn.microsoft.com/azure/azure-local/faq).
- The connection to Azure needs to be repaired (`RepairRegistrationRequired`), for example after updates or BIOS firmware changes that affect Secure Boot or VBS encryption keys.
- The Azure subscription that the cluster is registered to is disabled or expired. See [Azure subscription states](https://learn.microsoft.com/azure/cost-management-billing/manage/subscription-states).

# Mitigation Details

## Step 1: Sync with Azure

Run this on any machine in the cluster, wait a few minutes, then check every machine. This follows [Remediation 12 in Validate solution upgrade readiness](https://learn.microsoft.com/azure/azure-local/upgrade/validate-solution-upgrade-readiness#remediation-12-resolve-subscription-state-validation-failure).

**Changes:** uploads the cluster's status to Azure. Workloads are not affected.

```powershell
Sync-AzureStackHCI
Get-ClusterNode | ForEach-Object { Get-AzureStackHCISubscriptionStatus -ComputerName $_.Name }
```

Then run the check in Step 4 on every machine, because the command above doesn't read the connection status. If every machine prints `SUBSCRIPTION_ACTIVE`, go to Step 5. If a machine prints `REPAIR_REGISTRATION_REQUIRED`, go to Step 2; if it still prints it after Step 2 and Step 1, contact Microsoft Support. If a machine prints `SUBSCRIPTION_NOT_ACTIVE`, go to Step 3. If a machine prints `NOT_CONNECTED`, wait a few minutes and run Step 1 again once; if it still prints `NOT_CONNECTED`, contact Microsoft Support. If a machine prints `CHECK_FAILED`, fix the error it prints, for example by running PowerShell as an administrator, and run the check again.

## Step 2: Repair registration

**Operator action.** A person with **HciDeployment**/**HciRegistration** permissions repairs the registration from one machine and completes the device-code sign-in that the command starts, in a browser on a management machine. Done when the command finishes without an error and Step 4 prints `SUBSCRIPTION_ACTIVE` on every machine.

**Changes:** replaces the registration certificates on every machine and in the cluster's Microsoft Entra app, which renews the cluster's connection to Azure. The resource group, resource name, and other registration choices are kept. Workloads are not affected.

Replace `<region>` with the Azure region of the cluster's existing Azure resource (its **Location** in the Azure portal).

```powershell
Register-AzStackHCI -SubscriptionId "<subscription_ID>" -TenantId "<tenant_ID>" -Region "<region>" -RepairRegistration -UseDeviceAuthentication
```

Then run Step 1 again once.

## Step 3: Fix the Azure subscription state

**Operator action.** If the `Azure Stack HCI` entry still isn't `Active` after Step 1 (and Step 2 if it applied), the subscription owner checks the Azure subscription the cluster is registered to in the Azure portal. If it's disabled or expired, they reactivate it; see [Reactivate a disabled Azure subscription](https://learn.microsoft.com/azure/cost-management-billing/manage/subscription-disabled). After that, Step 1 is next. Done when the subscription shows as enabled in the Azure portal and Step 4 prints `SUBSCRIPTION_ACTIVE` on every machine.

If the subscription is enabled and the status still isn't `Active`, contact Microsoft Support.

## Step 4: Verify the fix

Run this on each machine. Each machine should print `SUBSCRIPTION_ACTIVE`. If a machine prints anything else, follow the routing for that result at the end of Step 1. This step changes nothing.

```powershell
& {
    try {
        $status = "$((Get-AzureStackHCI -ErrorAction Stop).ConnectionStatus)"
        $hci = @(Get-AzureStackHCISubscriptionStatus -ErrorAction Stop | Where-Object SubscriptionName -eq 'Azure Stack HCI')
        try {
            $event591 = Get-WinEvent -LogName 'Microsoft-AzureStack-Hci/Admin' -FilterXPath '*[System[EventID=591]]' -MaxEvents 1 -ErrorAction Stop
        } catch {
            if ($_.FullyQualifiedErrorId -like 'NoMatchingEventsFound*') { $event591 = $null } else { throw }
        }
    } catch {
        'CHECK_FAILED'
        "Couldn't read the registration status, the subscription status or the Azure Stack HCI event log: $($_.Exception.Message)"
        return
    }
    $subscription = if ($hci.Count -eq 1) { "$($hci[0].Status)" } else { 'Unknown' }
    if ($subscription -eq 'Active' -and $status -eq 'Connected') {
        'SUBSCRIPTION_ACTIVE'
        "Azure Stack HCI subscription: $subscription; connection status: $status. This machine passes the precheck."
    } elseif ($status -eq 'RepairRegistrationRequired') {
        'REPAIR_REGISTRATION_REQUIRED'
        "Azure Stack HCI subscription: $subscription; connection status: $status; event 591 found: $([bool]$event591). Follow Mitigation Step 2."
    } elseif ($subscription -ne 'Active') {
        'SUBSCRIPTION_NOT_ACTIVE'
        "Azure Stack HCI subscription: $subscription; connection status: $status. Follow Mitigation Step 1; if you already ran Step 1, follow Step 3."
    } else {
        'NOT_CONNECTED'
        "Azure Stack HCI subscription: $subscription; connection status: $status. Follow Mitigation Step 1."
    }
}
```

## Step 5: Retry the update

**Operator action.** When every machine prints `SUBSCRIPTION_ACTIVE`, retry the update from the cluster's **Updates** page in the Azure portal. Done when the update shows as in progress in the Azure portal and the precheck no longer reports the subscription status error.
