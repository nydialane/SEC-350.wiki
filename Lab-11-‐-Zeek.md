> [!NOTE]
> Your company wants to be able to monitor the network traffic that goes into the DMZ and detect threats. Therefore, they assigned you the task of installing and configuring Zeek to be used for network monitoring and threat hunting.

***

### MGMT01 will be turned into Zeek

***

# Downloading and Installing Zeek

* Before starting your mgmt01 VM- add a second network adapter. One adapter should be assigned to the MGMT segment and the other should be assigned to the DMZ segment.

* Connection to the DMZ (net1/ens19) using the IP Address 172.16.50.6

<img width="408" height="122" alt="image" src="https://github.com/user-attachments/assets/24104833-2a5a-4a17-a79a-f9ff16885855" />

* Connection to the MGMT (net0/ens18) using the IP Address 172.16.200.13

<img width="384" height="117" alt="image" src="https://github.com/user-attachments/assets/b84e90ec-5fcf-4fa9-a049-318c1390320f" />

* Change your system's host name, call it zeek-yourname

<img width="381" height="228" alt="image" src="https://github.com/user-attachments/assets/2a7d4b14-3bc8-4844-929c-4c14d659c1c0" />

* I had to remove a default route to get this to work! on mgmt01:

```
sudo ip route del 172.16.50.0/29 via 172.16.150.2 dev ens18
```

* DMZ-to-WAN rule for zeek to access internet

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "temp rule for internet on zeek"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
```

## DNS and Firewall

* Create a DNS entry pointing to Zeek’s management ip address

* on mgmt02

<img width="396" height="307" alt="image" src="https://github.com/user-attachments/assets/54312c25-2687-4dc9-b912-55ae8d2337d7" />

* continue with defaults -> 172.16.200.x -> continue with defaults

<img width="494" height="319" alt="image" src="https://github.com/user-attachments/assets/9e459aee-70a8-46ce-9e4b-20e650da3ca2" />

* new DNS entry

<img width="348" height="306" alt="image" src="https://github.com/user-attachments/assets/586be48c-ebb7-4a7c-acf4-47db7c2c2cf9" />

<img width="340" height="248" alt="image" src="https://github.com/user-attachments/assets/29884af9-b056-435b-bf2e-27fe39404fb8" />

* on edge01 - Create a DMZ-to-WAN firewall rule that allows UDP 123 for all DMZ hosts (network time protocol)

```
set firewall ipv4 name DMZ-to-WAN rule 40 description "Allow UDP port 123"
set firewall ipv4 name DMZ-to-WAN rule 40 action accept
set firewall ipv4 name DMZ-to-WAN rule 40 destination port 123
set firewall ipv4 name DMZ-to-WAN rule 40 protocol tcp
```

<img width="565" height="130" alt="image" src="https://github.com/user-attachments/assets/1c12ac44-bcaf-48b3-bc9d-d3ddec84e7ca" />

## NTP

* Install the ntp apt package and configure the service to start on boot, then start it.

* on mgmt01/zeek

```
sudo apt install ntp
sudo systemctl start ntp
sudo systemctl enable ntp 
sudo systemctl status ntp
ntpq -p
```

<img width="564" height="382" alt="image" src="https://github.com/user-attachments/assets/e367afbf-59e8-48d1-b394-5440cd920c8e" />


## Installing Zeek

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null

sudo apt update
sudo apt install zeek
```

* choose local

<img width="568" height="432" alt="image" src="https://github.com/user-attachments/assets/cdda36ac-95ca-49e8-99bc-0218f014ff79" />

## node.cfg

* Rename node.cfg and edit it to add the information

```
sudo mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig
sudo touch /opt/zeek/etc/node.cfg
sudo nano /opt/zeek/etc/node.cfg
```

```
#SEC350
[logger]
type=logger
host=zeek-nydia
#
[manager]
type=manager
host=zeek-nydia
#
[proxy-1]
type=proxy
host=zeek-nydia
#
[worker-1]
type=worker
host=zeek-nydia
interface=ens18
#
[worker-2]
type=worker
host=zeek-nydia
interface=ens19
```

## networks.cfg

* also edit this file-

```
sudo nano /opt/zeek/etc/networks.cfg
```

<img width="580" height="258" alt="image" src="https://github.com/user-attachments/assets/fbbb24be-3579-4342-80ce-27e0e141c237" />


## json logging and log rotation

* Zeek logs in a pipe delimited format which is kind of hard to read and even harder to parse.  We can change this default by modifying the local.zeek file.


