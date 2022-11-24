---
external help file: PSMDE-help.xml
Module Name: PSMDE
online version: https://learn.microsoft.com/en-us/microsoft-365/security/...
schema: 2.0.0
---

# Stop-MdeMachineAction

## SYNOPSIS
Cancel an already launched machine action.

## SYNTAX

```
Stop-MdeMachineAction [-id] <String> [-comment] <String> [<CommonParameters>]
```

## DESCRIPTION
Cancel an already launched machine action that is not yet in final state (completed, canceled, failed).
The necessary API permission (scope) depends on the type of machine action to be stopped.

## EXAMPLES

### EXAMPLE 1
```
Remove-MdeMachine -id "MACHINE_ACTION_ID" -comment "Your comment"
```

## PARAMETERS

### -id
Specifies the id of the target MDE machine action.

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

### -comment
Comment to associate with the cancellation action.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Author: Jan-Henrik Damaschke

## RELATED LINKS

[https://learn.microsoft.com/en-us/microsoft-365/security/...](https://learn.microsoft.com/en-us/microsoft-365/security/...)

