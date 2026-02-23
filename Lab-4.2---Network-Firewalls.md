# Task 1

## Configuring fw01:

```
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
commit save
```
# Task 2

## Creating default drop and log rules across fw01

### WAN and DMZ firewalls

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
commit
save
```

* From rw01 try to connect to web01 - it should fail

<img width="471" height="107" alt="image" src="https://github.com/user-attachments/assets/3a903527-0dac-4a7e-b8e3-7c44229c33a8" />

* On fw01, monitor your firewall logs

`tail -f /var/log/messages | grep WAN `

* attempt to connect on rw01 to web01 again and view the logs

* information in the logs 

           - That the default drop rule for WAN-TO-DMZ via eth0 was invoked
           - The source ip is rw01
           - The destination ip is web01
           - The protocol is ICMP
                      - Tip: Type and Code = Key ICMP elements

<img width="752" height="63" alt="image" src="https://github.com/user-attachments/assets/ea02c5dc-e70f-4c4d-8385-f2a08992bdd0" />

## Allow http inbound

* append rule 10 to the WAN-to-DMZ firewall

```
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'Allow HTTP to web01'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
commit
save
```

<img width="737" height="211" alt="image" src="https://github.com/user-attachments/assets/9e74a666-4345-4e31-8da1-168af296eeae" />

* Try to connect via http, the connection should still fail

<img width="352" height="56" alt="image" src="https://github.com/user-attachments/assets/3e4fd636-5fdd-44b9-8866-7dc4930cb87b" />

## Allowing established connections back out again

```
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established/related from WAN'
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
commit
save
``` 

## DMZ and LAN Traffic Firewalls

```
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-LAN default-log 
set firewall ipv4 name LAN-to-DMZ default-log

set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ 

# assign to zones

set firewall zone LAN from DMZ firewall name DMZ-to-LAN 
set firewall zone DMZ from LAN firewall name LAN-to-DMZ

```

## Allow Wazuh agent communications

```
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazuh agent communications"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
```

<img width="557" height="133" alt="image" src="https://github.com/user-attachments/assets/760ef0e0-b622-48fa-9b0d-49bc2aa17d94" />


## Allowing established Wazuh traffic back


```
set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow packets back from Wazuh to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
```

<img width="554" height="112" alt="image" src="https://github.com/user-attachments/assets/065024c6-aadd-4dbc-8cd5-183c4373159b" />

## Configure LAN-TO-WAN Firewall


```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log 
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 description "Allow LAN to WAN all connections"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
```

<img width="476" height="117" alt="image" src="https://github.com/user-attachments/assets/f5a75519-31b7-4c64-b428-8b1fb4e9768e" />

## Configure WAN-to-LAN Firewall

```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log 
set firewall zone LAN from WAN firewall name LAN-to-WAN
set firewall ipv4 name WAN-to-LAN rule 1 description "Allow coming back from WAN to LAN"
set firewall ipv4 name LAN-to-WAN rule 1 action accept
set firewall ipv4 name LAN-to-WAN rule 1 state established
set firewall ipv4 name LAN-to-WAN rule 1 state related
```

## Configure LAN to DMZ Firewall

```
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow port 80 from LAN to web01"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
```
<img width="553" height="102" alt="image" src="https://github.com/user-attachments/assets/3de5e8f8-30cc-4f13-95cd-05ed8e90574f" />

```
set firewall ipv4 name LAN-to-DMZ rule 21 description "Allow port 22 from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 21 action accept
set firewall ipv4 name LAN-to-DMZ rule 21 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 21 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 21 protocol tcp
```

<img width="555" height="148" alt="image" src="https://github.com/user-attachments/assets/599a5af0-6bf2-42f3-81bf-a95557b9f7c7" />


## DMZ to LAN Firewall

```
set firewall ipv4 name DMZ-to-LAN rule 1 description "Allow traffic back from DMZ to LAN"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN rule 1 state related
```

<img width="542" height="83" alt="image" src="https://github.com/user-attachments/assets/bc44bf35-3be7-4ab6-a390-4753ff01af2d" />

*  ssh into web01 from using the username testwazuhafterfirewall until the session is closed by web01. This is what the related security event in wazuh, after fw1 was configured, should look like:

<img width="1264" height="744" alt="image" src="https://github.com/user-attachments/assets/1d5f872a-fe6a-45dc-95f5-fdc6e1aa4758" />

## Configuring fw-mgmt

### LAN-to-MGMT

* zones and interfaces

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

<img width="607" height="147" alt="image" src="https://github.com/user-attachments/assets/b93b6b38-7d09-47ea-aa45-7f2f1bacb869" />

* allow 443/tcp from mgmt01 to wazuh

```
set firewall ipv4 name LAN-to-MGMT rule 20 description "Allow 443/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
```

<img width="610" height="199" alt="image" src="https://github.com/user-attachments/assets/f75e5d5e-7f8c-4a35-ad7b-aca28a7991ec" />


* allow 22/tcp from mgmt01 to wazuh

```
set firewall ipv4 name LAN-to-MGMT rule 30 description "Allow 22/tcp from mgmt01 to wazuh"
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
```

<img width="601" height="200" alt="image" src="https://github.com/user-attachments/assets/a60a84a1-3ba7-4fdc-93db-21bb1aa06c84" />


* allow established traffic back through related firewall

```
set firewall ipv4 name LAN-to-MGMT rule 1 description "Allow any established traffic ack through from LAN to MGMT"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name LAN-to-MGMT rule 1 state related
```

<img width="638" height="101" alt="image" src="https://github.com/user-attachments/assets/7e1218d9-334b-4a73-b4f6-3316b1457dcf" />


### MGMT-to-LAN

* allows initiation from MGMT any connection to the LAN

```
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow MGMT to LAN all connections"
set firewall ipv4 name  MGMT-to-LAN rule 10 action accept
```

<img width="597" height="64" alt="image" src="https://github.com/user-attachments/assets/481adc21-b30c-4a46-aad4-c980c43c9e9f" />


* allows initiation from MGMT any connection to the DMZ

```
set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow MGMT to DMZ all connections"
set firewall ipv4 name  MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'
```

<img width="596" height="113" alt="image" src="https://github.com/user-attachments/assets/33014a5b-1d62-4c17-954f-749143c0e4b6" />


* allow established traffic back through related firewall

```
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow any established traffic back through from MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
set firewall ipv4 name MGMT-to-LAN rule 1 state related
```

<img width="645" height="95" alt="image" src="https://github.com/user-attachments/assets/ef982f8b-7777-4100-9c46-0bf2670877dc" />

### Testing

If you do this right, you should be able to connect from mgmt02 to the DMZ like so:

* wget to web01

<img width="740" height="388" alt="image" src="https://github.com/user-attachments/assets/ee2da8ea-f82c-44a2-a198-f150f2dd5748" />

* ping to mgmt01

<img width="414" height="164" alt="image" src="https://github.com/user-attachments/assets/94e9dd11-6028-49c7-a135-2b7977ab081f" />





