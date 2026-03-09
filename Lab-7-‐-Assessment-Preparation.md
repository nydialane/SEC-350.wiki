SOME OF MY DEVICES ARE BEING BLOWN UP!

* rw01
* fw01
* web01


## fw01 configuration Backup

* add the info to a file on fw01

```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > /config/fw01-config-preassessment.txt
commit
save
```

* on mgmt01

`scp nydia@172.16.150.2:/config/fw01-config-preassessment.txt .`


The final config file can be found here:

[fw01-config-preassessment.txt](https://github.com/nydialane/SEC-350/blob/main/fw01-config-preassessment.txt)
