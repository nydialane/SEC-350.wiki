# Network Diagram

<img width="588" height="273" alt="image" src="https://github.com/user-attachments/assets/62c40866-a714-479d-9a58-0052c77ac902" />


## How to change a VyOS password

`configure`

`set system login user [username] authentication plaintext-password [password]`

`commit`

`save`

## How to use ssh keybased authentication

From MGMT01 -> LOG01

<img width="558" height="437" alt="image" src="https://github.com/user-attachments/assets/1fc3637b-e9a5-4094-a9d1-a2dac3f501cb" />

NAT source rule from LAN to WAN:


<img width="563" height="222" alt="image" src="https://github.com/user-attachments/assets/eaf4563f-f150-4380-a00b-e1d2b815e572" />

Set a new listening address and allowed IP with LAN:

`configure`

`set service dns forwarding listen-address 172.16.150.3`

`set service dns forwarding allow-from 172.16.150.0/24`

`commit`

`save`

Add new admin user:

`configure`

`set system login user nydia full-name "Nydia"`

`set system login user nydia authentication plaintext-password <password>`

`commit `

`save`

## Set up remote desktop:

* Login into chrome on the VM 

* Still on Ubuntu machine (and Google Browser), go to https://remotedesktop.google.com/headlessLinks to an external site., Download .deb file for debian (still on Ubuntu machine)

* Now, using the host computer (lab computer), navigate to https://remotedesktop.google.com/headless

* Begin -> Next -> Authorize

* Transfer the Debian command to Ubuntu by emailing it to yourself. 

* Log out of VM and access via chrome remote.

***

Comment out these sections of rsyslog.conf:

<img width="468" height="145" alt="image" src="https://github.com/user-attachments/assets/0d57fda5-c482-4e0a-bf0d-d968901ce01f" />

Set DNS listening address on 172.16.50.2:

<img width="556" height="132" alt="image" src="https://github.com/user-attachments/assets/cc3cac07-676e-4bf3-91b4-a0850e651c26" />

<img width="389" height="139" alt="image" src="https://github.com/user-attachments/assets/7374e08d-9c2e-4a70-91da-2720861a79fa" />

Sudo yum install wget

## Custom rsyslog drop-in file:

<img width="567" height="214" alt="image" src="https://github.com/user-attachments/assets/b8a029c1-5d09-49bf-b340-5bd726b353cd" />

Send a logger test from web01 to log01:

<img width="542" height="17" alt="image" src="https://github.com/user-attachments/assets/24b78468-a5f7-4825-8ec6-2f46e279c009" />

<img width="562" height="144" alt="image" src="https://github.com/user-attachments/assets/2136cb8f-a3d2-411f-a247-8093d203d5fd" />

On web01  /etc/rsyslog.d/sec350.conf:

<img width="193" height="50" alt="image" src="https://github.com/user-attachments/assets/13eec74c-7e71-4740-acf2-ab84ee6187cb" />

On mgmt:

<img width="733" height="94" alt="image" src="https://github.com/user-attachments/assets/971f1837-cd8a-43f0-9626-0c9629e47c73" />



On mgmt01  /etc/rsyslog.d/sec350.conf:


<img width="193" height="50" alt="image" src="https://github.com/user-attachments/assets/2be4b84b-7410-48cf-9454-7e9684996887" />

On rw:

<img width="558" height="131" alt="image" src="https://github.com/user-attachments/assets/8da9b640-3139-4ba1-a093-d45487c20b7d" />


Failed logins shown in the log01 logs

<img width="726" height="339" alt="image" src="https://github.com/user-attachments/assets/d8f10fe9-905a-419f-87db-4b4d3c6ad668" />

the tree structure of log01 /var/log/remote-syslog directory 

<img width="469" height="291" alt="image" src="https://github.com/user-attachments/assets/3beffb2e-8abb-4093-87e1-cea92a74f50d" />

Contents of failed login from fw01

<img width="735" height="231" alt="image" src="https://github.com/user-attachments/assets/bcd2763e-9ca5-4d0c-acab-be9d710aafa2" />
