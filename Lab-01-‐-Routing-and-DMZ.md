## Configuring rw01 

* Make sure the system is on the correct network (WAN)

<img width="615" height="243" alt="{EB846FBE-C2DA-49D1-8233-28B21C69FC3A}" src="https://github.com/user-attachments/assets/dd82105b-bdee-4bb2-b262-a109844eceed" />

1. Secure your champuser default account by changing the password

`passwd`

2. Add a new sudo user called yourname

`sudo adduser nydia`

`sudo usermod -aG sudo nydia`

3. Set your hostname

`sudo hostnamectl set-hostname rw01-nydia`

4. Make sure you have a static ip that matches the one in the IP assignments spreadsheet.

'ip a'

<img width="568" height="244" alt="image" src="https://github.com/user-attachments/assets/576deb04-7e1a-496a-bc52-4f4f6df67fdd" />

## Configuring fw01 

* Configure network settings in Proxmox

<img width="915" height="339" alt="image" src="https://github.com/user-attachments/assets/4e13a555-ad09-4a14-8011-f4c911ee0783" />

net0 - WAN

net1 - LAN

net2 - DMZ

1. Set hostname

`conf`

`set system host-name fw01-nydia`

`commit`

`save`

2. Check interfaces don't have DHCP connection

`show interfaces` 

none should list dhcp

3. Add descriptions for ethernet connections 

`set interfaces ethernet eth0 description SEC350-WAN `

`set interfaces ethernet eth1 description SEC350-LAN `

`set interfaces ethernet eth2 description SEC350-DMZ `

<img width="727" height="158" alt="image" src="https://github.com/user-attachments/assets/85580f3e-aa97-4e0c-ae1b-756db4d9c7a4" />

4. Set interface IPs

`set interfaces ethernet eth0 address 10.0.17.124/24`

`set interfaces ethernet eth1 address 172.16.150.2/24`

`set interfaces ethernet eth2 address 172.16.50.2/29`

`commit `

`save`

<img width="722" height="226" alt="image" src="https://github.com/user-attachments/assets/fdca0344-6a81-41a0-be16-6b81f1f34e66" />

5. Set default gateway and DNS server

`set protocols static route 0.0.0.0/0 net-hop 10.0.17.2`

`set system name-server 10.0.17.2`

`commit`

`save`

## Configuring web01

 * Configure network settings in Proxmox

network adapter should be on DMZ

1. Set ip & hostname

`sudo nmtui`

172.16.50.3/29

gateway - 172.16.50.2

hostname - web01-nydia

2. add a sudo user

`sudo adduser nydia`

`sudo passwd nydia`

`sudo usermode -aG wheel nydia`

`id nydia ` (should show wheel group)

3. change password for champuser

passwd champuser

4. ping the gateway to check connectivity

<img width="524" height="139" alt="image" src="https://github.com/user-attachments/assets/6935735b-1908-48df-8986-226cd056ec59" />

## Configuring fw01 for NAT and DNS Forwarding on fw01

`configure`

`set nat source rule 10 description "NAT FROM DMZ to WAN"`

`set nat source rule 10 outbound-interface name eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

<img width="537" height="277" alt="image" src="https://github.com/user-attachments/assets/675f79b9-29b5-48d8-9698-6f55bd2ef829" />

## Configuring fw01 for DNS forwarding

`set service dns forwarding listen-address 172.16.50.2`

`set service dns forwarding allow-from 172.16.50.0/29`

`set service dns forwarding system`

`commit`

`save`

Ping google.com to test 

<img width="692" height="165" alt="image" src="https://github.com/user-attachments/assets/1697c759-3933-455b-becd-323b6cbca19c" />


## Configuring log01

`nmtui`

<img width="441" height="130" alt="image" src="https://github.com/user-attachments/assets/d086094a-975c-48be-b21e-0d7321036608" />

`systemctl restart NetworkManager`

Add a new user

`adduser nydia`

`passwd nydia`

`usermod -aG wheel nydia`

update and install

`dnf update `

`dnf install net-tools`

<img width="683" height="420" alt="image" src="https://github.com/user-attachments/assets/0158209c-1c26-4c10-9bb1-a7ca53d155d9" />

## Configuring httpd on web01

`sudo dnf update`

`sudo dnf install httpd`

`sudo systemctl start httpd`

`sudo systemctl enable httpd`

`sudo systemctl status httpd`

<img width="1034" height="343" alt="image" src="https://github.com/user-attachments/assets/49ace323-007c-4f8f-8b26-49c964f39999" />

## Configuring firewall on web01

check firewall status

`sudo systemctl status firewalld`

add http and https as services

`sudo firewall-cmd --add-service=http --permanent`

`sudo firewall-cmd --add-service=https --permanent`

`sudo firewall-cmd --reload`

## Testing httpd on web01 from rw01

add static route to DMZ and test ping

<img width="518" height="215" alt="image" src="https://github.com/user-attachments/assets/05b69735-c107-43f4-8b86-f1bf4c41a1bc" />

## Configuring rsyslog services on log01

allow udp and tcp ports on firewall permanently

`sudo firewall-cmd --add-port 514/tcp --permanent`

`sudo firewall-cmd --add-port 514/udp --permanent`

`sudo firewall-cmd --reload`

edit  /etc/rsyslog.conf

vi /etc/rsyslog.conf

uncomment out these sections

<img width="481" height="156" alt="image" src="https://github.com/user-attachments/assets/686d850f-6e9c-4b8b-829c-9aa0fe79ebff" />

`sudo systemctl restart rsyslog`

`netstat -tupan | grep 514`

<img width="764" height="83" alt="image" src="https://github.com/user-attachments/assets/d88dc94c-e2fe-40f5-82d4-793e40ab0551" />

<img width="433" height="243" alt="image" src="https://github.com/user-attachments/assets/23b91b5f-e4c6-4bcf-b14a-4ee009e6fc6d" />

## Configuring rsyslog client on web01

check rsyslog

`systemctl status rsyslog`

Create file: /etc/rsyslog.d/sec350.conf

`vi /etc/rsyslog.d/sec350.conf`

add the line:

user.notice @172.16.50.5

`systemctl restart rsyslog`

## Test rsyslog messaging from web01 to log01

on log01:

`tail -f /var/log/messages`

on web01:

use the local logger utility to send a syslog message

`logger -t test TESTFROMWEB01TOLOG1`



