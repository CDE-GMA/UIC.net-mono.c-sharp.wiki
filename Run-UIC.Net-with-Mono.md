**Cross platform, open source .NET framework**

[http://www.mono-project.com/](http://www.mono-project.com/)

Sponsored by Microsoft, Mono is an open source implementation of Microsoft's .NET Framework based on the ECMA standards for C# and the Common Language Runtime. A growing family of solutions and an active and enthusiastic contributing community is helping position Mono to become the leading choice for development of cross platform applications.

# Supported Platforms:
* Linux
   * Ubuntu
   * Debian
   * Raspbian
   * CentOS
* Windows

# How To
1. install mono for [Linux](https://download.mono-project.com/sources/mono/) or [windows](http://www.mono-project.com/download/#download-win)
   1. The evaluated versions of Mono are:

      * 4.6.2
      * 4.8.1.0
      * 5.0.1.1
      * 5.8.022
   1. Build Mono
Build Mono

    1. Download the preferred Mono version

    1. Install the prerequisites and run the autogen.sh script
        ```
        $ sudo apt-get install automake
        $ sudo apt-get install autoconf
        $ sudo apt-get install libtool
        $ ./autogen.sh
        ``` 


    1. Compile Mono with the Makefile
        ```
        $ make -j4
        $ sudo make install -j4
        ```
1. Modify the UIC sources
   * In order to run the UIC on a Linux system, the source code of the UIC has to be modified. Otherwise the shared object for the EAPI cannot be found.

   * Following files have to be modified:

	```
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.SystemInformation\EApi\BoardInformation\BoardInformationDriver.cs(29):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.SystemInformation\EApi\BoardInformation\BoardInformationDriver.cs(32):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.I2c\EApi\i2c\I2cDriver.cs(18):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.I2c\EApi\i2c\I2cDriver.cs(21):        [DllImport("Eapi_1.dll")]       
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.I2c\EApi\i2c\I2cDriver.cs(24):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.I2c\EApi\i2c\I2cDriver.cs(27):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Gpio\Eapi\GpioDriver.cs(29):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Gpio\Eapi\GpioDriver.cs(32):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Gpio\Eapi\GpioDriver.cs(35):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Gpio\Eapi\GpioDriver.cs(38):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Gpio\Eapi\GpioDriver.cs(41):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Shared\EapiInitializer.cs(14):        [DllImport("Eapi_1.dll")]
	UIC.net-mono.c-sharp-master\UIC\UIC.EDM.EApi.Shared\EapiInitializer.cs(17):        [DllImport("Eapi_1.dll")]
	```

   * Following correction has to be made in all above files.
        
        ```
        [DllImport("Eapi_1.dll")] --> changed to -->  [DllImport("libEAPICGT.so")]
        ```
        
   * Build the sources again on the host system and copy the modified binaries to the Linux target system.

1. run the previously build UIC.NET solution 
   * prompt>mono <solution path>\Uic.Net\UIC\UIC.SGeT.Launcher\bin\Debug\UIC.SGeT.Launcher.exe