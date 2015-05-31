**How to access remote the database with SQL Server Management Studio?**<br />

Open the SQL Server 2014 Configurations-Manager

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/sql-server-management-studio/sq_1.png)

Go to **Protocol for Network configurations** and click the one you want then **enable/activate TCP/IP**.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/sql-server-management-studio/sq_2.png)

Go to IPAll make sure **TCP Dynamic Ports** is blank and that TCP Port is set to **1433**.<br />
I didn't know that I have to do this step. I couldn't connect from remote and I did some troubleshooting with `netstat -an` in the cmd. <br />
The console showed me that the port **1433** wasn't listening. I searched it on the internet and found that I have to enter the port into the settings from TCP/IP.<br />
Conclusion: Opening a port in **Windows Firewall** is not enough.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/sql-server-management-studio/sq_3.png)

Restart the SQL Server

Don't forget to open the TCP port 1433 in the firewall.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/sql-server-management-studio/sq_4.png)

Open the program Microsoft SQL Server Management Studio, right click on the server. Open connections and make sure that the remote connection is turned on.

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/sql-server-management-studio/sq_5.png)


Source: http://blogs.msdn.com/b/walzenbach/archive/2010/04/14/how-to-enable-remote-connections-in-sql-server-2008.aspx