There were the options used for the manual install of ARIS on the Windows VM using setup.exe (without the silent install):

`...\Windows setup\ARIS_Server\setup.exe NO_VALIDATION`

- Install ARIS Server on Remote Computer: **ARISapp-vm**
- Select Desired ARIS Products
- Specify External IP - Leave defaults; change later after local testing first
- Change ARIS Agent User Credentials - Leave defaults; change later after local testing first
- Specify Port Number - Leave defaults; change later after local testing first
- Select Desired Required Memory Option - This documentation built with Medium option
- Import License - Leave defaults; change later after local testing first
- Select **Microsoft SQL Database** Management System
- Select JDBC Driver - Locate **C:\SetupTools\sqljdbc_12.2\enu\mssql-jdbc-12.2.0.jre11.jar**
- SQL Database Parameters:
   -   Server: **ARISsql-vm**
   -   Port: **1433**
   -   Database Name: **ARIS10DB**
   -   Application User: **ARIS10**
   -   Password: ***ARIS!1dm9n#**
- Specify Schema Names:
   -   Master: **ARIS_MASTER**
   -   Default: **ARIS_DEFAULT**
-  SQL Connection URL: Leave deaults
-  Specify Mail Server Connection: **Uncheck** Enable Mail Processing (unless you know SMTP settings)
-  Specify Server Connection: Leave defaults
-  Select Start Mode: Start Automatically