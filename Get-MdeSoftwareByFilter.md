---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exposed-apis-odata-samples?view=o365-worldwide
schema: 2.0.0
---

# Get-MdeSoftwareByFilter

## SYNOPSIS
Retrieves the organization software inventory by OData filter.

## SYNTAX

```
Get-MdeSoftwareByFilter [-filter] <String> [<CommonParameters>]
```

## DESCRIPTION
Retrieves the organization software inventory by OData filter.

## EXAMPLES

### EXAMPLE 1
```
$software = Get-MdeSoftwareByFilter -filter "vendor ne 'microsoft'"
```

### EXAMPLE 2
```
$software = Get-MdeSoftwareByFilter -filter "id+eq+'microsoft-_-edge'&`$top=10"
```

## PARAMETERS

### -filter
Optional.
Specifies the filter for MDE software.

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

### PSCustomObject. The Get-MdeSoftwareByFilter function returns a list of or a single PSCustomObject containing the parsed MDE software object.
## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS

[https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exposed-apis-odata-samples?view=o365-worldwide](https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exposed-apis-odata-samples?view=o365-worldwide)

