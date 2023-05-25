### Prerequisites

* [Azure AD Secure LDAP Setup](https://learn.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-ldaps)

### Azure AD Steps
1. In the Azure portal, access your Azure Active Directory Services

2. Create a new App Registration. For example:
- Name: ARIS App
- Redirect URI Type: Web
- Redirect URL: https://aristest.mydomain.com/umc/rest/saml/initsso/
&nbsp;   
&nbsp;<img width="500" alt="image" src="https://github.com/BlargoKRM/Azure-ARIS/assets/28100515/1868a07f-63bf-42a9-b374-f0c70df88d52">

3. From the App Registration, you will need to copy/save the values from:
- Application (client) ID (for example: 2fae65de-432e-40fd-a1f1-50546be8a11f)
- Directory (tenant) ID (for example: e107a1de-b4c7-4204-ba3e-7b71f4ac9906)
&nbsp;   
&nbsp;<img width="500" alt="image" src="https://github.com/BlargoKRM/Azure-ARIS/assets/28100515/fc04928b-dd8f-47e8-8cc1-338fda6954be">

4. Click Endpoints, copy/save the text from the SAML-P sign-on endpoint value:   
- For example: https://login.microsoftonline.us/e107a1de-b4c7-4204-ba3e-7b71f4ac9906/saml2
&nbsp;<img width="500" alt="image" src="https://github.com/BlargoKRM/Azure-ARIS/assets/28100515/a84bd22a-7000-4c78-8128-6761a2e6543c">


### ARIS Steps
1. Navigate to Administration --> Configuration --> User management --> SAML --> General

2. Edit/Save the settings:
- Enable single sign on: **Checked**
- Binding: **Redirect**
- Identity provider ID: https://sts.windows.net/ **Directory (tenant) ID ** (for example: https://sts.windows.net/e107a1de-b4c7-4204-ba3e-7b71f4ac9906/)
- Service provider ID: **Application (client) ID** (for example: 2fae65de-432e-40fd-a1f1-50546be8a11f)
- Single sign-on URL: **SAML-P sign-on endpoint** (for example: https://login.microsoftonline.us/e107a1de-b4c7-4204-ba3e-7b71f4ac9906/saml2)
&nbsp;   
&nbsp;<img width="500" alt="image" src="https://github.com/BlargoKRM/Azure-ARIS/assets/28100515/eb914454-4273-4cab-b660-a71aeaede0dc">

3. Navigate to Advanced Settings and edit/save
- Automatically create user: **Enabled** (if desired)
- Authentication context comparison: **exact**
- NameID Format: **emailAddress**

### Test SSO
1. Open a new Incognito Browser window
2. Access your ARIS url (https://aristest.mydomain.com)
3. You should be prompted with the Microsoft Login
4. Login success!

### Note
- Have an oops and the SSO fails and you can't get back in? Try https://aristest.mydomain.com/?skipsso=true