* add a part to the end of /opt/zeek/share/zeek/site/local.zeek file

```
sudo nano /opt/zeek/share/zeek/site/local.zeek
```

<img width="632" height="681" alt="image" src="https://github.com/user-attachments/assets/9ed05379-3b56-41c0-a9c5-1ab4e38668c4" />

* Adjust the log rotation value in /opt/zeek/etc/zeekctl.cfg so that to rotates every 86400 seconds (once a day)

```
sudo nano /opt/zeek/etc/zeekctl.cfg
```

<img width="583" height="675" alt="image" src="https://github.com/user-attachments/assets/d4d127f2-3b85-4ead-a6f9-e9b308de31bc" />


## Adjusting root's PATH

*  add /opt/zeek/bin to root's path and then confirm it is there

```
sudo su
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
source /root/.profile
echo $PATH
```

<img width="807" height="83" alt="image" src="https://github.com/user-attachments/assets/6b622a22-2069-4586-b00c-d0be56166617" />

*  how to use zeekctl to "deploy" a new configuration

```
zeekctl
deploy
status
```

<img width="520" height="521" alt="image" src="https://github.com/user-attachments/assets/e2e779b6-108e-4a21-b43c-2075f223537a" />

# Zeek Local Logs

*  start a capture on edge01

```
timeout 60 tcpdump -i eth1 -w /tmp/dns_capture.pcap port 53
```

* make some noise - on wks01 browse to a site and do a nslookup of some others

<img width="1004" height="766" alt="image" src="https://github.com/user-attachments/assets/f5d5d685-35b0-4817-b371-f084d4754d39" />

* Make sure to let the packet capture time out naturally. If not, it will corrupt the file

* send the packet capture from edge01 to mgmt01/zeek

* i have to clear the default route again `sudo ip route del 172.16.50.0/29 via 172.16.150.2 dev ens18`

```
scp /tmp/dns_capture.pcap nydia@172.16.50.6:/home/nydia/dns_capture.pcap
```

*  process the pcap on mgmt01/zeek

```
/opt/zeek/bin/zeek -C -r /home/nydia/dns_capture.pcap policy/tuning/json-logs.zeek
```

* cat dns.log to find information

* i couldn't get it to display wks01 IP - but you can clearly see the address i searched

<img width="1269" height="64" alt="image" src="https://github.com/user-attachments/assets/311bd704-44db-4d00-8177-abfcc3829b66" />

* start a http capture on edge01

```
timeout 60 tcpdump -i eth1 -w /tmp/http_capture.pcap port 80
```

* view a few different pages on wks01 

* send it to mgmt01/zeek

```
scp /tmp/http_capture.pcap nydia@172.16.50.6:/home/nydia/http_capture.pcap
```

*  process the pcap on mgmt01/zeek

```
/opt/zeek/bin/zeek -C -r /home/nydia/http_capture.pcap policy/tuning/json-logs.zeek
```

<img width="1271" height="80" alt="image" src="https://github.com/user-attachments/assets/8a726e82-8811-405d-b8bb-98cbf8e3903b" />

## Traveler

* start a capture on edge01

```
timeout 60 tcpdump -i eth0 -w /tmp/traveler_capture.pcap
```

* on traveler:
     * Browse to nginx (http)
     * SSH to jump (10.0.17.124)
     * RDP to wks01

<img width="1026" height="764" alt="image" src="https://github.com/user-attachments/assets/8bdc8727-3145-4a25-9ad7-222da6bffaa0" />

* these didn't all work but it still generated logs

* send it to mgmt01/zeek

```
scp /tmp/traveler_capture.pcap nydia@172.16.50.6:/home/nydia/http_capture.pcap
```

*  process the pcap on mgmt01/zeek

```
/opt/zeek/bin/zeek -C -r /home/nydia/traveler_capture.pcap policy/tuning/json-logs.zeek
```

* cat the http file for nginx server

<img width="1275" height="244" alt="image" src="https://github.com/user-attachments/assets/ca048fbe-e45e-4ab3-a49b-ca8323fa5cfe" />

* cat ssh.log

<img width="1271" height="70" alt="image" src="https://github.com/user-attachments/assets/65afa21b-928b-41f6-ab2f-81bb0844f804" />

* i could not get RDP working xOx



### Reflection

I really disliked this lab. The log transfer is so messy and would work occasionally even when I did the same exact thing. I couldn't get RDP to work on traveler :(




