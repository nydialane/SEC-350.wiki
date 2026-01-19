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


