## Milestone 4: vCenter AD, PowerCLI, and Linked Clones

## 4.1: Active Directory LDAPs SSO Provider
### Install AD Certificate Authority + Tools
- First, open up dc1 and open a new administrator powershell window. Enter the following commands (they can all be entered on one line):
```
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -Credential (Get-Credential)
  -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider"
  -KeyLength 2048 -HashAlgorithmName SHA512
  -ValidityPeriod Years -ValidityPeriodUnits 5
  -CACommonName "miles-local-CA"
```
- Assuming this all works, you should be able to see a new tab on the left in Server Manager for ADCS. 

### SSO in vCenter
- Open up xUbuntu-wan and navigate to your vCenter homepage. Hit the burger menu and go to administration, and head to Single Sign On -> Configuration. Hit Join AD, and enter your domain name (firstname.local) and -adm creds. To reboot, go to Deployment -> System Configuration -> Select the node and click Reboot Node.

### OU Creation
- While vCenter reboots, open dc1 up again and go to ADDS (Users and Computers), select firstname.local, and right-click New -> Organizational Unit - name it 480. Within 480, create another OU called Accounts. Under this OU, create ANOTHER OU called ServiceAccounts. Finally, create a new user in here named vcenterldap. Create a good password and set it to never expire. Should look something like the following:

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/4bb809cf-014a-4a38-8709-7ad1ae3bc27f)


- Open up a terminal in xubuntu-wan and run the following command, rebooting dc1 when it finishes running:
```
openssl s_client -connect dc1-miles:636 -showcerts
```
- Once the reboot completes, enter the following command to see the cert:
```
openssl s_client -connect dc1-miles.miles.local:636 -showcerts
```
- Copy the cert file to a new file called ca.crt and save it on xubuntu-wan somewhere.


- Now that dc1 has rebooted, open ADUC again and move your named OU admin (-adm account) into the Accounts OU. Create a new group under Accounts as well named vcenter-firstname, and make your -adm account a member of it.


### Secondary SSO Provider
- Head back into vCenter. Go to Administration -> Single Sign On -> Configuration again, and add a new identity provider in Identity Sources. Set it to AD over LDAP, and fill it out similarly to the following (SET AS DEFAULT WHEN YOU'RE DONE!):
![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/3c7557e6-0a23-4998-a0d2-91757570b3b9)

- Make sure to grab your .crt file at the bottom! Save and go to Users and Groups under Single Sign On, go to Groups -> Administrators and add the vcenter-admins group:

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/93b72eb6-0d08-4c1e-bc60-76b2a5ccb259)

- Reboot the node again, and you should now be able to sign in as miles.cummings-adm@miles.local!
## 4.2: Powershell, PowerCLI, and Our First Clone
## 4.3: Ubuntu Server Base VM and Linked Clone