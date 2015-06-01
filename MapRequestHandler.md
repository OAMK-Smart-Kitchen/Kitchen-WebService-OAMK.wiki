I asked a question on StackOverflow:
http://stackoverflow.com/questions/29914365/web-api-2-error-401-0-with-iis8-5-on-one-maphttproute 

I was testing with PostMan and everything worked fine. When I tried to do the same with the application it trowed a 404 error.

##HTTP Error 404.0 - Not Found, MapRequestHandler
I found on the internet some post about Server Side Includes. 

http://forums.iis.net/t/1178445.aspx?HTTP+Error+404+0+Not+Found+MapRequestHandler+Error+Code+0x80070002+ <br />
http://stackoverflow.com/questions/5677099/routing-http-error-404-0-0x80070002 <br />
Just found that lines below must be added to web.config file, now everything works fine on Prod server too.

```cs
  <system.webServer>
    <modules runAllManagedModulesForAllRequests="true" >
      <remove name="UrlRoutingModule"/>    
    </modules>
  </system.webServer>
```

Source: http://stackoverflow.com/questions/5677099/routing-http-error-404-0-0x80070002

##CORS
The second problem was that I only could have **one CORS Attribute at the same time**.

```cs
var corsAttr = new EnableCorsAttribute("http://app.verhofstadt.eu", "*", "*");
config.EnableCors(corsAttr);
```

I installed Server Side Includes on the server and local in IIS Express.<br />
To enable it local on IIS Express:<br />
`%userprofile%\documents\iisexpress\config\applicationhost.config`<br />
`%userprofile%\my documents\iisexpress\config\applicationhost.config`

Source: http://stackoverflow.com/questions/12946476/where-is-the-iis-express-configuration-metabase-file-found 

Find and change this line to `"Allow"`<br />
`<section name="serverSideInclude" overrideModeDefault="Allow" />`

On the server
**WINDOWS SERVER 2012 OR WINDOWS SERVER 2012 R2**
<ol>
<li>On the taskbar, click Server Manager.</li> 
<li>In Server Manager, click the Manage menu, and then click Add Roles and Features.</li> 
<li>In the Add Roles and Features wizard, click Next. Select the installation type and click Next. Select the destination server and click Next.</li> 
<li>On the Server Roles page, expand Web Server (IIS), expand Web Server, expand Application Development, and then select Server Side Includes. Click Next.</li> 
</ol>

![](https://github.com/OAMK-Smart-Kitchen/Kitchen-WebService-OAMK/blob/master/Documentation/wiki/MapRequestHandler/mp_1.png)

<ol start="5">
<li>On the Select Features page, click Next.</li> 
<li>On the Confirm installation selections page, click Install.</li> 
<li>On the Results page, click Close.</li> 
</ol>

Source: http://www.iis.net/configreference/system.webserver/serversideinclude