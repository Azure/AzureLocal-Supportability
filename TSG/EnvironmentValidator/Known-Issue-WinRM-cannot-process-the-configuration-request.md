# Symptoms

Cluster Validation fails with the following error:

```
Type 'ValidateCluster' of Role 'EnvironmentValidator' raised an exception:

{
    "ExceptionType":  "text",
    "ErrorMessage":  "WinRM cannot process the configuration request. The hostname pattern is invalid: \"*\" Hostname patterns must contain one or more patterns. A pattern can contain at most one wildcard (\"*\"). The special pattern \"\u003clocal\u003e\" can be used to indicate all hostnames that do not have a \u0027.\u0027. To trust all hosts use \"*\" as the only pattern. ",
    "ExceptionStackTrace":  "at \u003cScriptBlock\u003e, \u003cNo file\u003e: line 8"
}
```

# Issue Validation

To confirm the scenario that you are encountering is the issue documented in this article, please run this script on the first node of the cluster:
```PowerShell
(Get-Item WSMan:\localhost\Client\TrustedHosts).Value;
```
If it returns a '*' you are impacted by this issue. 

# Mitigation Details

Clear the trustedHost entries on each node of the cluster, run the following script:

**Changes:** removes only the `'*'` entry from the TrustedHosts setting on this node. If `'*'` was the only entry, the setting is cleared; any other hosts in the list stay. A node whose setting has no `'*'` entry isn't changed.

```PowerShell
& {
    Write-Host "Removing the '*' entry from TrustedHosts on $ENV:COMPUTERNAME";
    $current = [string](Get-Item WSMan:\localhost\Client\TrustedHosts -ErrorAction Stop).Value;
    $entries = @($current -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ });
    if ($entries -contains '*') {
        $rest = @($entries | Where-Object { $_ -ne '*' });
        if ($rest.Count -eq 0) {
            Clear-Item -Path WSMan:\localhost\Client\TrustedHosts -Force -ErrorAction Stop;
        } else {
            Set-Item -Path WSMan:\localhost\Client\TrustedHosts -Value ($rest -join ',') -Force -ErrorAction Stop;
        }
    } else {
        Write-Host "TrustedHosts setting on $ENV:COMPUTERNAME is '$current' and has no '*' entry. Leaving it unchanged.";
    }
}
```

Verify the setting on each node of the cluster:
```PowerShell
& {
    try {
        $trustedHosts = (Get-Item WSMan:\localhost\Client\TrustedHosts -ErrorAction Stop).Value
    }
    catch {
        Write-Output "TRUSTEDHOSTS_UNAVAILABLE: couldn't read TrustedHosts on $ENV:COMPUTERNAME. Error: $($_.Exception.Message)"
        return
    }
    Write-Host "TrustedHosts setting on $ENV:COMPUTERNAME is '$trustedHosts'"
    $entries = @([string]$trustedHosts -split ',' | ForEach-Object { $_.Trim() })
    if ($entries -contains '*') {
        Write-Output "TRUSTEDHOSTS_WILDCARD_REMAINS"
    } else {
        Write-Output "TRUSTEDHOSTS_WILDCARD_CLEARED"
    }
}
```

- `TRUSTEDHOSTS_WILDCARD_CLEARED`: the `'*'` entry is gone on this node. The setting is either empty (`TrustedHosts setting on node1 is ''`) or a list of other hosts, which the script above keeps on purpose.
- `TRUSTEDHOSTS_WILDCARD_REMAINS`: the setting on this node still contains `'*'`. Run the script above again on this node.
- `TRUSTEDHOSTS_UNAVAILABLE`: the setting couldn't be read on this node, so nothing was checked. Run the check in an elevated PowerShell session; if it prints `TRUSTEDHOSTS_UNAVAILABLE` again, check that the WinRM service is running on this node (`Get-Service WinRM`).

# Cause

Cluster validation must update the TrustedHosts entries with IP, NodeName and cluster name in order to perform cluster validation. If '*' is present already in the TrustedHosts list, WSMAN does not allow updating the list with IP as it considers the '.' as a special pattern.

# Next action

Rerun validation from the portal.