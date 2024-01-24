# Lab 00: Routing and Windows

## Mgmt01
- Put it on the LAN adapter and start up the VM. Open a command prompt as admin, and type `sconfig`. Hit 5 if it says automatic, and this should make updates manual. 
- Set the IP address to 10.0.5.10 with a gateway of 10.0.5.2, and the DNS will be the IP of Ad01 which is 10.0.5.5. Hostname should be `mgmt01-firstname` - join it to firstname.local. 