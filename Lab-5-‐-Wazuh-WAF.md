# Adding software to web01

## WAN-to-DMZ

on fw01:

 * allow established connections from DMZ to WAN

```
set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow traffic back from DMZ to WAN"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
set firewall ipv4 name WAN-to-DMZ rule 1 state related
```

* temporary rule for software updates

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "Temp rule for software updates"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```

## mod_security

* ssh from mgmt01 -> web01

` sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y `

* on fw 

```
delete firewall ipv4 name DMZ-to-WAN rule 999
commit
save
show firewall ipv4 name DMZ-to-WAN
```

* on web01

```
sudo systemctl restart httpd
sudo httpd -M | grep security2
```


