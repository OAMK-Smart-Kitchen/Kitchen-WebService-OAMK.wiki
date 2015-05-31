## Server Requirements
- [Strato.de V-Server](http://www.strato.de/windows-vserver/)
- [Microsoft Windows Server 2012 R2](https://www.microsoft.com/en-us/server-cloud/products/windows-server-2012-r2/)
- [Plesk v12](http://www.plesk.com/)
- [Microsoft Sql Server 2014 Express](https://www.microsoft.com/en-us/server-cloud/products/sql-server/)
- [Microsoft Web Deploy](http://www.iis.net/downloads/microsoft/web-deploy)

## Host Computer Requirements
- [Windows 8.1 Pro x64](http://www.microsoftstore.com/store/msusa/en_US/pdp/Windows-8.1-Pro/productID.288401500) or Higher
- [Visual Studio 2013](https://www.visualstudio.com/products/visual-studio-ultimate-with-MSDN-vs) or Higher
- [Postman (for Chrome)](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en)
- [SQL Server 2014 Management Studio](https://msdn.microsoft.com/en-us/sqlserver2014express.aspx)

## Server Configurations
Cloud Virtual Machine with Plesk v12 installed.

First you need to have a remote desktop to the server.
Go to your Plesk panel e.g. https://server.example.net:8443 (depends on your hosting provider)
Login and go to 'Server' in the menu

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_1.png)

Select Firewall under Security

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_2.png)

Click on Firewall rules

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_3.png)

Enable the Remote Desktop<br />
When you want to use SQL Server 2014 Management Studio enable MS SQL over TCP Protocol.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_4.png)

Open on your computer Remote Desktop and make connection to you remote server.

How to get access to the MS Sql Server?<br />
You can do it with Plesk (see discription Firewall Plesk) or you can open the Windows Firewall and add a rule with local port 1433 over TCP to the incoming rules.

For development open the MS SQL

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_5.png)

How to open the webpage/app you created on the remote server?<br />
Open InternetInformationService (IIS)-Manager<br />
Go to your site that you've created.<br />
Show options and click on Show Site Bindings<br />
Click on add.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/server-configuration/sc_6.png)

Chose a port you want for the localhost and click Ok<br />
Now you can navigate with the browser on your server to [http://localhost:84]()
