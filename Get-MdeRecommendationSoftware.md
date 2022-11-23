---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/list-recommendation-software?view=o365-worldwide
schema: 2.0.0
---

# Get-MdeRecommendationSoftware

## SYNOPSIS
Retrieves a security recommendation related to a specific software.

## SYNTAX

```
Get-MdeRecommendationSoftware [-id] <String> [<CommonParameters>]
```

## DESCRIPTION
Retrieves a security recommendation related to a specific software.

## EXAMPLES

### EXAMPLE 1
```
$recommendations = Get-MdeRecommendationSoftware
```

### EXAMPLE 2
```
Get-MdeRecommendationSoftware -id 'va-_-google-_-chrome'
```

## PARAMETERS

### -id
Optional.
Specifies the id of the target MDE recommendation.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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

[https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/list-recommendation-software?view=o365-worldwide](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/list-recommendation-software?view=o365-worldwide)

