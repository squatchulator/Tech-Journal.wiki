# Milestone 9: Blue.local

- Firsts steps here are to make two new sysprepped VMs, one with Windows Server Core 2019 and one with Windows 10 LTSC. 
  - For the Windows 10 one, leaving things as defaults is fine because it really doesn't need to do much. 
  - For the Server Core one, give it a little more juice. MAKE SURE TO THIN PROVISION THESE. Update it and do all that fun stuff first too. You might need to manually set an alternate DNS server to do anything internet-related though.
  - Make sure to install VMWare tools before sysprepping as well. Sysprepping can be done with:
```
powershell (only need to run this first on Server Core)
# Run in Admin window on Windows 10, and set execution policy
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -o windows-prep.ps1
Unblock-File windows-prep.ps1
./windows-prep.ps1
```
  - To get VMWare tools on Server Core, mount it and run:
```
D:\setup.exe /v "/qn REBOOT=R"
```
- Take snapshots named "Base" as well for both.

- Once this is all done (and it will take a long time), run your 480-utils to make a linked clone of the Server Core base image named `dc-blue1`. This is gonna be our domain controller for Blue!
- Also start the VM up using your script once it's made. 
- Add a new function to the script called `Set-StaticIP` which will do exactly what you think it'll do. We want to set our DC's IP to be static (10.0.5.5). The new function can look something like this:
```
function Set-StaticIP {
    param(
        [string] $vmName
    )

    $password = Read-Host "Passowrd for deployer user: " -AsSecureString
    $ipAddress = Read-Host "Enter the IP address"
    $subnetMask = Read-Host "Enter the subnet mask"
    $dnsPrimary = Read-Host "Enter the primary DNS server"
    $dnsAlternate = Read-Host "Enter the alternate DNS server"
    $gateway = Read-Host "Enter the default gateway"

    # Got some help from David on this one, apparently WSMan is required for this and we didn't have access to those libraries.
    # At this point, after figuring out the basic auth issue later on, I could probably replace this with the solution in
    # the lab, but this works well so I am going to leave it as it doesn't require additional configuration. 
    # A working solution he showed me is to use the Invoke-VMScript function rather than Invoke-Command to pass commands.
    $setAddr = "netsh interface ipv4 set address Ethernet0 static $ipAddress $subnetMask $gateway"
    $setDnsP = "netsh interface ipv4 add dnsserver Ethernet0 address=$dnsPrimary index=1"
    $setDnsA = "netsh interface ipv4 add dnsserver Ethernet0 address=$dnsAlternate index=2"

    
    Invoke-VMScript -ScriptText $setAddr -VM $vmName -GuestUser deployer -GuestPassword $password
    Invoke-VMScript -ScriptText $setDnsP -VM $vmName -GuestUser deployer -GuestPassword $password
    Invoke-VMScript -ScriptText $setDnsA -VM $vmName -GuestUser deployer -GuestPassword $password
}
```
- It will set the default gatway, the subnet mask, and the appropriate DNS server for this VM. 

- Now, we need to create some new Ansible files. 
- Some actions first need to be run on the Windows server in order to get the playbook running. Thanks to [this](https://groups.google.com/g/ansible-project/c/vjNV8iRt2Bs?pli=1) forum post, I was able to diagnose an issue in which WinRM would refuse authentication if unless it was encrypted. To allow Ansible WinRM basic authentication, run the following in Powershell on DC-blue1:
```
Set-Item -Path WSMan:\localhost\Service\Auth\Basic -Value $true
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
Set-ExecutionPolicy Unrestricted
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
```