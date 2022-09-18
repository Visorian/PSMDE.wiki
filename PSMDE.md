---
Module Name: PSMDE
Module Guid: 5fef5bda-5b7b-4eff-a0aa-5e5cd85dc452
Download Help Link: https://psmdehelpfiles.blob.core.windows.net/help/PSMDE-help.xml
Help Version: 0.10.2
Locale: en-US
---

# PSMDE Module
## Description
Microsoft Defender for Endpoint (MDE) PowerShell module

## PSMDE Cmdlets
### [Add-MdeMachineTag](Add-MdeMachineTag)
Adds tag to a specific Machine.

### [Clear-MdeAuthorizationInfo](Clear-MdeAuthorizationInfo)
Clears the authorization information that is used to get a valid MDE token.

### [Get-MdeAuthorizationInfo](Get-MdeAuthorizationInfo)
Returns the authorization information that is used to get a valid MDE token.

### [Get-MdeMachine](Get-MdeMachine)
Gets one or multiple machine objects

### [Get-MdeMachineAlerts](Get-MdeMachineAlerts)
Retrieves all Alerts related to a specific device.

### [Get-MdeMachineByFilter](Get-MdeMachineByFilter)
Gets one or multiple machine objects by OData filter

### [Get-MdeMachineByIp](Get-MdeMachineByIp)
Find Machines seen with the requested internal IP in the time range of 15 minutes prior and after a given timestamp.

### [Get-MdeMachineByTag](Get-MdeMachineByTag)
Find Machines by Tag.

### [Get-MdeMachineLogonUsers](Get-MdeMachineLogonUsers)
Retrieves a collection of logged on users on a specific device.

### [Get-MdeMachineMissingKbs](Get-MdeMachineMissingKbs)
Retrieves missing KBs (security updates) by device ID

### [Get-MdeMachineRecommendations](Get-MdeMachineRecommendations)
Retrieves a collection of security recommendations related to a given device ID.

### [Get-MdeMachineSoftware](Get-MdeMachineSoftware)
Retrieves a collection of installed software related to a given device ID.

### [Get-MdeMachineVulnerabilities](Get-MdeMachineVulnerabilities)
Retrieves a collection of discovered vulnerabilities related to a given device ID.

### [Get-MdeRoles](Get-MdeRoles)
List roles for a given function.

### [Get-MdeSoftware](Get-MdeSoftware)
Retrieves the organization software inventory.

### [Get-MdeSoftwareByFilter](Get-MdeSoftwareByFilter)
Retrieves the organization software inventory by OData filter.

### [Get-MdeSoftwareDistribution](Get-MdeSoftwareDistribution)
Retrieves a list of your organization's software version distribution.

### [Get-MdeSoftwareMachineReferences](Get-MdeSoftwareMachineReferences)
Retrieve a list of device references that has this software installed.

### [Get-MdeSoftwareMissingKbs](Get-MdeSoftwareMissingKbs)
Retrieves missing KBs (security updates) by software ID.

### [Get-MdeSoftwareVulnerability](Get-MdeSoftwareVulnerability)
Retrieve a list of vulnerabilities in the installed software.

### [Get-MdeUserAlerts](Get-MdeUserAlerts)
Retrieves a collection of alerts related to a given user ID.

### [Get-MdeUserMachines](Get-MdeUserMachines)
Retrieves a collection of devices related to a given user ID.

### [Get-MdeVulnerability](Get-MdeVulnerability)
Retrieves vulnerability information.

### [Get-MdeVulnerabilityByMachine](Get-MdeVulnerabilityByMachine)
Retrieves a list of all the vulnerabilities affecting the organization per machine and software.

### [Get-MdeVulnerabilityMachinesByVulnerability](Get-MdeVulnerabilityMachinesByVulnerability)
Retrieves a list of devices affected by a vulnerability.

### [New-MdeServicePrincipal](New-MdeServicePrincipal)
Creates a service principal (app registration) for Defender for Endpoint.

### [Remove-MdeMachineTag](Remove-MdeMachineTag)
Removes tag to a specific Machine.

### [Set-MdeAuthorizationInfo](Set-MdeAuthorizationInfo)
Set the authorization information that is used to get a valid MDE token.

### [Update-MdeMachine](Update-MdeMachine)
Updates properties of existing Machine.

