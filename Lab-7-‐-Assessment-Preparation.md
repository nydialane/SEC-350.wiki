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

* add temporary rule for software downloads

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.4
```