# Symptoms
The Azure portal may still reflect the OS on the node to be Azure Local, version 22H2 even though the 23H2 upgrade has been completed.

# Issue Validation
In the Azure portal, navigate to either the cluster overview page or the node-specific page within Machine - Azure Arc.  The operating system version may still be reflected at 10.20349.X.X (22H2).

To check from a node instead, first sign in to Azure with `Connect-AzAccount` using an account that can read the cluster's Azure Arc machines. `Get-AzConnectedMachine` needs the Az.ConnectedMachine module. Then run this on each node. It reads the node's Azure Arc machine name, resource group and subscription with `azcmagent show`, compares the OS version Azure reports for that machine with the build the node is running, and prints one result line. This check changes nothing.

```powershell
& {
    try {
        $arcInfo = & azcmagent show -j | ConvertFrom-Json
        $machine = Get-AzConnectedMachine -Name $arcInfo.resourceName -ResourceGroupName $arcInfo.resourceGroup -SubscriptionId $arcInfo.subscriptionId -ErrorAction Stop
    } catch {
        'ARC_OS_VERSION_UNAVAILABLE'
        "Couldn't read this node's Azure Arc machine: $($_.Exception.Message)"
        return
    }
    $localBuild = [Environment]::OSVersion.Version.Build
    $reported = [string]$machine.OSVersion
    $reportedBuild = 0
    $parts = $reported.Split('.')
    if ($parts.Count -lt 3 -or -not [int]::TryParse($parts[2], [ref]$reportedBuild)) {
        'ARC_OS_VERSION_UNAVAILABLE'
        "Azure reports an OS version that can't be read for $($arcInfo.resourceName): '$reported'."
        return
    }
    if ($reportedBuild -lt $localBuild) {
        'ARC_OS_VERSION_STALE'
        "Azure reports OS version $reported for $($arcInfo.resourceName), but this node runs build $localBuild."
    } else {
        'ARC_OS_VERSION_CURRENT'
        "Azure reports OS version $reported for $($arcInfo.resourceName), which matches this node's build $localBuild."
    }
}
```

- `ARC_OS_VERSION_STALE`: Azure still reports the older OS version for this node. This is the issue; go to **Mitigation Details**.
- `ARC_OS_VERSION_CURRENT`: Azure reports the version this node runs. This node doesn't have the issue.
- `ARC_OS_VERSION_UNAVAILABLE`: the check couldn't read the Arc machine or its OS version; the line after it shows why. Check the sign-in and that the account can read the Arc machine, then run it again.

# Cause
This issue seems to occur due to the timing of the cluster uploading census data to Azure.

# Mitigation Details
This issue seems to clear on its own after a few hours, but you can run `Sync-AzureStackHCI` from any of the cluster nodes to force the cluster to update its census data.  This should update the OS version to the correct 10.0.25398.X.X (23H2) version. To confirm, wait 30 minutes and run the check under **Issue Validation** again on each node. If a node still prints `ARC_OS_VERSION_STALE` a few hours after `Sync-AzureStackHCI`, contact Microsoft Support.
