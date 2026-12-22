# Invoke-AzsSupportInsight

## SYNOPSIS
This function executes the support insight for a specific component or all components, locally or remotely.

## SYNTAX

### AllComponents (Default)
```
Invoke-AzsSupportInsight [-OutputDirectory <String>] [-ComputerName <String[]>] [-Credential <PSCredential>]
 [-SkipSummary] [-SkipHtmlReport] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### SingleComponent
```
Invoke-AzsSupportInsight -Component <String[]> [-OutputDirectory <String>] [-ComputerName <String[]>]
 [-Credential <PSCredential>] [-SkipSummary] [-SkipHtmlReport] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## PARAMETERS

### -Component
The name of the component to generate insights for.

```yaml
Type: String[]
Parameter Sets: SingleComponent
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputDirectory
The directory where the output HTML report will be saved.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: "$(Get-AzsSupportWorkingDirectory)\InsightReport"
Accept pipeline input: False
Accept wildcard characters: False
```

### -ComputerName
One or more target computers, including the local computer if specified.
When no targets are specified, only the current node is processed.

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

### -Credential
Credential to use for remote session.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: [System.Management.Automation.PSCredential]::Empty
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipSummary
If specified, a summary of the insight run will not be written to the console.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipHtmlReport
If specified, skips generation of the HTML report and report artifacts but still returns the insight result.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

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

### AzStack.Insights.InsightResult

Returns the same result shape whether or not ComputerName is specified.
Results contains the flattened component results from every node, and ComputerName contains the requested targets or the local computer name when no targets are specified.
ReportFilePath is the report output directory, or null with SkipHtmlReport, and ReportArtifacts contains relative report paths, or is empty with SkipHtmlReport.
Nodes contains AzStack.Insights.InsightNodeResult objects exposing ComputerName, Collected, NodeReportPath, NodeReportArtifacts, ClusterName, ClusterMetadata, EnvironmentInfo, ModuleVersion, ClusterArmResourceId, SystemInformation and Hotfixes.
For successful collections, ComputerName is the reported node name when available; for failed collections, it is the requested target.
Collected indicates whether the node's results and, when requested, its report bundle were collected successfully.
NodeReportPath is the collected node bundle's path on the computer running this command, and NodeReportArtifacts contains paths relative to that bundle.
Node-specific results are available in Results by filtering on each component result's ComputerName.
Nodes that could not be collected appear with an UNKNOWN collection result in Results and null metadata.
SkipSummary suppresses the console summary, not the result object.
