# Installation:

`sudo apt-get install curl`

`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

* log into the web interface via https://172.16.200.10 using the credentials that were given

7nb?14y3H.sKdjzcFnV0gVt0WLBj9DCd

<img width="1293" height="654" alt="image" src="https://github.com/user-attachments/assets/97c3e555-dd40-4c50-8567-1eac8d8e4af5" />

* go to the groups screen 

<img width="641" height="409" alt="image" src="https://github.com/user-attachments/assets/54f8dc67-b75c-4d2a-885d-642818441bf4" />

* add a new group called "linux"

<img width="1275" height="317" alt="image" src="https://github.com/user-attachments/assets/31724e70-55df-471b-9be0-b82a187e7118" />

* deploy a new agent with...


              - Redhat/CentoS
              - CentOS 6 or higher (Note, it will work on Rocky)
              - x86_64
              - 172.16.200.10
              - Linux
              - This will give you syntax for a command that you can run on Web01 to install the agent, but first … 
              - Install chkconfig on web01
              - Then run the wazuh provided commands on web01 
              - Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

* Installing chkconfig
```
ssh nydia@172.16.50.3
sudo yum install chkconfig
sudo WAZUH_MANAGER='172.16.150.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

* Commands for install on web01

```
sudo WAZUH_MANAGER='172.16.150.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
```

```
sudo systemctl daemon-reload
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

<img width="1267" height="589" alt="image" src="https://github.com/user-attachments/assets/59c3383b-cfac-4bd2-8d8e-b19e3f53771b" />


* Create a security event by attempting to ssh into web01 with wrong user and failed password

<img width="1275" height="797" alt="image" src="https://github.com/user-attachments/assets/89d034bd-7018-455b-9e1e-7b845578cc2f" />

