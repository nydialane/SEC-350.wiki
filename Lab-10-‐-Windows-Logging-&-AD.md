# Lab 10. 1 - Wazuh - Windows Logging

turn off devices as they are not needed for this module:

* traveler
* nginx
* jump

***

## Install Active Directory Domain Services on mgmt02

[source used](https://medium.com/@serkanturan_79203/installing-active-directory-with-powershell-ea48de56088c)

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Import-Module ADDSDeployment
Install-ADDSForest -DomainName "YourDomainName.com" -InstallDNS
```