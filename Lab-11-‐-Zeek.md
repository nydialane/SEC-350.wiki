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


* DMZ-to-WAN rule for zeek to access internet

```
set firewall ipv4 name DMZ-to-WAN rule 999 description "temp rule for internet on zeek"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
```

