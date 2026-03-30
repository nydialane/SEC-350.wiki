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
Install-ADDSForest -DomainName "nydia.local" -InstallDNS
```

* after reboot

```
Get-Service adws,kdc,netlogon,dns
```

<img width="433" height="123" alt="image" src="https://github.com/user-attachments/assets/eb280fa9-efa7-4e78-bc12-f9c47ba54817" />

## Create domain admin user:

* Make a password -

`$password = ConvertTo-SecureString "YourStrongPassword" -AsPlainText -Force`

* Create the user 

`New-ADUser -SamAccountName "nydia-adm" -UserPrincipalName "nydia-adm@nydia.local" -Name "nydia-adm" -Enabled $true -AccountPassword $password -ChangePasswordAtLogon $false`

* Add the user to the domain admins group -

`Add-ADGroupMember -Identity "Domain Admins" -Members "nydia-adm"`

* Create a DNS zone and forwarder:

```
Add-DnsServerPrimaryZone -NetworkID "172.16.150.0/24" -ReplicationScope "Forest" -DynamicUpdate "Secure"

Add-DnsServerForwarder -IPAddress 172.16.150.3 -PassThru
```

* Create A records for wks01:

`Add-DnsServerResourceRecordA -Name "wks01-nydia" -ZoneName "nydia.local" -IPv4Address "172.16.150.100"`

<img width="718" height="144" alt="image" src="https://github.com/user-attachments/assets/3c407fa6-13f9-479d-88a8-42e3348d9606" />
