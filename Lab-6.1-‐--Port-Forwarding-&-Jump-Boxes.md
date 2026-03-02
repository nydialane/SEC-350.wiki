## remove static route from rw01

`sudo ip route del 172.16.50.0/29`

<img width="529" height="215" alt="image" src="https://github.com/user-attachments/assets/a7250902-0458-4866-87b8-4090e0d6fd28" />


## Port Forwarding

* on fw01...

* add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01

    * The destination port refers to the port received by eth0 on fw1

    * The inbound interface is eth0/WAN

     * The address received is "translated" and forwarded to web01 port 80


```
set nat destination rule 10 description "HTTP -> WEB01 NAT"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

