During the upgrade of Azure Local 22H2 to 23H2, customers may see that live migrations start failing.  If customers are upgrading via Cluster Aware Updating (CAU), this will result in a failed CAU run as live migrations will eventually start to fail. 

**Severity:** live migrations and the CAU run that drains each machine can fail until the registry value is set and each machine restarted. Virtual machines that already run keep running.

# Symptoms
Live migrations will not complete.  These may hang at a certain percentage, or they may stay queued.  CAU may fail due to the node failing to drain.

# Issue Validation
This issue applies only while a cluster is being upgraded from 22H2 to 23H2, that is, while at least one machine in the cluster still runs the 22H2 operating system (build 20349). On a cluster where every machine already runs 23H2 (build 25398) or later, the `SkipSmallLocalAllocations` value is usually absent, and that's expected: don't add it there.

Run this read-only check on each machine in the cluster. It reads the registry value on the machine it runs on and the operating system build of every machine in the cluster, and changes nothing.

```powershell
& {
    $build = [Environment]::OSVersion.Version.Build
    $value = (Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters' -Name SkipSmallLocalAllocations -ErrorAction SilentlyContinue).SkipSmallLocalAllocations
    $builds = @()
    try {
        $builds = @(Get-ClusterNode -ErrorAction Stop | ForEach-Object { [int]$_.BuildNumber })
    }
    catch {
        Write-Output "LM_CLUSTER_UNAVAILABLE: couldn't read the cluster machines from ${env:COMPUTERNAME}: $($_.Exception.Message)"
        return
    }
    if ($null -ne $value -and [int]$value -eq 0) {
        Write-Output "LM_REGISTRY_VALUE_SET: SkipSmallLocalAllocations is 0 on $env:COMPUTERNAME (build $build)."
    }
    elseif (@($builds | Where-Object { $_ -eq 20349 }).Count -gt 0) {
        Write-Output "LM_REGISTRY_VALUE_NEEDED: at least one machine in the cluster runs 22H2 (build 20349), and SkipSmallLocalAllocations isn't 0 on $env:COMPUTERNAME (build $build)."
    }
    else {
        Write-Output "LM_UPGRADE_NOT_APPLICABLE: no machine in the cluster runs 22H2 (builds: $(($builds | Sort-Object -Unique) -join ', ')), so this article doesn't apply."
    }
}
```

| Result | What it means | What to do |
| --- | --- | --- |
| `LM_REGISTRY_VALUE_NEEDED` | The cluster is on 22H2 or is being upgraded from it, and this machine doesn't have the value. | Apply the [Mitigation Details](#mitigation-details) on this machine. |
| `LM_REGISTRY_VALUE_SET` | The value is already 0 on this machine. | If you added it but haven't restarted the machine since, restart it. Otherwise this machine needs no change. |
| `LM_UPGRADE_NOT_APPLICABLE` | No machine runs 22H2, so the cluster isn't in this upgrade. | Don't add the value. If live migrations still fail, contact Microsoft Support. |
| `LM_CLUSTER_UNAVAILABLE` | The cluster machines couldn't be read. | Run the check in an elevated session on a machine in the cluster. If it prints this again, contact Microsoft Support. |

# Cause
This appears to be related to an issue with virtual machines that utilize dynamic memory.  

# Mitigation Details

To fix this issue, the following registry key needs to be added to each node and the node rebooted for the change to take effect.

> :ledger: **NOTE**
>
> This registry key should be added to the 22H2 nodes prior to performing the upgrade to avoid this issue.  A reboot is required for the change to take effect.

- Path: HKLM\System\CurrentControlSet\Services\Vid\Parameters.
- Subkey name: SkipSmallLocalAllocations
- Type: REG_DWORD
- Value : 0

The following PowerShell commands can be used to create the registry value.

> :exclamation: **IMPORTANT**
>
> The first command may fail with an error that the item already exists which may be expected.  The command is included to ensure the item does indeed exist so the value will be properly created.  Do not append the `-Force` parameter to the command as this would overwrite the existing key which could unintentionally remove existing subkeys or values.

```PowerShell
    New-Item -Path HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters
    New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Services\Vid\Parameters -Name SkipSmallLocalAllocations -Value 0 -PropertyType DWord

```

## Verify the fix

After you restart the machine, run the check in [Issue Validation](#issue-validation) on it again.

| Result | What to do |
| --- | --- |
| `LM_REGISTRY_VALUE_SET` | The fix is in place on this machine. |
| `LM_REGISTRY_VALUE_NEEDED` | The value wasn't added. Go back to [Mitigation Details](#mitigation-details) once, restart the machine, and run the check again. If it prints `LM_REGISTRY_VALUE_NEEDED` a second time, contact Microsoft Support. |
| `LM_CLUSTER_UNAVAILABLE` | Run the check in an elevated session. If it prints this again, contact Microsoft Support. |
