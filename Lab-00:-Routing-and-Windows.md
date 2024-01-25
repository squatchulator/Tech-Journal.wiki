# Lab 00: Routing and Windows

## Fw01
- This is a PfSense router which means we can web manage it after initial setup. 
- Before boot, make the first network adapter set to the WAN and the second to our LAN. 
Boot the system up. Make the adapter names em0 and em1 respectively. 
- Set em0 to the network address you were assigned, and the upstream address to 10.0.17.2. Don't use IPv6 or DHCP or anything like that.
- Set em1 to 10.0.5.2
## Wks01
- Network it on the LAN network. 
- Boot it up, and go to accounts and create a new admin user with your name. Log out and delete the champuser.
- Give it the IP 10.0.5.100/24, and gateway/DNS of 10.0.5.2.
- Set the hostname to wks01-firstname
- Go to http://10.0.5.2 to set up the firewall now. 
- Set the hostname to fw01-firstname, domnain to firstname.local, primary DNS to 8.8.8.8, unckeck block RFC1918, and finish. You should be able to ping the internet now.
## Ad01
