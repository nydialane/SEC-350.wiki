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

[source](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain?tabs=powershell&pivots=windows-server-2025)

* in the active directory tool 'Users and Computers' - create new computer

<img width="658" height="322" alt="image" src="https://github.com/user-attachments/assets/177a5706-c6eb-45bb-9f28-2688ce48172c" />

<img width="426" height="374" alt="image" src="https://github.com/user-attachments/assets/474b3d56-8350-4c13-b997-33fd01531f44" />


* open the appropriate ports to allow wks01 to join the domain - TCP: ~ 9 individual ports plus another range - UDP: About 5 individual ports

[source](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/config-firewall-for-ad-domains-and-trusts)

* on fw-mgmt


```
set firewall group port-group AD-JOIN-TCP port 53
set firewall group port-group AD-JOIN-TCP port 88
set firewall group port-group AD-JOIN-TCP port 135
set firewall group port-group AD-JOIN-TCP port 389
set firewall group port-group AD-JOIN-TCP port 445
set firewall group port-group AD-JOIN-TCP port 464
set firewall group port-group AD-JOIN-TCP port 636
set firewall group port-group AD-JOIN-TCP port 3268
set firewall group port-group AD-JOIN-TCP port 3269
set firewall group port-group AD-JOIN-TCP port 49152-65535
set firewall ipv4 name LAN-to-MGMT rule 33 action accept
set firewall ipv4 name LAN-to-MGMT rule 33 destination group port-group AD-JOIN-TCP
set firewall ipv4 name LAN-to-MGMT rule 33 protocol TCP
```

<img width="589" height="184" alt="image" src="https://github.com/user-attachments/assets/5b366eb5-876a-4f3d-b9cf-648e492a7fc6" />

```
set firewall group port-group AD-JOIN-UDP port 53
set firewall group port-group AD-JOIN-UDP port 88
set firewall group port-group AD-JOIN-UDP port 123
set firewall group port-group AD-JOIN-UDP port 389
set firewall group port-group AD-JOIN-UDP port 464
set firewall ipv4 name LAN-to-MGMT rule 34 action accept
set firewall ipv4 name LAN-to-MGMT rule 34 destination group port-group AD-JOIN-UDP
set firewall ipv4 name LAN-to-MGMT rule 34 protocol UDP
```

<img width="582" height="101" alt="image" src="https://github.com/user-attachments/assets/85f7f381-818d-46b1-b9b8-64901f0bfa0d" />
<img width="354" height="286" alt="image" src="https://github.com/user-attachments/assets/39a3735b-c4a4-4ba2-93fb-b53c26477cae" />


* allow icmp on fw-mgmt both ways

```
set firewall name LAN-to-DMZ rule 11 action 'accept'
set firewall name LAN-to-DMZ rule 11 description 'Allow ICMP'
set firewall name LAN-to-DMZ rule 11 protocol 'icmp'
```
```
set firewall name DMZ-to-LAN rule 12 action 'accept'
set firewall name DMZ-to-LAN rule 12 description 'Allow ICMP'
set firewall name DMZ-to-LAN rule 12 protocol 'icmp'
```
<img width="602" height="79" alt="image" src="https://github.com/user-attachments/assets/d902cd06-44f9-4fed-bb87-93d818b333a1" />

* allow icmp pings on wks01 via firewall defender - inbound and outbound

<img width="817" height="477" alt="image" src="https://github.com/user-attachments/assets/52848da4-b1d7-4bfb-8bc8-ff816269d862" />


* in powershell on wks01

`Add-Computer -DomainName "YourDomainName" -Credential (Get-Credential) Restart-Computer`

<img width="322" height="253" alt="image" src="https://github.com/user-attachments/assets/3259e640-3b59-473a-a782-20777ac3e8bd" />

* restart and log into your domain admin account

* there we go!

<img width="567" height="441" alt="image" src="https://github.com/user-attachments/assets/2e5cadc0-964e-48bc-a1d2-ef3dbf183510" />

* to remove the nydia.lan we accidentally made before 

```
nano /etc/dhcp/dhcpd.conf
```

* remove the nydia.lan

## Wazuh Agents

* WAZUH was not working 😢 

* change IP config to point to new dns

<img width="527" height="452" alt="image" src="https://github.com/user-attachments/assets/114a70d4-5a53-47f6-aec1-97521721ad97" />

* remove source address on firewall rule 20 on fw-mgmt

<img width="598" height="163" alt="image" src="https://github.com/user-attachments/assets/6257bd77-b808-49e2-8f8b-38f01382a7d9" />

* install Wazuh agents on wks1 and mgmt02

* first make a new windows group 

<img width="579" height="406" alt="image" src="https://github.com/user-attachments/assets/e16dcbd9-2c1a-438b-9f0a-aeeed2b281e5" />

<img width="312" height="194" alt="image" src="https://github.com/user-attachments/assets/f703b7d0-e17c-442b-8dd9-c313fb3d8ad4" />

<img width="585" height="546" alt="image" src="https://github.com/user-attachments/assets/218c9460-b4ac-4199-9b24-418e73fb2e75" />

* ON EDGE01 update static route

```
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
```

* copy and paste the installation command to github

* access github on wks01 and copy the command in an ADMIN powershell session

<img width="854" height="127" alt="image" src="https://github.com/user-attachments/assets/6f90ee2b-7d48-402d-ac6d-106bcc98bdb8" />

* repeat on mgmt02

* download browser

<img width="784" height="614" alt="image" src="https://github.com/user-attachments/assets/bad5c575-87f5-4299-aefc-82e6875913a9" />

* go to a site to download firefox then navigate to github on the browser

<img width="856" height="103" alt="image" src="https://github.com/user-attachments/assets/6665a77e-7d9d-41ee-9349-fb9ca469e715" />

* wooooohooo

<img width="1267" height="634" alt="image" src="https://github.com/user-attachments/assets/3b0eee47-4f59-40ff-9e0b-15e3453032db" />

* tests 

* log in with non admin user on wks01 - find event

<img width="641" height="461" alt="image" src="https://github.com/user-attachments/assets/05a2e8e1-2805-44eb-b1c4-2f68682df3a8" />

* log in with fake user - find event

<img width="727" height="610" alt="image" src="https://github.com/user-attachments/assets/fa4a62b7-f8ef-4801-acec-b54de67b3a8c" />

* RDP with adm from wks1 to mgmt02 - find event

* first open 3389 on fw-mgmt

```
set firewall ipv4 name LAN-to-MGMT rule 9 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 9 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 9 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 9 protocol 'tcp_udp'
```

* initiate RDP on wks01

<img width="698" height="623" alt="image" src="https://github.com/user-attachments/assets/2dacbdfd-43bb-4617-b6f7-14cc4439ec57" />

* turn on failure auditing on mgtm02

<img width="932" height="665" alt="image" src="https://github.com/user-attachments/assets/b7679881-05ed-48e9-bc9a-6f05efd87314" />

* open the ossec.conf file and add the event number for failed log ins

<img width="891" height="737" alt="image" src="https://github.com/user-attachments/assets/3c3ff517-3a6c-4e03-8509-e845183398b9" />

* attempt the RDP connect with incorrect credentials

<img width="676" height="644" alt="image" src="https://github.com/user-attachments/assets/169035b5-ff2b-44cd-856f-11a4362db939" />
