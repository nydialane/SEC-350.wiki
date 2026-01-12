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

<img width="569" height="262" alt="{D2B61005-0BE7-4AB6-92C8-FB597E9E29D8}" src="https://github.com/user-attachments/assets/0ed81b96-3996-4787-a0e3-dd0cd8e930c3" />
