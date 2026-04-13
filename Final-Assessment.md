> [!IMPORTANT]
> Scenario: You are interviewing for a solid position, and you have passed the first round. The next round is the technical portion, where you have been given two weeks to complete & upload a recorded demonstration instead of submitting a written submission with screenshots. In order to demonstrate your proficiency, the approximate 15-20-minute recorded demo should present your infrastructure as a client tour, where you illustrate and prove relevant configurations mentioned below.

***

Same Hosts using the same IPs: 

* traveler 
    * ** 10.0.17.24 (WAN/24)**
* edge01 
    * ** eth0 - 10.0.17.124 (WAN/24)**
    * ** eth1 - 172.16.150.2 (LAN/24)**
    * ** eth2 - 172.16.50.2 (DMZ/29)**
* nginx
    * ** 172.16.50.3 (DMZ/29)**
* jump
    * ** 172.16.50.4 (DMZ/29)**
* wks01
    * ** 172.16.150.50 (LAN/24)**
* fw-mgmt
    * ** eth0 - 172.16.150.3 (LAN/24)**
    * ** eth1 - 172.16.200.2 (MGMT/28)**
* mgmt01 (linux)
    * ** 172.16.150.10 (LAN/24)**
* mgmt02 (windows)
    * ** 172.16.200.11 (MGMT/28)**
* wazuh
    * ** 172.16.200.10 (MGMT/28)**


