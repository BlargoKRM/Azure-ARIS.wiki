We have an Azure AD domain and wanted to connect ARIS to it for user administration. 

### Prerequisites

* [Azure AD Secure LDAP Setup](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-ldaps)

### Server Steps
1. In the Azure AD Secure LDAP Setup, you should have created a Client Certified file ([here](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-ldaps#export-a-certificate-for-client-computers)). Upload this file to the ARIS vm:   
`scp -i $KeyFile.FullName "azure-ad-ds-client.cer" arismaster@aristest.mydomain.com:/home/arismaster`

2. SSH into the ARIS vm:   
`ssh -i $KeyFile.FullName arismaster@aristest.mydomain.com`

3. Import this cert into the keystore and reboot the server.   
`sudo /home/ARIS10/jre11/bin/keytool -importcert -keystore ./home/ARIS10/jre11/lib/security/cacerts -storepass changeit -file /home/arismaster/azure-ad-ds-client.cer -alias "azureadldap"`   
&nbsp;    
`sudo /home/ARIS10/jre17/bin/keytool -importcert -keystore ./home/ARIS10/jre17/lib/security/cacerts -storepass changeit -file /home/arismaster/azure-ad-ds-client.cer -alias "azureadldap"`     
&nbsp;    
`sudo reboot`   

4. Wait a while for the server to reboot, ARIS services to load, then continue on.   
_Note: I am having an issue with the RedHat saving the [iptables rules as documented here](https://github.com/BlargoKRM/Azure-ARIS/wiki/Configure-Web-Access) so I have to run them after a reboot. Future troubleshooting..._

### ARIS Setup Steps
1. Login to ARIS and navigate to Administration --> Configuration --> User Management

2. Navigate to LDAP --> General Settings & edit to check **Use LDAP** and **Save**

3. Click the **+** to Add an LDAP Server

4. Specify LDAP Settings & Save
```
- Name: Azure AD Secure LDAP
- Server URL: ldaps://ldaptest.mydomain.com:636
- Username: DOMAIN\ldapbind
- Password: Password created for the ldapbind user
- SSL Mode: SSL
- Verify Certificated: Unchecked
```

5. Navigate to LDAP --> Azure AD Secure LDAP (or whatever name you gave it) --> Connection

6. Click the Test Connection (up arrow) icon to test. Confirmation should appear "The LDAP Connection is valid."
&nbsp;<img width="500" alt="image" src="https://github.com/BlargoKRM/Azure-ARIS/assets/28100515/4854a403-cc44-4c97-bdab-a7f8a47035cd">
&nbsp;   
&nbsp;Getting an error? Check out the log file on the server:   
`cat /home/ARIS10/cloudagent/work/work_umcadmin_m/base/logs/ldap.log`


7. Under Behavior, edit/save the setting. For example:   
`Paths for user search: DC=mydomain,DC=com`

8. Under User attribute mapping, edit/save the settings. For example:   
`Name: mail`

### Import LDAP Users
1. Login to ARIS and navigate to Administration --> User Management

2. Select **Additional Functions** --> **Start LDAP import** from the right hand menu

3. Under the filter, test with a user by entering *keith* into the **User name** field.

4. Click **Preview**

5. User(s) should appear. If all good, click **Start import**
