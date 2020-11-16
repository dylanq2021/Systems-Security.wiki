## Installing a Certificate Authority on Server 2019
This step can be done either through Powershell or the Server Manager GUI. I chose to use the GUI for my project. The first step is to select Manage --> Add Roles and Features. Select Active Directory Certificate Services under the Server Roles. The rest of the options can be left as default but it is important that you install a Root Certificate authority. 

Once the CA is set up, the certificate must be created and then moved over to the Ubuntu Linux client. The certificate can be created by opening the Certificate Manager and copying an existing template. Right-click on Kerberos Authentication and select Duplicate Template. Open the properties of the New Template and then make the following changes.  

* Under General, check Publish certificate in AD
* Under Request Handling, check Allow private key to be exported
* Under Subject name, ensure DNS name is checked
* When you're all set, click Apply

After the template is created, right-click on Certificate Templates and select New --> Certificate Template to Issue and select the templater just created. Open the Master Connsole under File --> Add/Remove snap-in --> select certificate and add it. Select Computer account and Local computer. Right-click on Personal --> Certificates and click Request for new Certificate. Once the certificate is created, right-click and select export. Export as a Base-64 encoded X.509 .CER file. Next, copy to certificate over to the Linux client using SCP.

`scp cert.crt champuser@10.0.5.6:/home/champuser/Downloads/cert.crt`

## Installing a Certificate on Xubuntu
On xubuntu-lan, move the cert and run the certificate update utility.

`sudo mv cert.crt /usr/local/share/ca-certificates/`

`sudo update-ca-certificates`

## Setting up LDAP on Linux
The first step is to install JXplorer, a client that will establish LDAP connections. 

`sudo apt-get update`

`sudo apt-get install jxplorer`

I had to add my AD Server to /etc/hosts as well as define the search domain in the IPv4 Setting. JXplorer can be run using the command:

`sudo jxplorer`

In JXplorer, select Security --> Trusted Servers and CAs and add the certificate that was copied over. To connect to AD, select File --> Connect and input the necessary information. For my project, I put in the Host, Port), Base DN, Level, User DN, and Password. Port 389 is the base port, but that is insecure as passwords are transmitted in plain-text. Port 636 can be used as it is reserved for LDAP over TLS which is more secure. Once the information has been input, select connect and you are done.
***
[Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=0708682d-a4ec-41cb-abf1-ac75002d2f29)
***
[[LDAP Reflections]]
***
## References
https://www.miniorange.com/guide-to-setup-ldaps-on-windows-server

https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/enable-ldap-over-ssl-3rd-certification-authority

https://www.datasunrise.com/blog/professional-info/integrating-a-linux-machine-into-windows-active-directory-domain/

https://askubuntu.com/questions/1004745/java-cant-find-cacerts