# Symptoms
The Azure portal may still reflect the OS on the node to be Azure Local, version 22H2 even though the 23H2 upgrade has been completed.

# Issue Validation
In the Azure portal, navigate to either the cluster overview page or the node-specific page within Machine - Azure Arc.  The operating system version may still be reflected at 10.20349.X.X (22H2).

To check from the cluster's nodes instead of the portal, first sign in to Azure with `Connect-AzAccount` using an account that can read the Azure Local cluster resource and the cluster's Azure Arc machines. `Invoke-AzRestMethod` needs the Az.Accounts module and `Get-AzConnectedMachine` needs the Az.ConnectedMachine module. Then run this on each node. It prints two results:

- The first compares the OS version in this node's entry under `reportedProperties.nodes` on the Azure Local cluster resource (the census data the cluster overview page shows, and that `Sync-AzureStackHCI` refreshes) with the build the node is running. It finds the cluster resource from `(Get-AzureStackHCI).AzureResourceUri`.
- The second compares the OS version on the node's Azure Arc machine (the value the Machine - Azure Arc page shows, which the Azure Connected Machine agent reports) with the same build. It reads the Arc machine name, resource group and subscription with `azcmagent show`.

Each result is a result line followed by a line that shows the values. This check changes nothing.

```powershell
& {
    $localBuild = [Environment]::OSVersion.Version.Build
    $node = $env:COMPUTERNAME
    $toBuild = {
        param($version)
        $build = 0
        $parts = ([string]$version).Split('.')
        if ($parts.Count -ge 3 -and [int]::TryParse($parts[2], [ref]$build)) { $build } else { $null }
    }

    $entry = $null
    $clusterError = $null
    try {
        $uri = [string](Get-AzureStackHCI -ErrorAction Stop).AzureResourceUri
        if (-not $uri) { throw 'Get-AzureStackHCI returned no AzureResourceUri for this node.' }
        $response = Invoke-AzRestMethod -Method GET -Path "$($uri)?api-version=2024-04-01" -ErrorAction Stop
        if ($response.StatusCode -ne 200) { throw "Azure returned HTTP $($response.StatusCode) for ${uri}: $($response.Content)" }
        $nodes = @(($response.Content | ConvertFrom-Json).properties.reportedProperties.nodes | Where-Object { $_ })
        $entry = @($nodes | Where-Object { $_.name -eq $node -or $_.name -like "$node.*" })
        if ($entry.Count -ne 1) { throw "The cluster resource has $($entry.Count) entries for $node in reportedProperties.nodes (it lists $($nodes.Count) nodes)." }
        $entry = $entry[0]
    } catch {
        $clusterError = $_.Exception.Message
    }
    if ($clusterError) {
        'CLUSTER_OS_VERSION_UNAVAILABLE'
        "Couldn't read this node's entry on the Azure Local cluster resource: $clusterError"
    } else {
        $clusterReported = [string]$entry.osVersion
        $clusterBuild = & $toBuild $clusterReported
        if ($null -eq $clusterBuild) {
            'CLUSTER_OS_VERSION_UNAVAILABLE'
            "The cluster resource reports an OS version that can't be read for ${node}: '$clusterReported'."
        } elseif ($clusterBuild -lt $localBuild) {
            'CLUSTER_OS_VERSION_STALE'
            "The cluster resource reports OS version $clusterReported for $node, but this node runs build $localBuild."
        } else {
            'CLUSTER_OS_VERSION_CURRENT'
            "The cluster resource reports OS version $clusterReported for $node, which matches this node's build $localBuild."
        }
    }

    try {
        $arcInfo = & azcmagent show -j | ConvertFrom-Json
        $machine = Get-AzConnectedMachine -Name $arcInfo.resourceName -ResourceGroupName $arcInfo.resourceGroup -SubscriptionId $arcInfo.subscriptionId -ErrorAction Stop
    } catch {
        'ARC_OS_VERSION_UNAVAILABLE'
        "Couldn't read this node's Azure Arc machine: $($_.Exception.Message)"
        return
    }
    $arcReported = [string]$machine.OSVersion
    $arcBuild = & $toBuild $arcReported
    if ($null -eq $arcBuild) {
        'ARC_OS_VERSION_UNAVAILABLE'
        "The Arc machine reports an OS version that can't be read for $($arcInfo.resourceName): '$arcReported'."
    } elseif ($arcBuild -lt $localBuild) {
        'ARC_OS_VERSION_STALE'
        "The Arc machine reports OS version $arcReported for $($arcInfo.resourceName), but this node runs build $localBuild."
    } else {
        'ARC_OS_VERSION_CURRENT'
        "The Arc machine reports OS version $arcReported for $($arcInfo.resourceName), which matches this node's build $localBuild."
    }
}
```

- `CLUSTER_OS_VERSION_STALE`: the Azure Local cluster resource still reports the older OS version for this node, so the cluster overview page shows it. This is the issue; go to **Mitigation Details**.
- `CLUSTER_OS_VERSION_CURRENT`: the cluster resource reports the version this node runs, so the cluster overview page doesn't have the issue for this node.
- `CLUSTER_OS_VERSION_UNAVAILABLE`: the check couldn't read this node's entry or its OS version on the cluster resource; the line after it shows why. Check the sign-in and that the account can read the cluster resource, then run it again.
- `ARC_OS_VERSION_STALE`: the node's Azure Arc machine still reports the older OS version, so the Machine - Azure Arc page shows it. `Sync-AzureStackHCI` doesn't update this value; the Azure Connected Machine agent reports it. Run the check again after a few hours.
- `ARC_OS_VERSION_CURRENT`: the Arc machine reports the version this node runs.
- `ARC_OS_VERSION_UNAVAILABLE`: the check couldn't read the Arc machine or its OS version; the line after it shows why. Check the sign-in and that the account can read the Arc machine, then run it again.

# Cause
This issue seems to occur due to the timing of the cluster uploading census data to Azure.

# Mitigation Details
This issue seems to clear on its own after a few hours, but you can run `Sync-AzureStackHCI` from any of the cluster nodes to force the cluster to update its census data.  This should update the OS version to the correct 10.0.25398.X.X (23H2) version. To confirm, wait 30 minutes and run the check under **Issue Validation** again on each node. The cluster overview page is fixed for a node when it prints `CLUSTER_OS_VERSION_CURRENT`. If a node still prints `CLUSTER_OS_VERSION_STALE` a few hours after `Sync-AzureStackHCI`, or still prints `ARC_OS_VERSION_STALE` a few hours after the upgrade, contact Microsoft Support.
