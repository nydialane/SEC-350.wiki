## WKS01 setup:

* This system will be a Windows client VM that represents a typical client in our internal LAN (SEC-350-LAN). 

* Create a named user and add it to the host's local administrators group. 

`net user /add [username] [password]`

`net localgroup administrators [username] /add`

<img width="548" height="126" alt="image" src="https://github.com/user-attachments/assets/b2fe4f8a-57eb-4197-a837-b5996ee3c766" />


* Change the hostname to wks01-yourname

<img width="801" height="631" alt="image" src="https://github.com/user-attachments/assets/0d249d34-50aa-41bf-8032-15d92e67b42d" />

* Configure IP address

<img width="396" height="451" alt="image" src="https://github.com/user-attachments/assets/3360c6a9-19da-4e90-8706-51e998406d28" />


## Update fw01 LAN configuration:

`configure`

`set nat source rule 30 description "NAT FROM MGMT to WAN"`

`set nat source rule 30 outbound-interface name eth0` -> WAN

`set nat source rule 30 source address 172.16.200.0/28`

`set nat source rule 30 translation address masquerade`

`commit`

`save`

<img width="1626" height="393" alt="image" src="https://github.com/user-attachments/assets/b4a76589-4ba7-42fb-8a6c-16089401abc4" />


***

Check connectivity, hostname, and user configuration on wks01:

<img width="475" height="250" alt="image" src="https://github.com/user-attachments/assets/c6a0eadc-1302-47c7-b74a-bd1d3e4ac537" />

Access the DMZ based web server from WKS01

<img width="934" height="434" alt="image" src="https://github.com/user-attachments/assets/1e3d7997-61f8-4b5a-a9fc-f2af1806a778" />

## Configure fw-mgmt:

* add a network adapter and configure eth0 -> LAN and eth1 -> MGMT

<img width="1266" height="374" alt="image" src="https://github.com/user-attachments/assets/4a760e58-9f67-4433-a271-96fd3cfafe07" />

* Configure hostname

`conf`

`set system host-name fw-mgmt01-nydia`

`commit`

`save`

### Configure interface descriptions and addresses

* Check interfaces don't have DHCP connection

`show interfaces`

* Add descriptions for ethernet connections

set interfaces ethernet eth0 description SEC350-LAN

set interfaces ethernet eth1 description SEC350-MGMT

* Set interface IPs

set interfaces ethernet eth0 address 172.16.150.3/24

set interfaces ethernet eth1 address 172.16.200.2/28

