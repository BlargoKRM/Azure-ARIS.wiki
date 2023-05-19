We have an Azure AD domain and wanted to connect ARIS to it and use SSO.

### Prerequisites

* [Azure AD Secure LDAP Setup](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-ldaps)

### Server Steps
1. In the Azure AD Secure LDAP Setup, you should have created a Client Certified file ([here](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-ldaps#export-a-certificate-for-client-computers)). Upload this file to the ARIS vm:

`scp -i $KeyFile.FullName "azure-ad-ds-client.cer" arismaster@aristest.mydomain.com:/home/arismaster`

2. SSH into the ARIS vm
`ssh -i $KeyFile.FullName arismaster@aristest.mydomain.com`

3. Import this cert into the keystore and reboot the server.   
`sudo /home/ARIS10/jre11/bin/keytool -importcert -keystore ./home/ARIS10/jre11/lib/security/cacerts -storepass changeit -file /home/arismaster/azure-ad-ds-client.cer -alias "azureadldap"`   
&nbsp;    
`sudo /home/ARIS10/jre17/bin/keytool -importcert -keystore ./home/ARIS10/jre17/lib/security/cacerts -storepass changeit -file /home/arismaster/azure-ad-ds-client.cer -alias "azureadldap"`     
&nbsp;    
`sudo reboot`   

### ARIS Steps
1. Login to ARIS and navigate to Administration --> Configuration --> User Management

2. Navigate to LDAP --> General Settings & edit to check **Use LDAP** and **Save**

3. Click the **+** to Add an LDAP Server

4. Specify LDAP Settings & Save
- Name: Azure AD Secure LDAP
- Server URL: ldaps://ldaptest.leansc.com:636
- Username: LEANSC\ldapbind
- Password: <Password created for the ldap user>
- Verify Certificated: Unchecked

5. Navigate to LDAP --> Azure AD Secure LDAP (or whatever name you gave it) --> Connection

6. 


