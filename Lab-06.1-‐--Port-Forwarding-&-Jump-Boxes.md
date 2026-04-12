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

* set correct permissions

`sudo chmod 600 /home/champuser/ssh/authorized_keys`

* on rw01, edit the /etc/ssh/sshd_config file

<img width="149" height="84" alt="image" src="https://github.com/user-attachments/assets/5cf90b17-e981-4607-84e4-4bc0040fe71f" />

<img width="218" height="52" alt="image" src="https://github.com/user-attachments/assets/86e6c28f-e6a0-4c7d-9b07-226bbbdee3eb" />

### Open port for jump

* on fw01, make a port forward to jump

```
set nat destination rule 20 description "SSH -> JUMP NAT"
set nat destination rule 20 destination port 22
set nat destination rule 2 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
commit
save
```
<img width="421" height="209" alt="image" src="https://github.com/user-attachments/assets/d15977e9-0ed5-4ad2-aa1b-21251c5c52e4" />

* create rule for WAN-TO-DMZ to allow SSH from WAN into jump

```
set firewall ipv4 name WAN-to-DMZ rule 20 description "Allow SSH from WAN to jump"
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
```

<img width="557" height="181" alt="image" src="https://github.com/user-attachments/assets/d6348a58-4fbc-4e2b-98bf-ca1b79f07257" />

> [!WARNING]
> DO NOT PUT ESTABLISHED/RELATED INTO THIS RULE, IT WILL BLOCK THINGS

* check that established connections are allowed back

<img width="495" height="170" alt="image" src="https://github.com/user-attachments/assets/65faa75d-bd13-4e6a-846f-51632f2d5d07" />


* test on rw01

`ssh -i jump_access_key.pub 10.0.17.124`

<img width="835" height="581" alt="image" src="https://github.com/user-attachments/assets/7da1b4f8-7a0f-4e94-b70f-e6ec1ec7bdd7" />

* thats not working correctly...

* messed up early with the storage of the key on jump. fix by

```
mv /home/champuser/ssh /home/champuser/.ssh
chown -R champuser:champuser /home/champuser/.ssh
chmod 700 /home/champuser/.ssh
chmod 600 /home/champuser/.ssh/authorized_keys
```

* now it works!

<img width="841" height="492" alt="image" src="https://github.com/user-attachments/assets/ca442895-e5e8-4953-adab-609b51d8a251" />


## Create an account for the internal admin

```
adduser nydia-jump
adduser nydia-adm
usermod -aG sudo nydia-adm
```

<img width="604" height="73" alt="image" src="https://github.com/user-attachments/assets/4a42b608-7ebe-427c-a47a-72106040e2c6" />


## Wazuh agent on Jump

* from mgmt01

```
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb
scp wazuh-agent_4.7.5-1_amd64.deb nydia-adm@172.16.50.4:/home/nydia-adm/
```

<img width="1242" height="362" alt="image" src="https://github.com/user-attachments/assets/860b7543-ea44-4b67-87da-1dca3c5bb19c" />


* from jump signed in as nydia-adm

```
sudo dpkg -i wazuh-agent_4.7.5-1_amd64.deb
sudo apt-get install -f
sudo nano /var/ossec/etc/ossec.conf
```

* add our manager address

<img width="301" height="118" alt="image" src="https://github.com/user-attachments/assets/c1f8ae71-79c7-4c50-b573-216249ab5dbc" />

<img width="317" height="120" alt="image" src="https://github.com/user-attachments/assets/188e1b59-ad70-46ec-ad9b-98716403203e" />

```
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

<img width="875" height="208" alt="image" src="https://github.com/user-attachments/assets/da562bd5-0313-4da9-bafa-c1237305aa73" />


* our jump box is now successfully registered with wazuh

<img width="1163" height="624" alt="image" src="https://github.com/user-attachments/assets/91732d25-e07b-422e-baa2-5f7334376803" />

## Network Diagram

<img width="900" height="748" alt="image" src="https://github.com/user-attachments/assets/b279d188-7d5a-46af-8c83-b3f60c7fd923" />
