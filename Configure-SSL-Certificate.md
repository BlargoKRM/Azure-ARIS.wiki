### Prerequisites

* [Configure Web Access](https://github.com/BlargoKRM/Azure-ARIS/wiki/Configure-Web-Access) Completed
* SSL Certificate for your domain (aristest.mydomain.com) - I got a free 90 day one from [ZeroSSL](https://zerossl.com/)  
* SSH access into ARISapp-vm (See [10b-Connect to App Linux VM.ps1](https://github.com/BlargoKRM/Azure-ARIS/blob/main/PowerShell/10b-Connect%20to%20App%20Linux%20VM.ps1))

### Steps
1. Get your SSL Cert  
_We need to copy them up to the server and then compress them into one file (ex: certs.zip) No matter what I tried on my local PC, couldn't get ARIS to read the file correctly I found that by compressing them on the server, things were great. Dunno!_

2. Copy files to server:   
`scp -i $KeyFile.FullName "private.key" arismaster@aristest.mydomain.com:/home/arismaster`  
`scp -i $KeyFile.FullName "server.crt" arismaster@aristest.mydomain.com:/home/arismaster`  

3. Connect to server:  
`ssh -i $KeyFile.FullName $VMUser@$AppIP`  

4. Create the zip file:  
`zip certs.zip private.key server.crt`  
`chmod 777 certs.zip`

5. Move the file to the ARIS10 folder  
Once again, not sure why I had to do this; Couldn't get anything else to work unless it was in this folder  
`sudo mv certs.zip /home/ARIS10/cloudagent`  

6. Connect to ACC:  
`acc10.sh -h localhost -pwd g3h31m -u Clous`  

7. Stop the loadbalancer:  
`stop loadbalancer_m`  

8. Install Cert:  
`enhance loadbalancer_m with sslCertificate local file "certs.zip"`  

9. Optionally, enforce https  
`reconfigure loadbalancer_m +HTTPD.EnforceHTTPS=true`  

10. Restart the loadbalancer:  
`start loadbalancer_m`  

If needed, view the error log for info on why loadbalancer doesn't start  
`cat /home/ARIS10/cloudagent/work/work_loadbalancer_m/httpd/logs/error.log`  

You should now be able to access https://aristest.mydomain.com/