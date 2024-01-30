# Project 2: Web Redundancy

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/aa58d78d-fac7-4897-bdba-98214166639b)

## HAProxy Servers
- Both of these guys need to be set on to the OPT network before being booted. 
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
    dhcp4: no
    addresses: [234.3434.3434/24]
    gateway4: 234234.234234./24
    nameservers:
      addresses: [8.8.8.8]
```