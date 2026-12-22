# Get-AzsSupportVMNetworkAdapter

## SYNOPSIS
Gets virtual network adapters on the local Hyper-V host.

## SYNTAX

### VM (Default)
```
Get-AzsSupportVMNetworkAdapter -VM <Object[]> [-MacAddress <String[]>] [<CommonParameters>]
```

### All
```
Get-AzsSupportVMNetworkAdapter [-All] [-MacAddress <String[]>] [<CommonParameters>]
```

### ManagementOS
```
Get-AzsSupportVMNetworkAdapter [-ManagementOS] [-MacAddress <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Select adapters with VM objects, All, or ManagementOS, as with Get-VMNetworkAdapter.
Pass objects from Get-AzsSupportVM to return only the adapters belonging to those VMs.
All includes guest and management OS adapters; ManagementOS includes only host adapters.
Each result includes the adapter name, VM name and ID, switch name and ID, MAC address, and MAC address spoofing setting.
Disconnected guest adapters are included.

The command is read-only and queries only the computer where it runs.
It uses bulk CIM queries and does not require the Hyper-V PowerShell module.

## EXAMPLES

### EXAMPLE 1
```
Get-AzsSupportVMNetworkAdapter -All
```

Lists adapters for all local VMs and the management OS.

### EXAMPLE 2
```
Get-AzsSupportVMNetworkAdapter -ManagementOS -MacAddress '00-11-22-33-44-55'
```

Gets the management OS adapter with the specified MAC address.

### EXAMPLE 3
```
Get-AzsSupportVM -Name 'web01' | Get-AzsSupportVMNetworkAdapter
```

Lists adapters for VMs named web01.

### EXAMPLE 4
```
Get-AzsSupportVM | Get-AzsSupportVMNetworkAdapter
```

Lists adapters for all local VMs, excluding management OS adapters.

## PARAMETERS

### -VM
Specifies local VM objects returned by Get-AzsSupportVM.
Accepts objects through the pipeline or as an array.
VMs are selected by their Id, not their display name.
Repeated VM IDs do not duplicate results.
A VM with no adapters returns no objects.

```yaml
Type: Object[]
Parameter Sets: VM
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -All
Gets adapters from all local VMs and the management operating system.
Cannot be combined with VM or ManagementOS.

```yaml
Type: SwitchParameter
Parameter Sets: All
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ManagementOS
Gets adapters from the management operating system only.
Cannot be combined with VM or All.

```yaml
Type: SwitchParameter
Parameter Sets: ManagementOS
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -MacAddress
Filters the selected adapters by one or more exact MAC addresses, without wildcards.
Accepts twelve hexadecimal digits or six hexadecimal pairs separated by hyphens or colons.
Matching ignores separators and letter case.
An empty address array returns no objects and performs no provider queries.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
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
Results contain Name, VMName, VMId, IsManagementOs, SwitchName, SwitchId, MacAddress, and MacAddressSpoofing ('On' or 'Off').
VMId is null for management OS adapters.
Results are reporting objects, not Hyper-V VMNetworkAdapter objects.
Guest IP addresses, VLAN settings, and isolation settings are not included.
Requires access to the local Hyper-V CIM provider in root\virtualization\v2.
The entire VM input is collected before issuing bulk CIM queries, regardless of how many VMs are supplied.
MAC address spoofing settings are resolved through the provider's port-to-feature associations, not by guessing InstanceID prefixes.
Query failures and incomplete or ambiguous security associations are logged and rethrown without returning partial results.
