Run Start-Sleep -Seconds 3
Invoke-RestMethod :  
 
 
IIS 10.0 Detailed Error - 500.19 - Internal Server Error 
 
 
 
 
 
 
 
 
  HTTP Error 500.19 - Internal Server Error 
  The requested page cannot be accessed because the related configuration data for the page is invalid. 
 
 
 
 Detailed Error Information: 
   
    
    Module&nbsp;&nbsp;&nbsp;IIS Web Core 
    Notification&nbsp;&nbsp;&nbsp;Unknown 
    Handler&nbsp;&nbsp;&nbsp;Not yet determined 
    Error Code&nbsp;&nbsp;&nbsp;0x8007000d 
    Config Error&nbsp;&nbsp;&nbsp;Unrecognized attribute 'responseBufferLimit'
 
Config File&nbsp;&nbsp;&nbsp;\\?\C:\Projects\tv4all\backend\web.config 
    
   
   
    
    Requested URL&nbsp;&nbsp;&nbsp;http://localhost:8001/api/health 
    Physical Path&nbsp;&nbsp;&nbsp; 
    Logon Method&nbsp;&nbsp;&nbsp;Not yet determined 
    Logon User&nbsp;&nbsp;&nbsp;Not yet determined 
     
    
    
   
  
 
   
     
    Config Source: 
       39:     &lt;!-- Disable response buffering so live video chunks stream immediately --&gt;
   40:     &lt;serverRuntime responseBufferLimit=&quot;0&quot; /&gt;
   41: 
 
     
   
 
 
 More Information: 
  This error occurs when there is a problem reading the configuration file for the Web server or Web application. In 
some cases, the event logs may contain more information about what caused this error. 
  View more information &raquo; 
   
  
 
 
 
 
At C:\actions-runner\_work\_temp\40f6a704-2fac-4e3d-b48f-3e6a1e3e717c.ps1:3 char:11
+ $health = Invoke-RestMethod -Uri "http://localhost:8001/api/health" - ...
+           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (System.Net.HttpWebRequest:HttpWebRequest) [Invoke-RestMethod], WebExc 
   eption
    + FullyQualifiedErrorId : WebCmdletWebResponseException,Microsoft.PowerShell.Commands.InvokeRestMethodCommand
Error: Process completed with exit code 1.