### Enable RDP on mgmt02

* open server manager and navigate to local server tab

<img width="1028" height="507" alt="image" src="https://github.com/user-attachments/assets/c1689c63-4abc-4fae-ba80-fc116d638d27" />

* enable RDP

<img width="399" height="466" alt="image" src="https://github.com/user-attachments/assets/0fce841e-9d34-4d96-be92-9df4822fec2d" />

* nice...

<img width="1013" height="519" alt="image" src="https://github.com/user-attachments/assets/9437a831-0c28-49de-875b-037fa4a43815" />

### named admin user

<img width="236" height="309" alt="image" src="https://github.com/user-attachments/assets/2b726022-ec1e-4b5e-aa5f-d625c1d65150" />

### Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02

* on egde01

* wan to dmz that enabled ssh to jump

```
set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 description 'RDP from DMZ hosts to fw-mgmt'
set firewall ipv4 name DMZ-to-LAN rule 20 source address '172.16.50.3'
set firewall ipv4 name DMZ-to-LAN rule 20 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 20 destination address '172.16.150.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'
```

* nat detsinatinon rule to forward wan ssh to jump DMZ ip


* allow rdp 

* rule allowing 3389 on LAN to MGMT 

```
set firewall ipv4 name LAN-to-MGMT rule 20 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 20 description 'Allow RDP from DMZ (via LAN) to mgmt02'
set firewall ipv4 name LAN-to-MGMT rule 20 source address '172.16.50.3'
set firewall ipv4 name LAN-to-MGMT rule 20 source address '172.16.50.4'
set firewall ipv4 name LAN-to-MGMT rule 20 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 20 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 20 protocol 'tcp'
```


* port 22 allowed from wan to DMZ

* allow 3389 from DMZ to LAN

```
set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 description 'Allow RDP from nginx to fw-mgmt'
set firewall ipv4 name DMZ-to-LAN rule 20 source address '172.16.50.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination address '172.16.150.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'

set firewall ipv4 name DMZ-to-LAN rule 21 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 21 description 'Allow RDP from jump to fw-mgmt'
set firewall ipv4 name DMZ-to-LAN rule 21 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 21 destination address '172.16.150.3'
set firewall ipv4 name DMZ-to-LAN rule 21 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 21 protocol 'tcp'
```