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

* Create the user -
`New-ADUser -SamAccountName "firstname-adm" -UserPrincipalName "firstname-adm@firstname.local" -Name "firstname-adm" -Enabled $true -AccountPassword $password -ChangePasswordAtLogon $false`

* Add the user to the domain admins group -

`Add-ADGroupMember -Identity "Domain Admins" -Members "firstname-adm"`

* Create a DNS zone and forwarder:
```
Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest" -DynamicUpdate "Secure"
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
```

* Create A records for all but dc:

`Add-DnsServerResourceRecordA -Name "HostnameOfDevice" -ZoneName "firstname.local" -IPv4Address "IP.Address.Of.Device"`

* Create PTR records:

`Add-DnsServerResourceRecordPtr -Name "" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "hostname.firstname.local"`
