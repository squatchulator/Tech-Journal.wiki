# Project 2: Web Redundancy

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/aa58d78d-fac7-4897-bdba-98214166639b)

## HAProxy Servers
- Both of these guys need to be set on to the OPT network before being booted. 
- Edit the network with netplan. To do this, edit the file `/etc/netplan/00-installer-config.yaml` with the following:
```
network:
  ethernets:
    ens160:
    dhcp4: false
    addresses: [10.0.6.11(2)/24]
    gateway4: 10.0.6.1
    nameservers:
      addresses: [10.0.6.1]
```
- Once done, save the file and run `sudo netplan try` to test the config. If all works, run `sudo netplan apply`. 