---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version:
schema: 2.0.0
---

# Get-MdeSoftwareMachineReferences

## SYNOPSIS
Retrieve a list of device references that has this software installed.

## SYNTAX

```
Get-MdeSoftwareMachineReferences [-id] <String> [<CommonParameters>]
```

## DESCRIPTION
Retrieve a list of device references that has this software installed.

## EXAMPLES

### EXAMPLE 1
```
Get-MdeSoftwareMachineReferences -id 'microsoft-_-edge'
```

## PARAMETERS

### -id
Optional.
Specifies the id of the target software.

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

### PSCustomObject. The Get-MdeSoftwareMachineReferences function returns a list of or a single PSCustomObject containing the parsed MDE machine object.
## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS
