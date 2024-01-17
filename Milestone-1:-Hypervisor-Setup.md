# Milestone 1: Hypervisor Setup

## Installation
- In order to get started, navigate to the IP address (IPMI) and enter the credentials sent by the instructor to login. Go to Remote Control -> IKVM/HTML5 to remotely access the server.
- Install Rufus and install a new copy of ESXi8 to the USB. Plug it into the server, and reboot the server. While it boots, press F11 in order to access the boot menu.
- Once in the boot menu, select the UEFI drive and wait for the installer to load.
- Let it scan for devices, and install ESXi to the largest available drive.
- Select the language you want to install with, and enter a new root password for the hypervisor install. 
- Navigate through the rest of the prompts and take note of warnings that appear, and install ESXi.
## Configuration
- After rebooting and removing the boot media, press F2 and enter your root credentials we just created in order to configure the installation.
- First, go to "Configure Management Network". Select Network Adapters, de-select the default one and connect the one that says "Connected". 
- Back out, and go to IPv4 Configuration. Disable dynamic IPv4 addresses, and enable static IPv4. Enter the networking information.
- Now, go to DNS Configuration and disable automatic DNS servers again. Enter DNS server information.
- Restart and test the network now. You should get OK messages for each ping that appears.
- By this point, you should be able to navigate to the VSphere IP in a web browser and log in with your root credentials to access the ESXi web interface.
## 
- Navigate on the left to Storage and click datastore1. Rename the datastore to datastore1-super(your_number)
- Create a new datastore as well. Create a new VMFS datastore, name it datastore2-super(your_number) and select the drive, set it to use the full disk on VMFS 6, and click create.
- Navigate to the new datastore, and go to Datastore browser. Create a new directory called isos. Click "Upload" and select the xubuntu and pfSense isos to upload them.
- Back out and go to Host -> Actions -> Services and enable Secure Shell (SSH). 
- You should now be able to ping the hostname super5. You can do ssh using this hostname as well. 
