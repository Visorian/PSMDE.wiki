---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-package-sas-uri?view=o365-worldwide
schema: 2.0.0
---

# Get-MdeMachineInvestigationPackageUri

## SYNOPSIS
Get a URI that allows downloading of an Investigation package.

## SYNTAX

```
Get-MdeMachineInvestigationPackageUri [-id] <String> [<CommonParameters>]
```

## DESCRIPTION
Get a URI that allows downloading of an Investigation package.

## EXAMPLES

### EXAMPLE 1
```
$result = Get-MdeMachineInvestigationPackageUri
```

### EXAMPLE 2
```
Get-MdeMachineInvestigationPackageUri -id "MACHINE_ACTION_ID"
```

## PARAMETERS

### -id
Specifies the id of a machine action with the type CollectInvestigationPackage.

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

[https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-package-sas-uri?view=o365-worldwide](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-package-sas-uri?view=o365-worldwide)

