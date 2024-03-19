# Lab 05: AD GPO & SW Deployment

- First, head into MGMT01. Go into Server Manager -> ADUC, and create a new OU called `Test OU`. Now, go back into Server Manager and launch a Powershell instance on AD01 and enter the following commands:
```
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=miles,DC=local"
Move-ADObject -Identity "CN=WKS01-MILES,CN=Computers,DC=miles,DC=local" -TargetPath "OU=Software Deploy,DC=miles,DC=local"
Move-ADObject -Identity "CN=Miles Cummings,CN=Users,DC=miles,DC=local" -TargetPath "OU=Software Deploy,DC=miles,DC=local"
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=miles,DC=local"
```