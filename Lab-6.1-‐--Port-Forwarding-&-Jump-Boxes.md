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
set nat destination rule 10 description "HTTP -> WEB01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

<img width="436" height="234" alt="image" src="https://github.com/user-attachments/assets/165fc94d-f29b-45c1-a7c6-1c3c461d59dd" />

* curl to fw01's eth0 interface's IP address on rw01

`curl http://10.0.17.124`

<img width="349" height="95" alt="image" src="https://github.com/user-attachments/assets/156fbcf3-0f35-4207-9071-27bff479399f" />

## The Jump Box

* add jump to DMZ on interface

<img width="1030" height="396" alt="image" src="https://github.com/user-attachments/assets/62ca360b-af87-402c-8cbd-d82b094059a2" />

* create new user 

`sudo adduser nydia`

* set hostname

`sudo hostnamectl set-hostname jump-nydia`

`sudo vi /etc/hosts`

<img width="186" height="50" alt="image" src="https://github.com/user-attachments/assets/b98c6b07-6b8c-4158-9b4a-27eddbcee975" />

* set IP via netplan

`sudo vi /etc/netplan/50-cloud-init.yaml`

<img width="260" height="225" alt="image" src="https://github.com/user-attachments/assets/fc0210e6-e6d6-4e14-994f-25dfe800a6c0" />

`sudo netplan apply`

* check set up

<img width="809" height="325" alt="image" src="https://github.com/user-attachments/assets/9dd63edc-fc13-40df-a97d-9d5c1ce4d9e0" />

## Firewalls and SSH

* make sure all devices on the DMZ can be accessed via SSH from mgmt01

* Make sure that fw01 is only listening for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0)

`set service ssh listen-address 172.16.150.2`

## Key Generation on rw01

* make a directory

`mkdir keys`

* generate key

`ssh-keygen -t ed25519 -f ~/keys/jump_access_key -C "rw01-to-jump access key"`

* add to ssh-agent

```
eval "$(ssh-agent -s)"
ssh-add jump_access_key
```

<img width="406" height="83" alt="image" src="https://github.com/user-attachments/assets/8a241b10-cf3d-40cf-b992-9a1f6ce3f95f" />


## Passwordless User on jump

* how to make passwordless user 

* from chrome remote desktop connection on MGMT

*ssh into rw01

`ssh champuser@10.0.17.24`

`cat jump_access_key.pub`

* copy everything and exit ssh session

* ssh into jump box

`ssh champuser@172.16.50.4`

`mkdir ssh`

`nano authorized_keys`

* paste the results of the cat from before

<img width="1056" height="45" alt="image" src="https://github.com/user-attachments/assets/03ecc455-f53f-4310-b155-7b37c0a22624" />
