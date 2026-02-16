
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






