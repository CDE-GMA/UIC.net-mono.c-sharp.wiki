The UIC.NET reference implementation was written in C#. The IDE is Visual Studio 2017. The following steps guides you through the setup process:

1. Download and install the Visual Studio 2017 (a free Community Edition is available)
1. create a fork of the repo in order to make changes without interfering this repository
1. clone or download the repo to your local drive and open the solution with the Visual Studio IDE
1. Make sure that **UIC.SGeT.Launcher**-Project is set as Startup Project 
   * The project name in the solution explorer must be bold
   * If not, right-click on the project in the solution explorer and click on set as start project
1. Configure the needed target platform (Any CPU, x86 or x64)
1. Compile UIC.NET solution

[[https://github.com/sgetuic/UIC.net/blob/master/UIC/Resources/GettingStartedVisualStudio.png|alt=octocat]]

## Using the supported communication agents
The UIC is able to use different communication agents, which are used to communicate with the supported Iot Services AWS, M2MGO, AZURE. 
To select one of the communication agents, a config file has to be created called **uic_config.json** and placed in the same directory as the **UIC.SGeT.Launcher.exe**, which might be
**UIC.net-mono.c-sharp\UIC\UIC.SGeT.Launcher\bin\x64\Release** depending which build target you choose in VS2017. 
When there is no **uic_config.json** in the directory a backup file **uic_config_bak.json** will be created, which can be modfified and canged to **uic_config.json**

**uic_config.json:**
``` python
{
  "ProjectKey": "26895846c960465ebd89f28d10e6460c",
  "IsEdmSnychronizationEnabled": true,
  "ProjectJsonFilePath": ".\\project.json",
  "IsRemoteProjectLoadingEnabled": true,
  "CommunicationAgent": "[CommunicationAgent]"
}
```

### 1. M2MGO 
		1. In Order to use the M2MGO communication agent, replace the "[CommunicationAgent]" in the **uic_config.json** with "M2MGO". 
		1. Change the Project Key to the one that suits you project.
		1. Start the UIC by double cklicking the **UIC.SGeT.Launcher.exe**.


### 1. AZURE
		1. Create an Azure Account https://azure.microsoft.com/en-us/free/ 
		1. Create a Azure Iot Hub https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-send-telemetry-c#create-an-iot-hub 
		1. Create 2 Iot Devices **"uic_device_mockup"** and **"uic_device_eapi"** https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-send-telemetry-c#register-a-device
			* After that you get a connection String of both devices that looks like this:
			HostName={YourIoTHubName}.azure-devices.net;DeviceId=uic_device_mockup;SharedAccessKey={YourSharedAccessKey}
			HostName={YourIoTHubName}.azure-devices.net;DeviceId=uic_device_eapi;SharedAccessKey={YourSharedAccessKey}
		1. Create a config file **"azure_communication_agent.json"** and insert YourIoTHubName and the SharedAccessKey of the 2 devices. Place this config file in the same directory as **UIC.SGeT.Launcher.exe**.
		
		``` python
		{
			"IotHubUri": "INSERT_YourIoTHubName",
			"DeviceKeys": {
				"uic_device_mockup": "INSERT_YourSharedAccessKey",
				"uic_device_eapi": "INSERT_YourSharedAccessKey"
		},
			"EdmMappings": {
				"1e7b861c-d6a0-4993-812e-0ffd42a4c77d": "uic_device_mockup",
				"b3bb9ffa-43ba-49f9-bbb2-40d1de291215": "uic_device_eapi",
				"d958bb24-7a1a-4cb6-bb7f-3a5868d3170d": "uic_device_eapi"
			}
		}
		```
	
		1. Change the "[CommunicationAgent]" with "AZURE"
		1.