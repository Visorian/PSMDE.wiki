---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version:
schema: 2.0.0
---

# Get-MdeBaselineConfiguration

## SYNOPSIS
Retrieves a list of all the possible security baselines assessment configurations and settings for all the available benchmarks.

## SYNTAX

```
Get-MdeBaselineConfiguration [[-filter] <String>] [<CommonParameters>]
```

## DESCRIPTION
If no parameters are specified, returns all Defender for Endpoint baseline configurations.

## EXAMPLES

### EXAMPLE 1
```
$machines = Get-MdeBaselineConfiguration
```

### EXAMPLE 2
```
$machines = Get-MdeBaselineConfiguration -filter "`$filter=id+eq+'123'"
```

## PARAMETERS

### -filter
Optional.
Specifies the filter for baseline configurations.
A filter is supported for "id", "name", "operatingSystem", "operatingSystemVersion", "status", "settingsNumber", "passedDevices" and "totalDevices".

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### PSCustomObject. The Get-MdeBaselineConfiguration function returns a list of or a single PSCustomObject containing the parsed baseline configuration objects.
## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS
