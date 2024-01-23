# Project 1: Network Redundancy
> 
## Network
![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/3d2ccb99-a10f-41b6-9248-6d49352cb321)



1. Update net adapters + boot VMs
2. VyOS
  - IP Addresses
  - Hostname
  - DNS + DNS Forwarding
  - Default Route
  - NAT (so LAN can get out)
  - Port Forwarding (80 + 22 to web01)
3. Workstations
  - IP addresses
  - Hostnames
4. Web Server - Apache
5. SSH MFA on Web01 (Google Auth)

VyOS1 Commands
```
configure
set system host-name vyos1-miles
set interfaces ethernet eth0 description SEC440-WAN
set interfaces ethernet eth1 description MILES-LAN
set interfaces ethernet eth2 description MILES-OPT
set interfaces ethernet eth0 address 10.0.17.12/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth2 address 10.0.6.2/24
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save

```
VyOS2 Commands
```
configure
set system host-name vyos2-miles
set interfaces ethernet eth0 description SEC440-WAN
set interfaces ethernet eth1 description MILES-LAN
set interfaces ethernet eth2 description MILES-OPT
set interfaces ethernet eth0 address 10.0.17.72/24
set interfaces ethernet eth1 address 10.0.5.3/24
set interfaces ethernet eth2 address 10.0.6.6/24
set nat source rule 10 description 'NAT from LAN to WAN'
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```
