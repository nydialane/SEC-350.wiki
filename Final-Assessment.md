# Intro

> [!IMPORTANT]
> Scenario: You are interviewing for a solid position, and you have passed the first round. The next round is the technical portion, where you have been given two weeks to complete & upload a recorded demonstration instead of submitting a written submission with screenshots. In order to demonstrate your proficiency, the approximate 15-20-minute recorded demo should present your infrastructure as a client tour, where you illustrate and prove relevant configurations mentioned below.

***

# IPs

* traveler 
    * **10.0.17.24 (WAN/24)**
* edge01 
    * **eth0 - 10.0.17.124 (WAN/24)**
    * **eth1 - 172.16.150.2 (LAN/24)**
    * **eth2 - 172.16.50.2 (DMZ/29)**
* nginx
    * **172.16.50.3 (DMZ/29)**
* jump
    * **172.16.50.4 (DMZ/29)**
* wks01
    * **172.16.150.50 (LAN/24)**
* fw-mgmt
    * **eth0 - 172.16.150.3 (LAN/24)**
    * **eth1 - 172.16.200.2 (MGMT/28)**
* mgmt01 (linux)
    * **172.16.150.10 (LAN/24)**
* mgmt02 (windows)
    * **172.16.200.11 (MGMT/28)**
* wazuh
    * **172.16.200.10 (MGMT/28)**

***

# Get the basics of each device setup:

hostname
* linux
```
hostnamectl set-hostname <>
```

add sudo named user

* windows 

``` 
net user /add [username] [password]
net localgroup administrators [username] /add
```           

linux

```
sudo adduser <username>` then `sudo adduser <username> sudo
```

***            

### wks01

* change network adapter to LAN

<img width="380" height="216" alt="image" src="https://github.com/user-attachments/assets/0d1f1eb9-9789-4d39-8ffe-73732423b8e8" />

### traveler 

* on WAN network adapter

<img width="382" height="215" alt="image" src="https://github.com/user-attachments/assets/79be7874-2e49-4a5b-a33a-b0d20df340f9" />


### mgmt01

* change network adapter to LAN

<img width="722" height="252" alt="image" src="https://github.com/user-attachments/assets/eb3e8b8a-0137-46bf-95ff-56e2eae66bcf" />

### jump

* add nydia and nydia-adm account

* put on DMZ network adapter

* edit /etc/netplan/50-cloud-init.yaml then `sudo netplan apply`

<img width="263" height="219" alt="image" src="https://github.com/user-attachments/assets/274c28a2-d033-408f-a6c0-0e5e2ab575c6" />

<img width="482" height="312" alt="image" src="https://github.com/user-attachments/assets/cd8256da-a375-41ad-b16d-08f0d41b513a" />


### nginx

* put on DMZ network adapter

* edit /etc/netplan/50-cloud-init.yaml then `sudo netplan apply`

<img width="256" height="213" alt="image" src="https://github.com/user-attachments/assets/94b06667-21a1-4f49-843c-c4d679940584" />

<img width="510" height="292" alt="image" src="https://github.com/user-attachments/assets/e0931ec6-2bec-401a-8c07-e1a2fd6b321e" />

### mgmt02

* put on MGMT network adapter

<img width="399" height="227" alt="image" src="https://github.com/user-attachments/assets/8d21a399-8826-47c0-8049-694fda790061" />

### wazuh

* put on MGMT network adapter

* edit /etc/netplan/50-cloud-init.yaml then `sudo netplan apply`

<img width="264" height="216" alt="image" src="https://github.com/user-attachments/assets/58a4a35f-97d7-4261-8a05-7999eecc1f1a" />

<img width="531" height="290" alt="image" src="https://github.com/user-attachments/assets/960d1546-e930-4cfb-9ce0-27509aec844d" />

***

# edge01 config

