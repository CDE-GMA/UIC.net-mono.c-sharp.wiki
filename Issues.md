Following issues has been discovered in the installation and usage process of the UIC

## MQTT Port Issue
In order to establish a successful connection to the supported Iot Services AWS, Azure and M2MGO the MQTT ports **8883** and **8443** must be available in your network.

## Mono version issue (Ubuntu 16.04 & 18.04)
   * Mono framework must support .NET 4.5.
   * Mono version 4.2.1 seems not to support .NET 4.5. The error below shows that a method is missing that exists only since .NET 4.5.
       * https://docs.microsoft.com/en-us/dotnet/api/system.net.http.webrequesthandler.servercertificatevalidationcallback?redirectedfrom=MSDN&view=netframework-4.7.2#System_Net_Http_WebRequestHandler_ServerCertificateValidationCallback

``` python
[ERROR][Launcher] Method 'HttpWebRequest.set_ServerCertificateValidationCallback' not found. -  System.MissingMethodException: Method 'HttpWebRequest.set_ServerCertificateValidationCallback' not found.
at UIC.Communication.M2mgo.ProjectAgent.WebApi.ProjectCloudWebApiWrapper.SynchronizeEmbeddedModuleFunctions (UIC.Communication.M2mgo.ProjectAgent.M2mgoProjectAgentConfiguration configuration, UIC.Communication.M2mgo.ProjectAgent.WebApi.datamodel.SgetEmbeddedDriverModuleAppliance sgetEmbeddedDriverModuleAppliance) <0x410c93d0 + 0x0025b> in <filename unknown>:0
at UIC.Communication.M2mgo.ProjectAgent.M2mgoProjectAgent.Synchronize (EdmCapability edmCapability) <0x410c76f0 + 0x0003b> in <filename unknown>:0
at UIC.SGET.ConnectorImplementation.SgetUniversalIotConnector.Initialize (UIC.Framework.Interfaces.Edm.EmbeddedDriverModule[] embeddedDriverModules) <0x410bf7c0 + 0x00420> in <filename unknown>:0
at UIC.SGeT.Launcher.Launcher.Main () <0x4101fd50 + 0x001e2> in <filename unknown>:0 
```
* Working Mono Versions
    * Mono version 4.6.2
    * Mono version 4.8.1.0
    * Mono version 5.0.1.1
    * Mono version 5.8.022

* The most recent mono version 5.18 and 5.16 throws following Unhandled Exception:
```python
Unhandled Exception:
System.NullReferenceException: Object reference not set to an instance of an object
at UIC.SGeT.Launcher.Launcher.Main () [0x0008e] in <ef73ccba645f45488b38fde36d1b68be>:0
[ERROR] FATAL UNHANDLED EXCEPTION: System.NullReferenceException: Object reference not set to an instance of an object
at UIC.SGeT.Launcher.Launcher.Main () [0x0008e] in <ef73ccba645f45488b38fde36d1b68be>:0 
```

## Library Import Issue
* Running on Linux with Mono framework, the Eapi_1.dll can not be found. The Import function in the sources has to be modified
* Change the "Eapi_1.dll" to "libEAPICGT.so"
```pyhon
[DllImport("Eapi_1.dll")] ---> [DllImport("libEAPICGT.so")]
``` 
* There should be a dynamic library import selection for the Eapi shared object/DLL that recognizes the system/OS and imports the relevant shared objects/DLL