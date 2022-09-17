---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-user-related-alerts?view=o365-worldwide
schema: 2.0.0
---

# Get-MdeUserAlerts

## SYNOPSIS
Retrieves a collection of alerts related to a given user ID.

## SYNTAX

```
Get-MdeUserAlerts [-id] <String> [<CommonParameters>]
```

## DESCRIPTION
Retrieves a collection of alerts related to a given user ID.
The ID is not the full UPN, but only the user name.
(for example, to retrieve alerts for user1@contoso.com use '-id user1').

## EXAMPLES

### EXAMPLE 1
```
Get-MdeUserAlerts -id 'user1'
```

## PARAMETERS

### -id
Optional.
Specifies the id of the target user.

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

### PSCustomObject. The Get-MdeUserAlerts function returns a list of or a single PSCustomObject containing the parsed MDE machine object.
## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS

[https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-user-related-alerts?view=o365-worldwide](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/get-user-related-alerts?view=o365-worldwide)

