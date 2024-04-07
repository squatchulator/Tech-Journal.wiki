# Milestone 9: Blue.local

- Firsts steps here are to make two new sysprepped VMs, one with Windows Server Core 2019 and one with Windows 10 LTSC. 
  - For the Windows 10 one, leaving things as defaults is fine because it really doesn't need to do much. 
  - For the Server Core one, give it a little more juice. MAKE SURE TO THIN PROVISION THESE.
  - Make sure to install VMWare tools before sysprepping as well. Sysprepping can be done with:
```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -o windows-prep.ps1
Unblock-File windows-prep.ps1
./windows-prep.ps1
```