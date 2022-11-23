---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-remediation-one-activity?view=o365-worldwide
schema: 2.0.0
---

# Get-MdeRemediationTask

## SYNOPSIS
Returns information about all or one specified remediation activity.

## SYNTAX

```
Get-MdeRemediationTask [[-id] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns information about all or one specified remediation activity.
Presents the same columns as Get all remediation activity", but returns results only for the one specified remediation activity.

## EXAMPLES

### EXAMPLE 1
```
$exposures = Get-MdeRemediationTask
```

### EXAMPLE 2
```
'
```

## PARAMETERS

### -id
{{ Fill id Description }}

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

## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS

[https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-remediation-one-activity?view=o365-worldwide](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-remediation-one-activity?view=o365-worldwide)

