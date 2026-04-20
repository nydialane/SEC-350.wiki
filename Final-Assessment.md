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

* set firewall zones

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
```

* WAN and DMZ firewalls

* Firewalls for WAN and DMZ

```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
```

* Assigning Firewalls to Zones

```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
```

* Allowing established connections back out again

```
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established/related from WAN'
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
```

