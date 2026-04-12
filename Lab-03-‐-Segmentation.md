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

`set interfaces ethernet eth0 description SEC350-LAN`

`set interfaces ethernet eth1 description SEC350-MGMT`

* Set interface IPs

`set interfaces ethernet eth0 address 172.16.150.3/24`

`set interfaces ethernet eth1 address 172.16.200.2/28`

* set gateway next-hop (static route) & name server to your FW01’s LAN interface address 

`set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`

* set dns forwarding such that requests are allowed from your management subnet and management interface

`set system name-server 172.16.150.2`

`set service dns forwarding listen-address 172.16.200.2`

`set service dns forwarding allow-from 172.16.200.0/28`

`set service dns forwarding system`

`commit`

`save`





## Configure mgmt02

Add a named administrative user

`net user /add [username] [password]`

`net localgroup administrators [username] /add`

change the hostname

<img width="814" height="641" alt="image" src="https://github.com/user-attachments/assets/af45ede4-0d7f-4db6-9ed6-74b4832463f6" />

network 

<img width="395" height="456" alt="image" src="https://github.com/user-attachments/assets/107d5ee9-b1a0-4b12-8d4d-14e8e63a36d3" />

##  RIP on FW1 and FW-MGMT

* **On fw01**, enable RIP on eth1(LAN) and advertise the DMZ Network

`set protocols rip interface eth1`

share routes to the DMZ

`set protocols rip network 172.16.50.0/29`

* **On fw-mgmt**, Enable RIP on eth0(LAN) and advertise the MGMT network

`set protocols rip interface eth0`

share routes to the management network

`set protocols rip network '172.16.200.0/28'`

## Configure server Wazuh

Connect wazuh computer to MGMT network

<img width="716" height="502" alt="image" src="https://github.com/user-attachments/assets/76a04500-457e-439a-8d0a-c542250b8109" />


* add sudo user:

`# make user - DO NOT DO USERADD, it will not make home directory and whatnot`

`sudo adduser nydia `

`# add to sudo users`

`sudo usermod -aG sudo nydia`

`# enter user`

`su nydia`

* change hostname

`sudo hostnamectl set-hostname wuzuh-nydia`

`sudo vi /etc/hosts`

<img width="542" height="185" alt="image" src="https://github.com/user-attachments/assets/fd5ad2ff-7673-4c57-8544-3acc09d8af63" />

* edit the config file

`sudo vi /etc/netplan/50-cloud-init.yaml`

<img width="630" height="281" alt="image" src="https://github.com/user-attachments/assets/97769d04-2348-45dc-950c-2ee9237590ed" />

`sudo netplan apply`

test that it can properly ping out:

<img width="714" height="277" alt="image" src="https://github.com/user-attachments/assets/5b681359-098f-41e5-a0d4-5411c1895c88" />

## Update client logging configurations

* On web01, remove your rsyslog dropin configuration from /etc/rsyslog.d

`sudo rm /etc/rsyslog.d/sec350.conf`

* On fw1, delete syslog host 172.16.50.5 setting from configuration
 
`configure`

`delete system syslog remote 172.16.50.5`

`commit `

`save`

## Export fw config 


### fw01:

* on fw01 -

`# add the info to a file`

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config-1.txt`

`set service ssh`

`commit`

`save`

* on mgmt01

scp nydia@172.16.150.2:/config/fw01-config-1.txt .

* on fw01

`delete service ssh`

`commit`

`save`


### fw-mgmt01:

* on fw-mgmt

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw-mgmt01-config-1.txt`

`set service ssh`

`commit`

`save`

* on mgmt02

`scp vyos@172.16.200.2:/config/fw-mgmt01-config-1.txt`

* move the file from system32 to user

`scp C:\Users\nydia\fw-mgmt01-config-1.txt nydia@172.16.150.10:/home/nydia`

* set up github connection and push files



