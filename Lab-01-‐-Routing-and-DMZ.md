## Configuring rw01 

* Make sure the system is on the correct network (WAN)

<img width="615" height="243" alt="{EB846FBE-C2DA-49D1-8233-28B21C69FC3A}" src="https://github.com/user-attachments/assets/dd82105b-bdee-4bb2-b262-a109844eceed" />

1. Secure your champuser default account by changing the password

`passwd`

2. Add a new sudo user called yourname

`sudo adduser nydia`

`sudo usermod -aG sudo nydia`

3. Set your hostname

`sudo hostnamectl set-hostname rw01-nydia`

4. Make sure you have a static ip that matches the one in the IP assignments spreadsheet.

'ip a'

<img width="568" height="244" alt="image" src="https://github.com/user-attachments/assets/576deb04-7e1a-496a-bc52-4f4f6df67fdd" />

## Configuring fw01 

* Configure network settings in Proxmox

<img width="915" height="339" alt="image" src="https://github.com/user-attachments/assets/4e13a555-ad09-4a14-8011-f4c911ee0783" />

net0 - WAN

net1 - LAN

net2 - DMZ
