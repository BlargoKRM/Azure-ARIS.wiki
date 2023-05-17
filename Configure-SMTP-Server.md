We are using GCC High for our Microsoft 365 instance and it was just a pain to setup SMTP access. So, I went the free route and created an account with [Brevo](https://www.brevo.com/) (Formerly sendinblue). However, use whatever you'd like!

### Prerequisites

* SMTP Server Host, Port, Username, Password
* If using Brevo / sendinblue, create an SMTP key here: https://app.brevo.com/settings/keys/smtp 

### Steps
1. Connect to the ARISapp-vm and run the following commands to configure the URL (replacing values as needed):   
At the [arismaster@ARISapp-vm ~] prompt:   
`acc10.sh -h localhost -pwd g3h31m -u Clous`  
&nbsp;   
At the ACC+ localhost> prompt:    
`set mail.notification.enabled=true `  
`set mail.smtp.host=smtp-relay.sendinblue.com`  
`set mail.smtp.port=587`  
`set mail.smtp.username="me@you.com"`  
`set mail.smtp.password=blahblahblahtext`   
`set mail.recipients="me@you.com"`  
`set mail.sender.address="me@you.com"`  
&nbsp;   
