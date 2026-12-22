# Get-AzsSupportVMHardDiskDrive

## SYNOPSIS
Gets file-backed hard disks attached to a local virtual machine.

## SYNTAX

```
Get-AzsSupportVMHardDiskDrive [-VM] <PSObject> [<CommonParameters>]
```

## DESCRIPTION
Reads the storage allocations associated with the current Hyper-V CIM configuration returned by Get-AzsSupportVM.
Only current file-backed hard disks are reported, not checkpoint configurations, planned configurations, removable media, or physical pass-through disks.
Each attachment contains VMId, VMName, and Path.
A VM with no file-backed disks returns no objects.
The command does not query parent disks or require the Hyper-V PowerShell module.

## EXAMPLES

### EXAMPLE 1
```
Get-AzsSupportVM | Get-AzsSupportVMHardDiskDrive
```

Lists the file-backed hard disks attached to each local VM.

## PARAMETERS

### -VM
Specifies a local VM reporting object from Get-AzsSupportVM.
Accepts pipeline input, including VMs that are turned off.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## OUTPUTS

### System.Management.Automation.PSCustomObject
