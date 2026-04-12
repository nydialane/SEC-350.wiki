> [!WARNING]
> SOME OF MY DEVICES ARE BEING BLOWN UP!
> * rw01
> * fw01
> * web01


***

> [!NOTE]
> * There will be a 3-zone network to configure that consists of:
> * traveler. A WAN based road warrior user running Windows (this replaces the linux rw01)
> * edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
> * nginx01.  A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
> * dhcp01.  A LAN based dhcp server running Ubuntu


## fw01 configuration Backup

* add the info to a file on fw01

```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config-preassessment.txt
commit
save
```

* on mgmt01

`scp nydia@172.16.150.2:/config/fw01-config-preassessment.txt .`


The final config file can be found here:

[fw01-config-preassessment.txt](https://github.com/nydialane/SEC-350/blob/main/fw01-config-preassessment.txt)


## Nginx Web Server

* add temporary rule for software downloads via fw01

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.4
```

* on jump

```
sudo apt update
sudo apt install nginx
cd /var/www/html
sudo nano index.nginx-debian.html
```

* edit the file for the website:

<img width="765" height="155" alt="image" src="https://github.com/user-attachments/assets/59fb6030-2240-497e-8197-55fe47a97adc" />

* on fw01

* remove temp rule 

`delete firewall ipv4 name DMZ-to-WAN rule 999`

* allow port 80 on jump

```
set firewall ipv4 name LAN-to-DMZ rule 30 description "Allow port 80 from LAN->jump"
set firewall ipv4 name LAN-to-DMZ rule 30 action accept
set firewall ipv4 name LAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 30 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 30 protocol tcp
```

<img width="548" height="146" alt="image" src="https://github.com/user-attachments/assets/ca25a2bd-b93b-4490-9192-bb27271dd477" />

* connect on mgmt01

<img width="559" height="141" alt="image" src="https://github.com/user-attachments/assets/af06f429-4a09-4ede-acef-9a9d50e09d2d" />

## Ubuntu DHCP Server

Move jump to LAN, change the IP to something else and see if you can get wks01 to use dhcp services for IP, Netmask, Gateway and DNS settings.  Make sure to reset wks01 to static. 

Using a [guide](https://medium.com/@sydasif78/setting-up-a-dhcp-server-on-ubuntu-a-guide-for-network-engineer-d620c5d7afb2), configure the dhcp server on ubuntu

* put jump on the LAN 

`sudo nano /etc/netplan/50-cloud-init.yaml`

* change the addresses

<img width="253" height="221" alt="image" src="https://github.com/user-attachments/assets/77e2c56c-5757-4027-afb5-de3fff3d8116" /> ---> 
<img width="270" height="221" alt="image" src="https://github.com/user-attachments/assets/063f7fd7-8fda-48fc-aaa4-225723bf502a" />


`sudo netplan apply`

* checkout the new address

<img width="554" height="230" alt="image" src="https://github.com/user-attachments/assets/376b5a98-4e57-4732-bb04-49e83b803009" />

* add jump's hardware network device on proxmox to LAN

```
sudo apt install isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

* it was not working for me so I continued with config

`sudo nano /etc/dhcp/dhcpd.conf`

* add this info

<img width="410" height="228" alt="image" src="https://github.com/user-attachments/assets/87ec1eae-d898-449d-8581-2758db7efa58" />

`sudo nano /etc/default/isc-dhcp-server`

<img width="625" height="326" alt="image" src="https://github.com/user-attachments/assets/8291d53b-4d24-4d33-ae86-4781ad7030f6" />

```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

<img width="930" height="387" alt="image" src="https://github.com/user-attachments/assets/27ad956b-c355-4d84-86e4-d891b246a228" />

* on wks01, change the network settings to get an IP automatically

<img width="396" height="449" alt="image" src="https://github.com/user-attachments/assets/5f211547-3333-4390-8912-bdd9269b6bf5" />

* then run 

```
netsh int ip reset 
netsh winsock reset
```

* restart the computer

* check the new configuration

<img width="637" height="675" alt="image" src="https://github.com/user-attachments/assets/36e9677e-8ed6-4cdd-b548-9b81de408cce" />


> [!WARNING]
> revert both wks01 and jump to snapshot!


## Traveler is a Windows System

Create a keypair using powershell or putty, and make sure you can adjust jumps authorized_keys file to use your new windows public key.

* generate powershell key

`ssh-keygen -t ed25519 -f C:\Users\champuser\.ssh\wazuh_access_key -C "mgmt02-to-wazuh key"`

* add key to the SSH agent

```
sc.exe config ssh-agent start= demand
sc.exe start ssh-agent
sc.exe query ssh-agent
ssh-add C:\Users\nydia\.ssh\wazuh_access_key.pub
```

* copy the key

```
ssh nydia@172.16.200.10
mkdir .ssh
cd .ssh
nano authorized_keys
```

* paste the key in the file

<img width="737" height="64" alt="image" src="https://github.com/user-attachments/assets/67dfa426-9281-4d3d-a381-7210466c94ac" />

* connect!

`ssh nydia@172.16.200.10`

or

`ssh -i C:\Users\nydia\.ssh\wazuh_access_key nydia@172.16.200.10`

<img width="622" height="481" alt="image" src="https://github.com/user-attachments/assets/0d7d8db9-3a15-41c7-9961-30af3fa8d29a" />


