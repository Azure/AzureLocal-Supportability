# Get-AzsSupportArbClusterResource

## SYNOPSIS
Gets the Arc Resource Bridge virtual machine cluster resource.

## SYNTAX

```
Get-AzsSupportArbClusterResource [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Enumerates failover cluster virtual machine resources and returns resources whose owner
group matches the Arc Resource Bridge control-plane VM naming pattern.
The pattern requires
the hexadecimal ARB identifier prefix, which excludes AKS workload-cluster control-plane VMs.
Returns no output and writes a warning when no matching resource is found.
When multiple
resources match, returns every match and writes a warning that the result is ambiguous.

## EXAMPLES

### EXAMPLE 1
```
Get-AzsSupportArbClusterResource
```

Returns the Arc Resource Bridge virtual machine cluster resource.

### EXAMPLE 2
```
Get-AzsSupportArbClusterResource | Select-Object Name, State, OwnerNode, OwnerGroup
```

Returns the ARB cluster resource with its current state, owner node, and virtual machine name.

## PARAMETERS

### -ProgressAction

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### Microsoft.FailoverClusters.PowerShell.ClusterResource
