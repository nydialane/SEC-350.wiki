## Enable RDP on mgmt02

* open server manager and navigate to local server tab

<img width="1028" height="507" alt="image" src="https://github.com/user-attachments/assets/c1689c63-4abc-4fae-ba80-fc116d638d27" />

* enable RDP

<img width="399" height="466" alt="image" src="https://github.com/user-attachments/assets/0fce841e-9d34-4d96-be92-9df4822fec2d" />

* nice...

<img width="1013" height="519" alt="image" src="https://github.com/user-attachments/assets/9437a831-0c28-49de-875b-037fa4a43815" />

## named admin user

<img width="236" height="309" alt="image" src="https://github.com/user-attachments/assets/2b726022-ec1e-4b5e-aa5f-d625c1d65150" />

## Create the DMZ->LAN and LAN->MGMT rules necessary for RDP to connect to mgmt02

* On edge01 

### DMZ to LAN

* On edge01 

```
set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 description 'RDP nginx to fw-mgmt'
set firewall ipv4 name DMZ-to-LAN rule 20 source address '172.16.50.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination address '172.16.150.3'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'
```

<img width="567" height="199" alt="image" src="https://github.com/user-attachments/assets/1102d4ef-bd07-435b-b82a-e2db5b6606b6" />

```
set firewall ipv4 name DMZ-to-LAN rule 21 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 21 description 'RDP jump to fw-mgmt'
set firewall ipv4 name DMZ-to-LAN rule 21 source address '172.16.50.4'
set firewall ipv4 name DMZ-to-LAN rule 21 destination address '172.16.150.3'
set firewall ipv4 name DMZ-to-LAN rule 21 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 21 protocol 'tcp'
```

<img width="563" height="203" alt="image" src="https://github.com/user-attachments/assets/46109da8-9424-4108-9339-e12fd992586b" />


### LAN to MGMT

* On fw-mgmt 
```
set firewall ipv4 name LAN-to-MGMT rule 21 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 21 description 'RDP DMZ to mgmt02'
set firewall ipv4 name LAN-to-MGMT rule 21 source address '172.16.50.3'
set firewall ipv4 name LAN-to-MGMT rule 21 source address '172.16.50.4'
set firewall ipv4 name LAN-to-MGMT rule 21 destination address '172.16.200.11'
set firewall ipv4 name LAN-to-MGMT rule 21 destination port '3389'
set firewall ipv4 name LAN-to-MGMT rule 21 protocol 'tcp'
```

<img width="607" height="195" alt="image" src="https://github.com/user-attachments/assets/26c552d0-7f2c-4076-a221-4c869fd99e84" />


### ssh tings

```

set nat destination rule 30 description 'SSH to NGINX NAT'
set nat destination rule 30 destination port '2222'
set nat destination rule 30 inbound-interface name 'eth0'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation address '172.16.50.3'
set nat destination rule 30 translation port '22'
```
<img width="442" height="227" alt="image" src="https://github.com/user-attachments/assets/3d6e311d-b1dc-4b3f-aa9e-2c164453fddd" />

```
set firewall ipv4 name WAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 30 description 'SSH WAN to nginx'
set firewall ipv4 name WAN-to-DMZ rule 30 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 30 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 30 protocol 'tcp'
```

<img width="562" height="151" alt="image" src="https://github.com/user-attachments/assets/2e9464c8-2399-4341-86a9-bac8d83186e7" />
