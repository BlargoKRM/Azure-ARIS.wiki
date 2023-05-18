The initial scripts to create the VMs and only configure ARIS for local network access. To get access to ARIS from the web, I followed these steps:

### Prerequisites

* Public IP for the ARISapp-vm
* SSH access into ARISapp-vm (See [10b-Connect to App Linux VM.ps1](https://github.com/BlargoKRM/Azure-ARIS/blob/main/PowerShell/10b-Connect%20to%20App%20Linux%20VM.ps1))
* DNS Server Access for your domain

### Steps
1. In your DNS environment, create an A record to point to the ARISapp-vm Public IP Address.   
`Type: A`  
`Name: aristest.mydomainname.com`  
`Value: 52.235.146.999`  

2. Connect to the ARISapp-vm and run the following commands to configure the URL (replacing values as needed):   
At the [arismaster@ARISapp-vm ~] prompt:   
`sudo -i`  
`iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 1080`  
`iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 1443`  
`iptables-save > /etc/sysconfig/iptables`  
`acc10.sh -h localhost -pwd g3h31m -u Clous`  
&nbsp;   
At the ACC+ localhost> prompt:    
`stop zoo_m`  
`stop loadbalancer_m`  
`reconfigure loadbalancer_m +HTTPD.servername="aristest.mydomainname.com"`  
`reconfigure loadbalancer_m +zookeeper.application.instance.host="aristest.mydomainname.com" `  
`start zoo_m`  
`start loadbalancer_m`  
&nbsp;   
_Note: Doing this will 'break' the original url of http://ARISapp-vm when testing from the ARISsetup-vm._   

