***
## What are the system-requirements to run Spec Explorer 2010 Reviver? <br> 
We have tested on several systems using: <br>
- Windows 7/8/10 using Home/Professional <br>
- Several IDE's: <br>
SharpDevelop Version : 5.1.0.5216-0e58df71 <br>
Microsoft Visual Studio Professional 2012 Version 11.0.50727.1 RTMREL <br>
Microsoft Visual Studio Express 2015 for Windows Desktop Version 14.0.23107.0 D14REL <br>
Though you need no IDE at all if you model inside the cord script on an existing adapter.<br>
- Microsoft .NET Framework Version v4.0.30319 (and many subversion).<br>
Only very few smaller issues occurred (e.g. enums had a problem in a certain .Net Framework version).<br>
***

## I get a runtime error starting the Reviver: <br>

`Cannot load assembly. Error details: System.IO.FileLoadException: Could not load file or assembly 'file:///Microsoft.GraphTraversal.dll' or one of its dependencies. Operation is not supported. (Exception from HRESULT: 0x80131515) File name: … An attempt was made to load an assembly from a network location which would have caused the assembly to be sandboxed in previous versions of the .NET Framework.` <br> 
<br>
In most cases you have not unpacked the binaries yourself.<br>
You downloaded them from GitHub using the web-browser. <br>
The problem with that is, that security can block the local loading of dll's downloaded from unsecured sources.<br>
We can't guarantee you that the binaries are unmodified.<br> 
So please download Spec Explorer directly from Microsoft and unpack the msi-File as described on the main-page.

