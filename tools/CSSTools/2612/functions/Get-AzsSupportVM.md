# Get-AzsSupportVM

## SYNOPSIS
Gets basic information about virtual machines on the local Hyper-V host.

## SYNTAX

### Name (Default)
```
Get-AzsSupportVM [[-Name] <String>] [<CommonParameters>]
```

### Id
```
Get-AzsSupportVM -Id <Guid[]> [<CommonParameters>]
```

## DESCRIPTION
Get-AzsSupportVM lists the virtual machines registered on the local Hyper-V host, including VMs that are turned off.
Run the command without parameters to list all VMs, or use Name or Id to select specific VMs.
Each result includes the VM's name, ID, state, status, uptime, and generation.

The command is read-only and does not require the Hyper-V PowerShell module.
It queries only the computer where it runs, not other nodes in the cluster.

## EXAMPLES

### EXAMPLE 1
```
Get-AzsSupportVM
```

Lists all VMs on this Hyper-V host, including VMs that are turned off.

### EXAMPLE 2
```
Get-AzsSupportVM -Name 'web01'
```

Gets VMs named web01, ignoring case.
Names such as web01-test are not included.

### EXAMPLE 3
```
Get-AzsSupportVM -Id '11111111-1111-1111-1111-111111111111'
```

Gets the VM with this exact ID on the local host.

### EXAMPLE 4
```
Get-AzsSupportVM | Select-Object -Property Id, Name, State, Status, Uptime, VirtualMachineSubType
```

Selects the basic VM details for display or export, leaving out the advanced CIM settings.

## PARAMETERS

### -Name
Specifies a single VM display name, such as 'web01'.
The name is matched exactly, ignoring case.
Wildcards are not supported; all characters are treated literally.
If multiple VMs have the same name, all are returned.

A name that is not found produces an error.
If neither Name nor Id is specified, all local VMs are returned.
Cannot be combined with Id.

```yaml
Type: String
Parameter Sets: Name
Aliases: VMName

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
Specifies one or more VM IDs (GUIDs) to match exactly.
Use the Id property from a previous Get-AzsSupportVM or Get-VM result.
Partial IDs and wildcards are not supported.
An ID that is not found produces an error.
Cannot be combined with Name.

```yaml
Type: Guid[]
Parameter Sets: Id
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### System.Management.Automation.PSCustomObject
## NOTES
One object per matching VM, with these properties:
- Id: Unique VM identifier (Guid).
- Name: VM display name (String).
- State: Current VM state, such as Running, Off, Saved, or Paused (String).
- Status: Status descriptions from Hyper-V, or operational codes if no description is available (String).
- Uptime: VM uptime (TimeSpan).
- VirtualMachineSubType: VM generation as text (String).
- CimSettings: Current VM configuration as a native CIM instance, including ConfigurationDataRoot, SnapshotDataRoot, and SwapFileDataRoot.

Requires access to the local Hyper-V CIM provider in root\virtualization\v2.
Results are reporting objects, not Hyper-V VirtualMachine objects, and cannot be passed to cmdlets that require those objects.

If VM data cannot be read or is inconsistent, the command reports an error instead of returning an incomplete inventory.
Use -ErrorAction Stop to stop on a missing exact name or ID before any matching VMs are returned.