[previous config](https://github.com/nydialane/SEC-350/wiki/Lab-01-%E2%80%90-Routing-and-DMZ#configuring-rw01)

* add the necessary adapters and assign them properly

* net0 - WAN
* net1 - LAN
* net2 - DMZ 

<img width="254" height="93" alt="image" src="https://github.com/user-attachments/assets/b3d67ea5-70d2-4e34-81c8-cb2a2937bbbb" />

* set hostname

```
configure
set system host-name edge01-nydia
commit
save
```

* add sudo user

```
set system login user nydia-adm full-name "nydia-adm"
set system login user <username> authentication plaintext-password <password>
```

<img width="315" height="69" alt="image" src="https://github.com/user-attachments/assets/47ee76f8-7936-4d9c-a99e-1fab2b959358" />

* Add descriptions for ethernet connections

```
set interfaces ethernet eth0 description SEC350-WAN 

set interfaces ethernet eth1 description SEC350-LAN 

set interfaces ethernet eth2 description SEC350-DMZ
```

* Set interface IPs

```
set interfaces ethernet eth0 address 10.0.17.124/24

set interfaces ethernet eth1 address 172.16.150.2/24

set interfaces ethernet eth2 address 172.16.50.2/29

```


<img width="734" height="229" alt="image" src="https://github.com/user-attachments/assets/5ea9b279-9ed7-47fb-b6c8-54a1a70e56b2" />


* Set default gateway and DNS server

```
set protocols static route 0.0.0.0/0 net-hop 10.0.17.2

set system name-server 10.0.17.2
```

* Configuring fw01 for NAT and DNS Forwarding on fw01

```
set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface name eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade
```

<img width="438" height="196" alt="image" src="https://github.com/user-attachments/assets/55d197f5-e455-4b01-bdfe-66292a7506fd" />

* check if nginx can ping the gateway

<img width="511" height="148" alt="image" src="https://github.com/user-attachments/assets/ce39c810-980d-4d83-84a8-baab9f402b7b" />


* Configuring edge01 for DNS forwarding

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding listen-address 172.16.150.2

set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system
```

* check dns on nginx 

<img width="691" height="147" alt="image" src="https://github.com/user-attachments/assets/5bb4233d-1adc-44e0-939c-ac2d6942b2b4" />

* Configuring nginx on nginx

```
sudo apt update

sudo apt upgrade

sudo apt install nginx

cd /var/www/html

sudo nano index.nginx-debian.html

```

<img width="442" height="152" alt="image" src="https://github.com/user-attachments/assets/fa08da5a-645d-46f0-b919-b1b01b019c58" />


# edge01 config (cont)

* set firewall zones

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
```

* Firewalls for WAN and DMZ

```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
```

* Allowing established connections back out again

```
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established/related from WAN'
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
```

<img width="601" height="82" alt="image" src="https://github.com/user-attachments/assets/4aaa720c-bc98-4c09-9b9b-c37b3b5731b4" />


```
set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 description 'Allow established/related WAN->DMZ'
set firewall ipv4 name WAN-to-DMZ rule 1 state established 
set firewall ipv4 name WAN-to-DMZ rule 1 state related 
```

<img width="596" height="95" alt="image" src="https://github.com/user-attachments/assets/36c6884a-d083-4118-8a9f-fec132e2368a" />


```
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'HTTP/HTTPS traveler to nginx'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80,443'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
```

<img width="609" height="146" alt="image" src="https://github.com/user-attachments/assets/2787cb92-da9d-4f58-900e-5f0351380aef" />


```
set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'SSH traveler to jump'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'
```

<img width="605" height="143" alt="image" src="https://github.com/user-attachments/assets/29f30f2a-bc15-4c7d-8ad0-8fc4d9d07bdd" />

```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 description 'Allow established/related WAN->LAN'
set firewall ipv4 name WAN-to-LAN rule 1 state established 
set firewall ipv4 name WAN-to-LAN rule 1 state related 
```

<img width="593" height="100" alt="image" src="https://github.com/user-attachments/assets/98b7dac3-c968-4f63-b6e4-680a9617b712" />



```
set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 description 'Allow established/related LAN->DMZ'
set firewall ipv4 name LAN-to-DMZ rule 1 state established 
set firewall ipv4 name LAN-to-DMZ rule 1 state related 
```

<img width="597" height="98" alt="image" src="https://github.com/user-attachments/assets/5757af98-02f0-4621-af30-698882a3d9cd" />


```
set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 description 'HTTP mgmt->nginx'
set firewall ipv4 name LAN-to-DMZ rule 20 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '80,443'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
```
<img width="609" height="148" alt="image" src="https://github.com/user-attachments/assets/78f023a0-ca93-4a2c-81a0-637711d2af21" />

```
set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 1 description 'Allow LAN->WAN established/related'
set firewall ipv4 name LAN-to-WAN rule 1 state established 
set firewall ipv4 name LAN-to-WAN rule 1 state related 
```

<img width="592" height="100" alt="image" src="https://github.com/user-attachments/assets/dd5fd175-f643-47c3-b7ff-58985b948f4f" />

```
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 description 'Allow established/related DMZ->LAN'
set firewall ipv4 name DMZ-to-LAN rule 1 state established 
set firewall ipv4 name DMZ-to-LAN rule 1 state related 
```

<img width="599" height="101" alt="image" src="https://github.com/user-attachments/assets/90336017-c6e7-4a0e-baef-44fac639ba6b" />


```
set firewall ipv4 name DMZ-to-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Wazuh agent logs to manager'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'
```

<img width="612" height="147" alt="image" src="https://github.com/user-attachments/assets/442e99cb-f389-4dc0-b8df-c384de689c56" />


* zone assignments

```
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
```

<img width="601" height="147" alt="image" src="https://github.com/user-attachments/assets/18e5d3b6-bc96-4058-906e-52b511ce5515" />

# config fw-mgmt

* add network adapter and asisgn properly

<img width="687" height="78" alt="image" src="https://github.com/user-attachments/assets/7d2e4c3d-51fe-46c6-9b2c-2c41629dfff9" />


* set hostname

```
configure
set system host-name fw-mgmt-nydia
commit
save
```

* add sudo user

```
set system login user nydia-adm full-name "nydia-adm"
set system login user <username> authentication plaintext-password <password>
```

* Add descriptions for ethernet connections

```
set interfaces ethernet eth0 description SEC350-LAN

set interfaces ethernet eth1 description SEC350-MGMT
```

* Set interface IPs

```
set interfaces ethernet eth0 address 172.16.150.3/24

set interfaces ethernet eth1 address 172.16.200.2/28

```

<img width="738" height="194" alt="image" src="https://github.com/user-attachments/assets/9e56e7db-ce53-4ae5-9069-b30b65feb3fb" />

* set gateway next-hop (static route) & name server to your edge01’s LAN interface address

```
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
```

* set dns forwarding such that requests are allowed from your management subnet and management interface

```
set system name-server 172.16.150.2

set service dns forwarding listen-address 172.16.200.2

set service dns forwarding allow-from 172.16.200.0/28

set service dns forwarding system
```

```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log 
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log 
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
```


* allow 1514,1515 tcp from LAN to wazuh

```
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow 1514,1515/tcp from LAN to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-WAN rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-WAN rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-WAN rule 10 protocol tcp

```

<img width="639" height="135" alt="image" src="https://github.com/user-attachments/assets/3417ca60-8cf3-4e56-a04d-60ff62805bc3" />


* allow 443/tcp from mgmt01 to wazuh


```
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```

<img width="630" height="195" alt="image" src="https://github.com/user-attachments/assets/aa67bfc3-1885-4f33-ac26-50478029ea09" />

*allow 22/tcp from mgmt01 to wazuh

```
set firewall ipv4 name LAN-to-MGMT rule 30 description "Allow 22/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
```

<img width="628" height="191" alt="image" src="https://github.com/user-attachments/assets/1e522a3a-496a-4690-9fcf-068b14bb0587" />

* allow established traffic back through related firewall
```
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow any established traffic ack through from LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name LAN-to-MGMT rule 1 state related
```

* MGMT-to-LAN
allows initiation from MGMT any connection to the LAN

```
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"
set firewall ipv4 name  MGMT-to-LAN rule 10 action accept

```

* allow established traffic back through related firewall

```
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow any established traffic back through from MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
set firewall ipv4 name MGMT-to-LAN rule 1 state related

```

On fw-mgmt, Enable RIP on eth0(LAN) and advertise the MGMT network

`set protocols rip interface eth0`

share routes to the management network

`set protocols rip network '172.16.200.0/28'`
